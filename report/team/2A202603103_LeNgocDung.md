# Báo cáo cá nhân — Lê Ngọc Dũng - 2A202603103

## 1. Thông tin thành viên

- Họ tên: Lê Ngọc Dũng
- MSSV: 2A202603103
- Email: chưa điền
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 3–7
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và tracking, cấp `gid` (Phase 2) cho khúc frame 3–7. Frame 3 gối với người 1 (Nguyễn Bảo Khánh), frame 7 gối với người 3 (Bùi Quang Huy).
- Giữ guideline: quản lý `QUYET_DINH.md`, ghi các ca khó, cách chốt và frame ví dụ.
- Kiểm chéo khúc của người 3 (frame 7–11) và ghi kết quả vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** cập nhật sau buổi hiệu chỉnh của nhóm (số vật mỗi người gán, các điểm khác nhau và cách chốt).
- **Phase 1 (cuboid):** gán 18 vật, 87 khối trong frame 3–7: 4 xe con đỗ bên trái (xe D chỉ gán ở frame 5–7 khi vào trong 40 m), 1 xe buýt (gán `Van`), 1 xe van đi ngược chiều, 1 người đi xe đạp và 11 người đi bộ (nhóm 5 người đi cạnh nhau bên phải, 2 người đi sát vai sau xe A, 1 người gần cột, 3 người ở xa). Dùng pre-label sinh tự động từ point cloud (lọc mặt đất, phân cụm, gộp điểm nhiều frame cho xe đỗ), sau đó tự soát từng frame trên ba hình chiếu và ảnh camera trong CVAT: sửa kích thước xe A, xe B, xe đạp, tách thêm 1 người ở xa, bổ sung 2 người sau xe A bị sót ở bản nháp. Rà lần cuối để mỗi vật giữ một kích thước, một hướng, đáy chạm mặt đất, không còn khối chồng nhau; bỏ 2 khối người không đủ 10 điểm LiDAR.
- **Kiểm chéo & sửa lỗi:** cập nhật sau khi kiểm khúc frame 7–11 của người 3 và đối chiếu frame gối 3 (với người 1) và 7 (với người 3).
- **Phase 2 (tracking & `gid`):** gộp 18 vật thành 18 Track trong frame 3–7; người gần cột bị che ở frame 4 được giữ trong cùng một Track với `Occluded`; nhận `gid` của các vật ở frame 3 từ người 1 rồi mới cấp số mới, ghi số mới vào `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md` (13 quyết định ghi cho khúc 3–7), `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Pre-label giúp dựng khối nhanh nhưng không thay được bước soát: lỗi thực tế gặp là khối lơ lửng do ước lượng mặt đất sai, nhận nhầm tán cây thành người, và kích thước một vật bị lệch giữa các frame sau khi chỉnh tay.
- Với xe đứng yên, gộp điểm của nhiều frame cho khối khít hơn và giữ được một vị trí, một kích thước cố định, đúng yêu cầu của Phase 2.
- Người thấy rõ trong ảnh chưa chắc có đủ 10 điểm LiDAR, và ngược lại người bị xe che vẫn có thể đủ điểm; cần đếm điểm trong khối và soát lại theo ảnh camera để tránh cả khối thừa lẫn bỏ sót.
- Guideline chưa có lớp xe buýt; ca này cần chốt sớm cho cả nhóm và ghi vào sổ để các khúc gán thống nhất.
- Lần sau nên đối chiếu frame gối với người kề bên ngay khi xong Phase 1 để giảm bất đồng lúc ghép.
