# Báo cáo cá nhân — Nguyễn Sỹ Kiên - 2A202603245

## 1. Thông tin thành viên

- Họ tên: Nguyễn Sỹ Kiên
- MSSV: 2A202603245
- Email: 26ai.kienns@vinuni.edu.vn
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và gộp Track, gán `gid` (Phase 2) cho khúc frame 11–16 (gối với STT 3 tại frame 11 và STT 5 tại frame 16).
- Vai trò QC: quản lý biên bản kiểm chéo `KIEM_CHEO.md`, rà soát chất lượng gán nhãn và tổng hợp trạng thái sửa lỗi của cả nhóm.
- Kiểm chéo khúc của người 5 (frame 16–24) ở cả Phase 1 và Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập frame 0 và 12, đối chiếu ảnh cận cảnh xe thùng màu xanh dương đậm (VW Transporter) để đề xuất và cùng nhóm chốt lớp `Van` kích thước 4,8 × 1,9 × 2,0 m thay cho `Car` (QUYET_DINH dòng 13).
- **Phase 1 (cuboid):** Bản gốc `goc/4.json` có 74 khối; sau khi tự rà và kiểm chéo cùng người 3 đã cập nhật `p1/4.json` còn 67 khối thuộc 13 vật trong frame 11–16 (xóa 2 người đi bộ vượt quá 40 m ở f11–13, đổi xe buýt từ `Truck` sang `Van` 8,0 × 2,85 × 2,63 m và bỏ xe buýt ở f16 khi vượt 40 m, chuẩn hóa kích thước xe thùng xanh và các khối người đi bộ).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo chi tiết khúc frame 16–24 của người 5, ghi nhận đầy đủ các lỗi vượt ngưỡng 40 m, thiếu xe C ở f16–20, thiếu người đi bộ `gid=10` ở f16 và lệch kích thước tại frame gối 16 vào `KIEM_CHEO.md`. Ở Phase 2, kiểm tra xác nhận người 5 giữ đúng 1 Track `gid=17` có `Occluded` ở f17–20, điền `gid=10` cho Shape 1-frame ở f16 và đặt `Outside` đúng hạn.
- **Phase 2 (tracking & `gid`):** Hoàn thiện `p2/4.json` và `p2/goc/4.json` với 13 Track nhận đúng `gid` từ frame gối 11 (`gid` `1`–`5`, `10`–`17`), đặt cờ `Outside (O)` chính xác khi các vật rời khỏi vùng gán: `gid=5` tại frame 13, `gid=1` và `gid=4` tại frame 14, `gid=3` (xe buýt vượt 40 m) tại frame 16.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md` (toàn bộ biên bản Phase 1 và Phase 2), `QUYET_DINH.md` (dòng 13), `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Kiểm tra chéo theo danh mục cố định (ngưỡng 40 m, lớp, kích thước chuẩn, cờ `Occluded`/`Outside` tại biên khúc) giúp bắt lỗi có hệ thống và không bỏ sót vật ở frame gối.
- Khi có tranh luận về lớp (như xe thùng xanh VW Transporter), đối chiếu ảnh camera ở frame xe tiến lại gần (frame 11–18) kết hợp đo kích thước point cloud giúp cả nhóm đi đến đồng thuận nhanh và thuyết phục.
- Việc cập nhật trạng thái sửa lỗi rõ ràng trong `KIEM_CHEO.md` giúp nhóm theo dõi tiến độ từ 55 bất đồng ở Phase 1 về 0 bất đồng ở cả hai phase.
