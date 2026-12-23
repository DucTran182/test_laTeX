# Giáo án

## Cấu trúc

- Một tuần thường gồm **2 buổi**, mỗi buổi khoảng **90 phút**, ngăn bằng `\newpage` và `\setcounter{subsection}{0}`.
- Mỗi buổi: tiêu đề giữa trang → `\subsection{MỤC TIÊU CẦN ĐẠT}` → `\subsection{TIẾN TRÌNH DẠY HỌC}` → dòng đồ dùng → các `\subsubsection` hoạt động.
- Trình tự hoạt động:
  1. Khởi động, sửa BTVN (10–15 phút)
  2. Khám phá kiến thức mới qua trò chơi (15–30 phút mỗi phần)
  3. Luyện tập trong PBT
  4. Củng cố, giao BTVN (5–10 phút)
- Kết thúc file: `Hết`.

## Phong cách

- Mục tiêu viết theo "HS + làm được gì", đo được. Có thể chia Kiến thức / Năng lực / Phẩm chất.
- Đồ dùng ghi cụ thể: "giáo án, PBT, bút, khăn ẩm, laptop/TV, con dấu, sticker, ...".
- Mỗi hoạt động mở bằng khung `hd` (thời gian, mục tiêu).
- Viết **việc GV làm và HS làm**, không viết lý thuyết chung chung.
- Kiến thức mới đi qua trò chơi có tên và câu chuyện dẫn dắt; có luật chơi, cách tính sao/điểm.
- Lời GV nói với HS để trong `\GAloi{...}`; dùng câu hỏi gợi mở, ghi đáp án mong đợi trong ngoặc.
- Phân hóa: nêu rõ hỗ trợ gì cho HS chậm, thử thách gì cho HS nhanh.
- `luuy` cho lỗi HS hay mắc kèm cách sửa.
- Câu kiến thức cần chốt để `\textbf{}`.
- Không chê hay loại HS làm sai; phạt vui nhẹ nhàng, vẫn được chơi tiếp.
- Nhắc bài trong phiếu: `\textbf{Bài tập áp dụng:} Bài 1, 2 Phiếu bài tập.`
- Xưng hô: "GV", "HS"; với trẻ gọi "con", "các bạn".

## Khung mẫu

```latex
\documentclass[../main.tex]{subfiles}
\begin{document}
%=========================================================
% TĐ_GiaoAn_IQA_HK1_TuanXX_ChuDe
\graphicspath{{Hinh_GiaoAn_TuanXX/}{Data_GiaoAn_HK0/Hinh_GiaoAn_TuanXX/}}
%=========================================================

%---------- Lệnh dùng riêng cho giáo án ----------
% Mục nhỏ trong một hoạt động
\providecommand{\GAmucnho}{}\renewcommand{\GAmucnho}[1]{\par\addvspace{4pt}\noindent{\color{mauchinh}\bfseries #1}\par\nopagebreak\addvspace{2pt}}
% Lời GV nói với HS
\providecommand{\GAloi}{}\renewcommand{\GAloi}[1]{\textit{“#1”}}

\hktuan{1}{XX}
\par\medskip
\begin{center}
    {\color{mauchinh!120}\bfseries\Large TÊN CHỦ ĐỀ (BUỔI 1)}
\end{center}

\subsection{MỤC TIÊU CẦN ĐẠT}
\begin{itemize}
    \item \textbf{Kiến thức:} HS ...
    \item \textbf{Năng lực:} HS ...
    \item \textbf{Phẩm chất:} HS ...
\end{itemize}

\subsection{TIẾN TRÌNH DẠY HỌC}
\textbf{Đồ dùng dạy học:} giáo án, PBT, bút, khăn ẩm, laptop/TV, con dấu, sticker.

%---------------------------------------------------------
\subsubsection{KHỞI ĐỘNG -- SỬA BÀI TẬP VỀ NHÀ}
\begin{hd}
    \begin{itemize}
        \item Thời gian: 15 phút
        \item Ổn định lớp, ôn kiến thức cũ.
    \end{itemize}
\end{hd}
\GAmucnho{Trò chơi “...” (5 phút)}
\begin{itemize}
    \item GV hỏi: \GAloi{...?} (đáp án mong đợi)
\end{itemize}

%---------------------------------------------------------
\subsubsection{TÊN KIẾN THỨC -- “TÊN TRÒ CHƠI”}
\begin{hd}
    \begin{itemize}
        \item Thời gian: 20 phút
        \item HS ...
    \end{itemize}
\end{hd}
\begin{itemize}
    \item \textbf{Câu chuyện dẫn dắt:} \GAloi{...}
    \item \textbf{Cách chơi:} ...
\end{itemize}
\begin{vd}
    ...
\end{vd}
\begin{luuy}
    Lỗi HS hay gặp: ... Phân hóa: HS chậm ..., HS nhanh ...
\end{luuy}
\textbf{Bài tập áp dụng:} Bài 1, 2 Phiếu bài tập.

%---------------------------------------------------------
\subsubsection{CỦNG CỐ -- GIAO BÀI TẬP VỀ NHÀ}
\begin{hd}
    \begin{itemize}
        \item Thời gian: 10 phút
        \item HS tự tổng kết bài học.
    \end{itemize}
\end{hd}
\begin{itemize}
    \item GV giao BTVN phù hợp với HS lớp mình.
\end{itemize}

% Buổi 2
\newpage
\setcounter{subsection}{0}
\begin{center}
    {\color{mauchinh!120}\bfseries\Large TÊN CHỦ ĐỀ (BUỔI 2)}
\end{center}
% ... cùng cấu trúc ...

\begin{center}
    \faGg\faGg\quad Hết \quad\faGg\faGg
\end{center}
\end{document}
```
