# Phân loại ung thư hắc tố và nốt ruồi bằng Random Forest trên ảnh soi da

Đồ án cuối kỳ môn Học máy

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pepecrazy06/do-an-cuoi-ky-hoc-may/blob/main/nhom1_HocMay.ipynb)

Mô hình phân biệt **ung thư hắc tố** (`mel`) và **nốt ruồi sắc tố** (`nv`) từ ảnh soi da, tuổi và vị trí tổn thương.

## Sinh viên thực hiện

| Họ và tên | MSSV |
| --- | --- |
| Dương Thành Đạt | 24110191 |
| Thái Nhựt Huy | 24110227 |
| Nguyễn Phước Minh Triết | 24110357 |

## Cách chạy trên Google Colab

1. Bấm nút **Open In Colab** ở đầu trang và đăng nhập tài khoản Google.
2. Chọn **Runtime → Run all**. Nếu hiện cảnh báo notebook được tải từ GitHub, chọn **Run anyway**. Không cần cài thêm thư viện.
3. Lần chạy đầu, notebook tự tải khoảng 2,8 GB dữ liệu từ GitHub Releases và tự tạo hai thư mục `du_lieu`, `ket_qua`.
4. Khi chỉ cần demo, chạy riêng mục 9 (sau khi đã Run all trong cùng phiên làm việc).
5. Colab xóa các file khi phiên làm việc kết thúc. Muốn giữ kết quả, tải các file trong `ket_qua` về máy từ khung **Files** bên trái.

## Nội dung repo

| Đường dẫn | Nội dung |
| --- | --- |
| [`nhom1_HocMay.ipynb`](nhom1_HocMay.ipynb) | Notebook chính, gồm 10 mục từ đọc dữ liệu đến demo và kết luận |
| [`docs/ReportFinalSemester.docx`](docs/ReportFinalSemester.docx) | Báo cáo |
| [Releases](https://github.com/pepecrazy06/do-an-cuoi-ky-hoc-may/releases/tag/ham10000-v1) | Bộ ảnh HAM10000 và bảng metadata |

## Dữ liệu

- HAM10000 có 10.015 ảnh thuộc 7 lớp. Đồ án dùng **7.818 ảnh** của hai lớp: 1.113 ảnh `mel` và 6.705 ảnh `nv`.
- Dữ liệu được chia Train / Validation / Test theo tỷ lệ 60/20/20, theo `lesion_id`, để ảnh của cùng một tổn thương không nằm ở hai tập.

Nguồn: [HAM10000 của Tschandl, Rosendahl và Kittler](https://doi.org/10.1038/sdata.2018.161) và [ISIC 2018](https://challenge.isic-archive.com/data/). Ảnh © ViDIR Group, Department of Dermatology, Medical University of Vienna, theo giấy phép [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Bảng metadata được ghép từ các bảng nguồn ISIC.

## Phương pháp

1. Thu ảnh về 64 × 64, trải phẳng thành 12.288 số rồi chuẩn hóa z-score.
2. Dùng PCA giữ 90% phương sai, còn 20 cột.
3. Dùng K-Means (K = 2) tách vùng tổn thương, rồi đo 17 đặc trưng về màu và hình dạng.
4. Ghép với tuổi và vị trí thành bảng 53 cột để huấn luyện Random Forest.
5. Chọn siêu tham số theo AP trên Validation: 201 cây, độ sâu 16, tối thiểu 5 mẫu ở lá, entropy.
6. Chọn ngưỡng tỷ lệ phiếu để recall của `mel` trên Validation đạt ít nhất 0,90, sau đó mới đánh giá trên Test.

PCA, Random Forest và K-Means đều được tự cài đặt bằng NumPy và đối chiếu với scikit-learn.

## Kết quả trên Test

Tập Test có 1.204 tổn thương, gồm 123 `mel` và 1.081 `nv`.

| Mô hình | AP | Recall | Precision | Bỏ sót `mel` | Báo nhầm `nv` |
| --- | ---: | ---: | ---: | ---: | ---: |
| Random Forest, chỉ ảnh | 0,458 | 0,854 | 0,278 | 18 | 273 |
| Random Forest, ảnh + tuổi + vị trí | 0,625 | 0,878 | 0,356 | 15 | 195 |
| **Random Forest, thêm đặc trưng K-Means (mô hình cuối)** | **0,655** | **0,886** | **0,385** | **14** | **174** |
| SVM | 0,602 | 0,870 | 0,299 | 16 | 251 |
| Logistic Regression | 0,568 | 0,886 | 0,311 | 14 | 242 |
| KNN | 0,491 | 0,902 | 0,311 | 12 | 246 |
| Decision Tree | 0,469 | 0,951 | 0,232 | 6 | 387 |

SVM, Logistic Regression, KNN và Decision Tree dùng cùng đầu vào ảnh + tuổi + vị trí.

Các số trên lấy từ lần chạy trên Google Colab (Python 3.13, scikit-learn 1.6.1, NumPy 2.4.6, pandas 2.2.3). Khi chạy ở môi trường khác, một vài số có thể lệch nhẹ.

## Hạn chế

- Khi bỏ nguồn ảnh MoleMax khỏi Test, gần một nửa số `nv` bị báo nhầm.
- Mô hình dễ bỏ sót `mel` ở người từ 40 tuổi trở xuống.
- Vùng tổn thương dễ bị tách sai khi ảnh có nhiều lông. Ảnh 64 × 64 làm mất chi tiết nhỏ.

**Mô hình chỉ phục vụ học tập, không dùng để chẩn đoán.**
