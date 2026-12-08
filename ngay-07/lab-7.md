# Lab 7: ghi chép của nhóm

**Nhóm 1** gồm `congcoderht`, `thangdktd` và `vox304` theo [phân công của nhóm](../TEAM.md).

## Bốn câu hỏi

1. **Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt?** Nguồn cần đối chiếu kỹ nhất là `S1B_APP`. Có ô đồng ý riêng cho huấn luyện bằng hồ sơ đã ẩn tên, đồng thời bản xuất có 23 hồ sơ đánh dấu phản đối. Nhóm giữ nguồn có điều kiện, lọc 23 hồ sơ này còn 977 hồ sơ và yêu cầu xác nhận đã ẩn tên trước khi dùng. [Quyết định nguồn](quyet-dinh-nguon.csv) · [Số liệu sau lọc](../ket-qua/so-lieu-datasheet.md)
2. **Số liệu nào làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào?** Tỷ số tỷ lệ duyệt theo khu vực là **0,66**. Hồ sơ từ tỉnh lân cận có tỷ lệ duyệt lịch sử 38%, trong khi nội thành và ngoại thành đều khoảng 57%. Nhóm giữ `khu_vuc` riêng để kiểm định và dùng Y6 để kiểm tra chênh lệch khuyến nghị duyệt theo khu vực trước khi phát hành DriverFast. [Báo cáo số liệu](../ket-qua/so-lieu-datasheet.md) · [Quyết định thuộc tính](quyet-dinh-thuoc-tinh.csv) · [Yêu cầu Y6](yeu-cau-kiem-duoc.csv)
3. **Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không?** Thiên lệch theo giới vẫn có thể đi qua biến đại diện hoặc nhãn lịch sử. Trong tập sau lọc, tên đệm có Cramér’s V **1,00** với giới tính. Nhóm loại `ho_ten` và giữ `gioi_tinh` riêng để đo công bằng. [Báo cáo số liệu](../ket-qua/so-lieu-datasheet.md) · [Quyết định thuộc tính](quyet-dinh-thuoc-tinh.csv)
4. **Hệ thống nào có mức theo luật khác xa tác động nội bộ? Cần đọc kỹ mục nào của Danh mục?** DriverFast (`A10`) được xếp `THAP` theo luật và `CAO` về tác động nội bộ vì khuyến nghị có thể ảnh hưởng cơ hội việc làm. Mục VI.5 của QĐ 33/2026 giới hạn ở xử lý hồ sơ trong quản lý nhà nước và dịch vụ công thuộc phạm vi Bộ Xây dựng, còn DriverFast đưa khuyến nghị tuyển dụng cho nhân viên CaseCo. [Danh mục AI](../capstone/khung-ai/danh-muc-ai.csv) · [QĐ 33/2026](https://congbao.chinhphu.vn/van-ban/quyet-dinh-so-33-2026-qd-ttg-469951.htm) · [NĐ 142/2026](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-142-2026-nd-cp-469480.htm)

## Câu hỏi nhóm mang sang Ngày 8

- **Cần bằng chứng gì để xem xét đề xuất bổ sung AI tuyển dụng vào Danh mục?** Dùng kết quả kiểm định và thử nghiệm để đo số ứng viên chịu ảnh hưởng, tỷ lệ khuyến nghị từ chối sai theo từng nhóm so với đánh giá độc lập, và hậu quả nếu sai sót không được sửa kịp. Số liệu về nhãn lịch sử của Lab A là điểm xuất phát để thiết kế các phép đo này. [NĐ 142/2026, khoản 2 Điều 7 và khoản 1 Điều 8](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-142-2026-nd-cp-469480.htm)
- **Nhân viên tuyển dụng có giám sát thực chất không?** Đây là điều cần kiểm trong thử nghiệm DriverFast. Rà nhật ký theo mẫu hồ sơ để xem nhân viên có đủ thông tin để đánh giá độc lập, có thể sửa hoặc bác khuyến nghị trước khi quyết định có hiệu lực, và có ghi lý do cho quyết định cuối cùng hay không. [NĐ 142/2026, điểm b khoản 2 Điều 8](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-142-2026-nd-cp-469480.htm)

## Nguồn đối chiếu sổ rủi ro

- `R01` và `R02` dùng [số liệu Lab A](../ket-qua/so-lieu-datasheet.md) về tỷ lệ duyệt và biến đại diện. `R03`–`R08` đối chiếu các dòng được nêu trong [khảo sát CaseCo](../du-lieu/khao-sat-ai.csv) và [mô tả tính năng](../du-lieu/tinh-nang.csv). Điểm khả năng và tác động trong [sổ rủi ro](risk-register.csv) là ước lượng để ưu tiên kiểm soát trong bài lab.
