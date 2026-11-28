# Hệ thống quản lý phản hồi & đánh giá chất lượng khách sạn (AI)

**Công nghệ:** Cloudflare Workers (backend) + D1/SQLite (database) + Workers AI, mô hình Llama 3.3 70B (phân tích cảm xúc, bộ phận, mức khẩn cấp, soạn thư phản hồi) + HTML/CSS/JS thuần (frontend). Không cần máy chủ riêng. Workers AI có hạn mức miễn phí 10.000 Neurons/ngày; xem [bảng giá](https://developers.cloudflare.com/workers-ai/platform/pricing/).

- `/` trang khách gửi đánh giá. `/admin` trang quản trị (dashboard, lọc, soạn phản hồi bằng AI, đổi trạng thái và xóa đánh giá đã chọn hoặc toàn bộ). Sau khi gửi, khách nhận liên kết riêng để tra cứu phản hồi tại `/lookup`; phản hồi chỉ hiển thị khi quản trị viên lưu trạng thái "Đã xử lý".
- Nếu AI lỗi hoặc hết quota miễn phí trong ngày, hệ thống tự chuyển sang bộ phân tích theo từ khóa nên vẫn hoạt động.
- Phản hồi soạn bằng AI được cá nhân hóa theo nội dung đánh giá. Nếu Workers AI không khả dụng, trang quản trị sẽ báo lỗi thay vì hiển thị mẫu câu cố định.

## Triển khai (khoảng 10 phút)
1. Cài Node.js 18+ và tạo tài khoản miễn phí tại https://dash.cloudflare.com
2. Trong thư mục dự án: `npm install` rồi `npx wrangler login`
3. Tạo database: `npx wrangler d1 create hotel-feedback`, sao chép `database_id` được in ra, dán vào `wrangler.toml`
4. Tạo bảng: `npm run db:init` (nếu đã có database từ phiên bản trước, chạy lại lệnh này để thêm bảng mã tra cứu; không xóa dữ liệu cũ)
5. Đưa web lên internet: `npm run deploy`. Bạn nhận được địa chỉ miễn phí dạng `https://hotel-feedback-ai.<tên-bạn>.workers.dev`
6. Đặt khóa quản trị: `npx wrangler secret put ADMIN_KEY` (nhập mật khẩu tùy ý, dùng để đăng nhập `/admin`)
7. Mở `/admin`, đăng nhập, bấm "Nạp dữ liệu mẫu" để xem thử.

## Chạy thử trên máy
`npm run db:local` rồi `npm run dev` (khóa quản trị thử nghiệm nằm trong `.dev.vars`: `demo123`). Workers AI chạy qua dịch vụ Cloudflare, vì vậy cần đăng nhập bằng `npx wrangler login`; nếu AI không khả dụng, hệ thống tự dùng bộ phân tích theo từ khóa.

## Tên miền riêng
- Địa chỉ `*.workers.dev` miễn phí, dùng được ngay.
- Muốn tên miền của riêng bạn: thêm domain vào Cloudflare (DNS miễn phí), rồi vào Workers > hotel-feedback-ai > Settings > Domains & Routes > Add > Custom Domain. Tên miền thường mất vài chục nghìn đồng/năm; một số dịch vụ cấp subdomain miễn phí (ví dụ is-a.dev, eu.org) nhưng cần được duyệt và cần trỏ DNS phù hợp.

## Tùy biến
- Đổi tên khách sạn: `public/index.html`. Thay logo nền trong suốt tại `public/logo.png`, ảnh nền tại `public/pic.jpg`. Đổi màu: biến CSS đầu `public/style.css`.
- Thêm bộ phận: sửa `CATS`, `KW` trong `src/index.js` và `CAT` trong `public/admin.html`.
- Đổi mô hình AI: sửa hằng `MODEL` trong `src/index.js` (xem danh sách tại developers.cloudflare.com/workers-ai/models).
