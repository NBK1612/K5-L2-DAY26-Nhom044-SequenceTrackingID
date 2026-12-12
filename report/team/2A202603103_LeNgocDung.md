# Báo cáo cá nhân — Lê Ngọc Dũng - 2A202603103

## 1. Thông tin thành viên

- Họ tên: Lê Ngọc Dũng
- MSSV: 2A202603103
- Email: bachdungbiu3010-art@users.noreply.github.com
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 3–7
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và tracking, cấp `gid` (Phase 2) cho khúc frame 3–7. Frame 3 gối với người 1 (Nguyễn Bảo Khánh), frame 7 gối với người 3 (Bùi Quang Huy).
- Giữ guideline: quản lý `QUYET_DINH.md`, ghi các ca khó, cách chốt và frame ví dụ.
- Kiểm chéo khúc của người 3 (frame 7–11) và ghi kết quả vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12 cùng cả nhóm, đối chiếu sự khác biệt về lớp, hướng, kích thước và ghi nhận các quy ước cốt lõi vào `QUYET_DINH.md` (chỉ gán vật trong ảnh camera, cố định kích thước xe đỗ, hướng người đi bộ theo chiều di chuyển, xử lý cặp người đi sát vai và vật bị cột che).
- **Phase 1 (cuboid):** Bản gốc `goc/2.json` gồm 87 khối; sau khi đối chiếu frame gối 3 (với người 1) và frame gối 7 (với người 3) đã hoàn thiện `p1/2.json` còn 77 khối thuộc 16 vật: 2 xe con đỗ bên trái (xe A, xe B), 1 xe buýt (`Van`, `uncertain = có`), 1 xe thùng xanh đi ngược chiều (`Van`), 1 người đi xe đạp và 11 người đi bộ (bỏ xe C chưa lộ rõ ở f3–7, bỏ 2 người ngoài khung ảnh ở f7 theo QUYET_DINH dòng 15 và bỏ xe ở quá 40 m).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc frame 7–11 của người 3 ở cả Phase 1 và Phase 2 (xác nhận `gid=7` giữ 1-frame Shape tại frame 7, `gid=10` bật `Occluded` tại frame 9, `gid=6` bật `Outside` tại frame 10 và `gid=17` cấp mới cho xe C từ frame 9). Đồng bộ hướng xe B (180°) và kích thước toàn bộ vật ở frame gối 3 và 7 về 0 lỗi.
- **Phase 2 (tracking & `gid`):** Gộp toàn bộ 16 vật trong frame 3–7 thành 16 Track nhận đúng `gid` `1`–`16` từ người 1 tại frame gối 3; đánh dấu `Occluded (Q)` cho người gần cột (`gid=10`) ở frame 4 (QUYET_DINH dòng 10); đặt `Outside (O)` tại frame 7 cho 2 người ngoài cùng nhóm 5 người (`gid=8, 9`) đã ra khỏi khung ảnh camera (QUYET_DINH dòng 15).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md` (các quyết định ghi cho khúc 3–7 và đồng thuận nhóm), `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Với xe đứng yên, gộp điểm của nhiều frame cho khối khít hơn và giữ được một vị trí, một kích thước cố định, đúng yêu cầu của Phase 2.
- Người thấy rõ trong ảnh chưa chắc có đủ 10 điểm LiDAR, và ngược lại người bị xe che vẫn có thể đủ điểm; cần đếm điểm trong khối và soát lại theo ảnh camera để tránh cả khối thừa lẫn bỏ sót.
- Guideline chưa có lớp xe buýt; ca này cần chốt sớm cho cả nhóm và ghi vào sổ để các khúc gán thống nhất.
- Đối chiếu frame gối ngay sau khi hoàn thành Phase 1 và bám sát `QUYET_DINH.md` giúp khúc 3–7 nối khớp hoàn toàn ở Phase 2 (0 lỗi tại cả frame 3 và frame 7).
