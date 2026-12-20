# Bé Học Tiếng Anh — Sách Tương Tác

App tương tác từ vựng tiếng Anh cho bé: nhân vật tranh 2D làm đúng hành động của từng từ, chạm là nghe phát âm kèm nghĩa tiếng Việt, lật trang như sách thật và chơi trò ôn tập có giọng hướng dẫn.

## Nội dung

- Gói nội dung hiện tại: **Từ vựng hành động** — 8 nhóm, 72 từ:
  - Hand Actions (Đôi tay, 16 từ), Ways to Drink (Uống nước), Ways to Eat (Ăn ngon), Smiles & Laughter (Cười), Walk & Run (Đi/Chạy), Feelings (Cảm xúc), Prepositions in Motion (Giới từ), Bring or Take? (Mang đến hay mang đi?).
- Mỗi nhóm chia trang 4 thẻ to, lật trang bằng mũi tên/vuốt, mục lục từ bấm nhảy tới từ; nút "Nghe cả nhóm" đọc lần lượt từng từ và tự lật trang.
- 2 trò chơi ôn tập ở mọi nhóm: Nghe và chạm đúng hình; Nối cặp thẻ ngửa (chạm hình nghe từ rồi chạm chữ đúng). Giọng Bảo Ngọc đọc cách chơi, khen, nhắc thử lại và khen kết thúc.
- Bố cục dọc làm chính, xoay ngang vẫn xem được. Chạy offline 100%, không quảng cáo, không đăng nhập, không thu thập dữ liệu.

## Bán hàng

- Freemium: miễn phí 2 nhóm Hand Actions (Đôi tay) và Ways to Drink (Uống nước), gồm cả 2 trò chơi của hai nhóm này.
- Mở khóa toàn bộ: **39.000đ mua một lần, dùng trọn đời**, mã sản phẩm Google Play `be_hoc_tieng_anh_full_39k`.
- Bản trong repo là bản bán đã khóa (`TEST_UNLOCK=false` trong `index.html`): nhóm khóa bấm vào hiện màn hình mở khóa 39.000đ; link sâu `?g=<mã nhóm>` vào nhóm khóa cũng bị chặn. Mua thành công qua cầu nối `AndroidBilling` → trang gọi `window.onPurchaseSuccess()` để mở khóa; cài lại app vẫn mở khóa nhờ kiểm tra giao dịch khi khởi động. Không có mở khóa giả khi chưa có giao dịch thật.
- Sau này bán thêm gói nội dung (cụm từ cơ bản, động từ bất quy tắc): thêm gói vào cấu trúc `PACKS` trong `index.html`, giao diện và trò chơi dùng chung.

## Cấu trúc repo

- `index.html` — toàn bộ app trong một file (ảnh, giọng đọc và giọng hướng dẫn đã nhúng sẵn; WebView load từ assets, offline).
- `app-icon-512.png` — icon 512×512 (bản tạm cắt từ logo hiện tại; chủ app sẽ thay logo mới sau).
- `prompt-aistudio.txt` — prompt đóng gói Android bằng Aistudio (bọc WebView dọc + Play Billing).

## Đóng gói

Gửi repo này cho Aistudio kèm nội dung trong `prompt-aistudio.txt`. Aistudio bọc WebView, gắn Play Billing cho sản phẩm `be_hoc_tieng_anh_full_39k` và trả file AAB ký release; chủ app tự tạo sản phẩm, khai báo trẻ em và test mua trên Play Console theo phần hướng dẫn ở cuối file prompt.
