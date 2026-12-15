[Về portfolio](../../README.md) · [Mã nguồn](https://github.com/LTH862006/NYC-taxi_Data-Mining) · [Notebook đánh giá](https://github.com/LTH862006/NYC-taxi_Data-Mining/blob/main/Business_Evaluation.ipynb)

# NYC Taxi | Khai phá dữ liệu chuyến đi

Liệu ưu tiên khu vực có tỷ lệ tiền boa cao có giúp tài xế kiếm được nhiều hơn mỗi giờ? Dự án phân tích dữ liệu Yellow Taxi tại New York trong tháng 5/2026 để kiểm tra giả thuyết này và tìm các nhóm chuyến đi phục vụ điều phối xe.

**Python · pandas · scikit-learn · Jupyter · Parquet**

## Kết quả chính

Từ 4.090.836 bản ghi ban đầu, nhóm giữ lại **3.886.428 chuyến** để phân cụm và dùng **2.643.757 chuyến thanh toán bằng thẻ** để phân tích tiền boa.

| Câu hỏi | Phát hiện |
| --- | --- |
| Vì sao mô hình dự đoán tiền boa có vẻ hiệu quả? | 140.071 chuyến thẻ có mã giá cước không xác định đều ghi nhận tiền boa bằng 0. Khi loại nhóm này khỏi tập đánh giá, AUC giảm từ 0,7164 xuống 0,6226. |
| Nhóm chuyến nào đóng góp nhiều doanh thu? | Trong 6 cụm, các chuyến sân bay chiếm 8,5% số chuyến và 23,9% doanh thu. Mỗi chuyến kéo dài trung bình 55,5 phút. |

Để gợi ý khu vực đón khách, nhóm đề xuất thử nghiệm chỉ số thu nhập theo giờ. Kết quả trong mẫu chưa tính thời gian chờ tại sân bay và chỉ phản ánh một tháng dữ liệu.

[Chuẩn bị dữ liệu](https://github.com/LTH862006/NYC-taxi_Data-Mining/blob/main/reports/data_preparation_report.md) · [Huấn luyện mô hình](https://github.com/LTH862006/NYC-taxi_Data-Mining/blob/main/Data_Modeling.ipynb) · [So sánh các mô hình](https://github.com/LTH862006/NYC-taxi_Data-Mining/blob/main/models/dm1_results.csv)
