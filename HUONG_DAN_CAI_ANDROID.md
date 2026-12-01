# Đội CIO: cài thành app trên Android

Gồm 6 file: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-512-maskable.png. Phải đưa CẢ 6 file lên cùng một chỗ.

## Cách 1: GitHub Pages (miễn phí, làm bằng điện thoại)
1. Vào github.com, tạo tài khoản và đăng nhập.
2. Bấm dấu + > New repository. Đặt tên `doi-cio`, chọn Public, bấm Create repository.
3. Bấm "uploading an existing file", chọn đủ 6 file, bấm Commit changes.
4. Vào Settings > Pages. Ở Branch chọn `main` và thư mục `/ (root)`, bấm Save.
5. Chờ 1 đến 2 phút. Link sẽ là `https://TÊN-BẠN.github.io/doi-cio/`.
6. Mở link bằng Chrome trên Android. Bấm menu 3 chấm > "Cài đặt ứng dụng" (hoặc "Thêm vào màn hình chính").

Lưu ý: repository Public nghĩa là ai biết link đều mở được trang, nhưng trang KHÔNG chứa khóa API hay dữ liệu của bạn. Dữ liệu sổ giả lập nằm trong trình duyệt trên điện thoại của bạn.

## Cách 2: Netlify Drop
Vào app.netlify.com/drop, kéo cả thư mục (nén .zip) vào. Làm dễ hơn trên máy tính.

## Đóng thành file APK (không bắt buộc)
Có link công khai ở trên rồi thì dùng dịch vụ như PWABuilder (pwabuilder.com): dán link, bấm Package for Android.

## App làm gì, không làm gì
- Giả lập, ghi sổ, tính R, kiểm tra luật.
- Đọc giá Binance và OKX mỗi 15 giây khi app đang mở (công khai, chỉ đọc).
- Tự canh cắt lỗ, chốt lời, hết hạn giữ bằng nến 1 phút. Tắt app thì dừng canh; mở lại sẽ bù theo các nến đã qua (tối đa khoảng 4 ngày).
- KHÔNG đặt lệnh thật. KHÔNG nhận khóa API. Nút "Chạy thật" bị khóa tới khi đủ điều kiện ở tab Luật và bạn nhắn "lên thật" cho Claude.
- KHÔNG có nút CIO rút bài học (chỉ chạy được khi mở trong Claude).
