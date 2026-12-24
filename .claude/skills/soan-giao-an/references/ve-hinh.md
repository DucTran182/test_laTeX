# Chuẩn vẽ hình TikZ (đọc trước khi vẽ bất kì hình nào)

Mục tiêu: vẽ đẹp ngay lần đầu, cô không phải nhắc lại.

## Quy trình

1. Tìm trong `thu-vien-hinh.tex` trước. Có macro thì dùng lại, không vẽ mới.
2. Chưa có thì vẽ theo chuẩn dưới đây, rồi **thêm macro vào thư viện**.
3. Biên dịch, **phóng to từng hình** (ít nhất 200 dpi) và tự chấm theo bảng kiểm. Chưa đạt thì sửa trước khi gửi.

## Chuẩn cho mọi hình

- Khối màu chuyển sắc (`top color`/`bottom color` hoặc `shade`), viền cùng tông đậm hơn, nét 0,8pt, bo tròn.
- Có vệt sáng (`\PKsang`) và bóng đổ mềm (`\PKbong`) cho đồ ăn, hoa quả.
- Mặt đáng yêu dùng `\PKmat` (mắt to có đốm sáng, má hồng). Không đặt mặt lên nền quá tối.
- Mỗi bài tính hoặc nối đặt trong thẻ bo góc, nền màu nhạt, mỗi hàng một màu; ô trả lời màu trắng.
- Chữ số đậm, cùng cỡ; hình chỉ lớn hơn chữ thân bài vừa đủ, không phóng to cho đầy trang.
- Chữ trong hình bài Tiếng Việt dùng cùng phông in (`qag`) giữa các bài.
- Không vẽ vật bằng vài hình elip rời rạc: phải nhận ra ngay là vật gì (vẽ một đường viền liền cho thân).
- Con vật, người phức tạp: dùng `twemojis`, không tự vẽ sơ sài.

## Chuẩn riêng

- **Bàn tay đếm số:** dùng `\PKtay{k}`. Các ngón phải tách nhau, đếm được ngay; ngón gập và ngón cái nhìn khác ngón giơ.
- **Ô ly tập viết:** dùng `\PKtapviet`, nét chữ và chấm tô theo mẫu (`\PKchuL`, `\PKmoL`...). Chữ chưa có trong thư viện thì dò nét từ ảnh trong PDF mẫu (`pdfimages`, lấy đường đồng mức), không vẽ tay.
- Trong phiếu PRE1, cô viết "chữ L, B" để chỉ chữ **l, b thường** như mẫu. "Có chấm sẵn" là mọi dòng đều có chữ chấm để đồ; không tự vẽ chữ hoa khi chưa có mẫu.
- **Dòng kẻ điền đáp án trong thẻ/ô:** không dùng `\makebox{\hrulefill}` độ dài cố định; vẽ bằng `\draw` từ sau phép tính tới một hoành độ nằm trong khung, để đổi phông vẫn không lệch.
- **Mê cung:** sinh bằng mã (cây khung) để chắc chắn có đường đi.

## Bảng kiểm trước khi gửi

- [ ] Nhận ra đúng vật khi nhìn ở cỡ in thật.
- [ ] Số lượng vật, số ngón tay khớp phép tính; kết quả nằm trong phạm vi của bài.
- [ ] Không chi tiết nào bị đè, lem, cụt; không lỗi biên dịch (`grep '^!'` trong log trả về rỗng).
- [ ] Các hình trong cùng bài đồng nhất kích thước, nét, màu viền.

## Trình bày file phiếu

- **Mặc định một file `.tex` duy nhất** (chỉ tách file hình khi cô yêu cầu).
- Sau `\begin{document}`: phần A là định nghĩa (màu gom một chỗ, lệnh chia mục theo môn và bài, dữ liệu nét chữ để cuối); phần B là đề bài, mỗi bài có dòng `%---------- MÔN - Bài n ----------`.
- Toán và Tiếng Việt dùng chung một lệnh tiêu đề.
- Nối các đoạn thẳng hàng, rút gọn đường viền dò, bỏ lệnh và màu không dùng.
