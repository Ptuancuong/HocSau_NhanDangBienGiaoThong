# Nhận dạng biển báo giao thông bằng mạng nơ-ron tích chập

Bài tập lớn môn Nhận dạng mẫu, Trường Đại học Thủy Lợi.

Chương trình phân loại ảnh biển báo giao thông thành 43 lớp trên bộ dữ liệu GTSRB và so sánh HOG + SVM, MLP, CNN.

## Kết quả trên 12.630 ảnh kiểm tra

| Mô hình | Độ chính xác (%) | Macro-F1 (%) |
|---|---|---|
| HOG + SVM | 90,48 | 88,05 |
| MLP | 81,72 | 77,03 |
| CNN | 95,29 | 93,15 |
| CNN + tăng cường dữ liệu | 93,55 | 89,73 |

## Các tệp

- `BTL_NhanDangBienBao.ipynb`: mã nguồn, kết quả đã chạy và demo Gradio ở phần cuối.
- `BaoCao_BTL_NhanDangMau.docx`, `BaoCao_BTL_NhanDangMau.pdf`: báo cáo.
- `du_lieu_GTSRB/`: dữ liệu gốc, lưu bằng Git LFS.

## Cách chạy

1. Tải notebook lên Google Colab.
2. Chọn GPU T4 trong mục đổi loại thời gian chạy.
3. Chọn chạy tất cả. Notebook tự tải dữ liệu qua torchvision, không cần tải thư mục `du_lieu_GTSRB` lên.

## Nguồn dữ liệu

J. Stallkamp, M. Schlipsing, J. Salmen, C. Igel, "Man vs. computer: Benchmarking machine learning algorithms for traffic sign recognition", Neural Networks, vol. 32, pp. 323–332, 2012. DOI: 10.1016/j.neunet.2012.02.016.
