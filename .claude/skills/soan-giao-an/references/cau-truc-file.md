# Cấu trúc file

## Dự án

```
main.tex                      % mẫu trình bày cố định, chọn bài cần in
Template.tex                  % macro vẽ hình
KhoiTieuHoc.tex, MauKT.tex    % mẫu khối tiêu đề, khung giáo án
ex_test.sty                   % môi trường câu hỏi
Data_GiaoAn_HK0/
    GiaoAn_Tuan_XX_ChuDe.tex
    Hinh_GiaoAn_TuanXX/
Data_PhieuBaiTap_HK0/
    Tuan_XX_ChuDe.tex
    Hinh_TuanXX_PBT/
```

## main.tex (người dùng giữ, chỉ sửa 2 chỗ khi được yêu cầu)

```latex
\renewcommand{\lop}{B}        % cấp độ, phải khớp với bài đang in
\begin{document}
\subfile{Data_GiaoAn_HK0/HK0_Tuan05_SovaChuSo}
\end{document}
```

Chế độ đáp án nằm ở dòng nạp `ex_test`:

| Dòng trong main | Kết quả |
|---|---|
| `\usepackage[dethi]{ex_test}` | Bản học sinh: ẩn lời giải và đáp án |
| `\usepackage[loigiai]{ex_test}` | Bản giáo viên: hiện lời giải |
| `\usepackage[color]{ex_test}` | Tô màu đáp án, không in lời giải |

Lệnh có sẵn từ `main.tex`: `mauchinh` (màu), `\khungotap{rộng}{cao}` (lưới ô li, đơn vị cm), `\hoac`, `\heva`.
Gói đã nạp sẵn: tikz, pgfplots, tkz-euclide, tikz-3dplot, tkz-tab, tcolorbox, fontawesome5, qrcode, longtable, array, multirow, arydshln, diagbox, float, hyperref, tikzlings, twemojis; `ex_test` nạp thêm vietnam, multicol, enumitem.

## Khung subfile

```latex
\documentclass[../main.tex]{subfiles}
\begin{document}
%=========================================================
% TĐ_<GiaoAn|PBT>_IQA_HK1_TuanXX_ChuDe
% Mô tả ngắn: cấp độ, chủ đề, số buổi
% Đường dẫn hình tính từ thư mục của main.tex
\graphicspath{{Hinh_TuanXX/}{Data_GiaoAn_HK0/Hinh_TuanXX/}}
%=========================================================

%---------- Lệnh và màu dùng riêng cho bài này ----------

\hktuan{1}{XX}   % {học kì}{tuần}
\par\medskip     % để tiêu đề không dính cùng dòng với khung HK - Tuần
% ... nội dung ...
\end{document}
```

## Lỗi biên dịch hay gặp

| Triệu chứng | Nguyên nhân | Cách tránh |
|---|---|---|
| `Undefined control sequence` với lệnh tự đặt | Định nghĩa đặt trước `\begin{document}` | Chuyển xuống sau |
| `Command \dongho already defined` | Trùng tên với `Template.tex` | Đổi tên có tiền tố |
| `Undefined color` | Dùng màu chưa khai báo | `\definecolor` trong thân file |
| Lỗi ở `\rowcolor` | Cần gói `colortbl`, phụ thuộc main | Ưu tiên `\cellcolor`/`\rowcolor` chỉ khi file cũ đã dùng được |
| Hình không tìm thấy | Thiếu `\graphicspath` | Khai cả hai đường dẫn như khung trên |
