# Bản thiết kế: Hệ thống ôn tập & luyện vấn đáp xv6 (Lab 1, 2, 3)

## 1. Mục tiêu & Lý do
- **Mục đích:** Hiểu vững nền tảng lý thuyết môn Hệ điều hành thông qua kiến trúc thực tế của xv6, nắm chắc luồng thực thi (*flow code*) xuyên suốt từ user space xuống kernel, và giải thích được từng dòng code, từng biến trong toàn bộ bài làm của nhóm (cả phần Quang và phần Minh viết) để sẵn sàng trả lời các câu hỏi ngẫu nhiên trong buổi vấn đáp.
- **Phạm vi đầy đủ:**
  - **Lab 1 (`just-mint/Lab1_HDH-2026` — File System & User Programs):** 7 chương trình (`sleep`, `pingpong`, `primes`, `cp`, `tree`, `du`, `diff`) + `docs/CQ_Lab01.docx` + `docs/Report_1.pdf`.
  - **Lab 2 (`just-mint/Lab2_HDH` — System Calls):** 3 bài (`trace`, `sysinfo`, `ptree`/`pstree`) + `docs/Lab2_OS_System_Call.docx` + `docs/Report_2.pdf`.
  - **Lab 3 (`just-mint/Lab3_HDH` — Page Tables):** 3 bài (`ugetpid`/`USYSCALL`, `vmprint`, `pgaccess`) + `answers-pgtbl.txt` + `docs/Lab3_OS_PageTable.pdf` + `docs/Report_3.pdf`.

## 2. Goals, Non-Goals & Anti-Goals
- **Goals:**
  - Gom đủ mã nguồn 3 lab thành 3 nhánh cục bộ sạch (`lab1`, `lab2`, `lab3`) để chạy `git diff` chính xác so với commit gốc xv6 của từng lab.
  - Biên soạn 3 cuốn sổ tay giải phẫu code chuyên sâu theo mạch 3 tầng: **Lý thuyết HĐH → Cơ chế nền xv6 → Giải phẫu từng dòng diff & biến**.
  - Tổ chức luyện vấn đáp ngẫu nhiên theo từng lab và vòng tổng duyệt trộn cả 3 lab.
- **Non-Goals:**
  - Không sửa mã nguồn bài nộp và tuyệt đối không `git push` lên các repo GitHub của nhóm.
  - Không sửa `Makefile` để ép build QEMU/GDB trên Arch Linux (trừ khi phát sinh nhu cầu chạy thử một bài cụ thể sau này).
- **Anti-Goals:**
  - Viết tóm tắt chung chung kiểu báo cáo mà không đi vào từng dòng code, từng biến, kiểu dữ liệu, điều kiện biên và thứ tự câu lệnh.
  - Chỉ nói lý thuyết HĐH rời rạc mà không neo vào đúng code nền xv6.
  - Giải thích theo mẫu trên mạng mà sai lệch với đúng đoạn code nhóm đã viết trong repo.

## 3. Phương án đã chọn
- **Phương án 1:** Sổ tay giải phẫu code theo từng Lab + Luyện vấn đáp tương tác (cuốn chiếu **Lab 1 → Lab 2 → Lab 3**, sau đó Tổng duyệt chéo cả 3 lab).

## 4. Tổ chức Workspace & Git
- Giữ `origin` là `Lab3_HDH`, thêm 2 remote đọc-only: `lab1` (`Lab1_HDH-2026`) và `lab2` (`Lab2_HDH`).
- Tạo 3 nhánh cục bộ `lab1`, `lab2`, `lab3` trỏ đúng vào commit cuối cùng của từng repo.
- Thư mục `study_notes/` được loại trừ qua `.git/info/exclude` để giữ nguyên xuyên suốt khi checkout giữa `lab1`, `lab2`, `lab3` mà không làm bẩn `git status`.

## 5. Cấu trúc chuẩn 5 phần của mỗi Sổ tay (`labX-guide.md`)
1. **Bản đồ Lý thuyết HĐH ↔ Kiến trúc xv6** (kèm sơ đồ luồng thực thi).
2. **Tổng quan `git diff`** (danh sách mọi file thêm/sửa và vai trò).
3. **Giải phẫu chi tiết từng bài** (End-to-End Flow → Giải phẫu từng dòng & biến → Phân tích "What-if").
4. **Đối chiếu Báo cáo (`Report_X.pdf`) ↔ Code thực tế**.
5. **Bộ câu hỏi vấn đáp & Bẫy thường gặp**.

## 6. Nhịp độ triển khai & Luyện tập
1. **Bước 0:** Kéo 3 nhánh `lab1`, `lab2`, `lab3`, xác định commit gốc và kiểm tra `git diff --stat`.
2. **Vòng Lab 1:** Hoàn thiện `lab1-guide.md` → trao đổi & vấn đáp thử Lab 1 → ghi `oral-review-log.md`.
3. **Vòng Lab 2:** Hoàn thiện `lab2-guide.md` → trao đổi & vấn đáp thử Lab 2 → ghi `oral-review-log.md`.
4. **Vòng Lab 3:** Hoàn thiện `lab3-guide.md` → trao đổi & vấn đáp thử Lab 3 → ghi `oral-review-log.md`.
5. **Vòng Tổng duyệt:** Vấn đáp ngẫu nhiên trộn cả 3 lab + câu hỏi liên kết chéo xuyên 3 lab.

---

## Tóm tắt nhánh & baseline commit (Đã xác minh)

| Lab | Nhánh cục bộ | Remote ref | HEAD commit | Baseline xv6 gốc | Số file diff |
|---|---|---|---|---|---|
| **Lab 1** | `lab1` | `lab1/util` | `8017aae` | `79e8024` | 8 files (`+562 / -3`) |
| **Lab 2** | `lab2` | `lab2/syscall` | `15bd5f2` | `d5b09ff` | 11 files (`+279 / -1`) |
| **Lab 3** | `lab3` | `origin/pgtbl` | `1da8530` | `66e11db` | 8 files (`+131 / -4`) |
