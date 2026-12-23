# Macro vẽ hình có sẵn trong `Template.tex`

Dùng macro có sẵn trước khi tự vẽ. Không định nghĩa lại các tên dưới đây.

## Gọi trực tiếp (tự tạo tikzpicture)

| Cú pháp | Vẽ |
|---|---|
| `\DatTinh[bear\|rabbit\|cat\|panda]{tiêu đề}{phép tính}{số cột}{số hàng}` | Ô đặt tính có linh vật |
| `\PhepCongDoc{a & b & c}{d & e}{f & g & h}` | Cộng dọc (các chữ số cách nhau bằng `&`) |
| `\PhepTruDoc{...}{...}{...}` | Trừ dọc |
| `\dongho{giờ}{phút}` | Đồng hồ có kim |
| `\donghotrong` | Đồng hồ trống |
| `\ThoOmTrung[tỉ lệ]{nội dung}` | Thỏ ôm quả trứng chứa số/phép tính |
| `\VongTron[tỉ lệ]{số cánh}{tâm}{ds vành trong}{ds vành ngoài}` | Vòng tròn số |
| `\BieuDoCot{giá trị lớn nhất}{nhãn/giá trị/màu/hình, ...}` | Biểu đồ cột |
| `\NhomQua{số quả}{file ảnh}{chiều cao}` | Một nhóm quả đóng khung |
| `\HaiODapAn{dòng cộng}{dòng nhân}` | Hai ô đáp án |
| `\BaiTapPhepNhan{số nhóm}{số quả}{ảnh}{đáp án cộng}{đáp án nhân}` | Trọn một câu phép nhân |

Cỡ ô `\DatTinh` đã dùng: nhân `{5}{4}`; chia số 2 chữ số `{5}{6}`; chia số 3 chữ số `{6}{7}`.

## Dùng bên trong `tikzpicture`

```latex
\begin{tikzpicture}
    \begin{scope}[shift={(0,0)}, scale=0.8] \traitao \end{scope}
    \begin{scope}[shift={(3,0)}, scale=0.8] \carot \end{scope}
\end{tikzpicture}
```

- Con vật biển: `\conca`, `\concua`, `\conrua`, `\bachtuoc`
- Thời tiết: `\ngaynang`, `\ngaygio`, `\ngaymay`, `\ngaymua`
- Rau củ quả: `\quachuoi`, `\quadudu`, `\duahau`, `\traitao`, `\cachua`, `\hanhtay`, `\suplo`, `\carot`, `\bapngo`, `\cukhoaitay`, `\bingo`
- Đồ vật, đồ chơi: `\caiao`, `\lynuoc`, `\thuyen`, `\gaubong`, `\chongchong`, `\ongGiaNoel`
- Bóng: `\quabongro`, `\quabongda`, `\quabongchuyen`, `\quabongtennis`

Dụng cụ đo (cũng đặt trong `tikzpicture`):
- `\veButChi{x}{y}{chiều dài cm}{chiều cao thân, thường 0.35}`
- `\veThuocKe{x}{y}{số cm}{tỉ lệ}`

## Khi phải tự vẽ

- Đặt lệnh sau `\begin{document}`, tên có tiền tố.
- Chữ trong hình dùng phông của bài.
- Hình dùng một lần thì vẽ trực tiếp, không cần tạo macro.
- Kiểm tra: số vật đúng đề, không đè nhau, không tràn `\linewidth`.
