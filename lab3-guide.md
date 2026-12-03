# Sổ tay Ôn tập & Vấn đáp Chuyên sâu — Lab 3 (xv6 Page Tables)

> **Nhánh mã nguồn:** `lab3` (`1da8530`, theo `origin/pgtbl`)  
> **Commit xv6 gốc (baseline):** `66e11db` (`clean all zip files, even old ones`)  
> **Phạm vi:** 3 phần kỹ thuật (`4.1 ugetpid / USYSCALL`, `4.2 vmprint`, `4.3 pgaccess`) + `answers-pgtbl.txt` + đối chiếu `docs/Lab3_OS_PageTable.pdf` & `docs/Report_3.pdf`.

---

## Phần 1: Bản đồ Lý thuyết Hệ điều hành ↔ Kiến trúc xv6 (Lab 3)

Lab 3 là trọng tâm về **Bộ nhớ ảo (Virtual Memory)** trên kiến trúc **RISC-V Sv39**. Nếu nắm chắc cách phần cứng MMU giải mã địa chỉ ảo qua cây bảng trang 3 cấp, bạn sẽ nhìn ra ngay ý nghĩa của từng con số, phép dịch bit và thứ tự giải phóng trang trong toàn bộ 3 bài.

### 1.1. Kiến trúc Phân trang 3 cấp RISC-V Sv39 (`kernel/riscv.h`, `kernel/vm.c`)
- **Cấu trúc Địa chỉ Ảo (Virtual Address — VA) 39-bit:**  
  Dù thanh ghi RISC-V rộng 64-bit, chế độ Sv39 chỉ dùng **39 bit thấp** (`0..38`):
  - Bit `11..0` (12 bit): **Offset** trong một trang kích thước `PGSIZE = 4096` bytes ($2^{12}$).
  - Bit `20..12` (9 bit): **L0 index** — chỉ số mục trong bảng trang cấp 0 (trang lá, 512 mục = $2^9$).
  - Bit `29..21` (9 bit): **L1 index** — chỉ số mục trong bảng trang cấp 1 (512 mục).
  - Bit `38..30` (9 bit): **L2 index** — chỉ số mục trong bảng trang gốc cấp 2 (512 mục).
  - Macro trích xuất trong `kernel/riscv.h:356-358`:  
    `#define PX(level, va) ((((uint64)(va)) >> (12 + 9*(level))) & 0x1FF)`
  - **Vì sao `MAXVA` lại là `1L << 38` (`0x4000000000`, 256 GB) chứ không phải `1L << 39`?** (`kernel/riscv.h:364`): Phần cứng Sv39 quy định các bit `63..39` phải bằng đúng bit `38` (*sign extension* — địa chỉ nửa trên là `0xffffff...`). xv6 bỏ luôn bit `38` (bắt buộc bit `38 = 0`), giữ 38 bit địa chỉ dương liên tục từ `0` đến `MAXVA - 1` để tránh rắc rối với dấu âm ở con trỏ C!
- **Cấu trúc Một mục Bảng trang (PTE — 64-bit):**
  - Bit `53..10` (44 bit): **PPN** (Physical Page Number — số hiệu trang vật lý 4KB).
  - Bit `9..0` (10 bit): **Flags** (`PTE_FLAGS(pte)`):
    - `PTE_V (1L << 0)`: Hợp lệ (Valid). Nếu `= 0`, MMU bỏ qua toàn bộ các bit còn lại và phát sinh page fault.
    - `PTE_R (1L << 1)`, `PTE_W (1L << 2)`, `PTE_X (1L << 3)`: Quyền Đọc / Ghi / Thực thi.
    - `PTE_U (1L << 4)`: Cho phép **User space (U-mode)** truy cập. Nếu `= 0`, chỉ Kernel (S-mode) mới truy cập được!
    - `G (1L << 5)`: Global.
    - `PTE_A (1L << 6)`: **Accessed** — phần cứng tự động bật lên `1` khi trang được đọc, ghi hoặc nạp lệnh.
    - `D (1L << 7)`: **Dirty** — phần cứng tự động bật khi trang bị ghi.
  - **Phân biệt nút trung gian và nút lá:**
    - **PTE trung gian (trỏ tới bảng trang cấp dưới):** `PTE_V == 1` và **`(pte & (PTE_R | PTE_W | PTE_X)) == 0`**.
    - **PTE lá (trỏ thẳng tới trang RAM vật lý cuối cùng):** `PTE_V == 1` và có ít nhất một trong các bit `R, W, X` bằng `1`.
  - **Macro chuyển đổi (`kernel/riscv.h:349-351`):**
    - `PA2PTE(pa)`: dịch phải 12 bit (bỏ offset) rồi dịch trái 10 bit (chừa 10 bit cờ).
    - `PTE2PA(pte)`: dịch phải 10 bit (bỏ cờ) rồi dịch trái 12 bit (khôi phục địa chỉ vật lý đầu trang chia hết cho 4096).
- **Direct-mapping trong Kernel Page Table (`kernel/vm.c:86-105`):**  
  Trong bảng trang của kernel, địa chỉ vật lý `pa` trong dải `[KERNBASE, PHYSTOP]` được ánh xạ đồng nhất (`va == pa`). Vì vậy trong `walk()` và `vmprint_walk()`, giá trị `uint64 child = PTE2PA(pte)` có thể ép kiểu trực tiếp thành `(pagetable_t)child` để đọc bảng trang con như một con trỏ C thông thường!

### 1.2. Bố trí Không gian Địa chỉ Ảo User (`kernel/memlayout.h`) & 7 trang lá của `init`
```mermaid
flowchart TB
    subgraph HIGH["Đỉnh Không gian Ảo User (nhánh L2 = 255, L1 = 511)"]
        TR["TRAMPOLINE = MAXVA - PGSIZE (L0=511)\nCờ: 0x0b (V | R | X) — không U, dùng chung với kernel"]
        TF["TRAPFRAME = MAXVA - 2*PGSIZE (L0=510)\nCờ: 0x07 (V | R | W) — không U, lưu thanh ghi khi trap"]
        US["USYSCALL = MAXVA - 3*PGSIZE (L0=509)\nCờ: 0x13 (V | R | U) — Lab 3 Bài 4.1 (chứa PID)"]
    end
    GAP["... Vùng chưa ánh xạ (tối đa tới ~256GB) ..."]
    subgraph LOW["Đáy Không gian Ảo User (nhánh L2 = 0, L1 = 0)"]
        HP["Heap (sbrk tăng lên từ p->sz)"]
        ST["Trang 3: User Stack (L0=3)\nCờ: 0x17 (V | R | W | U)"]
        GD["Trang 2: Stack Guard Page (L0=2)\nCờ: 0x07 (V | R | W) — TẮT bit U chống tràn stack"]
        DT["Trang 1: .data / .bss (L0=1)\nCờ: 0x17 (V | R | W | U)"]
        TX["Trang 0: .text mã máy (L0=0)\nCờ: 0x1b (V | R | X | U) — Cấm W"]
    end
    TR --- TF --- US --- GAP --- HP --- ST --- GD --- DT --- TX
```

### 1.3. Cơ chế TLB, `PTE_A` và Lệnh `sfence_vma()`
- **TLB (Translation Lookaside Buffer):** Là bộ nhớ đệm cực nhanh trong CPU lưu sẵn các cặp ánh xạ `(VA → PA, flags)` vừa dùng gần đây để không phải đi bộ 3 cấp bảng trang trong RAM ở mọi lệnh truy cập bộ nhớ.
- **Vòng đời bit `PTE_A` & nguy cơ lệch TLB:**
  1. Khi user truy cập một trang mới, nếu chưa có trong TLB (TLB miss), phần cứng walk bảng trang, nạp mục vào TLB và ghi bit `PTE_A = 1` vào PTE trong RAM.
  2. Khi kernel ở `sys_pgaccess()` xóa bit `*pte &= ~PTE_A` trong RAM, bản sao lưu trong TLB trên CPU **vẫn giữ thông tin cũ**!
  3. Gọi **`sfence_vma()`** (`asm volatile("sfence.vma zero, zero")` ở `kernel/riscv.h:324-328`) buộc CPU xả sạch toàn bộ TLB, đảm bảo lần truy cập kế tiếp từ user space phải tra lại PTE từ RAM và dựng lại bit `PTE_A = 1` chính xác!

```mermaid
flowchart LR
    A["allocproc():\np->usyscall = kalloc()\np->usyscall->pid = p->pid"] --> B["proc_pagetable():\nmappages(USYSCALL, p->usyscall, PTE_R|PTE_U)"]
    B --> C["U-mode chạy ugetpid():\n((struct usyscall*)USYSCALL)->pid\n(Đọc thẳng RAM, 0 ecall)"]
    B --> D{"Nếu tiến trình gọi exec()?"}
    D -->|Có| E["exec() tạo new_pagetable via proc_pagetable()\n(map CÙNG p->usyscall) rồi\nproc_freepagetable(oldpagetable, do_free=0)"]
    E --> C
    D -->|Khi thoát exit + wait| F["freeproc():\n1. kfree(p->usyscall); p->usyscall=0;\n2. proc_freepagetable(do_free=0)"]
```

---

## Phần 2: Tổng quan `git diff` Lab 3

So sánh `git diff 66e11db..refs/heads/lab3` có **8 file thay đổi/thêm mới** (`+131` dòng thêm, `-4` dòng xóa):

| STT | File | Trạng thái | Tác giả (theo Báo cáo) | Vai trò trong hệ thống |
|---|---|---|---|---|
| 1 | `kernel/proc.h` | Sửa (`+1`) | Quang (4.1) | Thêm trường `struct usyscall *usyscall;` vào `struct proc`. |
| 2 | `kernel/proc.c` | Sửa (`+30`) | Quang (4.1) | Cấp phát/khởi tạo `p->usyscall` trong `allocproc()`, giải phóng trong `freeproc()`, ánh xạ & rollback trong `proc_pagetable()`, gỡ ánh xạ (`do_free=0`) trong `proc_freepagetable()`. |
| 3 | `kernel/defs.h` | Sửa (`+1`) | Minh (4.2) | Khai báo nguyên mẫu `void vmprint(pagetable_t pagetable);`. |
| 4 | `kernel/vm.c` | Sửa (`+26`) | Minh (4.2) | Cài đặt `vmprint_walk()` (đệ quy in cây PTE 3 cấp) và `vmprint()`. |
| 5 | `kernel/exec.c` | Sửa (`+2`) | Minh (4.2) | Gọi `if (p->pid == 1) vmprint(p->pagetable);` ngay trước `return argc`. |
| 6 | `kernel/riscv.h` | Sửa (`+1`) | Quang (4.3) | Định nghĩa `#define PTE_A (1L << 6)` (bit Accessed của Sv39). |
| 7 | `kernel/sysproc.c` | Sửa (`+35/-4`) | Quang (4.3) | Cài đặt `sys_pgaccess()` kiểm tra biên, quét `walk()`, gom bitmask `PTE_A`, xóa `PTE_A`, `sfence_vma()`, và `copyout()`. |
| 8 | `answers-pgtbl.txt` | Thêm mới (39 dòng) | Minh | Trả lời 2 câu hỏi lý thuyết: syscall khác có thể tăng tốc bằng `USYSCALL` và giải thích chi tiết 7 trang lá trong output `vmprint()`. |

---

## Phần 3: Giải phẫu chi tiết từng bài

### Phần 4.1: Tăng tốc System Call `getpid()` bằng trang `USYSCALL`

#### (a) Luồng thực thi đầu-cuối (So sánh `getpid()` truyền thống vs `ugetpid()`)
- **`getpid()` truyền thống:** User gọi `ecall` → trap S-mode → `uservec` lưu 31 thanh ghi → `usertrap` → `syscall` → `sys_getpid()` (`return myproc()->pid`) → `usertrapret` → `userret` → `sret`. Tốn hàng chục/trăm chu kỳ chỉ để đọc đúng một số nguyên 4-byte `pid`!
- **`ugetpid()` (`user/ulib.c:139-145` đã có sẵn khi `LAB_PGTBL` bật):**
  ```c
  int ugetpid(void) {
    struct usyscall *u = (struct usyscall *)USYSCALL;
    return u->pid;
  }
  ```
  User thực thi **đúng 1 lệnh đọc bộ nhớ (`lw`)** tại địa chỉ ảo cố định `USYSCALL` (`MAXVA - 3*PGSIZE = 0x3fffffd000`). Nhờ kernel đã ánh xạ sẵn trang này với cờ `PTE_R | PTE_U` và điền `p->usyscall->pid = p->pid` ngay lúc tạo tiến trình, CPU dịch thẳng qua MMU/TLB ngay trong **U-mode**, không hề trap vào kernel!

#### (b) Giải phẫu từng dòng code & từng biến (`kernel/proc.h`, `kernel/proc.c`)
1. **`kernel/proc.h:103`:** `struct usyscall *usyscall;` — Con trỏ lưu địa chỉ vật lý (cũng chính là địa chỉ ảo kernel vì direct-mapping) của trang chia sẻ 4KB cấp phát riêng cho mỗi tiến trình, song song với `struct trapframe *trapframe;`.
2. **`allocproc()` (`kernel/proc.c:135-143`):**
   ```c
   #ifdef LAB_PGTBL
   if ((p->usyscall = (struct usyscall *)kalloc()) == 0) {
     freeproc(p);
     release(&p->lock);
     return 0;
   }
   p->usyscall->pid = p->pid;
   #endif
   ```
   - **Thứ tự bắt buộc:** Phải cấp phát `p->usyscall` và gán `p->usyscall->pid = p->pid` **TRƯỚC** khi gọi `p->pagetable = proc_pagetable(p);` (dòng 146)! Vì bên trong `proc_pagetable(p)` sẽ dùng ngay địa chỉ `(uint64)(p->usyscall)` để truyền vào `mappages()`.
   - Nếu `kalloc()` trả `0` (hết RAM): gọi `freeproc(p)` (dọn cả `p->trapframe` vừa cấp phát ở dòng 129 và trả `p->state = UNUSED`), nhả `p->lock` rồi trả `0`.
3. **`proc_pagetable(struct proc *p)` (`kernel/proc.c:220-230`):**
   ```c
   #ifdef LAB_PGTBL
   if (mappages(pagetable, USYSCALL, PGSIZE, (uint64)(p->usyscall),
                PTE_R | PTE_U) < 0) {
     uvmunmap(pagetable, TRAPFRAME, 1, 0);
     uvmunmap(pagetable, TRAMPOLINE, 1, 0);
     uvmfree(pagetable, 0);
     return 0;
   }
   #endif
   ```
   - **Cờ quyền `PTE_R | PTE_U`:** `mappages` tự OR thêm `PTE_V` (`kernel/vm.c:165`), tạo nên giá trị cờ `0x13` (`V | R | U`). Bật `PTE_U` để U-mode đọc được; **cố tình KHÔNG bật `PTE_W` hay `PTE_X`** để tiến trình không thể tự sửa `pid` của mình thành PID khác (như `1`!) và không thể thực thi mã trên trang dữ liệu này.
   - **Thứ tự Rollback khi `mappages` thất bại:** Trước đó `proc_pagetable()` đã map thành công `TRAMPOLINE` và `TRAPFRAME`. Khi map `USYSCALL` lỗi (hết RAM cấp bảng trang), phải **`uvmunmap` cả `TRAPFRAME` lẫn `TRAMPOLINE` với `do_free = 0`** rồi mới gọi `uvmfree(pagetable, 0)`. (Vì `uvmfree` gọi `freewalk()`, mà `freewalk()` sẽ `panic("freewalk: leaf")` nếu gặp bất kỳ leaf PTE nào chưa gỡ từ `sz` trở lên!)
4. **`proc_freepagetable(pagetable_t pagetable, uint64 sz)` (`kernel/proc.c:242-244`):**
   ```c
   #ifdef LAB_PGTBL
   uvmunmap(pagetable, USYSCALL, 1, 0);
   #endif
   ```
   - Gỡ ánh xạ 1 trang tại `USYSCALL` với **`do_free = 0`** (không gọi `kfree` trên trang vật lý) trước `uvmfree(pagetable, sz);`.
5. **`freeproc(struct proc *p)` (`kernel/proc.c:171-175`):**
   ```c
   #ifdef LAB_PGTBL
   if (p->usyscall)
     kfree((void *)p->usyscall);
   p->usyscall = 0;
   #endif
   ```
   - Trả trang vật lý `p->usyscall` về `kmem.freelist` khi tiến trình bị thu hồi hẳn (`wait()` hoặc lỗi ở `allocproc()`), rồi gán con trỏ về `0` tránh dangling pointer.

#### (c) Phân tích "What-if"
1. **Điều gì xảy ra nếu ở `proc_freepagetable()` ta truyền `do_free = 1` (thay vì `0`)?**  
   **Gây ra 2 lỗi chết người!**  
   - **Lỗi 1 (Use-After-Free ngay khi `exec()` chạy):** Trong `kernel/exec.c:129`, khi nạp chương trình mới, `exec()` tạo bảng trang mới bằng `proc_pagetable(p)` (map **chính con trỏ `p->usyscall` hiện tại** vào bảng trang mới), rồi gọi `proc_freepagetable(oldpagetable, oldsz);` để hủy bảng trang cũ! Nếu `do_free = 1`, trang vật lý `p->usyscall` bị `kfree()` mất tiêu ngay trong `exec()`, khiến tiến trình vừa chạy `ugetpid()` sẽ đọc rác hoặc crash do trang đó bị cấp cho tiến trình khác!  
   - **Lỗi 2 (Double-free trong `freeproc()`):** Trong `freeproc()` (`kernel/proc.c:172-177`), `kfree(p->usyscall)` chạy trước rồi tới `proc_freepagetable()`. Nếu `do_free = 1`, cùng một địa chỉ trang sẽ bị `kfree()` 2 lần liên tiếp → `panic("kfree")` hoặc làm hỏng `freelist`!
2. **Nếu quên dòng `uvmunmap(pagetable, USYSCALL, 1, 0);` trong `proc_freepagetable()` thì sao?**  
   `uvmfree(pagetable, sz)` chỉ unmap vùng `0..sz`, không đụng vùng đỉnh `USYSCALL`. Sau đó `freewalk()` duyệt toàn bộ bảng trang, đụng phải PTE lá tại chỉ số `255.511.509` vẫn còn `PTE_V == 1` → sập ngay với **`panic("freewalk: leaf")`** (`kernel/vm.c:290`)!
3. **Nếu thiếu `PTE_U` trong `mappages(..., USYSCALL, ...)` thì sao?**  
   Khi `pgtbltest` gọi `ugetpid()` ở U-mode, phần cứng RISC-V từ chối truy cập trang không có quyền User → bắn trap vào `usertrap()` với `scause = 0xd` (Load page fault = 13) tại `sepc` của lệnh đọc `u->pid`, kernel gọi `setkilled(p)` giết tiến trình!
4. **Nếu bật thêm `PTE_W` cho `USYSCALL` thì vấn đề gì xảy ra?**  
   `pgtbltest` có thể vẫn chạy qua, nhưng phá vỡ tính **chỉ đọc** của đề bài: user space có thể viết `((struct usyscall *)USYSCALL)->pid = 1;` tự giả mạo PID ngay trên vùng nhớ của mình.
5. **Trong `fork()`, tại sao nhóm KHÔNG cần thêm code copy `p->usyscall` từ cha sang con (khác hoàn toàn `p->trace_mask` ở Lab 2)?**  
   Vì bên trong `fork()`, dòng đầu tiên gọi `allocproc()` đã tự cấp một trang `np->usyscall` mới riêng cho con và điền sẵn `np->usyscall->pid = np->pid` (PID của **con**, không phải của cha!), rồi `uvmcopy` chỉ sao chép dải `0..p->sz` (không chạm `USYSCALL`).

---

### Phần 4.2: In Bảng trang (`vmprint`)

#### (a) Luồng thực thi đầu-cuối
Khi xv6 khởi động (`init` là tiến trình đầu tiên có `p->pid == 1`), `initcode` gọi `exec("/init", ...)`. Sau khi `exec()` (`kernel/exec.c:124-133`) đã thay thế xong `p->pagetable = pagetable`, cập nhật `p->sz`, `epc`, `sp` và giải phóng `oldpagetable`, ngay tại dòng **131** (trước `return argc;`) kiểm tra `if (p->pid == 1) vmprint(p->pagetable);` → `vmprint()` in địa chỉ bảng trang gốc `L2` rồi gọi `vmprint_walk(pagetable, 1)` duyệt đệ quy DFS theo thứ tự chỉ số `0..511`, in toàn bộ các nhánh và lá hợp lệ của tiến trình `init`.

#### (b) Giải phẫu từng dòng code & từng biến (`kernel/vm.c:453-477`)
```c
void vmprint_walk(pagetable_t pagetable, int deep) {
  for (int i = 0; i < 512; i++) {
    pte_t pte = pagetable[i];
    if (pte & PTE_V) {
      for (int j = 0; j < deep; j++) {
        printf(" ..");
      }
      printf("%d: pte %p pa %p\n", i, pte, PTE2PA(pte));
      if ((pte & (PTE_R|PTE_W|PTE_X)) == 0) {
        uint64 child = PTE2PA(pte);
        vmprint_walk((pagetable_t)child, deep + 1);
      }
    }
  }
}

void vmprint(pagetable_t pagetable) {
  printf("page table %p\n", pagetable);
  vmprint_walk(pagetable, 1);
}
```
- **Tách `vmprint` và `vmprint_walk`:** `vmprint` chỉ chạy 1 lần để in tiêu đề `page table 0x...`, rồi chuyển vào `vmprint_walk(pagetable, 1)` với tham số độ sâu `deep` bắt đầu từ `1` (tương ứng L2 là `deep=1`, L1 là `deep=2`, L0 là `deep=3`).
- `for (int i = 0; i < 512; i++)`: Mỗi bảng trang kích thước 4096 bytes chứa $4096 / 8 = 512$ phần tử `pte_t` (64-bit).
- `if (pte & PTE_V)`: Chỉ in các mục hợp lệ (PTE có bit 0 bật).
- `(pte & (PTE_R|PTE_W|PTE_X)) == 0`: Điều kiện kinh điển phân biệt **PTE trỏ tới bảng trang cấp dưới** (các bit `R, W, X` đều bằng `0`) với **PTE lá** (có ít nhất một bit quyền đọc/ghi/thực thi). Khi đúng là bảng trang cấp dưới, dùng `PTE2PA(pte)` lấy địa chỉ vật lý 4KB-aligned, ép sang `(pagetable_t)` (hợp lệ nhờ direct-mapping trong kernel) và đệ quy với `deep + 1`.

#### Giải mã chi tiết 7 trang lá của `init` (Trọng tâm `answers-pgtbl.txt` & Báo cáo 2.2.1)
Cách tính địa chỉ ảo VA từ chỉ số cây `L2.L1.L0`:
$$\text{VA} = (\text{L2} \ll 30) \mid (\text{L1} \ll 21) \mid (\text{L0} \ll 12)$$

| Chỉ số cây `L2.L1.L0` | Địa chỉ ảo (VA) | 10 bit cờ thấp (hex) | Phân tích bit cờ | Ý nghĩa & cơ chế bảo vệ |
|---|---|---|---|---|
| `0.0.0` | `0x0000000000` | `0x1b` (`11011₂`) | `V \| R \| X \| U` | Đoạn mã máy **`.text`** của `init`. Cấm ghi (`W=0`) để chống tự sửa mã. |
| `0.0.1` | `0x0000001000` | `0x17` (`10111₂`) | `V \| R \| W \| U` | Đoạn dữ liệu tĩnh **`.data` / `.bss`** của `init`. Cấm thực thi (`X=0`) chống thực thi mã trên vùng dữ liệu (NX/W^X). |
| `0.0.2` | `0x0000002000` | `0x07` (`00111₂`) | `V \| R \| W` | **Stack Guard Page** nằm ngay dưới user stack. **`PTE_U = 0`**: tràn stack chạm trang này sẽ nổ page fault ngay thay vì âm thầm ghi đè lên `.data`. |
| `0.0.3` | `0x0000003000` | `0x17` (`10111₂`) | `V \| R \| W \| U` | **User Stack** của `init` (chứa biến cục bộ và mảng `argv`). Chưa có heap vì `init` chưa gọi `sbrk()`. |
| `255.511.509` | `0x3fffffd000` (`MAXVA - 3*PGSIZE`) | `0x13` (`10011₂`) | `V \| R \| U` | **`USYSCALL`** (Bài 4.1): chia sẻ `struct usyscall { int pid; }` **chỉ đọc** cho user. |
| `255.511.510` | `0x3fffffe000` (`MAXVA - 2*PGSIZE`) | `0x07` (`00111₂`) | `V \| R \| W` | **`TRAPFRAME`**: lưu 31 thanh ghi + thông tin kernel khi trap. Tắt `PTE_U` để user không thể tự sửa thanh ghi/nhảy vào kernel. |
| `255.511.511` | `0x3ffffff000` (`MAXVA - PGSIZE`) | `0x0b` (`01011₂`) | `V \| R \| X` | **`TRAMPOLINE`**: chứa mã assembly `trampoline.S` (cùng 1 VA ở cả user và kernel pagetable để đổi `satp` mượt mà khi trap). Tắt `PTE_U` và `PTE_W`. |

#### (c) Phân tích "What-if"
1. **Khi tham khảo `freewalk()` (`kernel/vm.c:280-294`) để viết `vmprint_walk()`, nếu quên bỏ 2 dòng `pagetable[i] = 0;` và `kfree((void*)pagetable);` thì chuyện gì xảy ra?**  
   Ngay lúc `init` vừa `exec` xong ở bước boot, `vmprint()` sẽ **xóa trắng và giải phóng toàn bộ cây bảng trang của `init`**! Ngay khi `exec` trả về `usertrapret()` và nhảy vào user mode của `init`, hệ thống panic hoặc page fault chết cứng!
2. **Nếu quên kiểm tra `(pte & (PTE_R|PTE_W|PTE_X)) == 0` mà cứ có `PTE_V` là đệ quy luôn xuống `PTE2PA(pte)` thì sao?**  
   Khi gặp PTE lá (như `0.0.0` chứa mã máy `.text` của `init` hay `0.0.3` chứa dữ liệu stack), hàm tưởng nhầm trang dữ liệu/mã máy đó là bảng trang cấp dưới và duyệt 512 qword bên trong nó như các PTE! Bất kỳ qword nào có bit `0` bằng `1` sẽ bị giải mã thành `PTE2PA` rác → in hàng loạt dòng rác hoặc truy cập địa chỉ vật lý không tồn tại gây **kernel page fault (panic)**!
3. **Nếu đặt dòng `if(p->pid == 1) vmprint(p->pagetable);` lên TRƯỚC dòng `p->pagetable = pagetable;` (`kernel/exec.c:125`) thì sao?**  
   Lúc đó `p->pagetable` vẫn còn đang trỏ tới bảng trang cũ (`oldpagetable` của `initcode` ban đầu) chứ chưa phải bảng trang mới vừa nạp ELF của `/init`! Còn đặt sau dòng 129 (`proc_freepagetable(oldpagetable, oldsz)`) vừa đúng bảng trang mới vừa đảm bảo bảng trang cũ đã được dọn dẹp sạch sẽ.

---

### Phần 4.3: Phát hiện trang đã truy cập (`pgaccess` & `PTE_A`)

#### (a) Luồng thực thi đầu-cuối (`pgaccess_test()` → `sys_pgaccess()`)
1. Trong `user/pgtbltest.c:55-68`, `pgaccess_test()` gọi `buf = malloc(32 * PGSIZE);` xin 32 trang liên tiếp (128 KB).
2. Gọi **`pgaccess(buf, 32, &abits)` lần 1**: mục đích là **xóa sạch các bit `PTE_A`** có thể đã bị bật sẵn trong quá trình `malloc`/`sbrk` cấp phát và ghi metadata.
3. User ghi trực tiếp vào 3 trang: `buf[PGSIZE * 1] += 1;`, `buf[PGSIZE * 2] += 1;`, `buf[PGSIZE * 30] += 1;`. Lúc này phần cứng MMU bật bit `PTE_A = 1` ở PTE của trang `1`, `2`, `30`.
4. Gọi **`pgaccess(buf, 32, &abits)` lần 2** → vào `sys_pgaccess()` (`kernel/sysproc.c:74-106`):
   - Lấy `va`, `len`, `mask_addr`. Kiểm tra `0 <= len <= 32`.
   - Lặp `i = 0..31`: tính `page_va = va + (uint64)i * PGSIZE`, kiểm tra `< MAXVA`, gọi `walk(p->pagetable, page_va, 0)` không cấp phát mới. Nếu PTE hợp lệ (`PTE_V`), thuộc user (`PTE_U`), và đang bật `PTE_A`, thì bật bit `i` trong `bitmask` và **xóa `PTE_A`** trong PTE (`*pte &= ~PTE_A`).
   - Gọi **`sfence_vma()`** xả TLB.
   - Gọi `copyout(p->pagetable, mask_addr, (char *)&bitmask, sizeof(bitmask))` chép 4 byte kết quả về biến `abits` ở user space.
5. `pgaccess_test` kiểm tra `abits == ((1 << 1) | (1 << 2) | (1 << 30))` → khớp → in `"pgaccess_test: OK"`.

#### (b) Giải phẫu từng dòng code & từng biến (`kernel/riscv.h:346`, `kernel/sysproc.c:74-106`)
- **`#define PTE_A (1L << 6)` (`kernel/riscv.h:346`):** Theo chuẩn RISC-V Privileged Architecture (Sv39), bit 6 (giá trị `0x40`) của PTE là bit Accessed (`A`). Dùng `1L` (64-bit) đồng nhất với `PTE_V..PTE_U` vì `pte_t` là `uint64`.
- **`uint64 va; int len; uint64 mask_addr; unsigned int bitmask = 0;`:**
  - Dùng `unsigned int` (32-bit không dấu) cho `bitmask` khớp với biến `unsigned int abits` trong `pgtbltest.c`.
  - Lấy 3 đối số qua `argaddr(0, &va)`, `argint(1, &len)`, `argaddr(2, &mask_addr)`.
- **`if (len < 0 || len > 32) return -1;`:** Chặn `len` âm và chặn `len > 32` vì `bitmask` chỉ rộng 32 bit (`unsigned int`), nếu `i >= 32` phép dịch `1U << i` sẽ bị *Undefined Behavior* và không đủ bit chứa kết quả.
- **`uint64 page_va = va + (uint64)i * PGSIZE;`:**
  - **Tại sao phải ép `(uint64)i` trước khi nhân `PGSIZE`?** Nếu `i` giữ kiểu `int` mà sau này ngưỡng lớn hơn (dù hiện tại `len <= 32` chưa tràn `int`), việc ép kiểu sang `uint64` đảm bảo phép nhân địa chỉ không bao giờ bị tràn số có dấu 32-bit.
- **`if (page_va >= MAXVA) return -1;`:**
  - Chặn bắt buộc trước khi gọi `walk()`! Vì ngay dòng đầu của `walk()` (`kernel/vm.c:88-89`), nếu `va >= MAXVA` thì kernel lập tức gọi `panic("walk")`. Để tránh user truyền `va` gần `MAXVA` làm sập toàn hệ thống, phải kiểm tra và trả `-1` êm đẹp.
- **`pte_t *pte = walk(p->pagetable, page_va, 0);`:**
  - Tham số thứ ba là **`alloc = 0`**: chỉ tra cứu, **tuyệt đối không tự ý tạo mới bảng trang cấp trung gian** nếu địa chỉ `page_va` chưa từng được ánh xạ.
  - `if (pte == 0 || (*pte & PTE_V) == 0) continue;` — Nếu trang chưa từng map hoặc chưa hợp lệ thì bỏ qua (bit tương ứng giữ nguyên là `0`), không coi đó là lỗi để tránh ngắt quãng việc kiểm tra các trang hợp lệ khác trong dải.
- **`if ((*pte & PTE_U) && (*pte & PTE_A))`:**
  - Kiểm tra **đồng thời `PTE_U` và `PTE_A`**: đảm bảo chỉ báo cáo và xóa bit truy cập trên các trang thuộc **không gian người dùng**, không động vào trang hệ thống (`TRAPFRAME`, `TRAMPOLINE`, guard page) nếu user truyền dải `va` chạm tới vùng đỉnh.
  - `bitmask |= (1U << i);` — **Dùng `1U` (unsigned) thay vì `1`**: cực kỳ quan trọng khi `i == 31` (trang thứ 32)! Trong chuẩn C, dịch trái `1 << 31` trên `int` 32-bit có dấu đẩy bit `1` vào bit dấu nên bị coi là *Undefined Behavior*, còn `1U << 31` là hoàn toàn chuẩn xác.
  - `*pte &= ~PTE_A;` — Xóa riêng bit `6` (`PTE_A`) ngay trên PTE thật trong bảng trang, giữ nguyên mọi bit cờ và PPN khác, để lần gọi `pgaccess()` tiếp theo chỉ phát hiện các trang vừa được truy cập **mới**.
- **`sfence_vma();`:** Đặt ngay sau vòng lặp để xả TLB sau khi đã chỉnh sửa các bit `PTE_A`.
- **`if (copyout(p->pagetable, mask_addr, (char *)&bitmask, sizeof(bitmask)) < 0) return -1;`:** Dùng `copyout` bảo vệ trường hợp user truyền địa chỉ `mask_addr` không hợp lệ/không có quyền ghi.

#### (c) Phân tích "What-if"
1. **Nếu ở dòng 92 truyền `walk(p->pagetable, page_va, 1)` (`alloc = 1`) thay vì `0` thì hậu quả gì?**  
   Nếu người dùng gọi `pgaccess` lên một vùng địa chỉ ảo rộng chưa được map (chưa có bảng trang L1/L0), `walk(..., 1)` sẽ **gọi `kalloc()` cấp phát hàng loạt bảng trang L1/L0 rỗng** để đi tới trang lá rồi thấy `PTE_V == 0`, vừa lãng phí RAM vật lý (rò rỉ bảng trang trung gian cho vùng chưa map), vừa tốn công vô ích!
2. **Nếu bỏ qua bước `*pte &= ~PTE_A;` thì điều gì xảy ra khi chạy ứng dụng thực tế (như Garbage Collector) hoặc chạy `pgaccess` 2 lần liên tiếp?**  
   Bit `PTE_A` đã bật sẽ dính mãi bằng `1` vĩnh viễn! Mọi lần gọi `pgaccess()` sau đó sẽ luôn báo trang đó vừa được truy cập mặc dù thực chất tiến trình không hề chạm vào nó nữa.
3. **Nếu bỏ `sfence_vma();` thì có lỗi gì trên QEMU hoặc phần cứng RISC-V thật?**  
   Khi CPU đã cache mục PTE (với trạng thái cũ) trong TLB, việc xóa bit `PTE_A` trong RAM không làm TLB mất hiệu lực. Trong nhiều CPU/trình mô phỏng, ở lần user truy cập lại vào trang đó (TLB hit!), phần cứng không đi walk RAM lại nên **không bật lại bit `PTE_A` lên `1`**, khiến lần gọi `pgaccess()` tiếp theo bị trả thiếu bit!
4. **Nếu người dùng truyền `va` là địa chỉ chưa căn lề trang (ví dụ `buf + 100`) thì sao?**  
   Phép cộng `page_va = va + (uint64)i * PGSIZE` sẽ tăng đều mỗi bước đúng 4096 bytes (`+ 100` offset). Khi truyền `page_va` vào `walk()`, macro `PX(level, va)` chỉ lấy các bit `38..12` (bỏ 12 bit offset thấp), nên `walk()` vẫn tìm đúng PTE của trang chứa `buf + i*PGSIZE + 100`! (Chỉ có một lưu ý biên: nếu `va + 100` nằm cuối trang thì `page_va` bước sang trang kế.)
5. **Nếu truyền `va` khiến `va + (uint64)i * PGSIZE` bị tràn số `uint64` (wrap-around từ `0xffff...` quay về `0x1000`) thì code hiện tại có bị lọt qua kiểm tra `page_va >= MAXVA` không?**  
   Kiểm tra kỹ: với `i = 0`, `page_va = va`. Nếu `va >= MAXVA`, điều kiện `if (page_va >= MAXVA)` ở dòng 90 bắt đứng **ngay ở vòng lặp `i = 0`** trước khi có thể cộng thêm `i * PGSIZE`! Còn nếu ở `i = 0` ta có `va < MAXVA` (`MAXVA = 2^38`), thì với `i <= 31`, `va + 31 * 4096 < 2^38 + 128KB << 2^64`, **không bao giờ** có thể wrap-around `uint64`! Do đó chặn `page_va >= MAXVA` ở trong vòng lặp là an toàn tuyệt đối khỏi overflow.

---

## Phần 4: Đối chiếu Báo cáo (`Report_3.pdf`) ↔ Code thực tế

| STT | Điểm đối chiếu | Báo cáo (`Report_3.pdf`) nói gì? | Thực tế trong code (`lab3`) & lưu ý khi vấn đáp |
|---|---|---|---|
| 1 | **Định dạng khoảng trắng ở `vmprint()`** | Mục 2.2 ghi in chuỗi thụt lề `" .."` lặp `deep` lần. | Code thật (`kernel/vm.c:457-460`) in `" .."` với `deep = 1` ở L2 nên dòng L2 in là **`" ..0: pte ..."`** (có 1 dấu cách trước `..` đầu tiên), giống đúng ví dụ `page table ... / ..0:` trong đề thi `Lab3_OS_PageTable.pdf` (trước khi text PDF bị strip khoảng trắng đầu dòng). `grade-lab-pgtbl` dùng regex khớp chính xác định dạng này và đạt OK. |
| 2 | **Kiểu trả về của `sys_pgaccess()`** | Mục 2.3 chỉ mô tả `sys_pgaccess()` trả `-1` hoặc `0`. | Trong `kernel/sysproc.c:74`, hàm mang chữ ký `int sys_pgaccess(void)` (giữ nguyên từ khung stub có sẵn của MIT) trong khi các hàm `sys_*` khác trong `sysproc.c` trả `uint64`. Trên RISC-V 64-bit, `syscalls[]` ép gọi như `uint64 (*)(void)` và giá trị `-1` kiểu `int` được sign-extend thành `0xffffffffffffffff` trong thanh ghi `a0` — hoạt động chuẩn xác khi user kiểm tra `< 0`. |
| 3 | **Vị trí gán `p->usyscall->pid`** | Mục 2.1 ghi *"khởi tạo trong allocproc()"*. | Đúng ở `kernel/proc.c:142` (`p->usyscall->pid = p->pid;`). Nếu giảng viên hỏi *"Có thể gán dòng này trong `fork()` hay không?"* → được, nhưng đặt ngay trong `allocproc()` sau khi `p->pid = allocpid()` giúp bao phủ luôn tiến trình đầu tiên `init` (vốn tạo bởi `userinit()`, không qua `fork()`!). |
| 4 | **Môi trường kiểm thử Arch Linux vs Ubuntu 22.04 (Mục 1.2 & 3.1)** | Báo cáo ghi chạy `usertests -q` đạt OK trên Ubuntu WSL2 (45/45 trên `grade-lab-pgtbl`) và có dùng Arch Linux cục bộ. | Nếu giảng viên hỏi về vấn đề trên Arch Linux: GCC 14 + binutils `ld` 2.42+ gộp ELF của `user/_usertests` thành 1 segment `RWE` đơn làm trang 0 có quyền ghi, khiến test `copyout` của `usertests` fail sai sự thật (`scause 0xc`), **không phải bug trong code Lab 3**; trên Ubuntu 22.04 LTS tất cả 45/45 điểm kỹ thuật đều pass. |
| 5 | **`answers-pgtbl.txt` câu hỏi mở rộng** | Trình bày `uptime()`, `getppid()`, `sz`. | Nếu giảng viên hỏi *"Tại sao `uptime()` dùng chung 1 trang toàn hệ thống được, còn `getpid()` lại phải cấp 1 trang riêng cho mỗi tiến trình?"* → Vì `ticks` là biến toàn cục giá trị giống nhau với mọi tiến trình (chỉ cần 1 trang vật lý read-only ánh xạ vào tất cả user pagetable), còn `pid` là giá trị riêng của từng tiến trình (nếu dùng chung 1 trang vật lý thì tiến trình này đọc ra PID của tiến trình khác!). |

---

## Phần 5: Bộ Câu hỏi Vấn đáp & Bẫy thường gặp (Lab 3 + Liên kết 3 Lab)

### Mức 1: Cơ bản — Sv39 & Bố cục Bộ nhớ
1. **Trong Sv39, một địa chỉ ảo có bao nhiêu bit được dùng để dịch địa chỉ? Chỉ số của 3 cấp bảng trang nằm ở các bit nào?**  
   *Trả lời:* Dùng 39 bit thấp: bits `38..30` là chỉ số L2 (9 bit), bits `29..21` là L1 (9 bit), bits `20..12` là L0 (9 bit), và bits `11..0` là offset 4KB (12 bit).
2. **Tại sao bảng trang mỗi cấp lại có đúng 512 mục?**  
   *Trả lời:* Mỗi bảng trang chiếm vừa đúng 1 trang vật lý `PGSIZE = 4096` bytes, mỗi PTE rộng 8 bytes (`uint64`) $\implies 4096 / 8 = 512 = 2^9$ mục (vừa khít 9 bit index cho mỗi cấp).
3. **Làm sao `vmprint_walk()` phân biệt một PTE hợp lệ trỏ tới bảng trang cấp dưới hay là trang lá chứa dữ liệu/mã máy?**  
   *Trả lời:* Kiểm tra `(pte & (PTE_R | PTE_W | PTE_X)) == 0`. Nếu cả 3 bit `R, W, X` đều bằng `0` (mà `PTE_V == 1`) thì đó là PTE trỏ tới bảng trang cấp thấp hơn; ngược lại là trang lá.
4. **Trong bố trí bộ nhớ user của `init`, tại sao trang `0.0.2` (Guard Page) lại tắt bit `PTE_U`?**  
   *Trả lời:* Guard page nằm ngay dưới user stack. Tắt `PTE_U` để nếu chương trình bị tràn stack (stack pointer tụt quá giới hạn xuống trang 2), CPU ở U-mode lập tức bắn page fault bắt lỗi ngay thay vì ghi đè sang trang `.data` (`0.0.1`).
5. **Trang `TRAMPOLINE` (`255.511.511`) có cờ `0x0b` (`V|R|X`, không có `U`). Tại sao nó lại nằm trong bảng trang của user mà user không được quyền truy cập?**  
   *Trả lời:* Khi xảy ra `ecall`/trap, phần cứng chuyển sang S-mode **trước khi** kịp đổi `satp` sang kernel pagetable! Đoạn mã `uservec` trong `trampoline.S` phải chạy trên bảng trang user ở S-mode ở cùng một địa chỉ ảo (`TRAMPOLINE`) rồi mới đổi `satp` sang kernel pagetable (cũng ánh xạ `TRAMPOLINE` ở đúng địa chỉ đó) để CPU không bị nhảy sai lệnh ngay sau lệnh đổi `satp`.

### Mức 2: Trung bình — Chi tiết Code `ugetpid`, `vmprint`, `pgaccess`
6. **Tại sao `ugetpid()` lại nhanh hơn `getpid()`?**  
   *Trả lời:* `getpid()` phải `ecall` → chuyển sang S-mode → lưu/khôi phục 31 thanh ghi qua `trapframe` → đổi `satp` 2 lần → tra bảng `syscalls[]` → `sret`. Còn `ugetpid()` đọc thẳng từ bộ nhớ tại địa chỉ `USYSCALL` ở U-mode qua trang chia sẻ chỉ đọc (`PTE_R | PTE_U`), tốn đúng 1 lệnh load, không trap.
7. **Giải thích tại sao trong `proc_freepagetable()` phải gọi `uvmunmap(pagetable, USYSCALL, 1, 0);` với `do_free = 0`, còn thực sự `kfree(p->usyscall)` lại nằm ở `freeproc()`?**  
   *Trả lời:* Có 2 lý do: (1) khi `exec()` gọi `proc_freepagetable(oldpagetable, oldsz)`, tiến trình vẫn còn sống và bảng trang mới đang dùng chung trang vật lý `p->usyscall` đó — nếu `do_free = 1` sẽ gây Use-After-Free ngay lập tức; (2) `freeproc()` đã tự gọi `kfree(p->usyscall)`, nếu `do_free = 1` sẽ gây double-free `panic("kfree")`. Ngoài ra bắt buộc phải unmap `USYSCALL` trước `uvmfree()` để `freewalk()` không gặp PTE lá chưa gỡ mà `panic("freewalk: leaf")`.
8. **Nếu `mappages` cho `USYSCALL` trong `proc_pagetable()` bị thất bại (hết RAM), tại sao phải `uvmunmap` cả `TRAPFRAME` và `TRAMPOLINE` trước `uvmfree(pagetable, 0)`?**  
   *Trả lời:* Vì `uvmfree(pagetable, 0)` với `sz = 0` không gọi `uvmunmap` vùng `0..sz` mà gọi thẳng `freewalk(pagetable)`. Nếu còn bất kỳ leaf PTE nào (`TRAPFRAME`, `TRAMPOLINE`) chưa gỡ, `freewalk` sẽ `panic("freewalk: leaf")`!
9. **Vì sao trong `sys_pgaccess()` phải định nghĩa `PTE_A = (1L << 6)`, dùng `walk(..., 0)`, và kiểm tra `page_va >= MAXVA`?**  
   *Trả lời:* Bit 6 là bit Accessed theo spec RISC-V Sv39; `alloc = 0` để không vô tình cấp phát bảng trang trung gian mới cho các vùng chưa từng map; và kiểm tra `page_va >= MAXVA` vì `walk()` sẽ gọi `panic("walk")` nếu nhận địa chỉ $\ge$ `MAXVA`.
10. **Tại sao trong `sys_pgaccess()` dùng `1U << i` thay vì `1 << i` và phải kiểm tra thêm `*pte & PTE_U`?**  
    *Trả lời:* `1U << i` tránh Undefined Behavior khi dịch bit `1` vào bit dấu tại `i = 31` của `int` 32-bit. Còn `*pte & PTE_U` ngăn user truyền vùng địa chỉ lên tới `USYSCALL`/`TRAPFRAME`/`TRAMPOLINE` để kiểm tra hoặc xóa bit truy cập của trang hệ thống không thuộc quyền user.

### Mức 3: Nâng cao — Phần cứng MMU, TLB & Liên kết chéo 3 Lab
11. **Nếu bỏ `sfence_vma()` trong `sys_pgaccess()`, lỗi gì có thể xảy ra ở lần kiểm tra kế tiếp?**  
    *Trả lời:* CPU vẫn giữ bản dịch cũ trong TLB nên có thể không đi walk lại bảng trang trong RAM khi user truy cập lại trang đó → phần cứng không bật lại bit `PTE_A` lên `1`, làm lần gọi `pgaccess()` sau báo sót trang đã truy cập. `sfence_vma()` xả sạch TLB để ép phần cứng cập nhật lại `PTE_A` ở lần truy cập tiếp theo.
12. **Trang chia sẻ `USYSCALL` giống nhau cho mọi tiến trình hay mỗi tiến trình có một trang vật lý riêng? Có thể tối ưu `uptime()` thế nào?**  
    *Trả lời:* `USYSCALL` là một **trang vật lý riêng cho mỗi tiến trình** (cấp bởi `kalloc()` trong `allocproc()`) vì mỗi tiến trình có `pid` khác nhau, dù cùng nằm ở 1 địa chỉ ảo `0x3fffffd000` trên mọi tiến trình. Ngược lại, `uptime()` đọc biến `ticks` toàn cục nên toàn hệ thống chỉ cần **1 trang vật lý duy nhất** chứa `ticks` ánh xạ read-only (`PTE_R | PTE_U`) vào tất cả các bảng trang user.

---

### Câu hỏi Tổng duyệt Liên kết chéo (Lab 1 ↔ Lab 2 ↔ Lab 3)
13. **[Cross-Lab 1] Khi `primes` hoặc `pingpong` gọi `fork()`, hàm `fork()` trong `kernel/proc.c` đã làm những việc gì liên quan tới cả 3 Lab?**  
    *Trả lời:*
    - Liên quan **Lab 1**: Tăng bộ đếm `f->ref` trên bảng file mở `ofile[0..NOFILE-1]` bằng `filedup()` (`kernel/proc.c:306-308`) khiến cha và con chia sẻ cùng `struct file`/`struct pipe`; đặt `np->trapframe->a0 = 0` để con nhận `0`, cha nhận `pid`.
    - Liên quan **Lab 2**: Sao chép mặt nạ `np->trace_mask = p->trace_mask` (kế thừa trace sang tiến trình con) và đặt `np->parent = p` dưới `wait_lock` (phục vụ `wait()` lẫn `get_ptree()`).
    - Liên quan **Lab 3**: Gọi `allocproc()` để cấp riêng `np->usyscall` (`pid` mới của con) + `proc_pagetable()` ánh xạ `TRAMPOLINE`, `TRAPFRAME`, `USYSCALL`; sau đó gọi `uvmcopy(p->pagetable, np->pagetable, p->sz)` sao chép vùng bộ nhớ `0..p->sz` sang các trang vật lý riêng cho con.
14. **[Cross-Lab 2] Lệnh `exec()` tác động thế nào tới tài nguyên của Lab 1 (FD), Lab 2 (`trace_mask`), và Lab 3 (`USYSCALL`, `vmprint`)?**  
    *Trả lời:*
    - **Lab 1:** Giữ nguyên các FD đang mở (`p->ofile[]`), nhờ vậy shell mới chuyển hướng I/O (`>`, `<`, `|`) trước khi `exec` được!
    - **Lab 2:** Giữ nguyên `struct proc` nên `p->trace_mask` giữ nguyên sau `exec` (giúp `trace 32 grep ...` theo dõi được `grep`).
    - **Lab 3:** Tạo bảng trang mới qua `proc_pagetable(p)` ánh xạ lại cùng trang `p->usyscall`, gỡ bỏ bảng trang cũ bằng `proc_freepagetable(oldpagetable, oldsz)` (với `do_free = 0` cho `USYSCALL`!), và nếu `p->pid == 1` thì gọi `vmprint(p->pagetable)` in cấu trúc bảng trang của `init`.
15. **[Cross-Lab 3] So sánh cách `copyout()` được dùng ở Lab 1 (`read`/`pipe`), Lab 2 (`sysinfo`/`ptree`), và Lab 3 (`pgaccess`)?**  
    *Trả lời:* Trong cả 3 lab, kernel không bao giờ ghi thẳng vào địa chỉ ảo user vì lúc chạy trong kernel thì `satp` đang trỏ vào bảng trang kernel (không có vùng nhớ user) và con trỏ user không đáng tin cậy. Do đó `piperead` (`Lab 1`), `sys_sysinfo`/`get_ptree` (`Lab 2`), và `sys_pgaccess` (`Lab 3`) đều gọi `copyout(p->pagetable, dstva, ...)` để đi bộ qua bảng trang user bằng `walk()`, xác nhận đủ `PTE_V | PTE_U | PTE_W` rồi mới `memmove` xuống đúng trang vật lý đích!
