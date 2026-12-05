# TEAM · Track 5 · Day 05

- **Tên nhóm:** VinhMinhDuc (K5-L3-Track5-Day05-VinhMinhDuc-SecurityLifecycle)
- **Lớp:** K5 · L3 · Track 5 (Data and AI Governance)
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi:** Cập nhật theo phân cặp chấm chéo trên lớp

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | VOX304 | | | Luồng A: `ngay-05/phan-loai-truong.csv` (20 trường), `ngay-05/ma-tran-truy-cap.csv` (16 ô), chạy `kiem_truy_cap.py`, gộp PR và soát `labkit` |
| 2 | dpduc313 | | | Luồng B: `ngay-05/nhan-dien.json` (6 loại bắt buộc + 2 loại mở rộng), `ngay-05/chinh-sach-che.json`, chạy `quet_pii.py --tap kiem --che` |
| 3 | vinhnk2753-blip | | | Luồng C: tra 5 sàn luật, hoàn thiện `ngay-05/lich-luu-giu.csv` (10 tập), chạy `kiem_luu_giu.py`, ghép `ngay-05/lab-5.md`, viết `TEAM.md` và hoàn thiện Checkpoint 1 (`charter-v0.md`, `checkpoint-1.md`) |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | VOX304 | vinhnk2753-blip | dpduc313 |
| Chu trình 2 · truy cập | dpduc313 | VOX304 | vinhnk2753-blip |
| Chu trình 3 · bảo vệ và vòng đời | vinhnk2753-blip | dpduc313 | VOX304 |
| Lab 5 | VOX304, dpduc313, vinhnk2753-blip | vinhnk2753-blip | VOX304, dpduc313, vinhnk2753-blip |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @vinhnk2753-blip

- Việc đã làm: Tra cứu 5 sàn luật lưu giữ (Nghị định 174/2016/NĐ-CP Điều 13, Nghị định 158/2024/NĐ-CP khoản 6 Điều 7 & Điều 18, Thông tư 71/2024/TT-BCA Điều 11, Luật An ninh mạng 24/2018/QH12 điểm b khoản 2 Điều 26 & Nghị định 53/2022/NĐ-CP khoản 3 Điều 27), hoàn thiện `ngay-05/lich-luu-giu.csv` cho 10 tập dữ liệu, chạy `scripts/kiem_luu_giu.py`, hoàn thiện Luồng B (`nhan-dien.json`, `chinh-sach-che.json`, `chat_kiem_da_che.csv`), ghép trọn bộ `ngay-05/lab-5.md`, `TEAM.md`, và hoàn thiện Checkpoint 1 (`capstone/van-hanh/charter-v0.md`, `capstone/checkpoint-1.md`).
- Điều học được: Phân biệt rõ dữ liệu có sàn luật vận tải (`du_lieu_gsht` 12 tháng, `hinh_anh_lai_xe` 3 tháng) với dữ liệu thu từ app tài xế (`diem_gps_tho` là vị trí nhạy cảm nên xóa sớm sau 6 tháng), luôn đặt lệnh giữ pháp lý lên trên lịch xóa định kỳ, và soát chéo đồng nhất chức danh owner xuyên suốt từ Ngày 2 đến Ngày 5.

### @VOX304

- Việc đã làm: Luồng A — phân loại 20 trường (`ngay-05/phan-loai-truong.csv`) đối chiếu bản gốc NĐ 356/2025/NĐ-CP, xây dựng ma trận truy cập 4 vai trò × 4 lớp (`ngay-05/ma-tran-truy-cap.csv`), chạy `scripts/kiem_truy_cap.py`, hoàn thiện Chặng 3 trong `lab-5.md` và gộp PR #18.
- Điều học được: Phân loại pháp lý chỉ là mức sàn (trường cơ bản có rủi ro cao như `so_cccd`, `lich_su_chuyen` vẫn cần nâng lên `HAN_CHE`), và kết hợp điều kiện ABAC (`co_ticket`, `trong_ca`) cùng danh sách mục đích giúp chặn truy cập ngoài ca hoặc sai mục đích ngay cả khi đúng vai trò.

### @dpduc313

- Việc đã làm: dựng bộ nhận diện 8 loại và chính sách che của Luồng B ở bản làm việc riêng, rồi đo tác dụng của từng cơ chế chống bẫy bằng cách bỏ ra từng cái và chạy lại `scripts/quet_pii.py`. Bản được gộp vào `main` là bản Vinh hoàn thiện; mình đối chiếu hai bản trên tập kiểm 180 tin và xác nhận sáu loại tính điểm cho **đúng cùng một tập phát hiện** (BIEN_SO 24, CCCD 23, EMAIL 31, SDT 47, STK 19, THE 13 — lệch 0 span), bản trên `main` bắt thêm 26 họ tên ở loại không tính điểm.
- Điều học được: cơ chế trông chặt chẽ nhất về thuật toán không phải cơ chế đang bảo vệ dữ liệu. Bỏ `kiem_tra: ma_tinh_cccd` ra khỏi bản đã nộp **không đổi một phát hiện nào** trên tập kiểm, vì các số đơn khiếu nại trong dữ liệu đều mở đầu bằng mã tỉnh hợp lệ; với THE thì bỏ riêng `luhn` hoặc riêng `loai_tru` cũng không đổi gì, phải bỏ **cả hai** mới có 9 mã giao dịch 16 số lọt qua. Chỗ không ai đoán trước được nằm ở `loai_tru` của SDT: bỏ nó ra thì 2 số căn cước trên tập kiểm bị nhận thành số điện thoại, và vì chính sách che cho SDT là `token`, số căn cước lẽ ra phải `xoa` lại biến thành khóa nối bảng `TK_SDT_…` giao cho nhà khoa học dữ liệu. Một từ thiếu trong danh sách loại trừ đổi một phép xóa thành một khóa nối.
