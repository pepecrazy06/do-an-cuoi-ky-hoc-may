# Đồ án cuối kỳ môn Học máy

## Đề tài

**Phân loại ảnh soi da bằng Random Forest kết hợp tuổi và vị trí tổn thương**

Bài toán phân biệt ung thư hắc tố (melanoma) và nốt ruồi sắc tố trên bộ dữ liệu HAM10000.

## Sinh viên thực hiện

| Họ và tên | MSSV |
| --- | --- |
| Dương Thành Đạt | 24110191 |
| Thái Nhựt Huy | 24110227 |
| Nguyễn Phước Minh Triết | 24110357 |

## Dữ liệu

Bộ HAM10000 có **10.015 ảnh**. Đồ án sử dụng **7.818 ảnh** thuộc hai lớp `mel` (ung thư hắc tố) và `nv` (nốt ruồi sắc tố). Bộ ảnh đầy đủ và bảng metadata sẽ được đính kèm trong GitHub Releases.

Nguồn [HAM10000 của Tschandl, Rosendahl và Kittler](https://doi.org/10.1038/sdata.2018.161) và [ISIC 2018](https://challenge.isic-archive.com/data/). Ảnh © ViDIR Group, Department of Dermatology, Medical University of Vienna, theo giấy phép [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Bảng metadata được ghép từ các bảng nguồn ISIC.

## Phương pháp và đánh giá

- Ghép ảnh với tuổi và vị trí tổn thương theo `image_id`. Đổi kích thước ảnh về `64 × 64` và chia tập theo `lesion_id`.
- So sánh ba cấu hình Random Forest dùng **chỉ ảnh**, **chỉ tuổi và vị trí**, và **kết hợp cả hai**.
- Đánh giá bằng recall của lớp `mel`, Average Precision và ma trận nhầm lẫn.
