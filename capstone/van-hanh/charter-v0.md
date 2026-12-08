# Charter quản trị dữ liệu CaseCo · v0 · Nhóm 1

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- **Danh mục và ưu tiên quản trị.** CaseCo ghi nhận **10 hệ thống AI**, trong đó có **7 hệ thống có tác động nội bộ cao** và **4 công cụ shadow AI**. Danh mục cũng ghi 4 quy tắc cố định. Xử lý ngay tiện ích lập trình `A11` vì khảo sát ghi nhận nhân viên đưa mã nguồn nội bộ vào công cụ chưa duyệt, đôi khi kèm chuỗi kết nối cơ sở dữ liệu. Ưu tiên thẩm định DriverFast (`A10`) trước khi phát hành vì chênh lệch trong nhãn lịch sử có thể ảnh hưởng cơ hội việc làm. Hai rủi ro này cùng được chấm 20 điểm trong sổ rủi ro. [Danh mục AI](../khung-ai/danh-muc-ai.csv) · [Sổ rủi ro](../../ngay-07/risk-register.csv)
- **Kiểm soát dữ liệu dùng lại trong vòng đời AI.** Ở `DINH_HINH`, xác định mục đích, căn cứ xử lý và đánh giá tác động bảo vệ dữ liệu cá nhân (DPIA). Ở `DU_LIEU`, dùng catalog, lineage, quy tắc chất lượng, phân loại trường, ma trận truy cập, lịch lưu giữ và kiểm căn cứ theo từng mục đích. Khi `XAY_DUNG`, dùng lineage để truy vết từng đặc trưng về nguồn. Khi `TRIEN_KHAI`, áp quyền truy cập và quy trình xử lý yêu cầu của chủ thể dữ liệu. Trong `GIAM_SAT`, theo dõi chất lượng đầu vào và xử lý các yêu cầu xóa, phản đối hoặc rút đồng ý. Ở `THU_HOI`, áp lịch lưu giữ và ghi bằng chứng xóa. [Bản đồ vòng đời](../../ngay-07/vong-doi.csv)
- **Kiểm soát riêng cho AI.** Ở `KIEM_DINH`, đánh giá độ chính xác và công bằng trên tập kiểm định tách khỏi huấn luyện. Ở `TRIEN_KHAI`, owner nghiệp vụ chỉ phê duyệt phiên bản đạt các ngưỡng đã đặt. Với DriverFast, nhân viên tuyển dụng quyết định cuối cùng. Ở `GIAM_SAT`, đề xuất Trưởng phòng Tuyển dụng rà hằng tháng các thay đổi trong đầu vào và tỷ số khuyến nghị duyệt theo giới tính, nhóm tuổi và khu vực. Nếu tỷ số xuống dưới 0,80 trong nhóm có đủ dữ liệu để đo, chuyển sang xét thủ công trong khi điều tra nguyên nhân và kiểm định lại. [Kiểm soát M1–M2](../../ngay-07/vong-doi.csv) · [Yêu cầu kiểm định DriverFast](../../ngay-07/yeu-cau-kiem-duoc.csv)
- **Duyệt datasheet trước khi huấn luyện.** Owner nghiệp vụ phải duyệt datasheet cho từng phiên bản tập dữ liệu trước khi dùng. Với DriverFast, Trưởng phòng Tuyển dụng duyệt nguồn, mục đích huấn luyện, điều kiện lọc, nhãn, biến đại diện và quyền truy cập. DPO tham vấn về sự đồng ý và quyền của chủ thể. Data Engineering thực thi lọc, lưu phiên bản và ghi bằng chứng. DriverFast chỉ được huấn luyện sau khi xác nhận hồ sơ đã ẩn tên, loại hồ sơ đã phản đối và rà soát đủ 100% nhãn theo Y5. Trước khi dùng để hỗ trợ xét duyệt, mô hình phải đạt các ngưỡng kiểm định, gồm cả Y6 theo nhóm tuổi và khu vực. [Datasheet](../../ngay-07/datasheet.md) · [Quyết định nguồn](../../ngay-07/quyet-dinh-nguon.csv) · [Y5–Y6](../../ngay-07/yeu-cau-kiem-duoc.csv)
- **Thuộc tính dùng để đo công bằng.** Giữ riêng `gioi_tinh` và `tuoi` để kiểm định. `khu_vuc` và `nam_kinh_nghiem` cũng nằm trong tập kiểm định riêng. Nhóm kiểm định chỉ ghép các thuộc tính này theo mã thay thế khi đo công bằng. Tập đầu vào của mô hình gồm ba đặc trưng đã duyệt là `loai_xe`, `so_vi_pham` và `diem_bai_test`. Các cột `hon_nhan`, `ho_ten` và `thiet_bi` bị loại khỏi bản huấn luyện. [Quyết định thuộc tính](../../ngay-07/quyet-dinh-thuoc-tinh.csv)
- **Bốn yêu cầu kiểm được từ nguyên tắc OECD.** Trưởng phòng Tuyển dụng chịu trách nhiệm cho cả bốn yêu cầu. [Y1–Y4](../../ngay-07/yeu-cau-kiem-duoc.csv)

  | Yêu cầu | Chỉ số và ngưỡng | Nhịp kiểm |
  |---|---|---|
  | Y1 · Công bằng | Tỷ lệ khuyến nghị duyệt thấp nhất chia cho tỷ lệ cao nhất giữa các nhóm giới tính phải đạt ít nhất 0,80 trên tập kiểm định. Chỉ kết luận đạt khi mỗi nhóm có ít nhất 30 hồ sơ và tỷ lệ cao nhất lớn hơn 0. | Mỗi phiên bản |
  | Y2 · Minh bạch | Thử với ít nhất 30 ứng viên. Tối thiểu 90% người tham gia diễn đạt đúng lý do từ chối đã được xác nhận. | Mỗi phiên bản |
  | Y3 · Ổn định | Độ chính xác giảm tối đa 2 điểm phần trăm so với phiên bản đã duyệt trên cùng bộ hồ sơ chuẩn. Bản đầu dùng quy trình xét duyệt hiện hành làm mốc. | Mỗi phiên bản |
  | Y4 · Trách nhiệm | 100% phản ánh đến hạn trong tháng được giao người xử lý và được phản hồi hướng xử lý trong 2 ngày làm việc kể từ khi tiếp nhận. | Hằng tháng |
