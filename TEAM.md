# TEAM · Track 5 · Day 05

- **Tên nhóm:** VinhMinhDuc (K5-L3-Track5-Day05-VinhMinhDuc-SecurityLifecycle)
- **Lớp:** K5 · L3 · Track 5 (Data and AI Governance)
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi:** Cập nhật khi giảng viên phân cặp buổi chiều

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | VOX304 | | | Luồng A: `ngay-05/phan-loai-truong.csv` (20 trường), `ngay-05/ma-tran-truy-cap.csv` (16 ô), chạy `kiem_truy_cap.py`, chạy `labkit` và push tổng hợp cuối |
| 2 | dpduc313 | | | Luồng B: `ngay-05/nhan-dien.json` (sửa SDT, thêm CCCD, BIEN_SO, STK, THE), `ngay-05/chinh-sach-che.json`, chạy `quet_pii.py --tap kiem --che` |
| 3 | vinhnk2753-blip | | | Luồng C: tra 5 sàn luật, hoàn thiện `ngay-05/lich-luu-giu.csv` (10 tập), chạy `kiem_luu_giu.py`, ghép `ngay-05/lab-5.md` và viết `TEAM.md` |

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

- Việc đã làm: Tra cứu 5 sàn luật lưu giữ (Nghị định 174/2016/NĐ-CP Điều 13, Nghị định 158/2024/NĐ-CP khoản 6 Điều 7 & Điều 18, Thông tư 71/2024/TT-BCA Điều 11, Luật An ninh mạng 24/2018/QH12 điểm b khoản 2 Điều 26 & Nghị định 53/2022/NĐ-CP khoản 3 Điều 27), hoàn thiện `ngay-05/lich-luu-giu.csv` cho 10 tập dữ liệu, chạy `scripts/kiem_luu_giu.py`, hoàn thiện Chặng 4 và khung ghép `ngay-05/lab-5.md` cùng `TEAM.md`.
- Điều học được: Phân biệt rõ dữ liệu có sàn luật vận tải (`du_lieu_gsht` 12 tháng, `hinh_anh_lai_xe` 3 tháng) với dữ liệu thu từ app tài xế (`diem_gps_tho` là vị trí nhạy cảm nên xóa sớm sau 6 tháng), và luôn đặt lệnh giữ pháp lý (`legal hold`) lên trên mọi lịch xóa định kỳ.

### @VOX304

- Việc đã làm: Luồng A — phân loại 20 trường (`ngay-05/phan-loai-truong.csv`), ma trận truy cập 4 vai trò × 4 lớp (`ngay-05/ma-tran-truy-cap.csv`), chạy `scripts/kiem_truy_cap.py` và rà soát `labkit`.
- Điều học được: (Minh cập nhật sau khi hoàn thành Luồng A)

### @dpduc313

- Việc đã làm: Luồng B — xây dựng bộ nhận diện PII (`ngay-05/nhan-dien.json`), chính sách che (`ngay-05/chinh-sach-che.json`) và chạy `scripts/quet_pii.py --tap kiem --che`.
- Điều học được: (Đức cập nhật sau khi hoàn thành Luồng B)
