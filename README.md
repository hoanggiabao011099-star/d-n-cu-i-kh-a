# Airbnb Clone - Dự án cuối khóa CyberSoft

Nguồn tham chiếu: https://github.com/kimchinam09/DuAnCuoiKhoa
Bản sao đã chỉnh cấu hình GitHub Pages cho repository d-n-cu-i-kh-a. Giữ nguyên lịch sử và ghi nguồn.

## Chạy local

Cài Node.js 24 LTS. Tạo .env.local từ .env.example; dùng thông tin API và token được CyberSoft cấp đúng phạm vi học tập. Không commit file có token.

Chạy lần lượt npm ci và npm run dev.

## Deploy GitHub Pages

Vào Settings → Pages → Source: GitHub Actions. Trong Settings → Secrets and variables → Actions → Variables:
- VITE_API_URL: mặc định https://airbnbnew.cybersoft.edu.vn/api.
- VITE_TOKEN_CYBERSOFT: chỉ dùng token học tập mà đơn vị cấp cho phép đưa vào frontend công khai. Vite nhúng biến VITE_ vào JavaScript mà mọi khách truy cập đều có thể đọc. Không dùng mật khẩu, token bí mật hoặc token đặc quyền.

Sau khi push nhánh main, workflow tự build và deploy. Có thể chạy lại bằng Run workflow trong tab Actions. Nếu chưa có token phù hợp, workflow dừng thay vì xuất bản trang không hoạt động.

Link dự kiến (chỉ dùng sau khi Actions báo thành công):
https://hoanggiabao011099-star.github.io/d-n-cu-i-kh-a/
