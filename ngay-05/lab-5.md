# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm VinhMinhDuc

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | 0 báo nhầm, bỏ sót 72/84 thực thể (13 SĐT có dấu chấm/cách/+84 và toàn bộ CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI) |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE (6 loại tính điểm, đều đạt F1 = 1.00) + HO_TEN, DIA_CHI (điểm gốc 0.45, không làm tụt 6 loại chính) | 1.00 | 1.00 | 1.00 | 0 báo nhầm trên tập dev (đã loại sạch bẫy mã chuyến `CX48`, hotline `1900 6868`, mã giao dịch 16 số, đơn khiếu nại 12 số đầu 0, cước `106.000đ` và tên đường) |

- Bộ nhận diện nào khó nhất, vì sao: Trong 6 loại bắt buộc, `STK` và `CCCD` là khó nhất vì chuỗi 10–14 chữ số dễ nhầm lẫn giữa số tài khoản, đơn khiếu nại 12 số bắt đầu bằng `0` (dù qua kiểm tra mã tỉnh như `017`, `053`) và số điện thoại 10 số; do đó phải đặt điểm gốc thấp hơn ngưỡng (`0.20` cho `STK`, `0.35` cho `CCCD`), dùng từ ngữ cảnh kéo lên kết hợp `loai_tru` và `ma_tinh_cccd`. Với `THE` 16 số, kết hợp `kiem_tra = "luhn"` (điểm gốc `0.75`, cộng ngữ cảnh `0.20`) và `loai_tru: ["mã giao dịch"]` giúp chặn hoàn toàn mã giao dịch 16 số. Ở 2 loại mở rộng, `HO_TEN` khó vì dễ đụng tên đường nên phải bật sau khi chốt 6 loại chính, đặt điểm gốc `0.45` và cửa sổ 15 ký tự để không bị chữ `"số "`/`"phố "` ở địa chỉ chặn nhầm.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Khi che chat trước khi giao phân tích, nhóm chấp nhận đánh đổi theo hướng ưu tiên **recall cao** (chấp nhận báo nhầm hiếm gặp, ví dụ một chuỗi số điện thoại không thuộc khách hàng hoặc tên riêng trùng họ Việt Nam) thay vì bỏ sót; vì một báo nhầm chỉ che thừa một mã không ảnh hưởng phân tích chủ đề, còn một lần bỏ sót làm lộ thẳng `CCCD`, `STK` hoặc `THE` nhạy cảm ra ngoài.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Antigravity AI gợi ý bộ mẫu regex định dạng Việt Nam ban đầu; nhóm kiểm thử trực tiếp trên `du-lieu/chat_dev.csv`, hạ điểm gốc `THE` xuống `0.75` (`them = 0.20`) để mọi chuỗi trượt `luhn` luôn rớt dưới ngưỡng `0.50`, đặt điểm gốc `HO_TEN`/`DIA_CHI` bằng `0.45` (`<= 0.50`) và kiểm tra xác nhận cả 6 loại bắt buộc giữ nguyên `F1 = 1.00`, đồng thời rà mẫu `ket-qua/chat_kiem_da_che.csv`.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu / Nhóm phân tích chất lượng dịch vụ | Cần nối bảng chat hỗ trợ với lịch sử chuyến đi theo cùng khách hàng mà không thấy SĐT gốc; đồng bộ với ma trận `nha_khoa_hoc_du_lieu × MAT = TOKEN` và chỉ dùng `token` cho đúng trường cần nối. |
| CCCD | `xoa` | Nhà khoa học dữ liệu / Nhóm phân tích chất lượng dịch vụ | Thuộc lớp `HAN_CHE` có rủi ro mạo danh cao, không dùng để nối bảng phân tích chat nên xóa hoàn toàn giá trị gốc. |
| STK | `xoa` | Nhà khoa học dữ liệu / Nhóm phân tích chất lượng dịch vụ | Dữ liệu tài chính nhạy cảm (`NĐ 356/2025/NĐ-CP, khoản 1 Điều 4, điểm k`), không cần cho phân tích chủ đề khiếu nại nên xóa hoàn toàn. |
| THE | `che:4` | Nhà khoa học dữ liệu / Nhóm đối soát khiếu nại thanh toán | Giữ 4 số cuối (`**** **** **** 4802`) để đối chiếu khiếu nại trừ tiền hai lần mà không làm lộ 12 số đầu của thẻ. |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu / Nhóm phân tích chất lượng dịch vụ | Giữ cấu trúc câu để phân loại chủ đề phản ánh (khách hay tài xế) nhưng không lộ danh tính cá nhân. |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: Toán tử **`token`** (HMAC-SHA256 với khóa bí mật `CASECO_KHOA_TOKEN` sau khi chuẩn hóa SĐT về đầu `0`) làm được vì cùng một số điện thoại ở hai bảng luôn sinh ra cùng một mã `TK_SDT_...` ổn định để `JOIN`. Toán tử `thay:<SDT>` không làm được vì biến mọi số điện thoại khác nhau thành cùng chuỗi `<SDT>`, làm mất khả năng phân biệt từng khách. Do token tất định cho phép liên kết chéo giữa các tập dữ liệu nên dữ liệu đã token hóa vẫn là dữ liệu cá nhân giả danh; vì vậy nhóm **chỉ dùng `token` cho đúng `SDT`** (trường thật sự cần nối), không token hóa `CCCD` hay `STK`.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Khóa `CASECO_KHOA_TOKEN` do **Data Engineering (Custodian)** lưu và luân chuyển trong kho bí mật (KMS/Secrets Manager) dưới sự giám sát của **DPO** — tách biệt hoàn toàn với Nhà khoa học dữ liệu (người nhận bản đã che không bao giờ được tiếp cận khóa hay bảng ánh xạ). Nhân viên tổng đài mặc định làm việc trên bản che (`CHE` với điều kiện `co_ticket;trong_ca` theo ma trận), và chỉ được phép mở số điện thoại thật (`DAY_DU`) khi **khách hàng đang mở yêu cầu hỗ trợ (`co_ticket`) trong ca trực (`trong_ca`) cần gọi lại xử lý khẩn cấp** có ghi nhật ký truy cập.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: **Không được dán vào trợ lý AI công cộng.** Dù đã xóa `CCCD`/`STK` và che `THE`, bản `chat_kiem_da_che.csv` vẫn chứa `TK_SDT_...` là **dữ liệu cá nhân đã giả danh** (có thể liên kết nhiều phiên chat của cùng một khách nếu kết hợp dữ liệu bổ sung), 4 số cuối thẻ và nội dung khiếu nại nghiệp vụ thuộc lớp `MAT`/`NOI_BO` (không thuộc `CONG_KHAI`). Chỉ được xử lý trên hạ tầng nội bộ hoặc AI doanh nghiệp có cam kết không huấn luyện được DPO duyệt.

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
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: **Owner nghiệp vụ** của từng tập dữ liệu (`Trưởng khối Vận hành`, `Trưởng khối Tài chính`, `Trưởng khối Chăm sóc khách hàng`, `Chủ tịch hội đồng dữ liệu`) ký lệnh xóa sau khi **Trưởng ban Pháp chế** xác nhận không vướng lệnh giữ pháp lý và **DPO** xác nhận tuân thủ; `Data Engineering` (Custodian) thực thi xóa kỹ thuật. Bằng chứng xóa (phiếu duyệt, tập/năm, số dòng đã xóa, thời điểm, log xác nhận xóa vĩnh viễn và chữ ký các bên) được lưu trong **Sổ nhật ký tiêu hủy dữ liệu bất biến (immutable audit log)** do Văn phòng quản trị dữ liệu và Ban Pháp chế lưu giữ để kiểm toán.

**Kết luận:** Mã hóa đơn thuần không giải quyết được bài toán quyền riêng tư vì người có quyền đọc vẫn giải mã được giá trị gốc; bảo vệ dữ liệu trọn vòng đời đòi hỏi kết hợp đồng bộ bốn lớp phòng thủ: (1) **phân loại 20 trường theo 4 lớp nội bộ và sàn pháp lý NĐ 356/2025/NĐ-CP**, (2) **nhận diện và che/token hóa theo đúng người nhận** (F1 = 1.00 trên tập dev, chỉ `token` cho `SDT` cần nối và tách khóa khỏi người nhận), (3) **ma trận truy cập RBAC + ABAC mặc định từ chối và tách nhiệm vụ**, và (4) **lịch lưu giữ đúng 5 sàn luật kèm tôn trọng lệnh giữ pháp lý** (xóa 219,7 triệu dòng quá hạn, bảo toàn 1,989 triệu dòng chứng cứ vụ kiện 8/2022).
