# Báo cáo cá nhân — Bùi Quang Huy - 2A202603201

## 1. Thông tin thành viên

- Họ tên: Bùi Quang Huy
- MSSV: 2A202603201
- Email: 91527494+qhuyyy@users.noreply.github.com
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và gộp Track, quản lý `gid` (Phase 2) cho khúc frame 7–11 (gối với STT 2 tại frame 7 và STT 4 tại frame 11).
- Giữ sổ ID: duy trì và kiểm soát tính nhất quán của `SO_ID.csv` (`gid`, lớp, mô tả, frame đầu, frame cuối, người cấp) cho toàn bộ 18 vật của nhóm.
- Kiểm chéo khúc của người 4 (frame 11–16) và ghi nhận kết quả vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12, đối chiếu ảnh camera giúp nhóm chốt hai ca ranh giới quan trọng: thời điểm bắt đầu gán xe C từ frame 9 (QUYET_DINH dòng 7) và loại 2 người đi bộ đã ra ngoài khung ảnh ở frame 7 (QUYET_DINH dòng 15).
- **Phase 1 (cuboid):** Bản gốc `goc/3.json` có 69 khối; bản sau sửa `p1/3.json` có 66 khối thuộc 15 vật trong frame 7–11 (bỏ xe C ở f7–8 khi còn bị che khuất, cố định kích thước xe đỗ, chuẩn hóa kích thước xe buýt 8,0 × 2,85 × 2,63 m và đổi xe thùng xanh sang lớp `Van` 4,8 × 1,9 × 2,0 m theo QUYET_DINH dòng 13).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc frame 11–16 của người 4 ở Phase 1, phát hiện và ghi vào `KIEM_CHEO.md` các lỗi lệch kích thước của xe buýt, xe thùng xanh và một số khối người đi bộ quá lớn; ở Phase 2 kiểm tra xác nhận 13 Track của người 4 đặt `Outside` đúng thời điểm và giữ đúng `gid` qua frame gối 11 và 16.
- **Phase 2 (tracking & `gid`):** Hoàn thiện `p2/3.json` và `p2/goc/3.json` gồm 14 Track và 1 `CUBOID SHAPE` 1-frame (`gid=7` tại frame 7, giữ nguyên Shape và điền `gid=7` để nối khớp với Track của người 2). Đặt `Occluded (Q)` cho `gid=10` tại frame 9 (QUYET_DINH dòng 16), đặt `Outside (O)` cho `gid=6` tại frame 10, cấp mới `gid=17` cho xe C xuất hiện từ frame 9 và hoàn thiện đầy đủ 18 dòng trong `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv` (toàn bộ 18 vật, cấp mới `gid=17`), `QUYET_DINH.md` (dòng 7, 15, 16), `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Đối chiếu trực tiếp ảnh camera tại các frame gối giúp giải quyết dứt điểm bất đồng có/không gán (như xe C ở frame 7–9 và 2 người ở mép phải frame 7).
- Vai trò giữ sổ ID đòi hỏi ghi rõ mô tả trực quan (màu áo, vị trí trái/phải, hướng đi) trong `SO_ID.csv` để các thành viên khúc sau không nhầm lẫn giữa các người đi bộ đi sát nhau.
- Với vật chỉ xuất hiện đúng 1 frame ở biên khúc (`gid=7` tại frame 7), giữ `CUBOID SHAPE` và điền `gid` là cách làm sạch sẽ giúp `tools/ghep.py --track` ghép liền mạch mà không tạo Track lỗi.
