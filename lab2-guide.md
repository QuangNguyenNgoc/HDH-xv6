# Sổ tay Ôn tập & Vấn đáp Chuyên sâu — Lab 2 (xv6 System Calls)

> **Nhánh mã nguồn:** `lab2` (`15bd5f2`, theo `lab2/syscall`)  
> **Commit xv6 gốc (baseline):** `d5b09ff` (`syscall lab`)  
> **Phạm vi:** 3 system call mới (`trace`, `sysinfo`, `ptree`) + tiện ích `pstree` + đối chiếu `docs/Lab2_OS_System_Call.docx` & `docs/Report_2.pdf`.

---

## Phần 1: Bản đồ Lý thuyết Hệ điều hành ↔ Kiến trúc xv6 (Lab 2)

Lab 2 đưa bạn vượt qua ranh giới **User mode ↔ Kernel mode**. Mọi bài tập đều xoay quanh cách CPU RISC-V chuyển đặc quyền khi gặp `ecall`, cách kernel nhận tham số từ user space mà vẫn giữ an toàn bộ nhớ, và cách kernel đồng bộ bằng **spinlock** khi truy xuất tài nguyên dùng chung.

### 1.1. Chuyển chế độ U-mode ↔ S-mode & Đường đi của System Call trên RISC-V
- **Lý thuyết HĐH:** Hệ điều hành tách **User space (U-mode)** bị giới hạn quyền khỏi **Kernel space (S-mode)** nắm quyền điều khiển phần cứng và bảng tiến trình. Ứng dụng user không thể tự đọc trực tiếp `kmem.freelist` hay `proc[NPROC]`, mà phải nhờ cổng giao tiếp duy nhất là **System Call (trap có chủ đích)**.
- **Luồng thực thi từng bước trong xv6:**
  1. **User stub (`user/usys.pl` → sinh ra `user/usys.S`):** Mỗi mục `entry("xxx");` sinh ra đoạn assembly: nạp hằng số `SYS_xxx` vào thanh ghi **`a7`**, rồi gọi lệnh **`ecall`**, sau đó `ret`. Các đối số của hàm C đã nằm sẵn theo chuẩn gọi hàm RISC-V ở các thanh ghi `a0, a1, a2, ...`.
  2. **Phần cứng RISC-V khi thực thi `ecall`:**
     - Lưu địa chỉ lệnh `ecall` vào CSR `sepc`.
     - Ghi nguyên nhân trap vào `scause = 8` (Environment call from U-mode).
     - Chuyển từ U-mode lên S-mode, tắt ngắt, nhảy tới địa chỉ trong `stvec` (tức `uservec` nằm trên trang `TRAMPOLINE`).
  3. **`uservec` (`kernel/trampoline.S`):** Lưu toàn bộ 31 thanh ghi người dùng vào trang `TRAPFRAME` (`p->trapframe`), nạp stack kernel `p->trapframe->kernel_sp`, đổi thanh ghi bảng trang `satp` sang bảng trang kernel, và nhảy vào **`usertrap()`**.
  4. **`usertrap()` (`kernel/trap.c:37-84`):**
     - `p->trapframe->epc = r_sepc();` (dòng 51).
     - Kiểm tra `r_scause() == 8` (dòng 53).
     - **Cộng `p->trapframe->epc += 4;`** (dòng 61): lệnh `ecall` dài 4 bytes; nếu không cộng 4 thì khi `sret` quay về user space sẽ chạy lại chính lệnh `ecall` đó thành vòng lặp vô hạn!
     - Gọi `intr_on();` (dòng 65) rồi gọi **`syscall()`** (dòng 67).
  5. **`syscall()` (`kernel/syscall.c:166-184`):**
     - Đọc số hiệu `num = p->trapframe->a7;`.
     - Tra bảng con trỏ hàm `syscalls[num]` và thực thi `syscalls[num]()`.
     - Lưu kết quả trả về của hàm `sys_xxx()` vào **`p->trapframe->a0`**.
     - *(Điểm móc của Lab 2 Bài 1)*: Kiểm tra `p->trace_mask` để in log vết syscall ngay sau khi `a0` đã có giá trị trả về.
  6. **Quay về User (`usertrapret()` → `userret`):** Khôi phục các thanh ghi từ `p->trapframe` (trong đó `a0` mang giá trị trả về, `sepc` trỏ vào lệnh sau `ecall`), chuyển `satp` về bảng trang user, rồi thực thi `sret` hạ đặc quyền về U-mode.

```mermaid
sequenceDiagram
    participant U as User Space (U-mode)
    participant HW as CPU RISC-V + trampoline
    participant T as usertrap() [kernel/trap.c]
    participant S as syscall() [kernel/syscall.c]
    participant K as sys_xxx() [kernel/sysproc.c]

    U->>HW: Gọi stub(arg0, arg1) -> li a7, SYS_xxx; ecall
    Note over HW: sepc = PC, scause = 8, chuyển S-mode<br/>uservec lưu 31 thanh ghi vào p->trapframe
    HW->>T: nhảy usertrap()
    T->>T: trapframe->epc += 4; intr_on()
    T->>S: syscall()
    S->>K: syscalls[p->trapframe->a7]()
    K->>K: argint/argaddr đọc trapframe->a0..a5<br/>Xử lý & copyout() về user nếu cần
    K-->>S: return value (uint64)
    S->>S: p->trapframe->a0 = kết quả<br/>nếu (trace_mask & (1<<num)) -> printf(...)
    S-->>T: return
    T-->>HW: usertrapret() -> userret -> sret
    HW-->>U: Quay về U-mode tại epc+4, a0 = kết quả
```

### 1.2. Đọc tham số & Sao chép dữ liệu giữa Kernel ↔ User (`kernel/syscall.c`, `kernel/vm.c`)
- **Đọc tham số từ `trapframe` (`kernel/syscall.c:34-80`):** Kernel không nhận tham số trực tiếp qua C stack như hàm bình thường, mà đọc từ `p->trapframe->a0..a5` qua `argraw(n)`:
  - `argint(n, &val)`: lấy số nguyên 32-bit.
  - `argaddr(n, &addr)`: lấy địa chỉ 64-bit (`uint64`) do user truyền vào (chỉ là *địa chỉ ảo user*, chưa hề kiểm tra hợp lệ!).
  - `argstr(n, buf, max)`: lấy chuỗi qua `copyinstr`.
- **Vì sao kernel KHÔNG được phép ghi trực tiếp `*ptr = val` vào con trỏ user?**
  1. Khi đang chạy trong kernel, thanh ghi `satp` dùng **kernel pagetable**, không phải `p->pagetable` của tiến trình! Một địa chỉ ảo user (ví dụ `0x1000`) trong kernel pagetable không phải là trang nhớ của tiến trình đó (ở kernel `0x1000` không ánh xạ hoặc là địa chỉ thiết bị MMIO).
  2. Người dùng có thể truyền con trỏ rác, `NULL`, hoặc địa chỉ vượt vùng được phép ghi (ví dụ `0xeaeb0b5b00002f5e` trong `sysinfotest`, hoặc trỏ vào `TRAMPOLINE` / vùng chỉ đọc).
- **Giải pháp chuẩn — `copyout(pagetable, dstva, src, len)` (`kernel/vm.c:359-383`):**
  - Tự dùng phần mềm đi bộ trên `p->pagetable` qua `walk(pagetable, va0, 0)`.
  - Kiểm tra **đủ 4 điều kiện**: `pte != 0`, `PTE_V`, `PTE_U` (thuộc user), và **`PTE_W`** (cho phép user ghi!). Nếu bất kỳ kiểm tra nào trượt hoặc `va0 >= MAXVA` → trả `-1` an toàn, không bao giờ gây kernel panic!

### 1.3. Quản lý RAM trống & Thứ tự khóa Spinlock
- **Cấp phát trang vật lý (`kernel/kalloc.c:17-91`):** Toàn bộ RAM trống từ `end` đến `PHYSTOP` (128MB) được chia thành các trang 4096 bytes (`PGSIZE`). Mỗi trang trống không cần cấp phát struct ngoài, mà kernel đặt thẳng con trỏ `struct run { struct run *next; }` vào **8 byte đầu của chính trang RAM trống đó**, nối thành danh sách liên kết đơn `kmem.freelist`, bảo vệ bởi `kmem.lock`.
- **Bảng tiến trình & Thứ tự khóa (`kernel/proc.c`):**
  - Toàn hệ thống có mảng tĩnh `struct proc proc[NPROC]` (`NPROC = 64`).
  - Mỗi tiến trình có khóa riêng `p->lock` bảo vệ `state`, `pid`, `chan`, `killed`, `xstate`.
  - Riêng trường **`p->parent`** được bảo vệ bởi khóa toàn cục **`wait_lock`** (`kernel/proc.h:95-96`), vì `reparent()` và `wait()` cần duyệt nhiều tiến trình cha-con cùng lúc.
  - **Quy tắc chống Deadlock AB-BA của xv6:** Trong `wait()` (`kernel/proc.c:397-405`) và `exit()` (`kernel/proc.c:368-376`), xv6 luôn lấy **`wait_lock` TRƯỚC, rồi mới lấy `p->lock`**. Bất kỳ hàm mới nào (như `get_ptree()`) muốn đọc `p->parent` và `p->state` cùng lúc **bắt buộc** phải giữ đúng thứ tự: `acquire(&wait_lock)` → `acquire(&p->lock)`.

```mermaid
flowchart TD
    G["get_ptree(buf_addr, max)"] --> V{"buf_addr == 0 hoặc max <= 0?"}
    V -->|Có| E1["Trả về -1"]
    V -->|Không| P1["Pha 1: Duyệt proc[NPROC] (giữ/nhả từng p->lock) đếm count != UNUSED"]
    P1 --> C{"count > max?"}
    C -->|Có| E2["Trả về -1 (tránh ghi dở dang)"]
    C -->|Không| P2["Pha 2: Duyệt từng slot p trong proc[NPROC]"]
    P2 --> L1["acquire(&wait_lock) -> acquire(&p->lock)"]
    L1 --> S["Nếu state != UNUSED: chép pid, ppid, state, sz, name ra biến stack info"]
    S --> L2["release(&p->lock) -> release(&wait_lock)"]
    L2 --> T{"is_active && written < max?"}
    T -->|Vượt max| E3["Trả về -1 (chốt chặn TOCTOU)"]
    T -->|Hợp lệ| CO["copyout(pagetable, buf_addr + written*sizeof, &info, sizeof)"]
    CO --> W["written++ -> lặp tiếp -> return written"]
```

---

## Phần 2: Tổng quan `git diff` Lab 2

So sánh `git diff d5b09ff..refs/heads/lab2` có **11 file thay đổi/thêm mới** (`+279` dòng thêm, `-1` dòng xóa). *(Lưu ý: `kernel/sysinfo.h`, `user/trace.c`, `user/sysinfotest.c` đã tồn tại sẵn trong commit gốc `d5b09ff` của nhánh `syscall` nên không nằm trong diff.)*

| STT | File | Trạng thái | Tác giả (theo Báo cáo) | Vai trò trong hệ thống |
|---|---|---|---|---|
| 1 | `Makefile` | Sửa (`+3/-1`) | Chung | Thêm `$U/_trace`, `$U/_sysinfotest`, `$U/_pstree` vào `UPROGS`. |
| 2 | `kernel/syscall.h` | Sửa (`+3`) | Chung | Định nghĩa `SYS_trace 22`, `SYS_sysinfo 23`, `SYS_ptree 24`. |
| 3 | `user/user.h` | Sửa (`+5`) | Chung | Forward declare `struct sysinfo;`, `struct ptreeinfo;` và prototype 3 syscall `trace`, `sysinfo`, `ptree`. |
| 4 | `user/usys.pl` | Sửa (`+3`) | Chung | Thêm `entry("trace")`, `entry("sysinfo")`, `entry("ptree")` để sinh stub `ecall`. |
| 5 | `kernel/proc.h` | Sửa (`+1`) | Minh | Thêm `int trace_mask;` vào `struct proc`. |
| 6 | `kernel/syscall.c` | Sửa (`+37`) | Minh + Chung | Khai báo `extern` & đăng ký bảng `syscalls[]`, thêm mảng `syscall_names[]`, chèn logic in trace trong `syscall()`. |
| 7 | `kernel/kalloc.c` | Sửa (`+18`) | Quang | Thêm `uint64 freemem_count(void)` đếm tổng byte RAM trống. |
| 8 | `kernel/proc.c` | Sửa (`+82`) | Minh + Quang | Khởi tạo/reset/kế thừa `trace_mask` (`allocproc`, `freeproc`, `fork`); thêm `nproc_count()` và `get_ptree()`. |
| 9 | `kernel/sysproc.c` | Sửa (`+50`) | Minh + Quang | Khai báo `extern` 3 hàm phụ trợ; cài đặt `sys_trace()`, `sys_sysinfo()`, `sys_ptree()`. |
| 10 | `kernel/ptree.h` | Thêm mới (13 dòng) | Quang | Định nghĩa `struct ptreeinfo` dùng chung giữa kernel và user space. |
| 11 | `user/pstree.c` | Thêm mới (64 dòng) | Quang | Chương trình user gọi `ptree()` và dựng cây tiến trình cha-con theo DFS. |

---

## Phần 3: Giải phẫu chi tiết từng bài

### Bài 1: System Call `trace`

#### (a) Luồng thực thi đầu-cuối (`trace 32 grep hello README` và `trace 2 usertests forkforkfork`)
1. `user/trace.c` (có sẵn trong MIT repo) kiểm tra `argc >= 3` và `argv[1]` bắt đầu bằng chữ số `'0'..'9'`, gọi **`trace(atoi(argv[1]))`** (với `32 = 1 << 5 = 1 << SYS_read`), rồi sao chép `argv[2..]` sang `nargv` và gọi **`exec("grep", nargv)`**.
2. Vì `exec()` chỉ thay thế bảng trang và bộ nhớ user của tiến trình hiện tại, **giữ nguyên `struct proc`**, nên trường `p->trace_mask` vừa được `sys_trace()` ghi nhận giá trị `32` vẫn tồn tại khi `grep` chạy!
3. Mỗi lần `grep` gọi `read()`, vào `syscall()` (`kernel/syscall.c:166-184`):
   - `num = p->trapframe->a7` (`= SYS_read = 5`).
   - `p->trapframe->a0 = syscalls[5]();` (`sys_read()` trả về số byte đọc được).
   - Kiểm tra `(p->trace_mask & (1 << 5)) != 0` → đúng! Kernel in `"3: syscall read -> 1023"`.
4. Nếu `grep` hoặc `usertests forkforkfork` gọi `fork()`, hàm `fork()` sao chép `np->trace_mask = p->trace_mask;` nên toàn bộ con cháu đều thừa hưởng mask và tiếp tục in log.

#### (b) Giải phẫu từng dòng code & biến
- **`kernel/proc.h:107`:** `int trace_mask;` — Mỗi bit $k$ ($0 \le k \le 31$) tương ứng với một số hiệu syscall `k` từ `1..24`. Lưu ý kiểu `int` (32 bit có dấu).
- **`kernel/proc.c:149` (`allocproc`) & `kernel/proc.c:173` (`freeproc`):** Gán `p->trace_mask = 0;` ở cả lúc cấp phát và lúc giải phóng. Đảm bảo tiến trình thường không bật `trace` luôn có mask bằng 0 và không bị "dính" mask cũ khi tái sử dụng slot `proc[i]`.
- **`kernel/proc.c:301` (`fork`):** `np->trace_mask = p->trace_mask;` — Đặt trong `fork()` ngay cạnh dòng copy `np->sz = p->sz;` giúp con kế thừa đúng cấu hình theo dõi của cha tại thời điểm phân nhánh.
- **`kernel/sysproc.c:101-108` (`sys_trace`):**
  ```c
  uint64 sys_trace(void) {
    int mask;
    argint(0, &mask);
    myproc()->trace_mask = mask;
    return 0;
  }
  ```
  Đọc đối số thứ 0 từ `trapframe->a0` vào `mask` rồi ghi thẳng vào `myproc()->trace_mask`, trả về `0`. (Nếu gọi `trace(mask)` một lần nữa với mask mới như `0`, mask sẽ bị ghi đè — tắt trace.)
- **`kernel/syscall.c:138-163` (`syscall_names[]`):**
  Dùng **C designated initializer** (`[SYS_fork] "fork"`, ..., `[SYS_ptree] "ptree"`). Nhờ vậy chỉ số mảng khớp tuyệt đối với hằng số `#define SYS_xxx` trong `kernel/syscall.h` bất chấp thứ tự dòng. Các ô không khai báo (như ô `[0]`) mặc định được trình biên dịch khởi tạo bằng `0` (`NULL`).
- **`kernel/syscall.c:175-178` (`syscall`):**
  ```c
  p->trapframe->a0 = syscalls[num]();
  if((p->trace_mask & (1 << num)) != 0) {
    printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], (int)p->trapframe->a0);
  }
  ```
  - **Tại sao đặt khối `if` SAU `p->trapframe->a0 = syscalls[num]();`?** Vì chỉ sau khi `syscalls[num]()` thực thi xong thì `a0` mới chứa giá trị trả về cần in ra sau dấu `->`! (Tuy nhiên cần cẩn thận trường hợp `exec`: với `exec()` thành công, `sys_exec()` đã sửa `p->trapframe->a1` và trả về `argc`, giá trị trả về `argc` vẫn được ghi vào `a0` và in ra đúng `"4: syscall exec -> 3"` như đề mẫu!).
  - **Tại sao ép kiểu `(int)p->trapframe->a0`?** Vì `p->trapframe->a0` có kiểu `uint64`, mà trong `kernel/printf.c` định dạng `%d` mong đợi `int` 32-bit; bật `-Werror=format` sẽ báo lỗi biên dịch nếu truyền thẳng `uint64` vào `%d`. Ngoài ra ép sang `(int)` giúp in `-1` chuẩn xác khi syscall lỗi (như `open` file không tồn tại trả `0xffffffffffffffff`).

#### (c) Phân tích "What-if"
1. **Nếu chạy `trace 2147483647 grep hello README` (mask bật 31 bit thấp), tại sao có dòng `syscall trace -> 0`, nhưng lại KHÔNG có dòng `syscall exit -> 0`?**  
   - Có `syscall trace -> 0`: vì trong `user/trace.c`, lệnh `trace(mask)` thực thi `sys_trace()` ghi xong `trace_mask` trước khi quay về `syscall()` — ngay lúc quay ra dòng 176 kiểm tra `(p->trace_mask & (1 << SYS_trace)) != 0` đã đúng!  
   - **Không có `syscall exit`:** vì `sys_exit()` (`kernel/sysproc.c:14`) gọi thẳng `exit(n)` (`kernel/proc.c:347`), và cuối `exit()` gọi `sched()` chuyển sang tiến trình khác **không bao giờ return về `syscall()`**! Vì vậy dòng 176 không bao giờ được chạy cho `SYS_exit` (cũng giải thích vì sao bit `SYS_exit = 2` không in log dù `2147483647` bật mọi bit `0..30`).
2. **Nếu quên dòng `np->trace_mask = p->trace_mask;` trong `fork()` thì chuyện gì xảy ra?**  
   Khi chạy `trace 2147483647 grep hello README`, vẫn ra log (vì `trace` gọi `exec` trong **cùng** tiến trình chứ không `fork`), nhưng khi chạy `trace 2 usertests forkforkfork`, các tiến trình con/cháu sinh ra đều có `trace_mask = 0` nên chỉ thấy duy nhất 1 dòng `fork` của cha gốc rồi im bặt.
3. **Nếu thêm `SYS_trace` vào `syscalls[]` nhưng quên thêm vào `syscall_names[]` thì sao?**  
   `syscall_names[22]` sẽ mang giá trị `NULL` (`0`). Khi in `%s`, `printf` của kernel sẽ in `"(null)"` (hoặc crash tùy hàm `printf`), chứ không in `"trace"`.
4. **Hạn chế tiềm ẩn của `1 << num` và `(int)p->trapframe->a0` là gì?**  
   - `1` là kiểu `int` 32-bit có dấu: nếu sau này hệ thống có `num = 31` thì `1 << 31` là *Undefined Behavior* trong chuẩn C (nên dùng `1U << num`); nếu có `num >= 32` thì `int trace_mask` không đủ bit chứa.  
   - Nếu syscall trả về địa chỉ 64-bit như `sbrk()` (thường vẫn nhỏ hơn 2GB trong xv6), ép `(int)` sẽ cắt mất 32 bit cao nếu địa chỉ lớn hơn `0x7fffffff`.

---

### Bài 2: System Call `sysinfo`

#### (a) Luồng thực thi đầu-cuối
`user/sysinfotest.c` cấp phát `struct sysinfo info;` trên stack user → gọi `sysinfo(&info)` → stub `usys.S` nạp `a7 = SYS_sysinfo (23)`, `a0 = &info`, chạy `ecall` → `syscall()` gọi `sys_sysinfo()` (`kernel/sysproc.c:112-130`) → lấy `addr` qua `argaddr(0, &addr)` → điền `s.freemem = freemem_count()` (đếm trang trên `kmem.freelist` × `PGSIZE`) và `s.nproc = nproc_count()` (đếm tiến trình `state != UNUSED`) → dùng `copyout(myproc()->pagetable, addr, (char *)&s, sizeof(s))` chép 16 bytes sang user → nếu user truyền con trỏ sai (như `0xeaeb0b5b00002f5e` trong `testcall()`) thì `copyout` trả `-1`, ngược lại trả `0`.

#### (b) Giải phẫu từng dòng code & biến
- **`kernel/sysinfo.h` (có sẵn):**
  ```c
  struct sysinfo {
    uint64 freemem;   // số byte bộ nhớ trống
    uint64 nproc;     // số tiến trình đang hoạt động
  };
  ```
- **`kernel/kalloc.c:96-111` (`freemem_count`):**
  ```c
  uint64 freemem_count(void) {
    struct run *r;
    uint64 count = 0;

    acquire(&kmem.lock);
    r = kmem.freelist;
    while(r) {
      count++;
      r = r->next;
    }
    release(&kmem.lock);

    return count * PGSIZE;
  }
  ```
  - `acquire(&kmem.lock)` trước khi đụng `kmem.freelist`: bắt buộc vì trên hệ thống đa nhân (`CPUS=3` mặc định trong `Makefile`), CPU khác có thể đang gọi `kalloc()` tách node đầu hoặc `kfree()` chèn node vào danh sách.
  - `count * PGSIZE`: mỗi node trong `freelist` đại diện cho đúng 1 trang vật lý 4096 bytes (`PGSIZE`). Dùng kiểu `uint64` khớp với `sysinfo.freemem`.
- **`kernel/proc.c:703-717` (`nproc_count`):**
  ```c
  uint64 nproc_count(void) {
    struct proc *p;
    uint64 count = 0;

    for(p = proc; p < &proc[NPROC]; p++) {
      acquire(&p->lock);
      if(p->state != UNUSED) {
        count++;
      }
      release(&p->lock);
    }

    return count;
  }
  ```
  - Tính cả `USED`, `SLEEPING`, `RUNNABLE`, `RUNNING`, `ZOMBIE` — tức mọi slot khác `UNUSED` (đúng nguyên văn đề: *"có trạng thái không phải là UNUSED"*). Lưu ý tiến trình `ZOMBIE` chưa được cha `wait()` vẫn được đếm là 1 tiến trình đang tồn tại!
  - Khóa và nhả `p->lock` cho từng tiến trình một (không giữ khóa toàn bộ cùng lúc) giúp giảm tranh chấp khóa giữa các CPU.
- **`kernel/sysproc.c:10-12` & `112-130` (`sys_sysinfo`):**
  - Nhóm dùng `extern uint64 freemem_count(void);` và `extern uint64 nproc_count(void);` trực tiếp đầu `kernel/sysproc.c` (thay vì thêm vào `kernel/defs.h`).
  - Dùng `copyout(myproc()->pagetable, addr, (char *)&s, sizeof(s))`: kiểm tra con trỏ `addr` hợp lệ, nằm trong giới hạn trang của tiến trình và có quyền `PTE_V | PTE_U | PTE_W`. Nếu lỗi trả `-1`.

#### (c) Phân tích "What-if"
1. **Trong `user/user.h:2-3`, tại sao phải viết `struct sysinfo;` (forward declaration) trước `int sysinfo(struct sysinfo *);`?**  
   Vì hầu hết các file trong `user/` (như `ls.c`, `sh.c`, `cat.c`) đều `#include "user/user.h"` mà **không** `#include "kernel/sysinfo.h"`. Nếu không khai báo trước `struct sysinfo;`, compiler sẽ báo lỗi scope cho tham số con trỏ `struct sysinfo *` ở mọi file user khác! (Tương tự cho `struct ptreeinfo;` ngay dòng dưới nó.)
2. **Nếu bỏ `acquire(&kmem.lock)` trong `freemem_count()` khi chạy `make qemu` đa lõi thì chuyện gì xảy ra?**  
   Khi `sysinfotest` gọi `testmem` hoặc chạy song song trên 3 CPU, một CPU đang `kalloc()` pop node đầu hoặc `kfree()` chèn node vào giữa lúc CPU kia đang chạy `r = r->next`, dẫn đến đếm sai số trang (fail `testmem`) hoặc đọc phải địa chỉ rác làm treo/panic hệ thống.
3. **Tại sao `testcall()` trong `user/sysinfotest.c:89` truyền `0xeaeb0b5b00002f5e` lại mong đợi `sysinfo()` trả `-1` (`0xffffffffffffffff`) thay vì kernel crash?**  
   Địa chỉ `0xeaeb0b5b00002f5e` lớn hơn `MAXVA` (`0x4000000000`). Trong `copyout()`, `va0 = PGROUNDDOWN(dstva); if (va0 >= MAXVA) return -1;` (`kernel/vm.c:366-367`) bắt ngay trường hợp này trước khi gọi `walk()` (nếu gọi thẳng `walk()` sẽ bị `panic("walk")`) và trả về `-1`. Nếu code nhóm tự ý gán thẳng `*(struct sysinfo *)addr = s` mà không qua `copyout()`, kernel sẽ sập ngay vì truy cập địa chỉ ảo bất hợp lệ!
4. **Khi chạy `sysinfotest`, tại sao `testmem()` chạy `countfree()` gọi `sbrk(PGSIZE)` đến khi hết sạch RAM rồi kiểm tra `info.freemem == 0`?**  
   Để xác minh `freemem_count()` đếm khớp từng trang 4KB một với toàn bộ `kmem.freelist`: khi `sbrk` lấy sạch mọi trang trống (tổng `n` bytes) thì `freemem` phải đúng bằng `0`; sau đó trả lại `sbrk(-n)`, `info.freemem` phải khớp chính xác bằng `n`.

---

### Bài 3: System Call `ptree` & Tiện ích `pstree`

#### (a) Luồng thực thi đầu-cuối
1. Người dùng gõ `pstree` ở shell → `user/pstree.c` khai báo mảng toàn cục tĩnh `procs[64]` → gọi `n = ptree(procs, 64)`.
2. Stub `usys.S` nạp `a7 = SYS_ptree (24)`, `a0 = procs`, `a1 = 64` → `ecall` → `syscall()` → `sys_ptree()` (`kernel/sysproc.c:133-143`) lấy `addr` và `max`, gọi **`get_ptree(addr, max)`** (`kernel/proc.c:721-777`).
3. Trong `get_ptree()`:
   - Kiểm tra `buf_addr == 0 || max <= 0` → trả `-1`.
   - **Lượt 1:** Đếm tổng tiến trình có `state != UNUSED`. Nếu `count > max` → trả `-1` ngay (không ghi dở dang vào `buf_addr`).
   - **Lượt 2:** Duyệt `proc[NPROC]`, với mỗi slot: khóa **`wait_lock` trước rồi `p->lock`**, nếu `p->state != UNUSED` thì trích toàn bộ 5 trường (`pid`, `ppid`, `state`, `memsize = p->sz`, `name`) vào biến cục bộ `struct ptreeinfo info` trên kernel stack, nhả `p->lock` rồi `wait_lock`. Sau khi nhả hết khóa mới kiểm tra `written >= max` và gọi `copyout()` từng phần tử ra user space. Trả về `written`.
4. Quay về `user/pstree.c`: với `n` phần tử nhận được, quét tìm các tiến trình gốc bằng `is_root(i)`, rồi với mỗi gốc gọi đệ quy DFS `print_tree(procs[i].pid, 0)` để in cây thụt lề 2 dấu cách mỗi tầng.

#### (b) Giải phẫu từng dòng code & biến
- **`kernel/ptree.h`:**
  ```c
  struct ptreeinfo {
    int pid;
    int ppid;
    int state;
    uint64 memsize;   // số byte bộ nhớ user của tiến trình
    char name[16];
  };
  ```
  Header dùng chung (include ở cả `kernel/proc.c` và `user/pstree.c`) để đảm bảo layout & padding struct ở 2 phía khớp tuyệt đối (4 + 4 + 4 + 4 padding + 8 + 16 = 40 bytes).
- **Lượt 1 kiểm tra biên trong `get_ptree()` (`kernel/proc.c:728-743`):**
  - `if (buf_addr == 0 || max <= 0) return -1;`: chặn sớm con trỏ NULL và kích thước mảng âm/bằng 0.
  - Đếm `count`: nếu `count > max` trả `-1` trước khi đụng tới `buf_addr` (tránh tình trạng user truyền `max = 2` mà vẫn bị ghi 2 phần tử nửa vời rồi mới báo lỗi hoặc im lặng cắt bớt).
- **Thứ tự khóa & biến tạm stack ở Lượt 2 (`kernel/proc.c:746-774`):**
  - `struct ptreeinfo info; int is_active = 0;` — khai báo trên kernel stack của syscall hiện tại.
  - `acquire(&wait_lock); acquire(&p->lock);`: bắt buộc giữ `wait_lock` mới đọc an toàn `p->parent ? p->parent->pid : 0` (vì tiến trình gốc `initproc` có `p->parent == 0`; các tiến trình khác có thể bị `reparent()` thay đổi `parent` nếu không giữ `wait_lock`).
  - `safestrcpy(info.name, p->name, sizeof(info.name));`: copy an toàn tối đa 16 byte, luôn chèn `'\0'` ở cuối.
  - `release(&p->lock); release(&wait_lock);`: **nhả toàn bộ spinlock TRƯỚC `copyout()`** (với spinlock trong xv6, việc giữ khóa khi gọi hàm phức tạp hoặc truy xuất bảng trang là điều tối kỵ vì có thể giữ khóa quá lâu, tắt ngắt lâu, hoặc deadlock nếu cơ chế mở rộng gây trap/sleep trong `copyout`).
  - `if (written >= max) return -1;` (dòng 765): **Chốt chặn TOCTOU (Time-of-Check to Time-of-Use)!** Vì giữa Lượt 1 (đếm) và Lượt 2 (lặp ghi) các CPU khác không bị chặn bởi khóa toàn cục nên tiến trình khác có thể `fork()` thêm con mới làm số lượng tăng lên vượt quá `max`! Dòng kiểm tra lại này đảm bảo không bao giờ ghi tràn mảng `buf` ở user space.
  - `copyout(myproc()->pagetable, buf_addr + written * sizeof(struct ptreeinfo), (char *)&info, sizeof(info))`: ghi tuần tự từng `struct` vào mảng đích `buf[written]`.
- **Thuật toán dựng cây ở `user/pstree.c`:**
  - `static struct ptreeinfo procs[MAX_PROC];` (`MAX_PROC = 64`): khớp với `NPROC = 64` trong kernel. Để `static` ở vùng BSS giúp không tốn $64 \times 40 = 2560$ bytes trên user stack (user stack chỉ có 1 trang = 4096B ở lab này!).
  - **`is_root(int idx)` (dòng 13-22):** Trả `1` nếu `procs[idx].ppid == 0` (như `init`, PID 1) **HOẶC** duyệt hết `0..n-1` không tìm thấy tiến trình nào có `pid == procs[idx].ppid`. Nhờ điều kiện thứ hai, nếu một tiến trình cha vừa kịp `exit()` ngay giữa thời điểm snapshot các slot trong `get_ptree()` làm con nó chưa kịp `reparent` về `init`, tiến trình mồ côi đó vẫn được in ra làm root thay vì biến mất khỏi cây!
  - **`print_tree(int pid, int depth)` (dòng 26-44):**
    - Tìm trong `procs` phần tử có `procs[i].pid == pid`.
    - In `depth * 2` khoảng trắng thụt lề, sau đó in `"%d %s state=%d mem=%ld\n"` (dùng **`%ld`** cho `uint64 memsize`, khớp `user/printf.c:72`).
    - Lặp `j = 0..n-1`: với mỗi `procs[j].ppid == pid`, gọi đệ quy `print_tree(procs[j].pid, depth + 1)`.
    - Độ phức tạp thời gian $O(n^2)$ với $n \le 64$ (tối đa vài nghìn phép so sánh, cực nhanh và đơn giản).

#### (c) Phân tích "What-if"
1. **Nếu trong `get_ptree()`, ta đảo thứ tự thành `acquire(&p->lock); acquire(&wait_lock);` thì chuyện gì xảy ra?**  
   **Nguy cơ Deadlock AB-BA!** Trong `wait()` (`kernel/proc.c:397-405`), tiến trình khác đang giữ `wait_lock` rồi xin `acquire(&pp->lock)`. Nếu CPU 1 chạy `wait()` giữ `wait_lock` và chờ `p->lock`, trong khi CPU 2 chạy `get_ptree()` giữ `p->lock` và chờ `wait_lock`, hai CPU sẽ khóa chết vĩnh viễn!
2. **Nếu trong `get_ptree()`, chỉ giữ `p->lock` mà không giữ `wait_lock` khi đọc `p->parent->pid` thì sao?**  
   **Race condition / Use-After-Free (hoặc Null Pointer Dereference)!** Vì trường `p->parent` do `wait_lock` bảo vệ. Nếu tiến trình cha vừa `exit()` gọi `reparent()`, `p->parent` có thể bị thay đổi đúng lúc `p->parent ? p->parent->pid : 0` vừa kiểm tra xong `p->parent != 0` hoặc đọc nhầm PID cũ của slot cha đã bị `freeproc` xóa về 0!
3. **Nếu bỏ biến `is_active` và gọi thẳng `copyout()` bên trong khi đang giữ `wait_lock` và `p->lock` thì sao?**  
   - **Thứ nhất:** `acquire` trong xv6 tắt ngắt CPU (`push_off()`); giữ spinlock trong suốt nhiều lần `walk()` + `memmove()` của `copyout()` làm giảm khả năng đáp ứng ngắt và gây nghẽn toàn cục trên các tiến trình đang `fork`/`wait`/`exit`.  
   - **Thứ hai:** Như chuẩn thiết kế OS (và nếu xv6 mở rộng sang page fault khi truy cập trang chưa cấp phát / swap), `copyout()` có thể cần lấy khóa bảng trang hoặc ngủ (`sleep`), mà giữ spinlock khi ngủ hoặc gặp fault sẽ gây `panic("acquire")` hoặc deadlock!
4. **Nếu trong `get_ptree()`, một tiến trình `sh` tạo thêm con đúng lúc `get_ptree()` đang ở giữa slot `i=5` và `i=10`, kết quả trả về cho `pstree` có bị lỗi không?**  
   - Nếu tổng số tiến trình tăng nhưng vẫn $\le 64$: `procs` có thể chứa đứa con mới (nếu slot nó ở chỉ số $\ge 10$) hoặc chưa chứa (nếu slot nằm ở chỉ số $< 5$). Nếu đứa con sinh sau mà cha nó có ở mảng thì vẫn nối đúng cây; còn nếu cha kịp thoát sau khi đã được ghi nhưng con không có cha trong mảng thì `is_root()` vẫn cứu không làm mất nút.  
   - Nếu vượt `max` (ví dụ user gọi `ptree(buf, 5)` đúng lúc hệ thống vừa từ 5 lên 6 tiến trình): dòng `if (written >= max) return -1;` ở dòng 765 chặn đứng ngay lập tức, không bao giờ ghi lố phần tử thứ 6 ra ngoài vùng nhớ `buf[5]` của user! *(Lưu ý nhỏ: lúc đó các phần tử `0..4` đã được `copyout` xuống `buf`, nhưng hàm vẫn trả về `-1` đúng hợp đồng báo lỗi của `ptree`.)*

---

## Phần 4: Đối chiếu Báo cáo (`Report_2.pdf`) ↔ Code thực tế

| STT | Điểm đối chiếu | Báo cáo (`Report_2.pdf`) nói gì? | Thực tế trong code (`lab2`) & giải thích chuẩn khi vấn đáp |
|---|---|---|---|
| 1 | **Nhả khóa trước `copyout()`** | Khung nhấn mạnh trang 4 & Mục 3.4: *"copyout() có thể gây page fault hoặc ngủ"*. | Trong xv6 gốc (Lab 2), `copyout()` dùng phần mềm `walk()` trên `p->pagetable` và trả `-1` chứ **không tự ngủ hay kích hoạt hardware page fault**. Tuy nhiên nói theo góc độ HĐH chuẩn (Linux `copy_to_user` / xv6 lazy allocation Lab 5) thì `copyout()` hoàn toàn có thể gây page fault/ngủ, và kể cả trên xv6 gốc việc nhả spinlock trước `copyout()` vẫn bắt buộc để tránh giữ spinlock (`wait_lock` + `p->lock`) lâu và tránh xung đột khóa nếu sau này mở rộng hệ thống. |
| 2 | **Chốt chặn TOCTOU giữa 2 lượt duyệt trong `get_ptree()`** | Mục 2.3 & 3.5 chỉ nói đếm trước `count > max` thì trả `-1`. | Trong code thật (`kernel/proc.c:765`), nhóm có thêm dòng **`if (written >= max) return -1;`** ngay trước `copyout()`. Nếu giảng viên hỏi *"Giữa lúc đếm xong lượt 1 và đang chép lượt 2, CPU khác `fork()` thêm tiến trình vượt `max` thì sao?"* → chỉ ngay dòng 765 chứng minh code đã phòng thủ tràn buffer! (Chỉ đánh đổi là `buf[0..max-1]` có thể đã bị ghi trước khi trả `-1`.) |
| 3 | **Vị trí khai báo prototype kernel** | Báo cáo mô tả ngắn gọn các hàm phụ trong `kalloc.c`, `proc.c`. | Nhóm không thêm prototype vào `kernel/defs.h`, mà khai báo `extern` trực tiếp đầu `kernel/sysproc.c:10-12`. Điều này hoàn toàn hợp lệ trong C (miễn chữ ký hàm khớp), và giúp giảm số file bị sửa trong diff nếu giữ `defs.h` nguyên vẹn. |
| 4 | **Giá trị `state` in ra bởi `pstree`** | Ví dụ trong đề (`Lab2_OS_System_Call.docx`) minh họa `1 init state=3`, `3 pstree state=4`. | Theo `enum procstate` (`kernel/proc.h:82`): `0=UNUSED, 1=USED, 2=SLEEPING, 3=RUNNABLE, 4=RUNNING, 5=ZOMBIE`. Thực tế khi `pstree` đang gọi `ptree()` trong kernel: chính `pstree` ở `RUNNING (4)`, còn `init` và `sh` đang ngủ trong `wait()` nên đều mang `SLEEPING (2)` (ví dụ đề minh họa là giả định). |
| 5 | **Kiểm tra bitmask & `1 << num` trong `trace`** | Mục 2.1 ghi `(trace_mask & (1 << num)) != 0`. | Đúng chính xác với code (`kernel/syscall.c:176`). Lưu ý nếu bị hỏi *"Trace một syscall mà muốn tắt thì làm sao?"* → gọi `trace(0)`; nếu bị hỏi *"Mask tối đa bao nhiêu bit?"* → `trace_mask` là `int` 32-bit, dùng được cho syscall số `1..30` an toàn (`2147483647 = 0x7fffffff`). |

---

## Phần 5: Bộ Câu hỏi Vấn đáp & Bẫy thường gặp (Lab 2)

### Mức 1: Cơ bản — Flow System Call & Cấu trúc Đăng ký
1. **Liệt kê đầy đủ những file cần chạm khi thêm một system call mới hoàn chỉnh vào xv6?**  
   *Trả lời:* `kernel/syscall.h` (mã số `SYS_xxx`), `kernel/sysproc.c` hoặc `sysfile.c` (cài đặt `sys_xxx()`), `kernel/syscall.c` (`extern` + đăng ký bảng `syscalls[]` và `syscall_names[]`), `user/usys.pl` (sinh stub RISC-V `ecall`), `user/user.h` (khai báo hàm + forward declare struct nếu có). Nếu có lệnh user đi kèm thì thêm file trong `user/` và `$U/_xxx` vào `UPROGS` của `Makefile`.
2. **File `user/usys.pl` thực chất làm gì lúc biên dịch?**  
   *Trả lời:* Là script Perl được `Makefile` chạy để sinh ra file hợp ngữ `user/usys.S`, trong đó mỗi syscall là một hàm nhỏ nạp hằng số `SYS_xxx` vào thanh ghi `a7` rồi gọi lệnh `ecall` để chuyển trap vào kernel.
3. **Khi `usertrap()` nhận `scause == 8`, tại sao dòng `p->trapframe->epc += 4;` lại bắt buộc?**  
   *Trả lời:* Khi `ecall` phát sinh ngoại lệ, CPU lưu chính địa chỉ của lệnh `ecall` vào `sepc`. Lệnh RISC-V dài 4 bytes; cộng 4 giúp khi `sret` quay về user space thì CPU chạy tiếp lệnh ngay sau `ecall`, nếu không sẽ lặp lại `ecall` vô tận.
4. **System call đọc đối số từ đâu và trả giá trị về cho user qua thanh ghi nào?**  
   *Trả lời:* Đọc đối số từ `p->trapframe->a0..a5` (qua `argint`, `argaddr`, `argstr`) và trả kết quả về `p->trapframe->a0` trong `syscall()`.
5. **`sysinfo` lấy hai thông tin nào và từ cấu trúc dữ liệu nào trong kernel?**  
   *Trả lời:* `freemem` (số byte RAM trống) bằng cách đếm node trên danh sách liên kết `kmem.freelist` trong `kernel/kalloc.c` nhân `PGSIZE` (4096); `nproc` (số tiến trình khác `UNUSED`) bằng cách duyệt mảng `proc[NPROC]` trong `kernel/proc.c`.

### Mức 2: Trung bình — Chi tiết Code & Biến
6. **Tại sao `trace 32 grep hello README` vẫn trace được tiến trình `grep` sau khi lệnh `trace` gọi `exec()`?**  
   *Trả lời:* Vì `exec()` chỉ thay mới `pagetable` (mã máy và dữ liệu user space) của chính tiến trình đó chứ giữ nguyên `struct proc` trong kernel, nên trường `p->trace_mask` đã thiết lập trước `exec()` vẫn còn nguyên vẹn.
7. **Tại sao trong `syscall()` của `kernel/syscall.c` phải viết `(int)p->trapframe->a0` khi `printf("%d", ...)`?**  
   *Trả lời:* `p->trapframe->a0` kiểu `uint64` 64-bit, nếu truyền thẳng vào `%d` (32-bit `int`) sẽ dính lỗi biên dịch `-Werror=format`. Ép `(int)` vừa hợp kiểu vừa in đúng số âm (như `-1`) khi syscall thất bại.
8. **Nếu một tiến trình chạy `trace` rồi `fork()` ra con, chuyện gì xảy ra nếu quên dòng `np->trace_mask = p->trace_mask;` ở `fork()`, và nếu quên đặt về `0` ở `freeproc()`?**  
   *Trả lời:* Quên copy ở `fork()` thì các tiến trình con không kế thừa được `trace_mask` (trượt test `forkforkfork`). Quên đặt về `0` ở `freeproc()`/`allocproc()` thì khi slot `struct proc` được cấp lại cho tiến trình mới hoàn toàn không liên quan, nó sẽ vô tình bị bật trace theo mask cũ!
9. **Giải thích tại sao `struct sysinfo;` và `struct ptreeinfo;` phải đặt forward declaration trong `user/user.h`?**  
   *Trả lời:* Vì nhiều chương trình user chỉ include `user/user.h` mà không include `kernel/sysinfo.h` hay `kernel/ptree.h`; không có forward declaration thì compiler không hiểu kiểu con trỏ `struct sysinfo *` / `struct ptreeinfo *` trong prototype.
10. **Trong `user/pstree.c`, tại sao lại khai báo `static struct ptreeinfo procs[64];` ở ngoài hàm `main()` thay vì biến cục bộ trong `main()`?**  
    *Trả lời:* `64 * sizeof(struct ptreeinfo)` $\approx 2560$ bytes (chiếm hơn nửa dung lượng 1 trang stack 4096B của xv6 mặc định). Đặt `static` giúp cấp phát ở phân đoạn BSS thay vì stack, vừa tránh tràn stack vừa tự động khởi tạo bằng `0`.

### Mức 3: Nâng cao — Concurrency, Locking & An toàn Bộ nhớ
11. **Phân tích lỗi nếu trong `get_ptree()` đổi thứ tự thành `acquire(&p->lock); acquire(&wait_lock);`.**  
    *Trả lời:* Gây deadlock AB-BA với `wait()` và `exit()` (vốn luôn giữ `wait_lock` trước rồi mới xin `p->lock`). Khi hai CPU đồng thời chạy `wait()` và `get_ptree()`, mỗi bên giữ một khóa và chờ khóa còn lại vĩnh viễn.
12. **Tại sao trong `get_ptree()`, dù đã đếm `count > max` ở Lượt 1, vẫn phải giữ dòng `if (written >= max) return -1;` ở Lượt 2?**  
    *Trả lời:* Vì giữa 2 lượt duyệt không giữ khóa toàn bảng `proc[]`, nên một tiến trình trên CPU khác có thể kịp gọi `fork()` làm số tiến trình hoạt động vượt quá `max` trong khoảng thời gian giữa 2 lượt (lỗ hổng TOCTOU). Dòng kiểm tra lại giúp bảo đảm tuyệt đối không `copyout()` vượt quá kích thước mảng `buf` ở user space.
13. **Trong `get_ptree()`, tại sao có thể nhả hết `p->lock` và `wait_lock` trước khi `copyout()`? Nếu giữa lúc vừa nhả khóa mà tiến trình mục tiêu `p` gọi `exit()` rồi bị thu hồi thì sao?**  
    *Trả lời:* Toàn bộ dữ liệu cần chép (`pid`, `ppid`, `state`, `memsize`, `name`) đã được sao chép hoàn chỉnh sang biến cục bộ `struct ptreeinfo info` nằm riêng trên stack kernel khi còn giữ khóa! Sau khi nhả khóa, `copyout()` chỉ đọc từ `info` trên stack nên hoàn toàn không đụng lại con trỏ `p` nữa — an toàn tuyệt đối kể cả khi `p` thoát ngay sau đó!
14. **Trong `user/pstree.c`, hàm `is_root()` làm hai kiểm tra gì và tại sao cần kiểm tra thứ hai?**  
    *Trả lời:* Kiểm tra `ppid == 0` (tiến trình khởi thủy `init`) hoặc **không tìm thấy tiến trình cha có `pid == ppid` trong mảng `procs`**. Điều kiện thứ hai giúp xử lý trường hợp snapshot không nguyên tử giữa các slot (tiến trình cha vừa thoát trước khi tới lượt đọc slot của nó, hoặc vừa thoát ngay trước khi con kịp `reparent`), đảm bảo nút đó vẫn được xem là gốc để in ra chứ không bị bỏ sót.
15. **Làm thế nào `copyout()` ngăn chặn được con trỏ giả `0xeaeb0b5b00002f5e` trong `sysinfotest` mà kernel không bị page fault?**  
    *Trả lời:* `copyout()` (`kernel/vm.c:359-383`) không dereference con trỏ người dùng trong S-mode; thay vào đó nó kiểm tra `va0 >= MAXVA`, rồi dùng phần mềm gọi `walk(pagetable, va0, 0)` kiểm tra các bit `PTE_V`, `PTE_U`, `PTE_W` trong bảng trang của tiến trình. Nếu sai, trả `-1` gọn gàng.
