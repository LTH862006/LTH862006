[Về portfolio](../../README.md) · **[Mở website](https://freshstock-lth862006.onrender.com/)** · [Swagger UI](https://freshstock-lth862006.onrender.com/api-docs/) · [Mã nguồn và hướng dẫn chạy](https://github.com/LTH862006/restful-api) · [Đặc tả OpenAPI](https://github.com/LTH862006/restful-api/blob/main/src/docs/openapi.yaml)

# FreshStock | RESTful API quản lý kho thực phẩm

Nhân viên kho lọc thực phẩm sắp hết hạn, ghi nhận nhập xuất và tra cứu lịch sử từng mặt hàng. Trong bài thực hành web này, bảng HTTP Inspector hiển thị yêu cầu và phản hồi API ngay bên cạnh thao tác trên giao diện.

**Node.js · Express · SQLite · JavaScript · OpenAPI · GraphQL**

## Dùng thử FreshStock

Chọn **viewer** để xem tồn kho hoặc **staff** để thử nhập và xuất hàng. Sau một thời gian không hoạt động, máy chủ có thể mất khoảng một phút để khởi động. Mọi người dùng chung dữ liệu mẫu. Mỗi lần máy chủ khởi động lại, dữ liệu trở về trạng thái ban đầu.

![Bảng tồn kho và các yêu cầu HTTP trong FreshStock](https://raw.githubusercontent.com/LTH862006/restful-api/main/docs/screenshots/inventory.png)

## Ba tình huống khi cập nhật kho

| Tình huống | Phản hồi của API |
| --- | --- |
| Phiếu xuất vượt quá tồn kho | Từ chối giao dịch và giữ nguyên số lượng. |
| Người dùng gửi lại cùng một phiếu sau khi mất kết nối | Nhận diện yêu cầu đã xử lý bằng `Idempotency-Key` để tránh ghi hai lần. |
| Hai nhân viên cùng sửa một sản phẩm | Kiểm tra phiên bản bằng `ETag` và `If-Match` để ngăn ghi đè dữ liệu mới. |

[Kiểm thử nhập xuất](https://github.com/LTH862006/restful-api/blob/main/tests/stock-and-more.test.js) · [Bộ yêu cầu Postman](https://github.com/LTH862006/restful-api/blob/main/postman/FreshStock.postman_collection.json) · [So sánh REST và GraphQL](https://github.com/LTH862006/restful-api/blob/main/docs/screenshots/comparison.png)
