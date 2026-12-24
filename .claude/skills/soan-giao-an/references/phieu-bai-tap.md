# Phiếu bài tập

## Cấu trúc

1. `\hktuan{HK}{tuần}`
2. Tiêu đề 2 dòng: `PHIẾU BÀI TẬP PHÁT TRIỂN TƯ DUY CẤP ĐỘ X` / `CHỦ ĐỀ: ...`
3. Dòng Họ và Tên HS, Lớp, Ngày
4. `\subsection{PHẦN CƠ BẢN}`
5. `\subsection{PHẦN NÂNG CAO}`
6. `\subsection{TRÍCH DẪN ĐỀ THI}` (chỉ khi có đề gốc)

Phiếu cho PRE1 và cấp độ A có thể chia theo buổi thay vì theo phần: mỗi buổi có tiêu đề và dòng thông tin riêng, ngăn bằng `\newpage`, đánh lại số bài.

## Phong cách

- Mỗi bài một `bt`. Đề một đến hai câu.
- Bài tính: xếp lưới 4 cột bằng `minipage` `0.2\textwidth` cách nhau `\hfill`; mỗi hàng một mức khó, ghi chú mức khó bằng comment `%`.
- Ví dụ thang khó phép nhân: không nhớ → nhớ 1 lần → nhớ nhiều, tích thêm chữ số. Phép chia: chia hết trực tiếp → có dư ở lượt chia trung gian → có dư cuối.
- Bài giải toán có lời văn: chữ **Bài giải** giữa trang và `\khungotap{15}{5}`.
- Bài điền ngắn: `\dotfill` hoặc `\dapso{}`.
- Đổi đơn vị: `multicols` 2 cột.
- Đề thi: mở đầu bằng nguồn và năm, ví dụ `(KÄNGURU 2022)`.
- Ngắt trang chủ động bằng `\newpage` để hình không bị tách khỏi đề.
- Có `\loigiai{}` cho bài cần lời giải; `\True` cho câu trắc nghiệm.

## Khung mẫu

```latex
\documentclass[../main.tex]{subfiles}
\begin{document}
%=========================================================
% TĐ_PBT_IQA_HK1_TuanXX_ChuDe
\graphicspath{{Hinh_TuanXX_PBT/}{Data_PhieuBaiTap_HK0/Hinh_TuanXX_PBT/}}
%=========================================================

\hktuan{1}{XX}
\par\medskip
\begin{center}
    {\color{mauchinh!120}\bfseries\Large PHIẾU BÀI TẬP PHÁT TRIỂN TƯ DUY CẤP ĐỘ C}\\[2pt]
    {\color{mauchinh!120}\bfseries\large CHỦ ĐỀ: ...}
\end{center}
{\bfseries\fontfamily{qag}\selectfont Họ và Tên HS:\dotfill\ Lớp:\dotfill\ Ngày:\dotfill\par}

\subsection{PHẦN CƠ BẢN}
\begin{bt}
    Đặt tính rồi tính.
    % Hàng 1: không nhớ
    \begin{center}
        \begin{minipage}[t]{0.2\textwidth}\centering
            \DatTinh[bear]{}{12 \times 4}{5}{4}
        \end{minipage}\hfill
        \begin{minipage}[t]{0.2\textwidth}\centering
            \DatTinh[rabbit]{}{23 \times 3}{5}{4}
        \end{minipage}\hfill
        \begin{minipage}[t]{0.2\textwidth}\centering
            \DatTinh[cat]{}{42 \times 2}{5}{4}
        \end{minipage}\hfill
        \begin{minipage}[t]{0.2\textwidth}\centering
            \DatTinh[bear]{}{31 \times 3}{5}{4}
        \end{minipage}
    \end{center}
    \loigiai{$48$; \quad $69$; \quad $84$; \quad $93$.}
\end{bt}

\subsection{PHẦN NÂNG CAO}
\begin{bt}
    Một cửa hàng mở cửa từ 11 giờ sáng đến 9 giờ 30 phút tối. Hỏi mỗi ngày cửa hàng mở cửa bao lâu?
    \begin{center}
        \textbf{Bài giải}\\
        \khungotap{15}{5}
    \end{center}
    \loigiai{9 giờ 30 phút tối là 21 giờ 30 phút. Cửa hàng mở cửa $10$ giờ $30$ phút.}
\end{bt}

\begin{center}
    \faGg\faGg\quad Hết \quad\faGg\faGg
\end{center}
\end{document}
```

## Trang tập viết trên ô ly

Không tự vẽ lại chữ. Chép `references/tap-viet.tex` thành `TapViet.tex` cạnh file phiếu, nạp bằng `\input{\subfix{TapViet.tex}}` sau `\begin{document}`, rồi gọi:

- `\PKbaiviet{a}`: một bài trọn trang, đề "Viết chữ a."
- `\PKbaiviet[1,...,10]{a}`: cả 10 dòng có chữ chấm.

Có sẵn: chữ thường a–z, ă â đ ê ô ơ ư, số 0–9. Chưa có dấu thanh và chữ hoa.

Chữ viết của học sinh phải theo mẫu chữ của Bộ GD&ĐT, **cỡ nhỡ**: a cao 2 ly; b h k l 5 ly; g y 2 trên 3 dưới; d đ 4 ly; p q 2 trên 2 dưới; t 3 ly; r s nhỉnh hơn 2 ly; chữ số 4 ly. Thư viện lấy nét từ phông Playwrite Việt Nam (OFL). Không dùng `frcursive` hay phông chữ viết nước ngoài.
