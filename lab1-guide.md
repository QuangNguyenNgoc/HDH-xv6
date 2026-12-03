# Sổ tay Ôn tập & Vấn đáp Chuyên sâu — Lab 1 (xv6 User Programs & File System)

> **Nhánh mã nguồn:** `lab1` (`8017aae`, theo `lab1/util`)  
> **Commit xv6 gốc (baseline):** `79e8024` (`param.h for USERSTACK=2`)  
> **Phạm vi:** 7 chương trình (`sleep`, `pingpong`, `primes`, `cp`, `tree`, `du`, `diff`) + `Makefile` + đối chiếu `docs/CQ_Lab01.docx` & `docs/Report_1.pdf`.

---

## Phần 1: Bản đồ Lý thuyết Hệ điều hành ↔ Kiến trúc xv6 (Lab 1)

Lab 1 hoàn toàn chạy ở **User space**, nhưng mọi dòng lệnh đều trực tiếp thao tác vào 4 cơ chế cốt lõi của kernel xv6. Khi vấn đáp, giảng viên sẽ xoáy vào mối liên hệ giữa *lệnh user bạn viết* và *hành vi bên trong kernel*.

### 1.1. Quản lý Tiến trình (`fork`, `exec`, `wait`, `exit`)
- **Trong lý thuyết HĐH:** Tiến trình là thực thể đang thực thi gồm không gian địa chỉ riêng, ngữ cảnh thanh ghi và bảng tài nguyên (file mở). Trong mô hình Unix:
  - `fork()` nhân bản tiến trình cha → tạo bản sao tiến trình con chạy song song.
  - `exec(path, argv)` thay thế toàn bộ ảnh bộ nhớ của tiến trình hiện tại bằng chương trình mới (giữ nguyên PID và các File Descriptor đang mở).
  - `exit(status)` kết thúc tiến trình, giải phóng tài nguyên mở nhưng giữ lại PCB ở trạng thái **Zombie** cho đến khi tiến trình cha gọi `wait(&status)` thu dọn.
- **Trong code nền xv6 (`kernel/proc.c`):**
  - `fork()` (`kernel/proc.c:280-326`): gọi `allocproc()`, sao chép không gian nhớ user bằng `uvmcopy(p->pagetable, np->pagetable, p->sz)`, sao chép `*(np->trapframe) = *(p->trapframe)`, đặt `np->trapframe->a0 = 0` (`kernel/proc.c:303`) để khi quay về user space thì tiến trình con nhận giá trị trả về `0`, còn tiến trình cha nhận `np->pid`.
  - `exit(status)` (`kernel/proc.c:347-386`): tự động đóng toàn bộ `p->ofile[fd]` đang mở (`fd = 0..NOFILE-1`), gọi `reparent(p)` (`kernel/proc.c:331-341`) chuyển các con còn sống của `p` sang làm con của `initproc` (PID 1) để tránh tiến trình mồ côi không ai thu dọn, đặt `p->state = ZOMBIE`, `wakeup(p->parent)`, rồi gọi `sched()` không bao giờ quay lại.
  - `wait(addr)` (`kernel/proc.c:391-435`): quét bảng `proc[NPROC]`; nếu có con `ZOMBIE` thì thu hồi hoàn toàn bằng `freeproc(pp)` và trả về `pid`; nếu còn con đang chạy thì ngủ tại `sleep(p, &wait_lock)`.
- **Cơ chế Shell chạy lệnh (`user/sh.c:160-171`):** Shell in `"$ "`, đọc lệnh vào `buf`, gọi `fork1()`: tiến trình con chạy `runcmd()` → `exec()`, tiến trình `sh` cha gọi `wait(0)`. **Hệ quả:** Nếu chương trình của bạn lại `fork()` ra con mà thoát trước khi chờ con (`wait(0)`), lệnh `wait(0)` của `sh` trả về ngay lập tức và in `"$ "` đè lên output của tiến trình cháu (lúc này đã bị `reparent` về `init`).

### 1.2. File Descriptor Table & Tham chiếu `struct file`
- **Các hằng số giới hạn (`kernel/param.h`):**
  - `NPROC = 64`: tối đa 64 tiến trình đồng thời toàn hệ thống.
  - `NOFILE = 16`: mỗi tiến trình chỉ giữ tối đa **16 File Descriptor (FD)** trong mảng `struct file *ofile[NOFILE]`.
  - `NFILE = 100`: tối đa **100 cấu trúc `struct file` đang mở trên toàn hệ thống** (`ftable.file[NFILE]`).
  - `USERSTACK = 2` (khi `LAB_UTIL` bật): stack user tối đa 2 trang = **8192 bytes**.
- **Mô hình 2 tầng (`kernel/file.h`, `kernel/file.c`, `kernel/sysfile.c`):**
  - Tầng 1 (theo tiến trình): `p->ofile[fd]` là mảng con trỏ trỏ tới `struct file`. `fd = 0, 1, 2` mặc định gắn vào thiết bị `console` (do `init`/`sh` mở sẵn bằng `open("console", O_RDWR)` ở `user/sh.c:152`). `fdalloc()` (`kernel/sysfile.c:40-52`) luôn cấp **số FD nhỏ nhất còn trống** (`0..15`).
  - Tầng 2 (toàn hệ thống): `struct file` chứa `type` (`FD_PIPE`, `FD_INODE`, `FD_DEVICE`), quyền `readable`/`writable`, con trỏ `pipe` hoặc `ip` (inode), vị trí con trỏ file `off`, và biến đếm tham chiếu **`ref`** (`kernel/file.h:1-10`).
  - **Cơ chế `ref` cực quan trọng cho `pipe`:** Khi `fork()` chạy, `kernel/proc.c:306-308` lặp qua `0..NOFILE-1` và gọi `filedup(p->ofile[i])` → tăng `f->ref++` (`kernel/file.c:48-56`). Cả cha và con cùng trỏ tới **cùng một `struct file`**, không tạo bản sao mới! Khi một tiến trình gọi `close(fd)`, `sys_close()` (`kernel/sysfile.c:98-108`) gán `myproc()->ofile[fd] = 0` và gọi `fileclose(f)` (`kernel/file.c:60-83`), chỉ giảm `--f->ref`. **Chỉ khi `f->ref` tụt về `0`** thì kernel mới thực sự đóng pipe (`pipeclose`) hoặc giải phóng inode (`iput`).

### 1.3. Cơ chế Pipe & Giao tiếp liên tiến trình (`kernel/pipe.c`)
- **Cấu trúc `struct pipe` (`kernel/pipe.c:11-20`):**
  - Ring buffer tĩnh kích thước **`PIPESIZE = 512` bytes** (`char data[512]`).
  - Hai bộ đếm đơn điệu: `uint nread` (tổng byte đã đọc) và `uint nwrite` (tổng byte đã ghi). Vị trí thực trong mảng vòng là `nread % PIPESIZE` và `nwrite % PIPESIZE`. Số byte đang nằm trong pipe là `nwrite - nread` (đầy khi `nwrite == nread + PIPESIZE`, rỗng khi `nread == nwrite`).
  - Cờ trạng thái: `int readopen`, `int writeopen`.
  - Đồng bộ: `struct spinlock lock` kết hợp `sleep()`/`wakeup()` trên hai kênh `&pi->nread` (đợi dữ liệu) và `&pi->nwrite` (đợi chỗ trống).
- **Quy tắc sống còn của `piperead()` (`kernel/pipe.c:106-130`) và `pipewrite()` (`kernel/pipe.c:77-103`):**
  1. `piperead()` kiểm tra điều kiện `while (pi->nread == pi->nwrite && pi->writeopen)`: nếu pipe rỗng **nhưng đầu ghi vẫn còn mở (`writeopen == 1`)**, tiến trình đọc sẽ **ngủ (`sleep(&pi->nread, &pi->lock)`)**, KHÔNG trả về 0!
  2. `piperead()` **chỉ trả về `0` (EOF)** khi `nread == nwrite` **VÀ `writeopen == 0`**. Mà `writeopen` chỉ về `0` khi `pipeclose(pi, 1)` được gọi — tức là **mọi FD trỏ vào đầu ghi của pipe đó ở TẤT CẢ các tiến trình (cả cha lẫn con)** đều phải được `close()` để `wf->ref == 0`.
  3. Ngược lại, nếu mọi đầu đọc đã đóng (`pi->readopen == 0`), `pipewrite()` trả `-1` ngay lập tức (broken pipe).
  4. Nếu ghi vượt quá 512 bytes mà bên đọc không đọc (ví dụ không chịu `fork()` hay bên đọc bị kẹt), `pipewrite()` sẽ ngủ mãi vì `nwrite == nread + PIPESIZE` (deadlock).

```mermaid
flowchart LR
    subgraph P["Tiến trình Cha (sau fork)"]
        P0["ofile[3]: p[0] (r) ❌ close(p[0])"]
        P1["ofile[4]: p[1] (w) ✍️ write(...)"]
    end
    subgraph C["Tiến trình Con (sau fork)"]
        C0["ofile[3]: p[0] (r) 📖 read(...)"]
        C1["ofile[4]: p[1] (w) ❌ BẮT BUỘC close(p[1])"]
    end
    subgraph K["Kernel ftable & pipe"]
        RF["struct file (read)\nref: 2 -> 1"]
        WF["struct file (write)\nref: 2 -> 1 -> 0 khi Cha close"]
        PI["struct pipe (512B ring)\nwriteopen: 1 -> 0 khi WF.ref==0"]
    end
    P1 --> WF
    C1 -. "Nếu quên đóng: WF.ref=1 mãi" .-> WF
    C0 --> RF
    P0 -.-> RF
    RF --> PI
    WF --> PI
```

### 1.4. Hệ thống Tập tin xv6 (`kernel/fs.h`, `kernel/stat.h`, `kernel/fcntl.h`, `kernel/sysfile.c`)
- **Kích thước & hằng số quan trọng:**
  - `BSIZE = 1024`: kích thước 1 block đĩa trong xv6-riscv (`kernel/fs.h:6`).
  - `DIRSIZ = 14`: độ dài tối đa của tên file/thư mục trong `struct dirent`.
  - `MAXPATH = 128`: độ dài tối đa đường dẫn truyền vào `sys_open`/`sys_exec`/`sys_chdir`.
- **Metadata (`struct stat` — `kernel/stat.h:1-11`):**
  - `type`: `T_DIR (1)` là thư mục, `T_FILE (2)` là file thường, `T_DEVICE (3)` là thiết bị (như `console`).
  - `ino`: số hiệu inode; `size`: kích thước tính bằng byte (`stati()` gán `st->size = ip->size` ở `kernel/fs.c:458-465`). Với thư mục, `st.size` chính là bội số của `sizeof(struct dirent)` = `16` bytes (`ushort inum` 2B + `char name[14]` 14B).
- **Mục thư mục (`struct dirent` — `kernel/fs.h:54-59`):**
  - `inum == 0` nghĩa là slot trống (ví dụ file vừa bị xóa trước đó hoặc slot chưa cấp phát) → **bắt buộc bỏ qua**.
  - `name[DIRSIZ]` chứa tối đa 14 ký tự; **nếu tên file dài đúng 14 ký tự thì KHÔNG có ký tự kết thúc chuỗi `'\0'`**. Do đó không được truyền trực tiếp `de.name` vào hàm chuỗi kiểu `printf("%s", ...)` nếu chưa sao chép ra buffer `char[DIRSIZ + 1]` và đặt `'\0'` ở cuối.
- **Các cờ mở file (`kernel/fcntl.h` & `kernel/sysfile.c:305-370`):**
  - `O_RDONLY (0x000)`, `O_WRONLY (0x001)`, `O_RDWR (0x002)`, `O_CREATE (0x200)`, `O_TRUNC (0x400)`.
  - Nếu là thư mục (`ip->type == T_DIR`) và `omode != O_RDONLY`, `sys_open` từ chối trả `-1` (`kernel/sysfile.c:331`).
  - Nếu có `O_TRUNC` và `ip->type == T_FILE`, `sys_open` gọi `itrunc(ip)` (`kernel/sysfile.c:363-365`) để giải phóng hết data blocks cũ và đặt `ip->size = 0`.

```mermaid
flowchart TD
    S["open(path, O_RDONLY) -> fd"] --> FS["fstat(fd, &st)"]
    FS -->|"st.type == T_FILE"| F["Xử lý file thường (st.size)"]
    FS -->|"st.type == T_DIR"| DIR{"Kiến trúc quản lý FD?"}
    DIR -->|"Cách của tree.c"| T1["malloc(st.size) -> read hết dirent -> close(fd) NGAY"]
    T1 --> T2["Lọc inum==0, '.', '..', (-d) -> Đệ quy (0 FD mở thêm)"]
    DIR -->|"Cách của du.c"| D1["Stack char buffer[512] -> while read 16B từng dirent"]
    D1 --> D2["Bỏ inum==0, '.', '..' -> Đệ quy khi fd VẪN MỞ -> close(fd) ở cuối"]
```

---

## Phần 2: Tổng quan `git diff` Lab 1

So sánh `git diff 79e8024..refs/heads/lab1` có **8 file thay đổi/thêm mới** (`+562` dòng thêm, `-3` dòng xóa):

| STT | File | Trạng thái | Tác giả (theo Báo cáo) | Vai trò trong hệ thống |
|---|---|---|---|---|
| 1 | `Makefile` | Sửa (`+7/-3`) | Chung | Thêm `$U/_sleep`, `$U/_pingpong`, `$U/_primes`, `$U/_cp`, `$U/_tree`, `$U/_du`, `$U/_diff` vào biến `UPROGS` để biên dịch và đưa vào `fs.img` qua `mkfs`. |
| 2 | `user/sleep.c` | Thêm mới (14 dòng) | Minh | Tạm dừng tiến trình theo số ticks truyền từ dòng lệnh. |
| 3 | `user/pingpong.c` | Thêm mới (68 dòng) | Minh | Truyền nhận 1 byte 2 chiều giữa cha và con bằng 2 pipe. |
| 4 | `user/primes.c` | Thêm mới (73 dòng) | Minh | Sàng số nguyên tố đồng thời từ 2..280 bằng pipeline tiến trình & pipe. |
| 5 | `user/cp.c` | Thêm mới (49 dòng) | Minh | Sao chép nội dung file `src` sang `dst` bằng buffer 512 bytes. |
| 6 | `user/tree.c` | Thêm mới (121 dòng) | Quang | In cây thư mục đệ quy, hỗ trợ `-L depth` và `-d`. |
| 7 | `user/du.c` | Thêm mới (87 dòng) | Minh | Tính dung lượng cộng dồn đệ quy, hỗ trợ `-a` và `-s`. |
| 8 | `user/diff.c` | Thêm mới (143 dòng) | Quang | So sánh 2 file theo dòng logic, hỗ trợ `-q` và chuẩn hóa `echo -e`. |

---

## Phần 3: Giải phẫu chi tiết từng bài

### Bài 1: `sleep` ([user/sleep.c](file:///home/quang/Workspace/24120127/HDH/project_1_xv6/user/sleep.c))

#### (a) Luồng thực thi đầu-cuối
`sh` fork + `exec("sleep", ["sleep", "<tick>"])` → `main` kiểm tra `argc < 2` → `atoi(argv[1])` chuyển chuỗi thành `int tick` → gọi `sleep(tick)` (qua `user/usys.S` sinh lệnh RISC-V `ecall` với mã `SYS_sleep`) → kernel vào `sys_sleep()` (`kernel/sysproc.c:52-71`) khóa `tickslock`, lặp `while (ticks - ticks0 < n)` và gọi `sleep(&ticks, &tickslock)` nhường CPU; mỗi ngắt timer (`clockintr`) tăng `ticks` và gọi `wakeup(&ticks)` đánh thức tiến trình dậy kiểm tra lại hiệu số → đủ ticks thì trả về user space → `exit(0)`.

#### (b) Giải phẫu từng dòng code & biến
```c
int main(int argc, char *argv[]) {
  if (argc < 2) {
    fprintf(2, "Usage: sleep <tick>\n");
    exit(1);
  }

  int tick = atoi(argv[1]);
  sleep(tick);
  exit(0);
}
```
- `argc`, `argv`: `argc` luôn $\ge 1$ nếu gọi chuẩn từ shell (`argv[0]` là tên chương trình `"sleep"`, `argv[1]` là chuỗi số ticks). Nếu `argc < 2` tức thiếu đối số → ghi thông báo ra `fd = 2` (`stderr`) bằng `fprintf(2, ...)` và thoát với mã lỗi `1`.
- `int tick = atoi(argv[1])`: hàm `atoi()` trong `user/ulib.c:99-107` chỉ đọc liên tiếp các ký tự `'0'..'9'`, không xử lý dấu `-` hay khoảng trắng đầu chuỗi.
- `sleep(tick)`: system call của xv6 nhận số *clock ticks* (ở xv6 mặc định ~10 ticks/giây), KHÔNG phải giây như Linux.
- `exit(0)`: bắt buộc kết thúc tiến trình để giải phóng PCB thông qua `wait(0)` của shell (dù `user/ulib.c:10-15` có wrapper `start()` gọi `exit(0)` hộ nếu quên, đề vẫn yêu cầu gọi tường minh).

#### (c) Phân tích "What-if"
1. **Nếu truyền `sleep -5` hoặc `sleep abc` thì sao?**  
   `atoi("-5")` và `atoi("abc")` đều gặp ký tự đầu không nằm trong `'0'..'9'` nên vòng `while` ở `user/ulib.c:104` không chạy lần nào và trả về `0`. `sys_sleep()` nhận `n = 0`, điều kiện `ticks - ticks0 < 0` sai ngay nên thoát ngay lập tức mà không báo lỗi.
2. **Tại sao trong kernel `sys_sleep()` dùng vòng `while (ticks - ticks0 < n)` chứ không dùng `if`?**  
   Vì mỗi lần ngắt đồng hồ xảy ra (sau đúng 1 tick), `clockintr()` gọi `wakeup(&ticks)` đánh thức **tất cả** các tiến trình đang ngủ trên kênh `&ticks`. Nếu dùng `if`, tiến trình vừa ngủ 1 tick đã tỉnh dậy luôn dù `n = 10`! Ngoài ra phép trừ `ticks - ticks0` (với `uint`) còn tránh được lỗi tràn số (*unsigned wrap-around*).
3. **Tại sao lỗi ở dòng 6 lại dùng `fprintf(2, ...)` thay vì `printf(...)`?**  
   `printf` ghi ra `fd = 1` (`stdout`), nếu người dùng chuyển hướng output sang file (`sleep > out`) thì thông báo lỗi sẽ bị nuốt vào file thay vì hiện lên màn hình qua `fd = 2` (`stderr`).

---

### Bài 2: `pingpong` ([user/pingpong.c](file:///home/quang/Workspace/24120127/HDH/project_1_xv6/user/pingpong.c))

#### (a) Luồng thực thi đầu-cuối
Cha tạo 2 pipe độc lập `p2c_pipe` (cha→con) và `c2p_pipe` (con→cha) → gọi `fork()`.
- **Nhánh con (`pid == 0`):** Đóng 2 đầu không dùng (`p2c_pipe[1]`, `c2p_pipe[0]`) → gọi `read(p2c_pipe[0], &byte, 1)` (nếu chạy trước cha thì ngủ trên `&pi->nread` đợi cha ghi) → nhận xong byte thì in `"<pid>: received ping"` → ghi 1 byte vào `c2p_pipe[1]` → đóng nốt 2 đầu còn lại → `exit(0)`.
- **Nhánh cha (`pid > 0`):** Đóng 2 đầu không dùng (`p2c_pipe[0]`, `c2p_pipe[1]`) → gọi `write(p2c_pipe[1], &byte, 1)` gửi `'a'` cho con → gọi `read(c2p_pipe[0], &byte, 1)` (chờ con phản hồi) → in `"<pid>: received pong"` → đóng nốt 2 đầu còn lại → gọi `wait(0)` thu hồi zombie của con → `exit(0)`.

#### (b) Giải phẫu từng dòng code & biến
- `int p2c_pipe[2], c2p_pipe[2];` (dòng 5-6): Mỗi mảng 2 `int` nhận về cặp FD từ `sys_pipe()` (`kernel/sysfile.c:478-505`): chỉ số `[0]` là đầu đọc (`readable = 1`), `[1]` là đầu ghi (`writable = 1`).
- `if (pipe(p2c_pipe) < 0 || pipe(c2p_pipe) < 0)` (dòng 8): Kiểm tra lỗi cạn `NFILE`/`NOFILE`/`kalloc`. Lưu ý: nếu `pipe(p2c_pipe)` thành công còn `pipe(c2p_pipe)` thất bại thì `exit(1)` vẫn an toàn vì `kernel/proc.c:355-361` đóng toàn bộ FD khi thoát.
- `char byte = 'a';` (dòng 19): Khai báo trước `fork()` nên cả cha và con đều có biến `byte` trong vùng nhớ riêng (do `uvmcopy` sao chép). Bên con ghi đè giá trị nhận được từ `read` vào `&byte` rồi gửi ngược lại.
- Đóng đầu thừa sau `fork()` (dòng 23-24 ở con; dòng 46-47 ở cha): Sau `fork()`, mỗi trong 4 FD của 2 pipe đều có `ref = 2`. Đóng đầu thừa giúp giữ đúng hướng luồng dữ liệu, đảm bảo `ref` giảm xuống `1` để bên còn lại khi đóng sẽ chạm `ref == 0` (đúng quy tắc EOF / broken pipe) và tránh lãng phí slot trong `ofile[16]`.
- `if (read(...) != 1)` và `if (write(...) != 1)`: Kiểm tra chặt việc đọc/ghi đúng 1 byte (nếu pipe gãy trả `-1`, hoặc gặp EOF sớm trả `0`, đều coi là lỗi).
- `wait(0)` (dòng 64): Truyền `0` vì cha không cần lấy `xstate` của con; mục đích là chờ con kết thúc hẳn và gọi `freeproc` dọn `ZOMBIE`, tránh in dấu nhắc `$ ` của shell trước hoặc để lại zombie.

#### (c) Phân tích "What-if"
1. **Nếu chỉ dùng 1 pipe chung cho cả cha và con để tiết kiệm FD thì có chạy được không?**  
   **Không an toàn / dễ tự đọc của chính mình.** Ví dụ cha `write` xong 1 byte vào pipe rồi gọi ngay `read` trên cùng pipe đó trước khi scheduler chuyển sang con: cha sẽ đọc lại chính byte `'a'` mà mình vừa ghi, dẫn tới in `received pong` sai thứ tự hoặc con ngủ vĩnh viễn ở `read()`.
2. **Nếu sau `fork()`, scheduler cho tiến trình con chạy trước tiến trình cha thì output có bị đảo thành `pong` trước `ping` không?**  
   **Không.** Vì con gọi `read(p2c_pipe[0], &byte, 1)` khi `nread == nwrite` và `writeopen == 1` → kernel đưa con vào `sleep(&pi->nread)` (`kernel/pipe.c:118`). Chỉ khi cha chạy và `write(p2c_pipe[1], ...)` gọi `wakeup(&pi->nread)` (`kernel/pipe.c:99`) thì con mới tỉnh dậy in `received ping` rồi mới ghi sang `c2p_pipe`, lúc đó cha đang chờ ở `read(c2p_pipe[0], ...)` mới nhận được để in `received pong`. Thứ tự được đồng bộ cứng bởi 2 pipe!
3. **Nếu quên kiểm tra `pipe() < 0` khi `p2c_pipe` mở thành công mà `c2p_pipe` thất bại, hoặc quên đóng `p2c_pipe[1]` ở con?**  
   Ở `pingpong` cha vẫn nhận lại byte nếu con ghi vào `c2p_pipe`, nhưng nếu cha chờ EOF sau khi đóng phía ghi hoặc tiến trình nào đó `read` thêm lần nữa thì sẽ treo vĩnh viễn vì `writeopen` của `p2c_pipe` vẫn bằng `1` do con giữ nhầm đầu ghi của cha.

---

### Bài 3: `primes` ([user/primes.c](file:///home/quang/Workspace/24120127/HDH/project_1_xv6/user/primes.c))

#### (a) Luồng thực thi đầu-cuối (Pipeline đồng thời của Doug McIlroy)
1. `main()` tạo pipe `p`, gọi `fork()`:
   - **Cha (`main`):** đóng `p[0]`, bơm các số nguyên 4-byte từ `2` đến `280` vào `p[1]`, đóng `p[1]` (báo EOF), gọi `wait(0)` chờ toàn bộ chuỗi con kết thúc rồi `exit(0)`.
   - **Con:** nhảy vào `primes(p)`.
2. Trong mỗi tầng `primes(int p_left[2])`:
   - Đóng `p_left[1]` ngay lập tức (tầng này chỉ đọc từ `p_left[0]`).
   - Đọc số đầu tiên `p` từ `p_left[0]`. Nếu `read == 0` (EOF — không còn số nào nữa) thì đóng `p_left[0]` và `exit(0)` (đây là điểm dừng đệ quy của tiến trình cuối cùng sau số nguyên tố 277).
   - Số đầu tiên đọc được luôn là số nguyên tố → in `"prime %d\n", p`.
   - Tạo pipe mới `p_right` và `fork()`:
     - **Con (`pid == 0`):** đóng `p_left[0]` (không dùng pipe cũ nữa!) và gọi đệ quy `primes(p_right)`.
     - **Cha (`pid > 0`):** đóng `p_right[0]`, đọc liên tục từng số `n` từ `p_left[0]` cho tới khi EOF (`read == 0`); số nào `n % p != 0` thì ghi 4 byte sang `p_right[1]`. Hết vòng lặp thì đóng cả `p_left[0]` lẫn `p_right[1]` **trước khi** gọi `wait(0)`, sau đó `exit(0)`.

#### (b) Giải phẫu từng dòng code & biến
- `void primes(int p_left[2]) __attribute__((noreturn));` (dòng 4): Thuộc tính của GCC báo cho trình biên dịch biết hàm `primes()` sẽ luôn tự `exit()` chứ không `return`. Vì xv6 bật `-Werror` (mọi cảnh báo biến thành lỗi biên dịch), nếu thiếu dòng này GCC mới sẽ báo lỗi `-Werror=infinite-recursion` khi thấy `primes()` gọi lại chính nó mà không có nhánh `return`.
- `close(p_left[1]);` (dòng 7): **Dòng tối quan trọng.** Khi cha gọi `fork()`, con thừa kế cả `p_left[0]` và `p_left[1]`. Nếu con không đóng `p_left[1]`, thì dù cha đã `close(p_right[1])`, `ref` của đầu ghi vẫn bằng `1` (`writeopen == 1`), khiến `read` trên `p_left[0]` không bao giờ trả `0` (EOF) → treo vĩnh viễn khi hết số!
- `sizeof(int)` = 4 bytes: Truyền thẳng biểu diễn nhị phân 32-bit của số nguyên thay vì chuỗi ASCII (vì ASCII có độ dài biến thiên, cần ký tự phân cách và tốn công parse lại).
- **Truy vết chỉ số FD qua từng tầng (chứng minh không cạn `NOFILE = 16`):**
  - Mọi tiến trình luôn giữ FD `0, 1, 2` (console).
  - Trong `main`: `pipe(p)` lấy FD `3, 4`. Sau `fork()`, `main` đóng `3` → chỉ giữ `{0, 1, 2, 4}`.
  - Con đầu vào `primes(p)` với `{0, 1, 2, 3, 4}` → dòng 7 `close(4)` → còn `{0, 1, 2, 3}`. `pipe(p_right)` lấy lại đúng FD `4, 5`!
  - Khi `fork()` tạo tầng kế:
    - Tầng cha đóng `p_right[0]` (FD `4`) → giữ `{0, 1, 2, 3, 5}` (chỉ **2 FD pipe** đang mở: đọc trái + ghi phải).
    - Tầng con đóng `p_left[0]` (FD `3`) → còn `{0, 1, 2, 4, 5}`, gọi `primes(p_right)` lại `close(5)` → còn `{0, 1, 2, 4}`, rồi `pipe()` mới lại lấy FD `3, 5`!
  - Như vậy tại mọi thời điểm, **mỗi tiến trình chỉ dùng tối đa FD `0..5`** (chỉ 2 FD pipe khi chạy và tối đa 3 FD pipe trong khoảnh khắc vừa gọi `pipe(p_right)` trước `fork()`).
- **Thứ tự dòng 41-44:**
  ```c
  close(p_left[0]);
  close(p_right[1]);
  wait(0);
  exit(0);
  ```

#### (c) Phân tích "What-if"
1. **Nếu đảo `wait(0);` lên trước `close(p_right[1]);` ở dòng 42-43 thì chuyện gì xảy ra?**  
   **Deadlock toàn bộ pipeline!** Cha đứng ở `wait(0)` chờ con thoát, trong khi con đang đứng ở `read(p_left[0], ...)` chờ cha đóng `p_right[1]` để nhận EOF. Cả hai chờ nhau mãi mãi.
2. **Nếu trong nhánh `pid == 0` (dòng 30) quên `close(p_left[0])` thì chết ở khoảng số nào?**  
   Mỗi tầng sẽ rò rỉ thêm 1 FD đọc (`p_left[0]` của cha, ông, cụ...). Xuất phát từ 3 FD (`0,1,2`), tầng $k$ giữ thêm $k$ FD trái + 2 FD mới = $3 + k + 2 > 16 \implies k > 11$. Khoảng tầng thứ 11–12 (số nguyên tố thứ 11 là 31 hoặc sớm hơn nếu không đóng cả đầu ghi), `pipe(p_right)` sẽ trả `-1` do `fdalloc()` cạn bảng `ofile[NOFILE]` (`NOFILE = 16`). *(Nếu quên đóng cả `p_left[1]` ở cha cũ nữa thì mỗi tầng mất 2 FD, chết ngay sau ~6 số nguyên tố đầu 2, 3, 5, 7, 11, 13 như đã ghi trong Report mục 3.1!)*
3. **Nếu tăng giới hạn từ `280` lên `400` thì sao?**  
   Đếm số lượng số nguyên tố $\le 280$: có đúng **59 số** (từ 2 đến 277). Cộng thêm `init` (1), `sh` (1), `main` (1), và tiến trình rỗng cuối (1) = **63 tiến trình đồng thời** (vì mọi tiến trình cha đều chờ `wait(0)` đến khi chuỗi sau thoát hết mới thoát được!). Giới hạn kernel là **`NPROC = 64`** (`kernel/param.h:4`). Vì thế `280` vừa khít `NPROC = 64` (chỉ dư 1 slot!), nếu nâng lên `281` (chỉ thêm số nguyên tố `281`) hoặc có tiến trình nền khác đang chạy thì `fork()` có thể thất bại do hết `NPROC`!
4. **Nếu `main()` ghi số quá 512 bytes (279 số × 4 byte = 1116 bytes > `PIPESIZE = 512`) mà không sao, tại sao không bị đầy pipe deadlock?**  
   Vì `main()` đã `fork()` trước khi ghi! Khi `p[2]` đầy 512 bytes (128 số đầu), `pipewrite` trong `main()` ngủ (`sleep(&pi->nwrite)`), hệ điều hành lập lịch cho tiến trình con `prime 2` chạy `piperead()` rút bớt dữ liệu và gọi `wakeup(&pi->nwrite)` đánh thức `main()` ghi tiếp. (Ngược lại, nếu viết vòng `for` ghi 2..280 **trước** `fork()` thì `main()` sẽ deadlock vĩnh viễn ở số thứ 130!)

---

### Bài 4: `cp` ([user/cp.c](file:///home/quang/Workspace/24120127/HDH/project_1_xv6/user/cp.c))

#### (a) Luồng thực thi đầu-cuối
Kiểm tra `argc != 3` → `open(argv[1], O_RDONLY)` mở nguồn → `open(argv[2], O_WRONLY | O_CREATE | O_TRUNC)` mở/tạo/xóa trắng đích → lặp `read(src, buffer, 512)` đọc từng khối tối đa 512 bytes rồi `write(dst, buffer, n)` ghi đủ `n` bytes sang đích → kiểm tra `n < 0` (lỗi đọc) → `close(src)`, `close(dst)` → `exit(0)`.

#### (b) Giải phẫu từng dòng code & biến
- `if (argc != 3)` (dòng 7): Phải là **khác 3** (chứ không phải `< 3`) để bắt cả trường hợp thiếu lẫn dư đối số (`cp a b c`).
- `int src = open(argv[1], O_RDONLY);` (dòng 13): Chỉ xin quyền đọc. Nếu file không tồn tại hoặc hết FD → trả `-1`.
- `int dst = open(argv[2], O_WRONLY | O_CREATE | O_TRUNC);` (dòng 20):
  - `O_WRONLY`: mở để ghi.
  - `O_CREATE`: nếu `argv[2]` chưa tồn tại thì tạo mới (`create(path, T_FILE, 0, 0)` ở `kernel/sysfile.c:320`); nếu đã tồn tại thì lấy lại inode cũ.
  - `O_TRUNC`: nếu file đích đã tồn tại trước đó, gọi `itrunc(ip)` (`kernel/sysfile.c:364`) cắt kích thước về 0 byte trước khi ghi mới.
- `char buffer[512];` (dòng 28): Bộ đệm tạm nằm trên stack user. Đọc/ghi theo khối 512 bytes giảm số lần chuyển ngữ cảnh syscall (trap) so với đọc từng byte.
- `while ((n = read(src, buffer, sizeof(buffer))) > 0)` (dòng 30):
  - `read()` trả `n > 0` là số byte thực tế đọc được (lần cuối có thể `< 512`), trả `0` khi hết file (EOF), trả `-1` khi lỗi.
  - `if (write(dst, buffer, n) != n)` (dòng 31): Đảm bảo ghi đủ đúng `n` byte (tránh ghi thiếu khi hết block đĩa `FSSIZE = 2000`).
- `if (n < 0)` (dòng 39): Phân biệt vòng `while` kết thúc bình thường do EOF (`n == 0`) với kết thúc do lỗi đọc (`n == -1`).

#### (c) Phân tích "What-if"
1. **Nếu thiếu cờ `O_TRUNC` khi mở `dst` thì chuyện gì xảy ra?**  
   Giả sử `dst` đang dài 1000 bytes và `src` chỉ dài 10 bytes. `cp src dst` sẽ ghi đè 10 bytes đầu, còn 990 bytes đuôi cũ của `dst` vẫn giữ nguyên thành rác!
2. **Nếu chạy `cp a a` (tên file nguồn và đích giống hệt nhau) với code hiện tại thì sao?**  
   **File `a` bị xóa trắng về 0 byte!** Lý do: `src = open("a", O_RDONLY)` chưa đọc gì cả, ngay sau đó `dst = open("a", O_WRONLY | O_CREATE | O_TRUNC)` kích hoạt `itrunc(ip)` cắt `a` về 0 byte ngay lập tức; tiếp theo `read(src, ...)` thấy `ip->size == 0` nên trả `0` và thoát!
3. **Nếu thiếu dòng `close(src);` ở nhánh `if (dst < 0)` hoặc lúc thoát thì có sao không?**  
   Vì ngay sau đó chương trình gọi `exit(1)`/`exit(0)` nên kernel sẽ tự đóng toàn bộ FD. Tuy nhiên tự tay `close(src)` trước `exit` là thói quen lập trình sạch, đảm bảo nếu đoạn code này về sau được tách thành hàm con gọi lặp nhiều lần thì không bị rò rỉ FD.
4. **So với `usage`, các câu thông báo lỗi ở dòng 15, 22, 32, 40 có điểm gì chưa nhất quán?**  
   Dòng 8 dùng `fprintf(2, "usage: cp src dst\n")` (ra stderr), còn các dòng 15, 22, 32, 40 lại dùng `printf(...)` (ra stdout). Ngoài ra `cp` không kiểm tra `fstat(src)` để chặn copy thư mục nên nếu chạy `cp dir file`, `read(src)` sẽ copy thô các struct `dirent` 16-byte thành file thường.

---

### Bài 5: `tree` ([user/tree.c](file:///home/quang/Workspace/24120127/HDH/project_1_xv6/user/tree.c))

#### (a) Luồng thực thi đầu-cuối
`main()` phân tích tham số dòng lệnh (`path` mặc định `"."`, `-L depth` lưu vào `maxDepth` mặc định `-1` nghĩa là không giới hạn, `-d` bật `onlyDir = 1`) → in tên gốc `path` → nếu `maxDepth != 0` thì gọi `tree(path, "", 1, maxDepth, onlyDir)`.  
Trong `tree()`: mở `path` bằng `open(path, 0)` → `fstat(fd, &st)` kiểm tra phải là `T_DIR` → cấp phát heap cho `ents` (bảng toàn bộ `struct dirent`), `full` (đường dẫn con), `newprefix` (chuỗi thụt lề mới) → **`read()` toàn bộ nội dung thư mục vào `ents` và `close(fd)` NGAY trước khi đệ quy** → lọc bỏ `inum == 0`, `"."`, `".."`, và nếu `onlyDir` thì bỏ file thường → lặp in từng mục bằng `"├── "` hoặc `"└── "` (tùy `i == n - 1`), nếu chưa chạm `maxDepth` và mục con là `T_DIR` thì gọi đệ quy `tree(full, newprefix, level + 1, ...)` → nhảy `done:` giải phóng toàn bộ heap.

#### (b) Giải phẫu từng dòng code & biến
- **`join(char *dst, char *dir, char *name)` (dòng 7-15):**
  ```c
  int n = strlen(dir);
  memmove(dst, dir, n);
  if(n > 0 && dst[n-1] != '/')
    dst[n++] = '/';
  strcpy(dst + n, name);
  ```
  Ghép `dir` và `name` vào `dst`. Điểm khéo ở dòng 12: kiểm tra `dst[n-1] != '/'` để tránh sinh ra dấu gạch chéo kép kiểu `a//b` hoặc `//b` khi người dùng truyền `tree a/` hay `tree /`.
- **`getname(char *dst, struct dirent *de)` (dòng 18-23):**
  Sao chép cố định `DIRSIZ` (14) bytes từ `de->name` rồi gán cứng `dst[DIRSIZ] = 0`. Giải quyết triệt để trường hợp tên file dài đúng 14 ký tự khiến `de->name` không có `'\0'`. (Nhờ vậy `nm` luôn là chuỗi C hợp lệ.)
- **Chiến lược quản lý FD & Heap (`tree()` dòng 41-55):**
  - `ents = malloc(st.size > 0 ? st.size : 1);` — cấp phát đúng kích thước `st.size` byte của thư mục (dùng `?: 1` tránh `malloc(0)`).
  - `full = malloc(strlen(path) + DIRSIZ + 2);` — đủ chứa `path` + `'/'` (1 byte) + `DIRSIZ` (14 bytes) + `'\0'` (1 byte).
  - `newprefix = malloc(strlen(prefix) + 8);` — Tại sao `+ 8`? Vì `"│   "` gồm ký tự box-drawing UTF-8 `'│'` (**3 bytes**: `0xE2 0x94 0x82`) + 3 dấu cách (`3 bytes`) + `'\0'` (`1 byte`) = **7 bytes** (cấp 8 bytes là vừa an toàn, chẵn word).
  - `bytes = read(fd, ents, st.size); close(fd);` (dòng 49-50): **Đóng `fd` ngay tại đây**, trước khi bước vào vòng đệ quy! Trong suốt quá trình đệ quy xuống hàng chục tầng thư mục, tại mỗi thời điểm chỉ tốn **tối đa 1 FD** (thêm 1 FD tạm khi gọi `stat()` vì `user/ulib.c:85-96` mở rồi đóng luôn).
- **Lọc hai pha (`n = 0; for(i = 0; i < total; i++) ... ents[n++] = ents[i];`, dòng 56-70):**
  - Bỏ slot chưa dùng (`ents[i].inum == 0`), bỏ `"."` và `".."`.
  - Nếu bật `onlyDir` (`-d`), phải `join(full, path, nm)` rồi `stat(full, &st)` để loại ngay file thường (`st.type != T_DIR`).
  - **Tại sao phải lọc gọn vào `0..n-1` trước rồi mới viết vòng `for` thứ 2 để in?** Vì cần biết chính xác đâu là phần tử **cuối cùng được in** (`int last = (i == n - 1);`) để chọn ký tự `"└── "` thay vì `"├── "`, và chọn prefix cho lớp con là `"    "` (hết nhánh) hay `"│   "` (còn anh em phía sau)! Nếu lọc và in trong cùng 1 vòng lặp, khi bật `-d` gặp file thường nằm cuối thư mục thì thư mục đứng trước nó đã lỡ in `"├── "` mất rồi.
- **Vòng lặp in & điều kiện dừng đệ quy (dòng 72-86):**
  - `if (maxDepth >= 0 && level >= maxDepth) continue;` — Lưu ý `main` gọi cấp đầu với `level = 1`. Khi `-L 1`, vòng lặp vẫn in các mục con trực tiếp ở `level = 1`, rồi `1 >= 1` đúng nên `continue`, không đệ quy xuống `level = 2`. Khi `-L 0`, `main` bỏ qua luôn lời gọi `tree(...)`, chỉ in tên gốc `path`.
  - Nhãn `done:` dùng `goto done;` tập trung `free()` tại một chỗ tránh rò rỉ heap trên nhánh lỗi (`bytes < 0` hoặc một trong ba `malloc` thất bại).

#### (c) Phân tích "What-if"
1. **Nếu bỏ phần lọc `onlyDir` ở vòng `for` đầu (chỉ kiểm tra `onlyDir` khi in ở vòng 2) thì hỏng gì?**  
   Giả sử thư mục `a` chứa `sub/` và `file.txt`. Khi chạy `tree a -d`, nếu không lọc trước thì `n` đếm cả `file.txt`; `sub` tưởng mình không phải phần tử cuối (`i=0 < n-1`) nên in `"├── sub"` thay vì `"└── sub"`, làm hỏng hoàn toàn đường nối cây!
2. **Nếu đổi `newprefix = malloc(strlen(prefix) + 5)` (tưởng `"│   "` chỉ dài 4 ký tự) thì chuyện gì xảy ra?**  
   **Heap buffer overflow!** Vì `"│"` trong UTF-8 tốn 3 byte + 3 space + 1 byte `'\0'` = **7 bytes**. `malloc(... + 5)` thiếu 2 bytes, `strcpy` sẽ ghi tràn sang metadata block kế tiếp của trình cấp phát `umalloc`, làm hỏng heap hoặc panic khi `free()`.
3. **Nếu người dùng truyền tên file thường (vd `tree a/b.txt`) hoặc đường dẫn không tồn tại (`tree nofile`) thì sao?**  
   Ở dòng 117, `main()` in `printf("%s\n", path);` **trước** khi gọi `tree()`. Nếu `path` là file thường, `tree()` thấy `st.type != T_DIR` rồi âm thầm return (chỉ in tên file). Nếu `path` không tồn tại, màn hình vẫn in ra tên `nofile` một dòng rồi mới in lỗi `"tree: cannot open nofile"` ra stderr.
4. **Nếu truyền `tree . -L -1` hoặc `tree . -L abc` thì chuyện gì xảy ra?**  
   Vì `atoi()` của xv6 trả về `0` cho cả `"-1"` lẫn `"abc"`, `maxDepth` trở thành `0`, nên dòng 118 `if (maxDepth != 0)` sai và không duyệt gì cả. (Trong khi `maxDepth = -1` là giá trị khởi tạo mặc định cho "không giới hạn".)
5. **Khi bật `-d`, `tree.c` gọi `stat()` cho mỗi thư mục con bao nhiêu lần?**  
   **2 lần:** 1 lần ở vòng lọc (dòng 66) để giữ lại các `T_DIR`, và 1 lần nữa ở vòng in (dòng 79) để quyết định có đệ quy xuống hay không. Có thể tối ưu nếu truyền trực tiếp kết quả đã lọc, nhưng chấp nhận đánh đổi để code tách bạch, dễ đọc.

---

### Bài 6: `du` ([user/du.c](file:///home/quang/Workspace/24120127/HDH/project_1_xv6/user/du.c))

#### (a) Luồng thực thi đầu-cuối
`main()` duyệt `argv`: đặt `display_mode = 1` nếu gặp `-a`, `display_mode = 2` nếu gặp `-s`, tham số còn lại gán vào `path` (mặc định `"."`) → gọi `du(path, 1)`.  
Trong `du(path, is_root)`: mở `path` (`open(path, 0)`) → `fstat(f, &st)` → rẽ nhánh theo `st.type`:
- Nếu là `T_FILE`: trả `st.size` (và in nếu `display_mode == 1`, tức `-a`).
- Nếu là `T_DIR`: kiểm tra tràn buffer (`strlen(path) + 1 + DIRSIZ + 1 > sizeof(buffer)`), copy `path + '/'` vào stack `char buffer[512]`, đọc từng `struct dirent` kích thước 16 bytes, bỏ `inum == 0`, `"."`, `".."`, nối tên con vào cuối `buffer`, gọi đệ quy `total_size += du(buffer, 0)` (duyệt hậu thứ tự - post-order), xong vòng đọc thì in tổng của thư mục hiện tại (nếu không phải `-s`, hoặc đang ở `is_root == 1`). Cuối cùng `close(f)` và trả `total_size`.

#### (b) Giải phẫu từng dòng code & biến
- `int display_mode = 0;` (dòng 8): Biến toàn cục điều khiển chế độ hiển thị: `0` (mặc định: chỉ in thư mục), `1` (`-a`: in cả file lẫn thư mục), `2` (`-s`: chỉ in duy nhất tổng tại `is_root`).
- `int is_root` (dòng 10): Tham số phân biệt lời gọi gốc từ `main` (`is_root = 1`) với các lần đệ quy con (`is_root = 0`), phục vụ cho cờ `-s` ở dòng 62 (`display_mode != 2 || is_root`).
- `char buffer[512], *p;` (dòng 11): Khai báo mảng 512 bytes **trên stack** tại mỗi tầng đệ quy. Con trỏ `p` trỏ ngay sau dấu `'/'` vừa chèn để mỗi vòng `while` ghi đè tên entry con trực tiếp vào vị trí `p` mà không cần gọi lại `strcpy(buffer, path)`.
- `if (strlen(path) + 1 + DIRSIZ + 1 > sizeof(buffer))` (dòng 38):
  - `strlen(path)`: độ dài chuỗi cha hiện tại.
  - `+ 1`: ký tự `'/'`.
  - `+ DIRSIZ` (`14`): độ dài tối đa tên con.
  - `+ 1`: ký tự kết thúc `'\0'`.
  - Nếu tổng $> 512$ → in `"du: path too long\n"`, đóng `f` và trả `0`.
- `memmove(p, diren.name, DIRSIZ); p[DIRSIZ] = 0;` (dòng 55-56): Gán thêm `'\0'` ở vị trí thứ 14 sau khi copy vì `diren.name` có thể đủ 14 ký tự không null-terminated.
- `printf("%d\t%s\n", (int)total_size, path);` (dòng 33 & 63): Ép kiểu `long total_size` về `(int)` cho khớp format `%d` (trong `user/printf.c:70-74`, `%ld` cũng được hỗ trợ nhưng ở `du.c` tác giả dùng `%d` đồng bộ kiểu 32-bit, và dung lượng hệ thống file xv6 `FSSIZE = 2000` blocks $\approx 2$MB vừa gọn trong `int`).
- **Tính nhất quán kích thước thư mục:** Case `T_DIR` chỉ cộng `du(buffer, 0)` của các con, **không cộng `st.size` của chính inode thư mục** (đúng như đề gợi ý: tổng dung lượng file bên trong, nên thư mục rỗng `./z` trả về `0`).

#### (c) Phân tích "What-if" (và so sánh trực tiếp với `tree.c`)
1. **Tại sao `du.c` dễ đụng giới hạn `NOFILE = 16` và `USERSTACK = 8192` ở cây thư mục sâu hơn ~13 tầng, trong khi `tree.c` thì không?**  
   - Trong `du.c`, `f = open(path, 0)` (dòng 17) mở ở đầu hàm, còn `close(f)` (dòng 68) nằm **sau** lời gọi đệ quy `du(buffer, 0)` (dòng 58). Do đó đi sâu xuống $k$ tầng thì có $k$ FD đang mở cùng lúc! Đã có sẵn FD `0, 1, 2`, nên từ tầng 14 (`3 + 13 = 16`) `open()` sẽ thất bại!  
   - Đồng thời, mỗi frame hàm `du()` chiếm `char buffer[512]` + biến cục bộ $\approx 560+$ bytes trên stack. Với `USERSTACK = 2` trang = 8192 bytes, ~14 tầng đệ quy cũng chạm ngưỡng tràn stack!
2. **Nếu chạy `du file.txt` (không có `-a`) hoặc `du file.txt -s` thì in ra gì?**  
   **Không in gì cả!** Nhìn dòng 30-35: nhánh `case T_FILE:` chỉ in khi `display_mode == 1` (`-a`), hoàn toàn không kiểm tra `|| is_root` như nhánh `T_DIR` ở dòng 62!
3. **Nếu chạy `du /` trên xv6, chương trình xử lý file `/console` như thế nào?**  
   `/console` có `st.type == T_DEVICE` (`3`). Trong `switch (st.type)` chỉ có `case T_FILE` và `case T_DIR`, không có `case T_DEVICE` hay `default` nên `total_size` giữ nguyên `0` và không in gì (kể cả khi bật `-a`).
4. **Nhìn dòng 52 (`strcmp(diren.name, ".") == 0`) trước dòng 55-56 (`memmove(p, diren.name, ...); p[DIRSIZ] = 0;`) — có nguy hiểm không?**  
   Với `"."` và `".."`, khi `strcmp` so sánh sẽ dừng ở ký tự thứ 2 hoặc 3 nếu tên dài hơn (nhưng ở xv6 tên file dài 14 ký tự mới thiếu `\0`, nếu ai tạo được file tên `".abcdefghijklm"` thì `diren.name[1]` là `'a' != '\0'`, `strcmp` vẫn dừng ở index 1 vì khác nhau!). Tuy nhiên chuẩn mực hơn vẫn là copy ra buffer có `p[DIRSIZ] = 0` trước rồi mới `strcmp(p, ".")`, giống cách `tree.c` đã làm với `getname()`.
5. **Nếu chạy `du a/` (có dấu `/` ở cuối) thì đường dẫn con tạo thành có dạng gì?**  
   Dòng 43-46 gán `*p = '/'` vô điều kiện → sinh ra `"a//f1.txt"`. Kernel `namei` vẫn phân giải được dấu `//`, nhưng chuỗi in ra màn hình bị dư dấu gạch chéo.

---

### Bài 7: `diff` ([user/diff.c](file:///home/quang/Workspace/24120127/HDH/project_1_xv6/user/diff.c))

#### (a) Luồng thực thi đầu-cuối
`main()` quét `argv` tách cờ `-q` (`quiet = 1`) và 2 tên file `name1`, `name2` (cho phép đặt `-q` ở bất kỳ vị trí nào: trước, giữa hay sau tên file) → kiểm tra thiếu tên thì báo usage → mở `fd1`, `fd2` gán vào hai struct tĩnh `sa`, `sb` → vòng lặp vô hạn với `lineno = 1, 2, ...`:
- Gọi `nextline(&sa, line1, MAXLINE)` và `nextline(&sb, line2, MAXLINE)` để lấy 1 **dòng logic** từ mỗi file.
- Nếu cả hai đều `< 0` (cùng hết file) → `break`.
- Nếu cả hai đều `>= 0` và `strcmp(line1, line2) == 0` → giống nhau, `continue` không in gì (*silent on success*).
- Ngược lại (khác nội dung hoặc một bên đã EOF trước bên kia): bật `differ = 1`; nếu có `-q` thì `break` sớm để in `"diff: files differ"`; nếu chế độ thường thì in 2 dòng `<` và `>` (thay nội dung bằng `"EOF"` nếu file đó đã hết). Cuối cùng đóng `fd1, fd2` và `exit(0)`.

#### (b) Giải phẫu từng dòng code & biến
- **Bối cảnh thiết kế đặc biệt của `nextline()` (dòng 26-84):**  
  Trong xv6, `user/echo.c` chỉ dùng `write(1, argv[i], ...)` — **không hiểu cờ `-e` hay ký tự `\n`**, và `user/sh.c:267-308` (`gettoken`) **cũng không lột dấu ngoặc kép `"`**. Do đó nếu gõ đúng lệnh minh họa của đề bài:  
  `echo -e "apple\nbanana\ncarrot" > f1`  
  thì file `f1` thực chất chỉ có **1 dòng vật lý duy nhất**: `-e "apple\nbanana\ncarrot"\n`! Để lệnh `diff f1 f2` ra đúng kết quả mong muốn trong đề, tác giả viết thêm bộ tách `struct src` + `nextline()`:
- **`readline(int fd, char *buf, int max)` (dòng 9-24):**
  - `int got = 0`: Biến cờ cực kỳ quan trọng để **phân biệt dòng trống `"\n"` (`len = 0, got = 1` → trả `0`) với hết file EOF (`got = 0` → trả `-1`)**. Nếu không có `got`, một dòng trống ở giữa file sẽ trả `0` hoặc `-1` gây hiểu nhầm thành EOF!
  - `if (len < max - 1) buf[len++] = c;`: Nếu dòng vật lý dài hơn 511 byte, phần ký tự dư vẫn được vòng `while` đọc tiếp cho tới khi gặp `'\n'` (chứ không `break` giữa chừng!) rồi mới kết thúc. Làm vậy để phần dư không bị trôi sang làm sai lệch dòng thứ `lineno + 1`.
- **`struct src` (dòng 29-34):**
  - `int fd`: File descriptor nguồn.
  - `int esc`: Cờ bật (`1`) nếu dòng vật lý hiện tại bắt đầu bằng tiền tố `"-e "`.
  - `char *p`: Con trỏ trỏ tới phần **chưa tiêu thụ** trong `raw`. Khi `s->p == 0`, `nextline()` biết phải gọi `readline()` nạp dòng vật lý mới; khi đang tách dở một dòng `-e` có nhiều `\n`, `s->p` trỏ tiếp vào sau cặp `\n` để lần gọi `nextline()` sau trả về dòng logic tiếp theo mà không cần đọc thêm từ đĩa!
  - `char raw[MAXLINE]`: Bộ đệm chứa dòng vật lý vừa đọc.
  - `static struct src sa, sb;` (dòng 86): Khai báo `static` ở vùng BSS nên mặc định `p = 0, esc = 0` ngay từ khi khởi động.
- **Logic tách dòng trong `nextline()` (dòng 43-84):**
  1. Nếu `s->p == 0`, gọi `readline()`. Hết file (`n < 0`) thì trả `-1`. Ngược lại đặt `s->p = s->raw; s->esc = 0;`.
  2. Kiểm tra `n >= 3 && s->raw[0] == '-' && s->raw[1] == 'e' && s->raw[2] == ' '` → bật `s->esc = 1`, dịch `s->p = s->raw + 3`. Nếu chuỗi còn lại bọc trong cặp dấu `"` ở đầu và cuối (`p_len >= 2 && s->p[0] == '"' && s->p[p_len-1] == '"'` — dòng 56-59) thì thay dấu `"` cuối bằng `0` và tăng `s->p++` để bỏ dấu `"` đầu.
  3. Dùng con trỏ `q = s->p`: nếu `s->esc` thì quét tới khi gặp cặp hai ký tự literal `'\'` và `'n'` (`q[0] == '\\' && q[1] == 'n'`, viết `'\\'` trong C để khớp 1 ký tự backslash) hoặc hết chuỗi; nếu không phải `-e` thì quét tới `\0`.
  4. Tính `len = q - s->p`, cắt tối đa `max - 1`, `memmove` sang `out` và thêm `out[len] = 0`.
  5. Cập nhật `s->p`: nếu dừng ở `\n` literal thì nhảy qua 2 ký tự đó (`s->p = q + 2`); ngược lại đã hết dòng vật lý thì đặt `s->p = 0` để lần sau nạp dòng mới.
- **Linh hoạt vị trí flag `-q` (`main` dòng 96-103):** Nhờ vòng `for` duyệt từng `argv[i]`, cả `diff -q f1 f2` (như đề bài) lẫn `diff f1 f2 -q` (như cú pháp syntax) đều chạy đúng!

#### (c) Phân tích "What-if"
1. **Nếu file là văn bản bình thường và vô tình có một dòng bắt đầu bằng chuỗi `"-e "` (vd: `"-e hello\nworld"`) thì chuyện gì xảy ra?**  
   Như chú thích ở dòng 26-28 và Báo cáo mục 2.7 đã nêu rõ: hàm `nextline()` sẽ coi đó là quy ước `echo -e` và tách nó thành 2 dòng logic! Đây là sự đánh đổi có chủ ý để tương thích với lệnh test `echo -e` của xv6 mà không cần sửa `user/echo.c` hay `user/sh.c`.
2. **Nếu trong `readline()`, ta `break` ngay khi `len == max - 1` (thay vì vẫn đọc hết tới `\n`) thì lỗi gì xảy ra?**  
   Nếu 1 dòng có 600 byte, 511 byte đầu trở thành dòng 1, còn **89 byte cuối bị đẩy sang trở thành dòng 2**, làm lệch toàn bộ `lineno` của mọi dòng phía sau!
3. **Nếu bỏ `int got = 0` trong `readline()` và thay dòng 23 bằng `return len > 0 ? len : -1;` thì hỏng trường hợp nào?**  
   File có một dòng trống ở giữa (`"a\n\nb"`): khi đọc dòng 2 chỉ gặp ngay `'\n'`, `len == 0` → hàm trả nhầm `-1` (báo EOF giả!), bỏ sót toàn bộ phần file phía sau dòng trống!
4. **Nếu chuỗi tạo bằng `echo -e "a\nb\n" > f1` có `\n` ở tận cuối cùng trước dấu `"` thì `nextline()` xử lý sao?**  
   Khi `q` dừng tại `\n` thứ hai (cuối chuỗi), dòng 79 đặt `s->p = q + 2`, mà tại `q + 2` là byte `'\0'` (hết chuỗi, không phải con trỏ `0`)! Lần gọi `nextline()` tiếp theo thấy `s->p != 0` trỏ vào chuỗi rỗng `""`, nên sẽ trả về **1 dòng logic rỗng** (`len = 0`), rồi sau đó mới gán `s->p = 0`.
5. **Điểm hạn chế hiệu năng của `readline()` khi chạy trên file lớn là gì?**  
   Mỗi lần gọi `read(fd, &c, 1)` chỉ đọc **1 byte** đồng nghĩa với **1 lần trap syscall (`ecall` → `sys_read` → `fileread` → `readi`) cho mỗi ký tự**, rất chậm nếu file dài vài chục KB (đáng lẽ có thể dùng buffer đọc theo khối rồi tự quản lý vị trí đọc trong `struct src`). Ngoài ra so sánh từng dòng theo vị trí tuyệt đối (`lineno`) chứ không dùng LCS (Myers diff), nên chèn 1 dòng ở đầu file sẽ khiến mọi dòng sau bị báo khác nhau.

---

## Phần 4: Đối chiếu Báo cáo (`Report_1.pdf`) ↔ Code thực tế

Bảng dưới tổng hợp **những điểm lệch hoặc chi tiết ẩn** giữa `docs/Report_1.pdf` và mã nguồn thật trên nhánh `lab1` để bạn chủ động trả lời nếu giảng viên đối chiếu chéo:

| STT | Mục trong Báo cáo | Báo cáo nói gì? | Code thực tế làm gì? | Cách giải thích chuẩn khi vấn đáp |
|---|---|---|---|---|
| 1 | **Mục 3.3** (Tràn bộ đệm đường dẫn trong `tree` và `du`) | Ghi cả `tree` và `du` đều kiểm tra `strlen(path)+1+DIRSIZ+1 > sizeof(buffer)` và in cảnh báo bỏ qua. | **Chỉ `du.c` (dòng 38)** dùng mảng tĩnh `char buffer[512]` và kiểm tra `sizeof(buffer)`. **`tree.c` (dòng 43)** dùng `malloc(strlen(path) + DIRSIZ + 2)` động trên heap, KHÔNG có buffer 512B và KHÔNG in `"path too long"`. | Thừa nhận báo cáo gộp chung ý cho gọn: `du` dùng buffer tĩnh 512B trên stack nên phải chặn trần, còn `tree` dùng `malloc` động kích thước vừa đủ `strlen(path) + DIRSIZ + 2` (vẫn chịu trần `MAXPATH = 128` ở `sys_open` của kernel). |
| 2 | **Mục 2.4** (`cp.c` buffer 512 bytes) | Ghi `buffer[512]` *"tương thích kích thước khối đĩa xv6"*. | Trong `kernel/fs.h:6`, **`BSIZE` của xv6-riscv là `1024` bytes** (512B là kích thước sector đĩa / xv6-x86 cũ, đồng thời bằng `PIPESIZE`). | Giải thích: `512` là kích thước 1 sector vật lý truyền thống (và bằng nửa block fs `1024B` của xv6-riscv), vẫn đủ an toàn trên stack mà giảm gấp 512 lần số syscall so với đọc 1 byte. |
| 3 | **Mục 2.3 & 3.1** (`primes.c` số FD mở) | Ghi mỗi mắt xích/tiến trình tại bất kỳ thời điểm nào chỉ duy trì *"tối đa 2 descriptor mở"*. | Đúng nếu tính **FD của pipe đang truyền-nhận** khi vào vòng lọc; nếu tính cả console `0, 1, 2` thì là **5 FD**, và ở khoảnh khắc vừa gọi `pipe(p_right)` trước khi `fork()` thì tạm mở **3 FD pipe** (tổng 6 FD: `0..5`). | Nói rõ con số chính xác: `0, 1, 2` giữ cho console; pipe thì mỗi tầng giữ tối đa 2 FD khi chạy (`p_left[0]` và `p_right[1]`), đỉnh điểm ngay trước `fork` là 3 FD pipe → tổng tối đa 6/16 (`NOFILE = 16`). |
| 4 | **Mục 2.5** (`tree.c` tiền tố nhánh cây) | Nêu *"in tiền tố nhánh cây chuẩn (`|--` hoặc cấu trúc phân nhánh)"*. | Code dùng các chuỗi UTF-8 box-drawing **`"├── "`**, **`"└── "`**, **`"│   "`** (giống đúng Output mẫu trong đề `CQ_Lab01.docx`). | Chỉ cần lưu ý `"│"` UTF-8 dài 3 bytes nên `newprefix` phải `malloc(strlen(prefix) + 8)` chứ không phải `+ 5`. |
| 5 | **Edge cases trong `cp.c`, `du.c`, `tree.c`** | Không nhắc tới các trường hợp biên đặc biệt. | - `cp a a` sẽ tự xóa trắng file do `O_TRUNC` chạy trước `read`.<br>- `du.c` giữ `fd` mở suốt đệ quy (tối đa ~13 tầng do `NOFILE = 16`), bỏ qua `T_DEVICE`, không in khi đầu vào là file thường không kèm `-a`.<br>- `tree.c` in tên path trước khi `open()`, `atoi("-1") == 0`. | Nắm sẵn nguyên nhân từng edge case để nếu bị giảng viên test thử hoặc hỏi *"Nếu chạy lệnh này trên code của em thì sao?"* thì trả lời đúng ngay hành vi thực tế của code! |

---

## Phần 5: Bộ Câu hỏi Vấn đáp & Bẫy thường gặp (Lab 1)

### Mức 1: Cơ bản — Flow & System Call
1. **Khi gõ `pingpong` trong shell `sh` của xv6, chuỗi các system call nào diễn ra từ lúc nhấn Enter tới khi dấu nhắc `$ ` hiện lại?**  
   *Trả lời:* `sh` đọc lệnh từ console (`read`) → `fork()` tạo con → con gọi `exec("pingpong", ...)` → trong `pingpong`: `pipe` (×2), `fork`, `close`, `write`/`read`, `getpid`, `wait(0)`, `exit(0)` → khi `pingpong` cha `exit(0)`, `wait(0)` trong `sh` đánh thức và `sh` gọi `write(2, "$ ", 2)` cho lệnh kế tiếp.
2. **Làm sao `fork()` phân biệt được tiến trình cha và tiến trình con?**  
   *Trả lời:* Kernel sao chép toàn bộ `trapframe` từ cha sang con nhưng sửa riêng thanh ghi `np->trapframe->a0 = 0` (`kernel/proc.c:303`), còn cha vẫn nhận `np->pid` (> 0). Nhờ vậy cùng một giá trị trả về của `fork()` mà hai nhánh rẽ khác nhau.
3. **Trong `cp.c`, bộ ba cờ `O_WRONLY | O_CREATE | O_TRUNC` làm gì khi ghép lại?**  
   *Trả lời:* Chỉ mở ghi, tạo mới nếu chưa có, và cắt rỗng về 0 byte (`itrunc(ip)`) nếu đã tồn tại để tránh dữ liệu cũ dư thừa ở cuối file.
4. **Hàm `stat()` trong `user/ulib.c` và `fstat()` khác nhau thế nào?**  
   *Trả lời:* `fstat()` là system call nhận vào `fd` đang mở; còn `stat(path, &st)` là hàm thư viện user (`user/ulib.c:85-96`) bọc 3 bước `open(path, O_RDONLY)` → `fstat(fd, st)` → `close(fd)`.
5. **Tại sao `diff` phải dùng thêm biến `got` trong `readline()`?**  
   *Trả lời:* Để phân biệt dòng trống `"\n"` (`len = 0, got = 1`, hàm trả `0`) với trạng thái hết file EOF (`got = 0`, hàm trả `-1`).

### Mức 2: Trung bình — Chi tiết Code & Biến
6. **Trong `primes.c`, giải thích tác dụng của từng lệnh `close()` ở dòng 7 (`p_left[1]`), dòng 30 (`p_left[0]`), dòng 33 (`p_right[0]`), và dòng 41-42 (`p_left[0]`, `p_right[1]`). Bỏ từng cái một thì chuyện gì xảy ra?**  
   *Trả lời:*
   - Bỏ dòng 7 (`close(p_left[1])` ở đầu `primes`): **Deadlock/treo vô hạn** — con vẫn giữ tham chiếu đầu ghi của pipe trái nên `read(p_left[0])` không bao giờ nhận được EOF khi cha đóng `p_right[1]`.
   - Bỏ dòng 30 (`close(p_left[0])` ở con mới): Rò rỉ 1 FD qua mỗi tầng đệ quy → cạn `NOFILE = 16` ở khoảng tầng ~11-13.
   - Bỏ dòng 33 (`close(p_right[0])` ở cha): Rò rỉ 1 FD của cha tại tầng đó (và nếu lỗi gì thì thừa đầu đọc).
   - Bỏ hoặc đẩy `close(p_right[1])` xuống sau `wait(0)` (dòng 42-43): **Deadlock** — cha chờ con kết thúc, con chờ cha đóng đầu ghi để thoát vòng `read`.
7. **Tại sao `primes.c` cần `__attribute__((noreturn))`?**  
   *Trả lời:* Vì `primes` gọi đệ quy vô điều kiện nhánh tiến trình con và kết thúc bằng `exit(0)` chứ không có câu lệnh `return`. Nếu không khai báo `noreturn`, GCC với `-Werror` báo lỗi `infinite-recursion`.
8. **Giải thích cách `tree.c` xác định ký tự `"├── "` hay `"└── "` khi có cờ `-d`. Tại sao không lọc ngay lúc in?**  
   *Trả lời:* Để vẽ đúng `"└── "` cho thư mục cuối cùng được hiển thị, phải biết trước tổng số phần tử hợp lệ `n` sau khi loại `inum == 0`, `"."`, `".."`, và file thường (khi `-d`). Lọc vào đoạn `ents[0..n-1]` trước giúp vòng in kiểm tra đơn giản `last = (i == n - 1)`.
9. **Trong `tree.c`, tại sao cần viết `getname()` copy `DIRSIZ` bytes rồi đặt `dst[DIRSIZ] = 0`?**  
   *Trả lời:* Vì trong `struct dirent` (`kernel/fs.h:56-59`), mảng `name[DIRSIZ]` cố định 14 bytes không bắt buộc chứa `'\0'` nếu tên file dài đủ 14 ký tự; nếu không đặt `'\0'` thì `strcmp`/`printf("%s")` sẽ đọc lố sang vùng nhớ bên cạnh.
10. **Trong `diff.c`, tại sao lại có `struct src` với con trỏ `p` và biến `esc`?**  
    *Trả lời:* `echo` và `sh` của xv6 không xử lý `-e`, dấu `"` và `\n` (chúng ghi thẳng chuỗi thô 1 dòng vào file). `struct src` lưu lại phần còn lại của dòng vật lý qua con trỏ `p` để mỗi lần gọi `nextline()` tách ra 1 dòng logic tại `\n` mà không mất trạng thái giữa 2 file `sa` và `sb`.

### Mức 3: Nâng cao — Kernel Internals & Giới hạn Tài nguyên
11. **Nếu máy chạy cùng lúc nhiều tiến trình `primes` đến 280, giới hạn nào trong `kernel/param.h` bị đe dọa trước tiên: `NOFILE`, `NFILE`, hay `NPROC`?**  
    *Trả lời:* **`NPROC = 64`** là sát ngưỡng nhất! Vì mọi tiến trình trong chuỗi đều chờ `wait(0)` đến khi tiến trình cuối cùng thoát, nên cả 59 tiến trình ứng với 59 số nguyên tố $\le 280$, cộng 1 tiến trình rỗng cuối, `main`, `init`, `sh` = **63 tiến trình tồn tại đồng thời** (chỉ cách trần 64 đúng 1 slot). Trong khi đó mỗi tiến trình chỉ dùng tối đa 6/16 FD (`NOFILE`), và các pipe trước lần lượt đóng FD trước `wait(0)` nên không vượt `NFILE = 100`.
12. **So sánh kiến trúc duyệt cây thư mục giữa `tree.c` và `du.c`: ưu/nhược điểm từng cách?**  
    *Trả lời:*
    - `tree.c` đọc toàn bộ `st.size` byte vào heap (`malloc`) rồi **`close(fd)` ngay trước khi đệ quy** → không bao giờ cạn `NOFILE = 16`, không tốn 512B stack mỗi tầng, nhưng tốn heap bằng tổng kích thước các thư mục dọc đường đi và yêu cầu thư mục đọc được trong 1 lần.
    - `du.c` đọc streaming từng `dirent` 16B vào `char buffer[512]` trên stack và **giữ `f` mở qua các tầng đệ quy** → hầu như không dùng heap, nhưng bị giới hạn độ sâu tối đa ~13 tầng bởi cả `NOFILE = 16` lẫn `USERSTACK = 8192` bytes.
13. **Trong `pingpong.c`, hai tiến trình cùng mở một pipe nghĩa là có hai `struct pipe` hay một `struct file`?**  
    *Trả lời:* Chỉ có **1 `struct pipe`** trong kernel cho mỗi cặp `pipe()`. Sau `fork()`, cha và con còn trỏ vào **cùng 2 `struct file`** (`rf` cho đầu đọc, `wf` cho đầu ghi) thông qua `filedup()` làm tăng `f->ref` từ 1 lên 2.
14. **Ở `diff.c`, nếu một dòng trong file dài 1000 bytes (chưa xuống dòng), điều gì xảy ra với dòng đó và dòng kế tiếp?**  
    *Trả lời:* `readline()` lưu 511 bytes đầu vào `buf`, đặt `buf[511] = 0`, và tiếp tục vòng `while(read(fd, &c, 1) == 1)` đọc bỏ các byte thứ 512..1000 cho đến khi gặp `'\n'`. Nhờ vậy dòng hiện tại bị cắt cụt ở 511 bytes nhưng dòng thứ 2 không bị lệch vị trí.
15. **Trong `sys_sleep()` (`kernel/sysproc.c:60-69`), tiến trình gọi `sleep(&ticks, &tickslock)` — tại sao `sleep()` lại bắt truyền theo con trỏ `&tickslock`?**  
    *Trả lời:* Để giải quyết bài toán *lost wakeup* kinh điển của HĐH! Nếu tiến trình nhả `tickslock` trước khi vào hàm `sleep()`, ngắt timer (`clockintr`) có thể xảy ra ở giữa khe hở đó, gọi `wakeup(&ticks)` hụt trước khi tiến trình kịp đổi trạng thái sang `SLEEPING`, làm tiến trình ngủ vĩnh viễn. Truyền khóa vào để kernel giữ `tickslock` cho đến khi lấy được `p->lock` và chuyển `p->state = SLEEPING` rồi mới nhả `tickslock`.
