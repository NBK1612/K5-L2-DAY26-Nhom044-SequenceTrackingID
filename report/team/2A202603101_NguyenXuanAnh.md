# Báo cáo cá nhân — Nguyễn Xuân Anh - 2A202603101

## 1. Thông tin thành viên

- Họ tên: Nguyễn Xuân Anh
- MSSV: 2A202603101
- Email: Xanh21807@users.noreply.github.com
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng và kích thước, viết báo cáo

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và gộp Track, cấp `gid` (Phase 2) cho khúc frame 16–24 (gối với STT 4 tại frame 16).
- Kiểm hướng và kích thước: rà soát độ lệch kích thước (>15%) và hướng (>15°) tại các frame gối và trong báo cáo `khac_biet*.csv`.
- Viết báo cáo: tổng hợp số liệu, ca khó và bài học rút ra vào báo cáo nhóm `report/team/group_report.md`.
- Kiểm chéo khúc của người 1 (frame 0–3).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12, đề xuất và ghi nhận quy ước gán xe buýt lớp `Van` (`uncertain = có`) với kích thước thật cố định 8,0 × 2,85 × 2,63 m ở mọi khúc (QUYET_DINH dòng 1–2).
- **Phase 1 (cuboid):** Bản gốc `goc/5.json` có 92 khối; sau khi tiếp nhận kiểm chéo từ người 4 và rà ngưỡng 40 m đã hoàn thiện `p1/5.json` còn 60 khối thuộc 10 vật trong frame 16–24 (xóa các khối vượt 40 m gồm xe buýt từ f16 trở đi và nhóm người ở xa 45–50 m; giữ xe D từ f20 khi tâm ≤ 40 m; bổ sung xe C và người đi bộ `gid=10` tại frame gối 16; đồng bộ kích thước toàn bộ vật để đạt 0 lỗi ghép).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc frame 0–3 của người 1 (xác nhận đủ 16 Track `gid` 1–16, đúng hướng và kích thước sau hiệu chỉnh). Rà soát độ ổn định kích thước xuyên suốt 25 frame cho toàn bộ 18 Track (0 Track bị lệch kích thước giữa các frame).
- **Phase 2 (tracking & `gid`):** Hoàn thiện `p2/5.json` và `p2/goc/5.json` gồm 9 Track và 1 `CUBOID SHAPE` 1-frame (`gid=10` chỉ xuất hiện tại frame gối 16, giữ nguyên Shape và điền `gid=10`). Xử lý ca che khuất kéo dài của xe C (`gid=17`) bị xe thùng xanh (`gid=16`) chạy ngang che kín tại frame 17–20 bằng cách gộp chung một Track từ frame 16 đến 24 và bật `Occluded (Q)` cho các frame nội suy 17–20 (QUYET_DINH dòng 17). Đặt `Outside (O)` tại frame 21 cho `gid=2, 11, 12` và tại frame 23 cho `gid=16`; cấp mới `gid=18` cho xe D (`f20–24`). Tổng hợp hoàn chỉnh `report/team/group_report.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `report/team/group_report.md`, `QUYET_DINH.md` (dòng 1, 2, 17), `SO_ID.csv` (cấp mới `gid=18`), `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Ở khúc cuối (frame 16–24), nhiều vật đi sát ranh giới 40 m (xe buýt, xe D, người ở xa); cần đo chính xác khoảng cách tâm cuboid ngay từ đầu để tránh phải xóa nhiều khối sau kiểm chéo.
- Trường hợp xe đứng yên bị xe khác chạy ngang che khuất nhiều frame liên tiếp (`gid=17` bị `gid=16` che tại frame 17–20) là minh họa rõ nhất cho việc phải bật `Occluded (Q)` và giữ chung một Track thay vì tạo `gid` mới khi vật hiện lại.
- Vai trò kiểm hướng và kích thước giúp tôi thấy rằng giữ kích thước cố định cho mỗi vật ngay từ Phase 1 sẽ làm bước gộp Track ở Phase 2 vừa nhanh vừa giữ hình học ổn định trên cả 25 frame.
