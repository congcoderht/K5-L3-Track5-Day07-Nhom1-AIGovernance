# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** Nhom1
**Phiên bản tập dữ liệu:** v1.0 – Nguồn S1B_APP, gồm 977 hồ sơ sau khi loại 23 hồ sơ phản đối việc huấn luyện AI. Ngày lập: 08/12/2026.

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? Tập dữ liệu được lập để huấn luyện mô hình DriverFast nhằm rút ngắn thời gian xét duyệt hồ sơ tài xế từ 5 ngày xuống 1 ngày. CaseCo là đơn vị đề xuất dự án; bộ phận Tuyển dụng là đơn vị có nhu cầu nghiệp vụ. Nguồn kinh phí cụ thể chưa được xác định trong tài liệu.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? Mô hình dự đoán kết quả duyệt hoặc từ chối hồ sơ của ứng viên đăng ký làm tài xế trên nền tảng CaseCo, dựa trên dữ liệu và quyết định tuyển dụng trong quá khứ. Đề xuất sử dụng kết quả dự đoán để hỗ trợ nhân viên tuyển dụng, không tự động từ chối ứng viên khi chưa có sự xem xét của con người.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ đăng ký tài xế, gồm thông tin cá nhân, đặc điểm ứng viên, điểm kiểm tra năng lực và kết quả xét duyệt lịch sử. Sau khi loại các nguồn không đủ điều kiện và 23 hồ sơ phản đối việc huấn luyện AI, tập dữ liệu còn 977/2.600 hồ sơ, thuộc nguồn S1B_APP.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Nhóm nữ (12%) và nhóm từ 50 tuổi trở lên (4%) có tỷ trọng dưới 15%, thiếu tính đại diện trong tập dữ liệu.
- Dữ liệu thiếu có dồn vào một nhóm không? Có. Tỷ lệ thiếu số năm kinh nghiệm ở nữ là 25%, trong khi ở nam chỉ 3%, cao gấp khoảng 8,3 lần. Việc loại bỏ hồ sơ thiếu dữ liệu hoặc thay thế bằng giá trị mặc định có thể làm tăng thiên lệch đối với nhóm nữ.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? Có. Cột ho_ten nhận diện trực tiếp ứng viên; ma_ho_so có thể nhận diện gián tiếp thông qua liên kết với dữ liệu gốc. Cột gioi_tinh, tuoi và hon_nhan chứa thông tin cá nhân cần được kiểm soát khi sử dụng.
  
## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? …
- Nguồn nào bị loại, vì sao? …

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? …
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? …

## 5. Mục đích sử dụng
- Được dùng cho việc gì? …
- Không được dùng cho việc gì? (ít nhất 2 điều) …

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? …

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? …
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? …

**Kết luận:** …

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): …
