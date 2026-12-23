# Môi trường và lệnh câu hỏi

## Từ `ex_test.sty`

| Lệnh / môi trường | Dùng để | In ra |
|---|---|---|
| `bt` | Bài tập tự luận (dùng chính trong PBT) | "Bài n." tự đánh số |
| `ex` | Câu trắc nghiệm | "Câu n." |
| `vdex` | Ví dụ đánh số | "Ví dụ n." |
| `\choice{}{}{}{}` | 4 phương án, `\True` đánh dấu đáp án đúng | tự chia 1, 2 hoặc 4 cột |
| `\loigiai{...}` | Lời giải, ẩn ở chế độ `dethi` | |
| `\dapso{...}` | "ĐS: ..." căn phải; **luôn hiện, kể cả bản học sinh** | |
| `listEX` | Danh sách ý a), b), c); `[2]` là 2 cột | |
| `enumEX` | Như trên, chọn kiểu nhãn: `\begin{enumEX}[a.]{2}` | |
| `\immini{chữ}{hình}` | Đề bên trái, hình bên phải | |
| `\choiceTF`, `\shortans` | Đúng/sai, trả lời ngắn | ít dùng ở tiểu học |

Lưu ý về `\dapso`: trong PBT cho học sinh chỉ viết `\dapso{}` (để trống chỗ điền). Đáp án thật đặt trong `\loigiai`.

```latex
\begin{bt}
    Số đã cho có thể là:
    \choice
    {$82$}
    {$62$}
    {\True $93$}
    {$13$}
    \loigiai{Hàng đơn vị là $3$, hàng chục là $9$, số là $93$.}
\end{bt}

\begin{bt}
    Viết \textit{sáng} hoặc \textit{tối} vào chỗ chấm.
    \begin{listEX}[2]
        \item An thức dậy lúc 6 giờ \dotfill
        \item An đi ngủ lúc 9 giờ \dotfill
    \end{listEX}
\end{bt}
```

`\choice` chỉ có đúng 4 phương án. Cần 3 hoặc 5 phương án (hoặc phương án là hình) thì xếp bằng `\makebox` hoặc `tabular`.

## Từ file phụ trợ của người dùng (dùng cho giáo án)

Các lệnh này không nằm trong `ex_test.sty` hay `Template.tex`. Cách dùng dưới đây lấy từ giáo án đã soạn:

| Lệnh / môi trường | Dùng để |
|---|---|
| `\hktuan{học kì}{tuần}` | Khung HK - Tuần ở đầu bài |
| `hd` | Khung đầu mỗi hoạt động: thời gian + mục tiêu |
| `vd` | Ví dụ, câu hỏi mẫu cho GV |
| `luuy` | Lưu ý, lỗi hay gặp, phân hóa, mẹo nhớ |
