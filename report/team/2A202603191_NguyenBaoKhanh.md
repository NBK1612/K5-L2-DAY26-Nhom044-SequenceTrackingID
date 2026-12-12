# Báo cáo cá nhân — Nguyễn Bảo Khánh - 2A202603191

## 1. Thông tin thành viên

- Họ tên: Nguyễn Bảo Khánh
- MSSV: 2A202603191
- Email: NBK1612@users.noreply.github.com
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Quản lý repo fork công khai của nhóm, thiết lập khung thư mục ban đầu (`TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`).
- Gán cuboid (Phase 1) và gộp Track, cấp `gid` đầu tiên (Phase 2) cho khúc frame 0–3 (gối với STT 2 tại frame 3).
- Kiểm chéo khúc của người 2 (frame 3–7).
- Chạy `tools/ghep.py` và `tools/kiem_tra.py` để ghép bài nhóm ở cả Phase 1 và Phase 2, điều phối xử lý bất đồng trước khi chốt mốc.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12 cùng nhóm, đối chiếu ảnh camera và point cloud để chốt quy ước không gán 2 người áo trắng có dưới 10 điểm LiDAR (QUYET_DINH dòng 3) và các quy ước chung về phạm vi 40 m, lớp `Van` cho xe buýt và xe thùng xanh.
- **Phase 1 (cuboid):** Hoàn thiện khúc frame 0–3 (`goc/1.json`: 64 khối; `1.json` sau sửa: 62 khối, gồm 16 vật: 2 `Car`, 2 `Van`, 1 `Cyclist`, 11 `Pedestrian`). Điều phối ghép Phase 1 giúp giảm từ 55 dòng bất đồng ban đầu xuống 0 dòng và push đúng mốc commit `Phase 1`.
- **Kiểm chéo & sửa lỗi:** Sửa hướng xe B về 180° (QUYET_DINH dòng 14), đổi xe thùng xanh sang lớp `Van`, bỏ khối vượt 40 m và đồng bộ kích thước tại frame gối 3 với người 2. Ở Phase 2, kiểm chéo khúc 3–7 của người 2, xác nhận `Occluded` cho `gid=10` tại frame 4 và `Outside` cho `gid=8, 9` tại frame 7.
- **Phase 2 (tracking & `gid`):** Gộp toàn bộ 16 vật trong frame 0–3 thành 16 Track và khởi tạo dải `gid` `1`–`16` làm chuẩn cho các khúc sau (16 Track trong `p2/1.json` và `p2/goc/1.json`). Chạy `tools/ghep.py --track` ghép đủ 18 Track toàn chuỗi (0 lỗi trong `khac_biet_p2.csv`) và kiểm tra bằng `tools/kiem_tra.py --phase 2 --so-nguoi 5`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md` (dòng 3, 18), `SO_ID.csv` (`gid` 1–16), `KIEM_CHEO.md`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`

## 5. Tự đánh giá và bài học rút ra

- Việc ghép sớm bằng `tools/ghep.py` ngay khi các thành viên nộp bản đầu giúp phát hiện nhanh 55 điểm lệch ở frame gối (chủ yếu do lệch kích thước >15% và khác ngưỡng 40 m) để sửa dứt điểm trước mốc Phase 1.
- Khi bản ghép Phase 1 đã sạch (0 lỗi) và `SO_ID.csv` được thống nhất thứ tự cấp từ người 1 sang người 5, việc ghép Phase 2 (`--track`) diễn ra mượt mà, không phát sinh tráo ID hay vỡ Track qua chỗ nối.
- Bài học rút ra là cần thống nhất quy ước kích thước chuẩn cho từng xe/người ngay tại bước hiệu chỉnh để tiết kiệm thời gian sửa lại ở bước kiểm chéo.
