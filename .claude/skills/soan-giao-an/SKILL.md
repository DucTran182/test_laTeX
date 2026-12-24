---
name: soan-giao-an
description: Soạn giáo án và phiếu bài tập (PBT) Toán tư duy, tiền tiểu học bằng LaTeX theo mẫu TITAN (main.tex + subfiles, Template.tex, ex_test.sty). Dùng khi người dùng nhắc tới giáo án, phiếu bài tập, PBT, BTVN, tuần học, buổi học, cấp độ A/B/C, PRE1, hoặc gửi file .tex, ảnh, đề cương để chuyển sang đúng mẫu.
---

# Soạn giáo án và phiếu bài tập LaTeX

## 1. Bối cảnh

- Người dùng là giáo viên, soạn bài cho học sinh tiền tiểu học và tiểu học.
- Tài liệu viết bằng LaTeX, theo mô hình: một `main.tex` giữ mẫu trình bày cố định, mỗi bài là một **subfile** chỉ chứa nội dung.
- Môi trường câu hỏi lấy từ `ex_test.sty`; macro vẽ hình lấy từ `Template.tex`.
- Trao đổi với người dùng và viết nội dung bằng tiếng Việt.

## 2. Đầu ra

**Mặc định chỉ xuất file subfile `.tex` hoàn chỉnh.** Không viết lại `main.tex`, `Template.tex`, `ex_test.sty` trừ khi được yêu cầu.

| Người dùng cần | Đọc | Tên file | Thư mục |
|---|---|---|---|
| Giáo án (cho giáo viên) | `references/giao-an.md` | `GiaoAn_Tuan_XX_ChuDe.tex` | `Data_GiaoAn_HK0/` |
| Phiếu bài tập (cho học sinh) | `references/phieu-bai-tap.md` | `Tuan_XX_ChuDe.tex` (PRE1: `PRE1_Tuan_XX_ChuDe.tex`) | `Data_PhieuBaiTap_HK0/` |

Nếu người dùng đã có cách đặt tên hoặc thư mục khác trong dự án thì theo dự án.

Luôn đọc thêm:
- `references/cau-truc-file.md`: khung file, cách ghép với `main.tex`, lỗi biên dịch hay gặp.
- `references/moi-truong.md`: `bt`, `choice`, `loigiai`, `listEX`...
- `references/macro-hinh.md`: chỉ cần khi bài có hình vẽ.
- `references/ve-hinh.md`: **bắt buộc** khi bài có hình vẽ (chuẩn thẩm mỹ của cô).
- `references/thu-vien-hinh.tex`: hình TikZ đã vẽ sẵn, dùng lại trước khi vẽ mới.

## 3. Quy trình

1. **Xác định 5 thông tin:** loại tài liệu, học kì, tuần, cấp độ (PRE1/A/B/C), chủ đề. Cái nào suy được từ file gửi kèm thì tự suy. Chỉ hỏi khi thiếu chủ đề hoặc cấp độ; các thông tin còn lại tự chọn và ghi rõ đã chọn gì.
2. **Đọc hết tài liệu gửi kèm** (đề cương, ảnh, file cũ). Giữ đúng nội dung gốc; thấy đề hoặc đáp án sai thì báo, không tự sửa âm thầm.
3. **Soạn** theo khung mẫu tương ứng.
4. **Giải lại từng bài** một cách độc lập, rồi mới ghi `\loigiai`. Kiểm tra hình vẽ khớp với lời đề (số lượng vật, số liệu trên cân, đồng hồ, lịch).
5. **Biên dịch thử** nếu môi trường có LaTeX và có đủ file phụ trợ; không có thì nói rõ là chưa biên dịch.
6. **Báo lại ngắn gọn:** file đã tạo, hình nào cần người dùng chèn, chỗ nào còn nghi ngờ.

## 4. Quy tắc bắt buộc

1. Dòng đầu file: `\documentclass[../main.tex]{subfiles}`.
2. **Mọi định nghĩa (màu, lệnh, tikzset) đặt SAU `\begin{document}`.** Phần giữa `\documentclass` và `\begin{document}` của subfile bị bỏ qua khi biên dịch từ `main.tex`.
3. Không `\usepackage`, không đổi lề, phông, cỡ chữ toàn cục trong subfile.
4. Không `\newcommand` trùng tên macro có sẵn (`\dongho`, `\duahau`, `\carot`, `\DatTinh`...). Xem danh sách trong `references/macro-hinh.md`.
5. Lệnh riêng của bài dùng mẫu `\providecommand{\X}{}\renewcommand{\X}[n]{...}` và đặt tiền tố (`TT`, `GA`, `PK`).
6. Không dùng màu hoặc lệnh chưa được khai báo. `titanorange`, `\hktuan`, `hd`, `vd`, `luuy` đến từ file phụ trợ của người dùng (`KhoiTieuHoc.tex`, `MauKT.tex`): dùng đúng cách đã ghi, **không tự định nghĩa lại**.
7. Không bịa đề thi. Chỉ ghi nhãn `(VTMO 2015)`, `(KÄNGURU 2022)`... khi người dùng cung cấp đề gốc; bài tự soạn thì không gắn nhãn.
8. Không bịa tên file ảnh. Ưu tiên vẽ bằng TikZ; nếu buộc phải dùng ảnh chưa có, ghi rõ tên file cần chèn.

## 5. Phong cách chung

- Câu lệnh đề ngắn, từ ngữ đời thường, đúng lứa tuổi: "Đặt tính rồi tính.", "Điền số thích hợp vào chỗ trống."
- Bài đi từ dễ đến khó, mỗi hàng hoặc mỗi nhóm tăng một bậc khó.
- Hình minh họa nhiều, gần gũi (con vật, hoa quả, đồ vật), chữ trong hình cùng phông với bài.
- **Phông và cỡ chữ theo `main.tex`** (mẫu: phiếu HK1 Tuần 14): chữ thường 12pt, không đổi `\familydefault`, không đặt `\large` cho cả phiếu; chỉ dòng "Họ và tên" dùng `qag`.
- **Hình và số vừa phải:** số trong hình chỉ nhỉnh hơn chữ đề bài một chút; không phóng to hình để lấp đầy trang, còn trống thì để trống hoặc cho bài sau dồn lên.
- Đề bài và hình của nó nằm cùng một trang; hình không tràn lề, không đè chữ.
- Chừa đủ chỗ cho học sinh viết.

## 6. Kiểm tra trước khi giao

- [ ] Đúng loại file, đúng tên, đúng thư mục.
- [ ] Không có định nghĩa nào trước `\begin{document}`; có `\end{document}`.
- [ ] Mọi môi trường và ngoặc đóng đủ.
- [ ] Đã tự giải lại từng bài; đáp án và hình khớp đề.
- [ ] Đổi đơn vị, phép tính, ngày tháng đã tính lại.
- [ ] Giáo án: tổng thời gian mỗi buổi khoảng 90 phút; bài PBT được nhắc trong giáo án khớp số bài của phiếu.
- [ ] Đã nói rõ phần nào chưa kiểm tra được.
