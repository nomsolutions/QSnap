# QSnap

**Quick Snap Windows** – Chụp vùng màn hình vào clipboard chỉ với một phím tắt, vẽ và đánh dấu lên ảnh ngay sau khi chụp.

[![Release](https://img.shields.io/github/v/release/nomsolutions/QSnap?label=Phiên%20bản)](https://github.com/nomsolutions/QSnap/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/nomsolutions/QSnap/total?label=Lượt%20tải)](https://github.com/nomsolutions/QSnap/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)
![Free](https://img.shields.io/badge/Giá-Miễn%20phí-2ea44f)
### [⬇️ Tải QSnap.exe (bản mới nhất)](https://github.com/nomsolutions/QSnap/releases/latest/download/QSnap.exe)
<p align="center">
<img width="966" height="1008" alt="image" src="https://github.com/user-attachments/assets/e1cc03fb-6a1a-427e-80f3-7a67dfd964cb" />
</p>

## Tính năng

- **Chụp nhanh bằng phím tắt** – mặc định `Ctrl + Shift + X`, đổi được trong Cài đặt.
- **Kéo chọn vùng** trên toàn bộ màn hình, hiện kích thước vùng chọn theo pixel.
- **Ảnh vào thẳng clipboard** – chụp xong nhấn `Ctrl + V` để dán vào Zalo, Word, email, trình chỉnh ảnh…
- **Vẽ lên ảnh ngay sau khi chụp** – 5 màu, 5 cỡ nét, nét vẽ mượt, hoàn tác và làm lại; bấm *Copy ảnh* là xong.
- **Hoặc chỉ xem trước** ảnh vừa chụp trong thông báo góc màn hình (chọn trong Cài đặt).
- **Nhiều màn hình, DPI cao** – chụp đúng pixel thật trên mọi màn hình (Per-Monitor DPI).
- **Gọn nhẹ** – một tệp `.exe` duy nhất, không cần cài .NET, chạy dưới khay hệ thống.
- **Giao diện sáng/tối** tự động theo Windows.
- **Tự cập nhật** – kiểm tra phiên bản mới mỗi ngày, bấm *Cập nhật ngay* là tự tải, kiểm tra mã SHA-256 và cài.
<p align="center">
<img width="462" height="572" alt="image" src="https://github.com/user-attachments/assets/60dc6594-98b4-4cd6-be83-877137fca307" />
</p>

## Cài đặt

1. Tải **[QSnap.exe](https://github.com/nomsolutions/QSnap/releases/latest/download/QSnap.exe)** (bản mới nhất), hoặc chọn phiên bản tại trang [Releases](https://github.com/nomsolutions/QSnap/releases).
2. Chạy tệp vừa tải. QSnap tự cài cho người dùng hiện tại (không cần quyền quản trị):
   - Ứng dụng: `%LocalAppData%\Programs\NOM Solutions\QSnap`
   - Có shortcut trong **Start Menu**, mục gỡ cài đặt trong **Settings → Apps**.
   - Mặc định **khởi động cùng Windows** (tắt được trong Cài đặt).
3. Tệp vừa tải có thể xoá sau khi cài.

> **Windows cảnh báo "Windows protected your PC"?** Ứng dụng miễn phí, chưa ký số nên SmartScreen có thể cảnh báo ở lần chạy đầu. Bấm **More info → Run anyway**. Mã SHA-256 của tệp được GitHub hiển thị cạnh tệp đính kèm trong trang Releases để đối chiếu.

**Chạy không cài (portable):** `QSnap.exe --portable`, ví dụ khi chạy từ USB.

## Cách dùng

| Thao tác | Cách làm |
|---|---|
| Chụp vùng màn hình | Nhấn `Ctrl + Shift + X`, hoặc bấm biểu tượng QSnap ở khay hệ thống |
| Chọn vùng | Kéo chuột trái |
| Huỷ | `Esc` hoặc chuột phải |
| Vẽ lên ảnh | Chọn màu, cỡ nét rồi kéo chuột trái trên ảnh |
| Hoàn tác / làm lại | `Ctrl + Z` / `Ctrl + Y`, hoặc hai nút mũi tên trên thanh công cụ |
| Copy ảnh đã vẽ | Bấm **Copy ảnh**, cửa sổ chỉnh sửa tự đóng |
| Dán ảnh | `Ctrl + V` vào ứng dụng bất kỳ |
| Cài đặt, Giới thiệu | Chuột phải biểu tượng ở khay hệ thống |

> Phím tắt là phím toàn cục, áp dụng cho mọi ứng dụng. Nếu trùng với phím quen dùng (ví dụ `Ctrl + Shift + X` mở Extensions trong VS Code), hãy đổi trong **Cài đặt → Phím tắt chụp vùng màn hình**.

### Sau khi chụp

Chọn một trong hai cách hiển thị trong **Cài đặt → Chụp màn hình**:

- **Hiển thị ảnh chỉnh sửa** (mặc định): ảnh mở trong cửa sổ để vẽ, khoanh, đánh dấu.
- **Hiển thị ảnh vừa chụp trong thông báo**: chỉ xem trước ở góc màn hình.

Tắt cả hai thì QSnap chỉ báo đã sao chép ảnh. Dù chọn cách nào, ảnh gốc cũng vào clipboard ngay khi chụp, nên không cần vẽ thì dán luôn.

> Đóng cửa sổ chỉnh sửa hoặc chụp ảnh mới khi chưa bấm **Copy ảnh** thì các nét đã vẽ sẽ mất.

## Cập nhật

- Tự kiểm tra phiên bản mới mỗi ngày (tắt được trong Cài đặt), hoặc vào **Giới thiệu → Kiểm tra cập nhật**.
- Có bản mới: bấm **Cập nhật ngay**, QSnap tự tải, kiểm tra và khởi động lại bản mới. Cài đặt của bạn được giữ nguyên.

## Gỡ cài đặt

**Settings → Apps → QSnap → Uninstall.** Ứng dụng, shortcut, mục khởi động cùng Windows và cấu hình đều được xoá sạch.

## Yêu cầu

- Windows 10 hoặc Windows 11, 64-bit.
- Không cần cài .NET Runtime.

## Thông tin

- Tác giả: **NHTU** – [nhtuid@gmail.com](mailto:nhtuid@gmail.com)
- Phát triển: **Công ty TNHH NOM Solutions**
- Xây dựng bằng thư viện giao diện Nom.Win32 (.NET 10, Native AOT).

© NOM Solutions. Phần mềm miễn phí.
