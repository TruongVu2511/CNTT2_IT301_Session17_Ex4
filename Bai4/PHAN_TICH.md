Phân tích lỗi: báo cáo số phép so sánh
1. Mỗi dòng dem += 1 đang đếm gì
| Hàm | Vị trí bộ đếm cũ | Thực ra đếm |
|---|---|---|
| Selection Sort | Sau vòng lặp bên trong | Số lượt của vòng lặp ngoài, không phải số phép so sánh hai phần tử |
| Bubble Sort | Bên trong if a[j] > a[j + 1] | Số lần đổi chỗ, bỏ sót những lần so sánh nhưng không đổi chỗ |
| Insertion Sort | Bên trong while sau khi điều kiện đúng | Số lần dịch chuyển phần tử, bỏ sót lần so sánh cuối cùng có kết quả sai |
Cách đếm đúng: tăng dem ngay trước mỗi lần so sánh hai phần tử dữ liệu.

2. Selection trên list đã xếp
Dữ liệu: [12, 18, 25, 31, 40].
Selection Sort vẫn phải tìm phần tử nhỏ nhất trong phần chưa sắp xếp, dù danh sách đã có thứ tự.
Số phép so sánh:
- Lượt 1: so sánh 4 lần.
- Lượt 2: so sánh 3 lần.
- Lượt 3: so sánh 2 lần.
- Lượt 4: so sánh 1 lần.
Tổng: 4 + 3 + 2 + 1 = 10.
Code cũ chỉ tăng biến đếm một lần ở mỗi lượt vòng lặp ngoài nên trả về 4. Kết quả đúng phải là 10.

3. Bubble trên list gần xếp xong
Dữ liệu: [12, 25, 18, 31, 40].
Bubble Sort thực hiện:
- Lượt 1: so sánh 4 cặp phần tử. Cặp 25 và 18 đổi chỗ.
- Lượt 2: so sánh 3 cặp phần tử. Không có cặp nào đổi chỗ.
- Vì không có đổi chỗ nên thuật toán dừng.
Tổng số phép so sánh: 4 + 3 = 7.
Code cũ chỉ đếm khi điều kiện đổi chỗ đúng nên chỉ đếm được 1 lần. Kết quả đúng phải là 7.

4. Insertion trên list gần xếp xong
Dữ liệu: [12, 25, 18, 31, 40].
Insertion Sort thực hiện:
- Xét 25: so sánh 25 > 12, kết quả sai. Đếm 1 lần.
- Xét 18: so sánh 25 > 18, kết quả đúng; tiếp tục so sánh 12 > 18, kết quả sai. Đếm 2 lần.
- Xét 31: so sánh 25 > 31, kết quả sai. Đếm 1 lần.
- Xét 40: so sánh 31 > 40, kết quả sai. Đếm 1 lần.
Tổng số phép so sánh: 1 + 2 + 1 + 1 = 5.
Code cũ chỉ đếm khi điều kiện a[j] > key đúng nên chỉ đếm được 1 lần. Kết quả đúng phải là 5.

5. Vì sao dòng xếp ngược trùng số đúng
Với danh sách xếp ngược, mỗi lần so sánh trong Bubble Sort đều dẫn đến đổi chỗ.
Tương tự, trong Insertion Sort, mỗi lần so sánh đều dẫn đến dịch chuyển phần tử. Vì vậy, số lần đổi chỗ hoặc dịch chuyển trùng với số phép so sánh.
Do đó, ở dữ liệu xếp ngược, bộ đếm cũ có thể tình cờ cho ra kết quả đúng là 10 với 5 phần tử.
Tuy nhiên, cách đếm cũ vẫn sai vì không đếm những lần so sánh có kết quả sai.

6. Bảng sau khi sửa và thuật toán nên dùng
Kết quả sau khi sửa:
| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| Đã xếp | 10 | 4 | 4 |
| Gần xếp xong | 10 | 7 | 5 |
| Xáo trộn | 10 | 9 | 8 |
| Xếp ngược | 10 | 10 | 10 |

Nhận xét:
- Selection Sort có số phép so sánh cố định với cùng kích thước danh sách.
- Bubble Sort và Insertion Sort có thể thực hiện ít phép so sánh hơn khi dữ liệu gần được sắp xếp.
- Với dữ liệu đã xếp hoặc gần xếp xong, nên ưu tiên Bubble Sort hoặc Insertion Sort.
- Với dữ liệu xáo trộn trong bộ thử này, Insertion Sort có số phép so sánh ít nhất.
- Với dữ liệu xếp ngược, cả ba thuật toán có cùng số phép so sánh.

7. Đếm thêm j >= 0
Trong Insertion Sort, điều kiện:
j >= 0 and a[j] > key

gồm hai phần:
- j >= 0: kiểm tra vị trí chỉ số còn hợp lệ.
- a[j] > key: so sánh hai phần tử dữ liệu.
Bài này chỉ yêu cầu đếm phép so sánh hai phần tử, vì vậy chỉ tăng dem trước khi kiểm tra a[j] > key.
Không tính j >= 0 vào số phép so sánh hai phần tử.
Nếu tính cả kiểm tra j >= 0, kết quả bộ đếm sẽ khác, nhưng độ phức tạp Big-O của thuật toán không thay đổi.

8. Bộ dữ liệu thử
Các bộ dữ liệu được sử dụng:
- Đã xếp: [12, 18, 25, 31, 40]
- Gần xếp xong: [12, 25, 18, 31, 40]
- Xáo trộn: [31, 12, 40, 18, 25]
- Xếp ngược: [40, 31, 25, 18, 12]

Kết quả mong đợi:
| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| Đã xếp | 10 | 4 | 4 |
| Gần xếp xong | 10 | 7 | 5 |
| Xáo trộn | 10 | 9 | 8 |
| Xếp ngược | 10 | 10 | 10 |
Ngoài ra, kiểm tra các trường hợp:
- Danh sách rỗng: cả ba hàm trả về 0.
- Danh sách có một phần tử: cả ba hàm trả về 0.
- Danh sách 100 phần tử đã xếp: Selection Sort trả về 4950, Bubble Sort và Insertion Sort trả về 99.
- Danh sách 100 phần tử xếp ngược: cả ba hàm trả về 4950.
Kết luận: Cần đặt bộ đếm ngay trước phép so sánh hai phần tử để kết quả phản ánh đúng số phép so sánh của thuật toán.