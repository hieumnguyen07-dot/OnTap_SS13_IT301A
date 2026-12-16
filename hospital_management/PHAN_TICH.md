# PHÂN TÍCH VÀ THIẾT KẾ – MINI PROJECT MEDCARE CLINIC

* **Họ tên:** \[Điền họ tên của bạn\]
* **Lớp:** \[Điền lớp của bạn\]
* **Link repository:** \[Điền link GitHub của bạn\]
* **Máy đo (CPU, hệ điều hành) và phiên bản Python:** \[Ví dụ: Intel Core i5-1240P, Windows 11, Python 3.11.5\]

## 1. Lựa chọn cấu trúc dữ liệu

| Chức năng | Cấu trúc đã chọn | Thao tác chính và Big-O | Lý do chọn | Phương án đã loại và vì sao |
| --- | --- | --- | --- | --- |
| Hàng bệnh nhân chờ (FR-01, FR-05) | Danh sách liên kết đơn có hai con trỏ head, tail (LinkedQueue) | enqueue: $O(1)$, dequeue: $O(1)$, size: $O(1)$ | Đảm bảo nguyên tắc FIFO với chi phí lấy đầu và thêm cuối đều $O(1)$ mà không tốn chi phí dịch chuyển phần tử hay cấp phát lại bộ nhớ. | list của Python vì pop(0) tốn $O(n)$ do phải dịch toàn bộ phần tử phía sau sang trái. |
| Gọi khám luân phiên ưu tiên/thường (FR-06) | Hai hàng đợi LinkedQueue (hang_uu_tien, hang_thuong) kèm biến đếm \_lien_tiep | goi_kham: $O(1)$, so_cho: $O(1)$ | Tách biệt rõ hai luồng bệnh nhân, việc kiểm tra ngưỡng 3 lượt ưu tiên liên tiếp và lấy bệnh nhân từ một trong hai hàng chỉ tốn $O(1)$. | Một hàng đợi duy nhất có sắp xếp chèn, vì mỗi lần tiếp nhận sẽ mất $O(n)$ để tìm vị trí chèn theo mức độ ưu tiên. |
| Bệnh nhân rời hàng chờ (FR-07) | Danh sách liên kết đơn (LinkedQueue.roi_hang) | roi_hang: $O(n)$ | Chỉ cần duyệt tuyến tính một lần từ head để tìm đúng mã bệnh nhân và nối lại con trỏ prev.next tại chỗ mà không tạo mảng mới. | Mảng động (list), vì thao tác remove() vừa tìm $O(n)$ vừa phải dịch chuyển các phần tử phía sau trong bộ nhớ. |
| Lịch khám có Hoàn tác, Làm lại (FR-03) | list lưu danh sách lịch và hai ngăn xếp LinkedStack (\_lich_su, \_lam_lai) | dat_lich: $O(n)$, huy_lich: $O(n)$, hoan_tac: $O(n)$, lam_lai: $O(n)$ | Cơ chế LIFO của hai ngăn xếp khớp tự nhiên với lịch sử thao tác gần nhất; lưu kèm vi_tri khi huỷ giúp hoàn tác khôi phục đúng thứ tự ban đầu. | Lưu bản sao toàn bộ ds_lich sau mỗi thao tác, vì tốn bộ nhớ $O(k \cdot n)$ và thời gian sao chép $O(n)$ cho mọi lần thêm. |
| Danh sách 5 bệnh nhân vừa gọi (FR-06) | Hàng đợi hai đầu giới hạn kích thước collections.deque(maxlen=5) | append: $O(1)$, duyệt hiển thị: $O(1)$ (tối đa 5 phần tử) | Tự động đẩy phần tử cũ nhất ở đầu ra ngoài khi thêm mới vượt quá 5 người mà không cần viết thêm logic kiểm tra độ dài. | list thông thường, vì khi đủ 5 phần tử phải gọi pop(0) thủ công để loại bỏ người cũ nhất. |
| Tính viện phí theo bậc (FR-08) | Danh sách các tuple bậc giá list\[tuple\] kết hợp hàm đệ quy | Đệ quy theo số bậc $b$: $O(b)$ ($O(1)$ với bảng giá cố định) | Bảng giá bậc thang có số lượng bậc nhỏ và cấu trúc phân rã tự nhiên theo từng khoảng ngày còn lại, dễ mở rộng khi thay đổi bảng giá. | Dùng dict ánh xạ từng ngày sang đơn giá, vì không tổng quát khi số ngày lớn và vi phạm ràng buộc C-03. |

## 2. Độ phức tạp các phương thức

| Phương thức | Big-O (xấu nhất) | Lý do (một câu) |
| --- | --- | --- |
| LinkedQueue.enqueue | $O(1)$ | Chỉ tạo một Node mới và gắn trực tiếp vào sau con trỏ tail hiện tại mà không cần duyệt danh sách. |
| LinkedQueue.dequeue | $O(1)$ | Chỉ lấy giá trị tại head và cập nhật head = head.next trong thời gian hằng số. |
| LinkedQueue.roi_hang | $O(n)$ | Trường hợp xấu nhất phải duyệt qua toàn bộ $n$ nút từ head đến tail để tìm bệnh nhân ở cuối hàng hoặc không tồn tại. |
| LichKham.huy_lich | $O(n)$ | Phải tìm kiếm tuyến tính vị trí của ma_bn trong ds_lich và dịch chuyển các phần tử phía sau khi pop(vi_tri). |
| LichKham.hoan_tac (thao tác huỷ) | $O(n)$ | Thao tác ds_lich.insert(vi_tri, ma_bn) phải dịch chuyển tối đa $n$ phần tử sang phải khi chèn lại vào đầu danh sách. |
| PhongKham.tiep_nhan | $O(n)$ | Phải chuyển cả hai hàng đợi sang danh sách (to_list()) để kiểm tra trùng mã bệnh nhân trên toàn bộ $n$ người đang chờ. |
| PhongKham.goi_kham | $O(1)$ | Chỉ kiểm tra điều kiện đếm liên tiếp và thực hiện một lần dequeue() trên LinkedQueue cùng append() vào deque. |

## 3. Số đo hiệu năng (chức năng 10 trên máy của bạn)

n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) 20000 | \[Dán số đo máy bạn\] | \[Dán số đo máy bạn\] | \[Dán số đo máy bạn\] 40000 | \[Dán số đo máy bạn\] | \[Dán số đo máy bạn\] | \[Dán số đo máy bạn\] 80000 | \[Dán số đo máy bạn\] | \[Dán số đo máy bạn\] | \[Dán số đo máy bạn\]

**Nhận xét:** Khi $n$ tăng gấp đôi (từ 20.000 lên 40.000 và 80.000), thời gian chạy của cột list.pop(0) tăng xấp xỉ **4 lần** (theo quy luật bậc hai $O(n^2)$ cho $n$ lần lấy phần tử), trong khi cả LinkedQueue và deque chỉ tăng khoảng **2 lần** (tuyến tính $O(n)$). Nguyên nhân là mỗi lần gọi list.pop(0) phải dịch chuyển toàn bộ $n-1$ phần tử còn lại trong mảng liên tiếp ($O(n)$ mỗi lần), còn LinkedQueue.dequeue() và deque.popleft() chỉ cập nhật con trỏ đầu hàng trong $O(1)$. Vì vậy, với MedCare Clinic cần xử lý hàng đợi bệnh nhân chuẩn FIFO và không dùng cấu trúc có sẵn bên trong thư viện lõi, LinkedQueue là lựa chọn tối ưu và phù hợp nhất.

## 4. Phân tích mã do AI sinh (ai_thong_ke.py)

| Hàm | Đúng/Sai với yêu cầu | Big-O | Giải thích |
| --- | --- | --- | --- |
| ai_tong_vien_phi | Đúng | $O(n)$ | Duyệt qua $n$ hồ sơ một lần và cộng dồn trường vien_phi, trả về 0 khi danh sách rỗng và giữ nguyên dữ liệu đầu vào. |
| ai_bo_ho_so_da_kham | Sai | $O(n^2)$ | Gọi ds_ho_so.remove(hs) ngay trong lúc đang duyệt trực tiếp trên ds_ho_so làm thay đổi danh sách gốc và gây nhảy cóc phần tử khi có hai hồ sơ da_kham nằm kề nhau. |
| ai_dem_luot_kham | Đúng (nhưng kém hiệu quả) | $O(n^2)$ | Trả về đúng kết quả theo thứ tự xuất hiện đầu tiên, nhưng mỗi vòng lặp đều tạo list mới \[cap\[0\] for cap in ket_qua\] ($O(n)$) và gọi ds_ma_bn.count(ma) ($O(n)$). |
