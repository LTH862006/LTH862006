[Về portfolio](../../README.md) · [Mã nguồn](https://github.com/LTH862006/Smart-Campus-Room-Reservation) · [Kiến trúc hệ thống](https://github.com/LTH862006/Smart-Campus-Room-Reservation/blob/main/docs/architecture/architecture.md)

# Smart Campus | Đặt phòng và điểm danh

Sinh viên đặt phòng tự học, chọn chỗ ngồi và điểm danh bằng QR. Giảng viên gửi yêu cầu đặt phòng học để quản trị viên duyệt.

**Java · Spring Boot · Next.js · TypeScript · PostgreSQL**

## Khi hai người cùng đặt một phòng

Ứng dụng kiểm tra lịch sử dụng phòng trước khi tạo lượt đặt. Nếu hai yêu cầu đến gần như cùng lúc, PostgreSQL ngăn việc lưu lịch chồng lấn. Backend chuyển lỗi này thành thông báo trùng lịch để người dùng chọn khung giờ khác.

[Xử lý đặt phòng](https://github.com/LTH862006/Smart-Campus-Room-Reservation/blob/main/backend/src/main/java/com/smartcampus/service/ReservationService.java) · [Kiểm thử đặt phòng](https://github.com/LTH862006/Smart-Campus-Room-Reservation/blob/main/backend/src/test/java/com/smartcampus/service/ReservationServiceTest.java) · [Báo cáo kiểm thử](https://github.com/LTH862006/Smart-Campus-Room-Reservation/blob/main/docs/testing/coverage.md)

## Đóng góp của tôi

Trong nhóm 4 thành viên, tôi tham gia xây dựng chức năng quản lý phòng và chỗ ngồi, phối hợp tích hợp giao diện với API và cơ sở dữ liệu, kiểm thử và hoàn thiện tài liệu kỹ thuật.

![Sơ đồ các tầng của ứng dụng Smart Campus](https://raw.githubusercontent.com/LTH862006/Smart-Campus-Room-Reservation/main/docs/architecture/02_kien_truc_phan_tang.png)
