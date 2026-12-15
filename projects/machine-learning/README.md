[Về portfolio](../../README.md) · [Mã nguồn](https://github.com/LTH862006/Machine-Learning) · [Báo cáo PDF](https://github.com/LTH862006/Machine-Learning/blob/main/52400061_52400188_52400228.pdf)

# Machine Learning | Hồi quy và phân loại ảnh

Hai thí nghiệm so sánh khả năng dự đoán của mạng nơ-ron trên dữ liệu chưa dùng để huấn luyện.

**Python · NumPy · PyTorch · scikit-learn · Jupyter**

## Dự đoán cường độ chịu nén của bê tông

Nhóm tự cài đặt mạng truyền thẳng (FNN) bằng NumPy, gồm lan truyền xuôi, lan truyền ngược và cập nhật trọng số. Trong 4 cấu hình thử nghiệm, mô hình dùng điều chuẩn L2 có sai số thấp nhất trên tập kiểm thử.

| Chỉ số | Mô hình cơ sở | FNN với L2 |
| --- | ---: | ---: |
| RMSE, càng thấp càng tốt | 6,31 MPa | **5,03 MPa** |
| R², càng gần 1 càng tốt | 0,8414 | **0,8991** |

[Notebook FNN](https://github.com/LTH862006/Machine-Learning/blob/main/source/cau1_fnn/main_cau1_fnn.ipynb) · [Bảng kết quả 4 cấu hình](https://github.com/LTH862006/Machine-Learning/blob/main/source/cau1_fnn/outputs/tables/table_3_3_results.md)

## Phân loại ảnh MRI não

Trên tập kiểm thử gồm 1.600 ảnh thuộc 4 lớp, CNN cơ sở đạt độ chính xác **89,81%**. Sau khi tinh chỉnh, ResNet18 đạt **94,44%** và Macro F1 đạt **0,9432**. Đây là kết quả thí nghiệm trên bộ dữ liệu học thuật.

[Notebook CNN và ResNet18](https://github.com/LTH862006/Machine-Learning/blob/main/source/cau2a_cnn/main_cau2a_cnn.ipynb)
