# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Gặp bẫy |

| 1. Xem bảng | Chọn 1 hoặc 2 | In theo thứ tự bảng hoặc xếp hạng giảm dần | Rỗng báo Chưa có nhân viên nào, chọn sai báo Lựa chọn không hợp lệ |
| 2. Cập nhật | Chọn 1 hoặc 2, mã NV, doanh số nếu cộng | Cộng doanh số hoặc xóa nhân viên | Sai mã hoặc doanh số sai báo Lỗi, bảng giữ nguyên |
| 3. Cao và thấp nhất | Không nhập | In người cao nhất và thấp nhất | Rỗng báo Chưa có nhân viên nào |
| 4. Thống kê | Chọn 1 hoặc 2, ngưỡng KPI nếu chọn 1 | Đếm người đạt KPI hoặc tính trung bình | Rỗng báo Chưa có nhân viên nào, KPI sai báo Lỗi |
| Menu chính và phụ | Nhập lựa chọn | Chạy mục chọn, chọn 5 thì thoát | Nhập sai báo Lựa chọn không hợp lệ |

## 2. Luồng chương trình
1. Tạo bảng nhân viên mẫu.
2. Lặp lại việc in menu chính và nhận lựa chọn từ 1 đến 5.
3. Chọn 1: kiểm tra bảng rỗng, nếu có người thì hỏi cách xem rồi in bảng.
4. Chọn 2: hỏi thao tác cộng doanh số hoặc xóa nhân viên, gặp lỗi thì báo và giữ nguyên bảng.
5. Chọn 3: tìm người cao nhất và thấp nhất trong một lượt duyệt rồi in ra.
6. Chọn 4: kiểm tra bảng rỗng, hỏi thống kê đạt KPI hoặc doanh số trung bình rồi in ra.
7. Chọn 5: in lời tạm biệt và dừng chương trình, nhập sai thì báo lỗi và lặp lại.

## 3. Xếp hạng: sort hay sorted
- Hàm sort sắp xếp tại chỗ làm đổi thứ tự bảng gốc.
- Hàm sorted tạo bản sao mới, giữ nguyên bảng gốc và giữ thứ tự đứng trước khi bằng nhau, tốn bộ nhớ phụ O(n).
- Chọn sorted để không làm hỏng thứ tự bảng chấm công.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) |

- Một lượt duyệt nhanh hơn và không tốn bộ nhớ phụ tạo bản sao.
