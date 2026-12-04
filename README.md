Các bước cài đặt và chạy

1	Cài Node.js 18+ và tạo tài khoản miễn phí tại Cloudflare.

2	Cài dependencies và đăng nhập Wrangler trong thư mục dự án.	

npm install 

npx wrangler login

3	Tạo database, sao chép database_id được in ra và dán vào wrangler.toml.	

npx wrangler d1 create hotel-feedback

4	Tạo các bảng trong database.

npm run db:init

Nếu đã có database từ phiên bản trước, chạy lại lệnh này để thêm bảng mã tra cứu; không xóa dữ liệu cũ.

5	Đưa web lên internet.

npm run deploy

Địa chỉ miễn phí dạng https://hotel-feedback-ai.<tên-bạn>.workers.dev.

6	Đặt khóa quản trị để đăng nhập /admin.	

npx wrangler secret put ADMIN_KEY

Chạy thử trên máy

npm run db:local 

rồi 

npm run dev 

(khóa quản trị thử nghiệm nằm trong .dev.vars: demo123). Workers AI chạy qua dịch vụ Cloudflare, vì vậy cần đăng nhập bằng npx wrangler login.
