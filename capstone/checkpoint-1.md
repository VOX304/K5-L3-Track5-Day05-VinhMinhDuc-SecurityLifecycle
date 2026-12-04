# Checkpoint 1 · Data Governance Charter · Nhóm VinhMinhDuc

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | `capstone/van-hanh/charter-v0.md#vai-tro` (kế thừa RACI Ngày 2 và bộ chức danh Ngày 5) | Bảng RACI có đúng một `A` là chức danh nghiệp vụ cho mỗi quyết định, tách bạch hoàn toàn Owner nghiệp vụ khỏi Custodian `Data Engineering`. |
| Glossary và catalog (Ngày 3) | `capstone/van-hanh/charter-v0.md#glossary--catalog` (kế thừa Catalog Ngày 3) | Đủ 3 thuật ngữ cốt lõi có sự kiện, khoảng thời gian, nguồn bảng/cột và 7 bảng catalog có owner, mô tả đã duyệt và nhãn DLCN đồng bộ với Ngày 5. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | `capstone/van-hanh/charter-v0.md#lineage-va-chat-luong-du-lieu` và fork Ngày 4 `vinhnk2753-blip/K5-L3-Track5-DAY04-2A202603390-NguyenKhanhVinh-DataQuality` (`dq_rules.sql`, `sla.csv`, `lineage-cot.md`, `hop-dong-chat-luong.md`) | Đủ 13 quy tắc SQLite chạy được (bắt 13/13 loại lỗi tuần 48, 0 báo động giả trên bản sạch), SLA 3 mức theo giờ, 24 cạnh lineage OpenLineage và hợp đồng 6 cột ODCS. |
| Phân loại trường (Ngày 5) | `ngay-05/phan-loai-truong.csv` | Đủ 20 trường theo 4 lớp nội bộ và NĐ 356/2025/NĐ-CP Điều 3–4, mọi trường nhạy cảm đều ghi rõ điều/điểm và xếp `HAN_CHE`, ghi cụ thể câu hỏi gửi Pháp chế cho các trường giáp ranh. |
| Ma trận truy cập (Ngày 5) | `ngay-05/ma-tran-truy-cap.csv` và `ngay-05/lab-5.md` | Đủ 4 vai trò × 4 lớp theo mặc định từ chối, có điều kiện ABAC (`co_ticket`, `trong_ca`) cho `MAT` và `HAN_CHE`, bảo vệ nhất quán 10 yêu cầu `Y01–Y10` và nêu rõ tách nhiệm vụ. |
| Lịch lưu giữ (Ngày 5) | `ngay-05/lich-luu-giu.csv` và `ngay-05/lab-5.md` | Đủ 10 tập dữ liệu đạt 5 sàn luật (NĐ 174/2016, NĐ 158/2024, TT 71/2024, Luật ANM 24/2018 & NĐ 53/2022), tách riêng `diem_gps_tho` 6 tháng khỏi GSHT và bảo toàn 1.989.000 dòng đang giữ pháp lý vụ kiện 8/2022. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Tài chính | Trưởng khối Tài chính | Trưởng khối Tài chính | Trưởng khối Tài chính | Khớp |
| trang_thai | Trưởng khối Vận hành | Trưởng khối Vận hành | Trưởng khối Vận hành | Trưởng khối Vận hành *(owner `chuyen_di.diem_don_vi_do_kinh_do`; riêng `lich_su_chuyen` liên khối giao Chủ tịch hội đồng dữ liệu)* | Khớp |
| tai_xe_id / hồ sơ tài xế | Trưởng khối Vận hành | Trưởng nhóm Quản lý tài xế *(thuộc Khối Vận hành)* | Trưởng nhóm Quản lý tài xế *(thuộc Khối Vận hành)* | Trưởng khối Vận hành *(6 trường hồ sơ tài xế; riêng `so_tai_khoan_ngan_hang` thuộc Trưởng khối Tài chính)* | Lệch cấp chức danh Ngày 3–4 vs Ngày 5 — đã thống nhất chuẩn hóa về `Trưởng khối Vận hành` trong Charter Checkpoint 1 và ghi kế hoạch đồng bộ ngược lại `owners.md` ở Ngày 12 |

## Điểm yếu nhất nhóm tự thấy

1. **Còn điểm lệch nhỏ về độ chi tiết chức danh Owner hồ sơ tài xế giữa Ngày 3–4 (`Trưởng nhóm Quản lý tài xế`) và Ngày 5 (`Trưởng khối Vận hành`)** cùng nhiều câu hỏi giáp ranh pháp lý (như `lich_su_chuyen`, `so_the_token`, `so_the_4_so_cuoi`, `so_tai_khoan_ngan_hang` và thời hạn xóa ảnh CCCD/khuôn mặt sau khi tài xế nghỉ việc) đang chờ Pháp chế chốt bằng văn bản — **Cách sửa:** chốt biên bản tham vấn Pháp chế trước Ngày 6, cập nhật thống nhất một bảng RACI chuẩn duy nhất cho toàn bộ hồ sơ từ Ngày 2–5 và bổ sung trigger xóa theo sự kiện tài xế nghỉ việc thay vì chỉ tính từ `cuoi_nam_tao`.
2. **Mức độ chặt của ma trận truy cập (`Y04` cấp một phần, `Y05` từ chối marketing trên lớp `MAT`) có thể gây tắc quy trình nghiệp vụ thực tế** nếu chưa tách bảng/view riêng cho danh sách email đã có `dong_y_tiep_thi = true` và chưa có luồng duyệt ticket cho `lich_su_chuyen` dạng token hóa — **Cách sửa:** tạo view cấp cột chỉ chứa các khách đã đồng ý tiếp thị (`dong_y_tiep_thi = true`) và chuẩn hóa quy trình cấp quyền có điều kiện cho nhóm Marketing/Khoa học dữ liệu ở giai đoạn triển khai sau Checkpoint 1.
3. **Các kiểm soát bảo mật và vòng đời hiện mới ở mức file cấu hình và script lab**, chưa tích hợp vào KMS/IAM vận hành tự động và chưa hoàn thiện mục `Bảo vệ dữ liệu cá nhân` (quyền chủ thể dữ liệu, DPIA) — **Cách sửa:** bổ sung mục `Bảo vệ dữ liệu cá nhân` ở Ngày 6 và lập lộ trình đưa `dq_rules.sql`, chính sách che/token và lệnh xóa bất biến vào hệ thống thật trước Ngày 12.
