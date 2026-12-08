# TEAM · Track 5 · Day 07

- **Tên nhóm**: Nhóm 1
- **Lớp**: L3 - Track5
- **Nhóm đọc chéo datasheet của chúng tôi**: Tự kiểm

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | congcoderht | Trương Việt Công | 2A202603585 | **Lab A** · chủ trì rà 4 nguồn, ghi căn cứ và điều kiện lọc đã thống nhất vào `quyet-dinh-nguon.csv`. **Lab B** · chủ trì `risk-register.csv` (ít nhất 8 rủi ro). **Capstone** · tổng hợp mục Quản trị AI của Charter, đối chiếu vòng đời và sổ rủi ro. |
| 2 | thangdktd | Nguyễn Hồng Thắng | 2A202603829 | **Lab A** · phân tích biến đại diện và ghi quyết định của nhóm cho 15 cột trong `quyet-dinh-thuoc-tinh.csv`. **Lab B** · phụ trách 14 phản hồi trong `khao-sat-phan-loai.csv`, cập nhật shadow AI và mức rủi ro theo luật trong `danh-muc-ai.csv`. **Capstone** · tổng hợp số liệu danh mục và lý do ưu tiên quản trị để đưa vào Charter. |
| 3 | vox304 | Võ Công Minh | | **Lab A** · chạy script và đối chiếu số liệu, tổng hợp 7 mục `datasheet.md`, ghi kết luận đã thống nhất và cập nhật Y5–Y6 trong `yeu-cau-kiem-duoc.csv`. **Lab B** · bàn giao số liệu DriverFast cho sổ rủi ro, tổng hợp ghi chép trong `lab-7.md` và chạy kiểm tra cuối. **Capstone** · chuẩn bị phần quy tắc duyệt datasheet và yêu cầu kiểm được để đưa vào Charter. |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | congcoderht | thangdktd | vox304 |
| Chu trình 2 · rủi ro AI | thangdktd | vox304 | congcoderht |
| Chu trình 3 · yêu cầu kiểm được | vox304 | congcoderht | thangdktd |
| Lab 7 | congcoderht | thangdktd | vox304 |

## Bàn giao và tự kiểm

- **Lab A.** Cả nhóm chốt quyết định về nguồn, thuộc tính và kết luận DriverFast. congcoderht báo khi quyết định nguồn đã được ghi để vox304 chạy lại script. thangdktd dùng báo cáo sau lọc để rà biến đại diện và chuyển kết quả cho vox304 viết datasheet.
- **Lab B.** thangdktd bàn giao mã hệ thống và danh mục đã cập nhật, vox304 bàn giao số liệu từ `ket-qua/so-lieu-datasheet.md` để congcoderht hoàn thiện sổ rủi ro. Cả nhóm rà bằng chứng, kiểm soát và chức danh chịu trách nhiệm trước khi chốt.
- **Nộp bài.** vox304 chạy `python3 -m labkit` ở mốc Lab 7 và `python3 -m labkit --capstone` sau khi ráp Charter. congcoderht tổng hợp kết quả trên nhánh `main` của fork nhóm, gồm cả báo cáo số liệu. Mỗi thành viên nộp link fork trên LMS, tự ghi mục INDIVIDUAL và làm phần cá nhân theo handout 19.

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @congcoderht
- **Việc đã làm** — Rà 4 nguồn dữ liệu DriverFast và ghi căn cứ cho từng quyết định. Sau khi loại 23 hồ sơ đã phản đối ở `S1B_APP`, mình đối chiếu kết quả còn 977 hồ sơ và dùng số liệu Lab A để lập sổ rủi ro.
- **Điều học được** — Cần kiểm tra quyền sử dụng dữ liệu theo đúng mục đích huấn luyện và theo từng hồ sơ. Với `S1B_APP`, ô đồng ý riêng là căn cứ để xem xét nguồn, còn cờ phản đối quyết định hồ sơ nào phải loại trước khi huấn luyện.

### @thangdktd
- Việc đã làm: Phân tích dữ liệu DriverFast, đánh giá tính đại diện, thiên lệch nhãn và biến đại diện bằng Cramér’s V; tham gia hoàn thiện Datasheet, phân loại thuộc tính, danh mục AI và nhận diện Shadow AI.
- Điều học được: Quản trị AI cần thực hiện xuyên suốt vòng đời, từ nguồn dữ liệu, quyền sử dụng, chất lượng nhãn đến kiểm định mô hình. Hiểu cách chuyển nguyên tắc công bằng thành yêu cầu đo được và phân biệt mức rủi ro theo pháp luật với mức tác động nội bộ của hệ thống AI.

### @vox304
- Việc đã làm:
- Điều học được:
