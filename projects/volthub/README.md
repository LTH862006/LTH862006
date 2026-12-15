[Về portfolio](../../README.md) · [Mã nguồn và hướng dẫn chạy](https://github.com/LTH862006/volthub-ecommerce) · [Kiểm thử](https://github.com/LTH862006/volthub-ecommerce/blob/main/src/test/java/com/linhkien/AppTest.java)

# VoltHub | Cửa hàng linh kiện điện tử

Khách hàng tìm linh kiện theo thông số, đặt mua và theo dõi giao hàng. Quản trị viên xử lý đơn và đối chiếu lịch sử nhập, xuất, hoàn kho.

**Java 21 · JDBC · SQLite · SQL Server · React · TypeScript**

## Giữ số lượng tồn kho chính xác

| Tình huống | Cách xử lý |
| --- | --- |
| Khách nhấn đặt hàng hai lần | Hệ thống nhận ra mã yêu cầu đã xử lý và trả về đơn cũ. |
| Một linh kiện hết hàng khi xác nhận | Hệ thống hoàn tác toàn bộ giao dịch và giữ nguyên giỏ hàng. |
| Khách hủy đơn hoặc giao hàng thất bại | Hệ thống hoàn kho một lần và ghi lại lý do thay đổi. |

[Giao diện mua hàng](https://github.com/LTH862006/volthub-ecommerce/blob/main/frontend/src/pages/ShopPage.tsx) · [Trang quản trị](https://github.com/LTH862006/volthub-ecommerce/blob/main/frontend/src/pages/AdminPage.tsx) · [Dịch vụ đặt hàng](https://github.com/LTH862006/volthub-ecommerce/blob/main/src/main/java/com/linhkien/service/DonHangService.java)

## Phiên bản cá nhân

Tôi phát triển VoltHub từ [đồ án nhóm PTTKYC](https://github.com/fragilov/PTTKYC), bổ sung đăng ký, đăng nhập và phân quyền trên giao diện web và API.
