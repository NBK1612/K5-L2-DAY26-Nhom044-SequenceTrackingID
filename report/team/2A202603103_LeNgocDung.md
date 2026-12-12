# Báo cáo cá nhân — Lê Ngọc Dũng - 2A202603103

## 1\. Thông tin thành viên

* Họ tên: Lê Ngọc Dũng
* MSSV: 2A202603103
* Email: chưa điền
* STT trong nhóm (khớp `2.json`): 2
* Khúc phụ trách (frame): 3–7
* Vai trò trong nhóm: Giữ guideline

## 2\. Phần việc phụ trách

* Gán cuboid (Phase 1) và tracking, cấp `gid` (Phase 2) cho khúc frame 3–7. Frame 3 gối với người 1 (Nguyễn Bảo Khánh), frame 7 gối với người 3 (Bùi Quang Huy).
* Giữ guideline: quản lý `QUYET\_DINH.md`, ghi các ca khó, cách chốt và frame ví dụ.
* Kiểm chéo khúc của người 3 (frame 7–11) và ghi kết quả vào `KIEM\_CHEO.md`.

## 3\. Đóng góp cụ thể

* **Hiệu chỉnh (frame 0 và 12):** cập nhật sau buổi hiệu chỉnh của nhóm (số vật mỗi người gán, các điểm khác nhau và cách chốt).
* **Phase 1 (cuboid):** gán 17 vật, 82 khối trong frame 3–7 (bản gốc 18 vật, 87 khối; bỏ xe C sau khi đối chiếu frame gối với người 1): 3 xe con đỗ bên trái (xe D chỉ gán ở frame 5–7 khi vào trong 40 m), 1 xe buýt (gán `Van`), 1 xe thùng xanh đi ngược chiều (gán `Car`), 1 người đi xe đạp và 11 người đi bộ (nhóm 5 người đi cạnh nhau bên phải, 2 người đi sát vai sau xe A, 1 người gần cột, 3 người ở xa).
* **Kiểm chéo \& sửa lỗi:** cập nhật sau khi kiểm khúc frame 7–11 của người 3 và đối chiếu frame gối 3 (với người 1) và 7 (với người 3).
* **Phase 2 (tracking \& `gid`):** gộp 17 vật thành 17 Track trong frame 3–7; người gần cột bị che ở frame 4 được giữ trong cùng một Track với `Occluded`; nhận `gid` của các vật ở frame 3 từ người 1 rồi mới cấp số mới, ghi số mới vào `SO\_ID.csv`.

## 4\. Bằng chứng

* Bản gốc cá nhân: `nop\_bai/p1/goc/2.json`, `nop\_bai/p2/goc/2.json`
* Bản sau sửa: `nop\_bai/p1/2.json`, `nop\_bai/p2/2.json`
* Ghi nhận khác: `QUYET\_DINH.md` (14 quyết định ghi cho khúc 3–7), `SO\_ID.csv`, `KIEM\_CHEO.md`

## 5\. Tự đánh giá và bài học rút ra

* Với xe đứng yên, gộp điểm của nhiều frame cho khối khít hơn và giữ được một vị trí, một kích thước cố định, đúng yêu cầu của Phase 2.
* Người thấy rõ trong ảnh chưa chắc có đủ 10 điểm LiDAR, và ngược lại người bị xe che vẫn có thể đủ điểm; cần đếm điểm trong khối và soát lại theo ảnh camera để tránh cả khối thừa lẫn bỏ sót.
* Guideline chưa có lớp xe buýt; ca này cần chốt sớm cho cả nhóm và ghi vào sổ để các khúc gán thống nhất.
* Lần sau nên đối chiếu frame gối với người kề bên ngay khi xong Phase 1 để giảm bất đồng lúc ghép.

