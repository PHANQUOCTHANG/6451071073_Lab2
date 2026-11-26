# 6451071073_Lab2 — Khai phá dữ liệu · Báo cáo thực hành Buổi 2

**Nội dung:** cây quyết định (ID3, CART) và Naive Bayes

- **Sinh viên:** Phan Quốc Thắng — MSSV 6451071073 — Lớp CNTT-K64
- **GVHD:** ThS. Nguyễn Thiện Dương

| Bài (số trang theo trình đọc PDF) | Nội dung | File mã nguồn |
|---|---|---|
| Bài 2 (Trang 15–16) | Adult Income: 10 yêu cầu lập trình | [6451071073_LAB2_Bai2_Trang15-16.ipynb](6451071073_LAB2_Bai2_Trang15-16.ipynb) |
| Bài 4 (Trang 26) | Red Wine Quality: yêu cầu 3 → 10 | [6451071073_LAB2_Bai4_Trang26.ipynb](6451071073_LAB2_Bai4_Trang26.ipynb) |
| Bài 5 (Trang 26–27) | Heart Disease: câu a và yêu cầu 3 → 10 | [6451071073_LAB2_Bai5_Trang26-27.ipynb](6451071073_LAB2_Bai5_Trang26-27.ipynb) |
| Bài 6 (Trang 27) | Mushroom: yêu cầu 4 → 10 | [6451071073_LAB2_Bai6_Trang27.ipynb](6451071073_LAB2_Bai6_Trang27.ipynb) |
| Bài 7 (Trang 27–31) | Nhận dạng chữ số viết tay bằng cây ID3 | [6451071073_LAB2_Bai7_Trang27-31.ipynb](6451071073_LAB2_Bai7_Trang27-31.ipynb) |
| Bài 2 (Trang 32) | F-measure cho các bài tập cơ bản; ID3/CART/Naive Bayes tự cài đặt | [6451071073_LAB2_Bai2_Trang32.ipynb](6451071073_LAB2_Bai2_Trang32.ipynb) |

Mỗi câu đều in ra họ tên – MSSV và có nhận xét kết quả. Các file `*_tree_*.png` / `decision_tree_*.png` là hình cây đầy đủ do notebook lưu ra.

## Chạy lại

```bash
pip install numpy pandas matplotlib seaborn scikit-learn pillow jupyter
jupyter nbconvert --to notebook --execute --inplace *.ipynb
```
