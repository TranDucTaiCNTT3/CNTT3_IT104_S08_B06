# Phiếu kết quả kiểm

Họ tên: Trần Đức Tài
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): 1.101.68 Chromium: 159.0.8154.113 (Official Build) (64-bit) 

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng 336 px, đệm 20 px bốn phía, viền 1 px bốn phía |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Bề rộng tăng lên 378 px (336 + 20×2 + 1×2); trang bị cuộn ngang |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên 12 px, cách mép phải 12 px |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn chạy lên bám vào góc trên bên phải của khung nhìn/trang |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Phần đầu trang dính ở mép trên (top: 0), nằm trên các thẻ, không có thẻ nào đè lên (khi tạm tắt z-index: 10 thì thẻ sản phẩm đè lên tên tiệm) |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Chữ nhãn (#ffffff trên #b42318): 6.57 : 1; chữ giá bán (#b42318 trên #ffffff): 6.57 : 1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: Quicksand; câu mô tả: Noto Sans |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở cả 390 px và 1280 px |