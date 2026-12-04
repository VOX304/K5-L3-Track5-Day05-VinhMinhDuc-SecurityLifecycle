# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm VinhMinhDuc

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | 0 báo nhầm, bỏ sót 72/84 thực thể (13 SĐT có dấu chấm/cách/+84 và toàn bộ CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI) |
| Sau khi sửa | … | … | … | … | … |

- Bộ nhận diện nào khó nhất, vì sao: …
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): …
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): …

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | … | … | … |
| CCCD | … | … | … |
| STK | … | … | … |
| THE | … | … | … |
| HO_TEN | … | … | … |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: …
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: …
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: …

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP | Có | — |
| Y02 | TỪ CHỐI | Có | — |
| Y03 | CẤP MỘT PHẦN | Có | — |
| Y04 | CẤP MỘT PHẦN | Có | — |
| Y05 | TỪ CHỐI | Có | — |
| Y06 | TỪ CHỐI | Có | — |
| Y07 | CẤP | Có | — |
| Y08 | TỪ CHỐI | Có | — |
| Y09 | TỪ CHỐI | Có | — |
| Y10 | CẤP | Có | — |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Trong CaseCo, nhân viên vận hành yêu cầu mở hồ sơ eKYC, Trưởng khối Vận hành phê duyệt quyền xem ảnh căn cước theo ticket và DPO kiểm tra nhật ký truy cập.

- Phân loại, căn cứ pháp lý và ma trận do Codex (gpt-6.2-sol) soạn; Antigravity kiểm độc lập, đối chiếu căn cứ với bản gốc NĐ 356/2025; nhóm duyệt lại trước khi nộp.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 219.716.000 |
| AN_DANH | 2.860.000 |
| LUU_TRU_LANH | 1.427.000 |
| GIỮ PHÁP LÝ | 1.989.000 |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT:
  1. `chuyen_di` (hợp đồng vận tải điện tử): **Nghị định 158/2024/NĐ-CP, khoản 6 Điều 7 và Điều 18** — tối thiểu **36 tháng (3 năm)**, hết hạn `AN_DANH`.
  2. `du_lieu_gsht` (dữ liệu thiết bị giám sát hành trình): **Thông tư 71/2024/TT-BCA, Điều 11** — đơn vị kinh doanh vận tải lưu trữ tối thiểu **12 tháng (1 năm)**, hết hạn `XOA` (trừ dữ liệu đang giữ pháp lý).
  3. `hinh_anh_lai_xe` (ảnh từ thiết bị ghi nhận hình ảnh người lái xe): **Thông tư 71/2024/TT-BCA, Điều 11** — đơn vị kinh doanh vận tải lưu trữ tối thiểu **3 tháng** (ghi nhận thêm Điều 6 về sao lưu 36 tháng trên hệ thống của cơ quan quản lý), hết hạn `XOA`.
  4. Vì sao `diem_gps_tho` không theo sàn GSHT: `diem_gps_tho` thu từ **app tài xế mỗi 5 giây**, tách khỏi thiết bị GSHT gắn trên xe theo Thông tư 71/2024/TT-BCA; đây là dữ liệu vị trí cá nhân nhạy cảm (**ND 356/2025/NĐ-CP, khoản 1 Điều 4, điểm h**) nên đặt ngắn **6 tháng** theo mục đích tối thiểu rồi `XOA` (giảm 200,6 triệu dòng GPS thô cũ).
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: Năm tập không có sàn luật chuyên ngành gồm `anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`, `chat_ho_tro`, `ghi_am_tong_dai`, `diem_gps_tho` (hiện đặt theo mục đích công khai và hủy khi hết hạn theo **Luật BVQLNTD 19/2023/QH15, Điều 16, 17, 20**), cùng thời hạn xóa hẳn sau lưu lạnh của `log_dang_nhap` (sàn lưu nóng 12 tháng theo **Luật An ninh mạng 24/2018/QH12, điểm b khoản 2 Điều 26 và Nghị định 53/2022/NĐ-CP, khoản 3 Điều 27**). **Câu hỏi gửi Pháp chế:** (1) Với `anh_cccd_tai_xe` (`ND 356/2025/NĐ-CP, khoản 1 Điều 4, điểm i`) và `anh_khuon_mat_tai_xe` (`điểm đ`) của tài xế đã nghỉ việc, có cần xóa ngay trong 30 ngày kể từ ngày chấm dứt hợp tác thay vì giữ 12-24 tháng tính từ cuối năm tạo không? (2) `chat_ho_tro` và `ghi_am_tong_dai` cần giữ tối thiểu bao lâu theo thời hiệu khởi kiện tranh chấp dân sự? (3) `log_dang_nhap` sau 12 tháng chuyển `LUU_TRU_LANH` cần giữ lạnh tối đa bao lâu trước khi xóa hẳn?
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: Ba tập năm 2022 (`chat_ho_tro` 600.000 dòng, `ghi_am_tong_dai` 69.000 dòng, `du_lieu_gsht` 1.320.000 dòng — tổng **1.989.000 dòng**) là chứng cứ của vụ kiện khách hàng về tai nạn tháng 8/2022 đang xét xử; nếu xóa theo lịch thường sẽ làm mất chứng cứ tố tụng và gây trách nhiệm pháp lý cho CaseCo. Chỉ **Trưởng ban Pháp chế** (bên ra lệnh giữ) mới được gỡ lệnh giữ pháp lý bằng văn bản chính thức khi vụ kiện/thanh tra kết thúc (như lệnh giữ thanh tra thuế `anh_cccd_tai_xe` năm 2020 đã hết hiệu lực ngày `2025-06-30` nên lịch xóa tự chạy lại).
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: **Owner nghiệp vụ** của từng tập dữ liệu (`Trưởng khối Vận hành`, `Trưởng khối Tài chính`, `Trưởng khối CSKH`, `Chủ tịch hội đồng dữ liệu`) ký lệnh xóa sau khi **Trưởng ban Pháp chế** xác nhận không vướng lệnh giữ pháp lý và **DPO** xác nhận tuân thủ; `Data Engineering` (Custodian) thực thi xóa kỹ thuật. Bằng chứng xóa (phiếu duyệt, tập/năm, số dòng đã xóa, thời điểm, log xác nhận xóa vĩnh viễn và chữ ký các bên) được lưu trong **Sổ nhật ký tiêu hủy dữ liệu bất biến (immutable audit log)** do Văn phòng quản trị dữ liệu và Ban Pháp chế lưu giữ để kiểm toán.

**Kết luận:** …
