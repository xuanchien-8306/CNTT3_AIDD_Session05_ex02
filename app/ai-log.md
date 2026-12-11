# Nhật ký AI - S05 Bài 02

## 1. Mục tiêu

Kiểm tra luồng đặt, hủy và đặt lại lịch trong `ex02/app`, xác minh phản hồi API và dữ liệu SQLite, chỉ sửa mã nguồn nếu phát hiện lỗi có thể tái hiện.

## 2. Tài liệu và mã nguồn đã đọc

- `README.md` ở thư mục gói bài tập: yêu cầu Node.js, lệnh chạy dự án và `npm run show:bookings`.
- `ex02/app/AGENTS.md`: quy ước giao diện, an toàn dữ liệu, REST API và khả năng bảo trì.
- `templates/ai-log.md`.
- `ex02/app/package.json` và `vite.config.js`.
- `ex02/app/src/BookingForm.jsx`, `MyBookings.jsx`, `Rooms.jsx`, `main.jsx`, `styles.css`.
- `ex02/app/server/index.js`, `db.js`, `show-bookings.js`.
- Không có thư mục tài liệu hoặc bộ test tự động trong `ex02/app`.

## 3. Vấn đề phát hiện và xử lý

- Trước kiểm thử, `server/data.db` và `node_modules` chưa tồn tại. Khởi chạy API tạo DB SQLite và ba lịch dữ liệu mẫu theo `server/db.js`.
- Luồng hủy đã có sẵn: người dùng xác nhận trên thẻ; giao diện gọi `DELETE /api/bookings/:id`; API xóa lịch và trả `404` khi không tìm thấy; giao diện bỏ lịch khỏi danh sách sau phản hồi thành công.
- Không tái hiện được lỗi chức năng. Không thay đổi mã nguồn hoặc quy tắc nghiệp vụ để tránh sửa thừa.
- Build lần đầu chưa chạy do thiếu `vite`; đã cài dependencies bằng `npm ci` theo lockfile và build lại thành công.
- `npm ci` báo một cảnh báo bảo mật mức cao trong dependency; không chạy cập nhật cưỡng bức hay thay dependency ngoài phạm vi.

## 4. Tệp thay đổi

- `ex02/app/ai-log.md`: nhật ký kiểm tra và kết quả.
- `ex02/app/evidence/.gitkeep`: giữ thư mục bằng chứng để người dùng tự lưu ảnh.
- Không sửa `AGENTS.md` vì tệp đã có và được áp dụng; không sửa source vì không tìm thấy lỗi có thể tái hiện.

## 5. Kiểm thử API và dữ liệu

Kiểm thử trực tiếp API đang chạy tại `http://localhost:5191` bằng dữ liệu thử nghiệm riêng ở phòng 1, ngày `2099-12-30`. Các lịch thử được dọn sau khi kiểm tra.

- `GET /api/bookings?owner=Nam`: `200`, trả hai lịch mẫu của Nam trước kiểm thử.
- Đặt lịch hợp lệ: `POST /api/bookings` trả `201`; lịch xuất hiện trong danh sách của Nam.
- JSON sai cú pháp và dữ liệu thiếu/giờ kết thúc trước giờ bắt đầu: trả `400`.
- Đặt chồng khung giờ trong cùng phòng: trả `409`.
- Hủy lịch vừa tạo: `DELETE /api/bookings/:id` trả `200`; lịch không còn trong danh sách API.
- Hủy lại ID đã xóa: trả `404`.
- Đặt lại đúng phòng và khung giờ vừa hủy: trả `201`; lịch xuất hiện lại trong danh sách. Lịch thử sau đó được xóa để không lưu dữ liệu kiểm thử.
- `npm run show:bookings`: còn đúng ba lịch mẫu: “Họp nhóm tuần” (Nam), “Demo cho khách” (Nam), “Phỏng vấn” (Hà); không còn lịch QA.

## 6. Build và test

- `npm run build`: thành công với Vite 7.1.5.
- `npm run`: dự án không khai báo script test tự động; các trường hợp trên được kiểm tra trực tiếp qua API và DB.
- `npm run show:bookings`: thành công, dữ liệu đã kiểm tra như mục 5.
- Không chụp ảnh màn hình theo yêu cầu. Thư mục `evidence/` sẵn sàng để người dùng tự thêm ảnh.

## 7. Git

- Không thể lấy trạng thái Git: workspace và `ex02/app` không nằm trong Git repository.
- Không commit, push hoặc thay đổi remote.
