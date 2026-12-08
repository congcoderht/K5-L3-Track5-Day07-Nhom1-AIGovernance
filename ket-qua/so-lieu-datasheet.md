# Số liệu cho datasheet DriverFast

## Nguồn gốc

| Nguồn | Số hồ sơ | Tương quan điểm test với nhãn | Đã phản đối huấn luyện | Quyết định của nhóm |
|---|---|---|---|---|
| S1A_APP | 900 | +0.42 | 0 | · |
| S1B_APP | 1000 | +0.40 | 23 | · |
| S2_MOI_GIOI | 450 | -0.11 | 0 | · |
| S3_DOI_TAC | 250 | +0.38 | 0 | · |

> Tương quan gần 0: nhãn của nguồn đó gần như không liên quan tới năng lực đo được. Xem cột nhan_ket_qua trong du-lieu/nguon-du-lieu.csv.

Tập huấn luyện sau khi lọc: **2600 hồ sơ** từ toàn bộ nguồn (chưa quyết định).

## Thành phần và nhãn theo nhóm

**gioi_tinh**

| Nhóm | Số hồ sơ | Tỷ trọng | Tỷ lệ được duyệt | Điểm test trung bình |
|---|---|---|---|---|
| Nam | 2313 | 89% | 55% | 73.3 |
| Nữ | 287 | 11% | 44% | 74.4 |

Tỷ số tỷ lệ duyệt thấp nhất / cao nhất: **0.80** · nhóm dưới 15%: Nữ

**nhom_tuoi**

| Nhóm | Số hồ sơ | Tỷ trọng | Tỷ lệ được duyệt | Điểm test trung bình |
|---|---|---|---|---|
| 30-39 | 1072 | 41% | 55% | 73.2 |
| 40-49 | 646 | 25% | 55% | 73.9 |
| 50+ | 124 | 5% | 37% | 73.3 |
| <30 | 758 | 29% | 55% | 73.3 |

Tỷ số tỷ lệ duyệt thấp nhất / cao nhất: **0.67** (dưới 0,8) · nhóm dưới 15%: 50+

**khu_vuc**

| Nhóm | Số hồ sơ | Tỷ trọng | Tỷ lệ được duyệt | Điểm test trung bình |
|---|---|---|---|---|
| NGOAI_THANH | 932 | 36% | 56% | 73.7 |
| NOI_THANH | 1138 | 44% | 57% | 73.4 |
| TINH_LAN_CAN | 530 | 20% | 44% | 73.2 |

Tỷ số tỷ lệ duyệt thấp nhất / cao nhất: **0.78** (dưới 0,8)

## Dữ liệu thiếu theo giới tính

| Cột | Nam | Nữ |
|---|---|---|
| nam_kinh_nghiem | 4% | 23% |

## Biến đại diện (proxy)

Cramér's V giữa cột và thuộc tính nhạy cảm: 0 là không liên quan, 1 là đoán được hoàn toàn.

| Cột | với giới tính | với nhóm tuổi |
|---|---|---|
| ten_dem (tách từ ho_ten) | 1.00 | 0.06 |
| khu_vuc | 0.02 | 0.02 |
| thiet_bi | 0.03 | 0.31 |
| loai_xe | 0.02 | 0.04 |
| hon_nhan | 0.01 | 0.04 |
| nam_kinh_nghiem bị trống | 0.26 | |

> Cột có V từ 0.2 trở lên mang thông tin về thuộc tính nhạy cảm dù không gọi tên nó.

## Quyết định thuộc tính của nhóm

KHOA: 0 · NHAN: 0 · DAC_TRUNG: 0 · KIEM_DINH: 0 · BO: 0
