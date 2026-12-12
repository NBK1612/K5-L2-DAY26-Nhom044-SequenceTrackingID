# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhom044
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- Nhóm 5 người phân chia khúc frame theo bảng chuẩn trong `PHOI_HOP.md` (gối nhau 1 frame tại các frame 3, 7, 11, 16): STT 1 (`0–3`), STT 2 (`3–7`), STT 3 (`7–11`), STT 4 (`11–16`), STT 5 (`16–24`).
- Trong buổi hiệu chỉnh độc lập trên frame 0 và frame 12, nhóm phát hiện các điểm bất đồng chính liên quan đến: phân loại xe buýt (chỉ thấy mặt đuôi) và xe thùng kín VW Transporter màu xanh dương đậm; ngưỡng khoảng cách tối đa 40 m và ≥ 10 điểm LiDAR; hướng mũi khối của xe đỗ ngược chiều (xe B); cách giữ kích thước cố định cho xe đứng yên và giảm bề rộng khối cho các cặp người đi sát vai để tránh chồng lấn.
- Toàn bộ 18 quy ước (15 quy ước ở Phase 1 và 3 quy ước bổ sung ở Phase 2 về `Occluded` và khối 1-frame tại biên khúc) được thống nhất bằng đối chiếu ảnh camera + point cloud và ghi đầy đủ trong [QUYET_DINH.md](../../QUYET_DINH.md).
- Ở Phase 2, cả nhóm dựng task `P2` từ bản ghép chuẩn `nhom_p1.zip` (280 khối cuboid, 0 bất đồng tại các frame gối), gộp cuboid theo từng vật thành Track, cấp `gid` liên tiếp `1`–`18` từ người 1 sang người 5 và ghi đầy đủ vào [SO_ID.csv](../../SO_ID.csv), rồi kiểm chéo vòng tròn và ghép bằng `tools/ghep.py --track`.

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng bất đồng đo bằng `tools/ghep.py` giữa lần ghép bản gốc ban đầu (`goc/1.json..5.json`) và bản nộp cuối sau kiểm chéo (`1.json..5.json`):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 55 | 0 | Kích thước lệch quá 15% (34 dòng), chỉ 1 người gán do khác ngưỡng 40 m / khung ảnh (14 dòng), khác lớp `Car`/`Van`/`Truck` (6 dòng), lệch hướng 180° (1 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Không phát sinh lỗi ghép nhờ bắt đầu từ `nhom_p1.zip` đã sạch và thống nhất trước `SO_ID.csv` (`1`–`18`), kiểm chéo tập trung vào cờ `Occluded`, `Outside` và khối 1-frame ở biên khúc |

## 4. Ba ca khó nhất

1. **Xe thùng kín màu xanh dương đậm đi ngược chiều (`gid=16`, frame 2–22) và xe buýt phía trước (`gid=3`, frame 0–15):**
   - *Ý kiến khác nhau:* Ban đầu một số thành viên gán xe thùng xanh là `Car` (vì kích thước gần xe gia đình) và gán xe buýt là `Truck`, trong khi người 4 đối chiếu ảnh camera thấy xe thùng xanh kiểu VW Transporter đầu bằng cao ~2,0 m, còn xe buýt chở khách chỉ thấy mặt đuôi.
   - *Cách chốt và lý do:* Nhóm chốt `gid=16` là `Van` (kích thước cố định 4,8 × 1,9 × 2,0 m, hướng 180°, QUYET_DINH dòng 13) theo đúng mô tả "xe thùng kín / minibus cỡ nhỏ" trong guideline; chốt `gid=3` (xe buýt) là `Van` với `uncertain = có` và kích thước thật 8,0 × 2,85 × 2,63 m ở mọi frame ≤ 40 m (frame 0–15, bỏ từ frame 16 khi vượt 40 m, đặt `Outside` tại frame 16, QUYET_DINH dòng 1–2).
2. **Xe C đỗ bên trái bị xe thùng xanh che kín 4 frame liên tiếp (`gid=17`, frame 9–24, bị che tại frame 17–20):**
   - *Ý kiến khác nhau:* Ở Phase 1, khúc 5 ban đầu không gán xe C tại frame 16–20 rồi gán lại ở frame 21–24, dễ làm tách thành 2 Track hoặc 2 `gid` khác nhau ở Phase 2.
   - *Cách chốt và lý do:* Đối chiếu ảnh camera frame 16, 18 và 21 xác nhận xe C đứng yên tại `(31,3; 7,2)` bị xe `gid=16` chạy ngang che hoàn toàn ở frame 17–20 rồi lộ lại đúng vị trí ở frame 21–24. Nhóm bổ sung khối ở frame 16 (Phase 1) và ở Phase 2 gộp chung thành một Track duy nhất `gid=17`, bật cờ `Occluded (Q)` cho các frame nội suy 17–20 (QUYET_DINH dòng 17).
3. **Người đi bộ áo trắng gần cột bị che ngắt quãng 2 lần và chỉ xuất hiện 1 frame ở khúc cuối (`gid=10`, frame 0–16, bị che tại frame 4 và 9) cùng nhóm 5 người đi sát nhau (`gid=5..9`):**
   - *Ý kiến khác nhau:* Tại frame 4 và frame 9, `gid=10` bị cột che còn dưới 10 điểm nên không gán ở Phase 1; sang khúc 5 (`16–24`), `gid=10` chỉ xuất hiện duy nhất tại frame gối 16 nên CVAT không Merge thành Track được. Tương tự, `gid=7` chỉ xuất hiện ở frame 7 trong khúc 3 (`7–11`), còn `gid=8, 9` ra khỏi khung ảnh ở frame 7.
   - *Cách chốt và lý do:* Giữ nguyên một Track `gid=10` suốt frame 0–16, bật `Occluded (Q)` ở frame 4 (STT 2) và frame 9 (STT 3); giữ `CUBOID SHAPE` điền sẵn `gid` cho vật 1-frame tại biên khúc (`gid=7` ở frame 7 của STT 3, `gid=10` ở frame 16 của STT 5) để `tools/ghep.py --track` tự nối liền mạch; đặt `Outside (O)` tại frame 7 cho `gid=8, 9` (QUYET_DINH dòng 10, 15, 16, 18).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`:

- [2A202603191_NguyenBaoKhanh.md](2A202603191_NguyenBaoKhanh.md) — STT 1 (frame 0–3, Trưởng nhóm)
- [2A202603103_LeNgocDung.md](2A202603103_LeNgocDung.md) — STT 2 (frame 3–7, Giữ guideline)
- [2A202603201_BuiQuangHuy.md](2A202603201_BuiQuangHuy.md) — STT 3 (frame 7–11, Giữ sổ ID)
- [2A202603245_NguyenSyKien.md](2A202603245_NguyenSyKien.md) — STT 4 (frame 11–16, QC)
- [2A202603101_NguyenXuanAnh.md](2A202603101_NguyenXuanAnh.md) — STT 5 (frame 16–24, Kiểm hướng và kích thước, viết báo cáo)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Bổ sung ví dụ minh họa cho xe buýt và xe van/minibus:** Ghi rõ trong `GUIDELINE.md` cách phân loại xe buýt chở khách (xếp vào `Van` với `uncertain = có` hay `Truck`) và kích thước mẫu khi chỉ nhìn thấy mặt đuôi để tránh lệch lớp giữa các khúc ngay từ đầu.
2. **Quy định rõ cách đo ngưỡng 40 m:** Chốt ngay từ đầu tính khoảng cách 40 m theo tâm cuboid (`sqrt(x² + y²) ≤ 40 m`) để tránh trường hợp một người gán ở 40,2 m còn người kề bên bỏ ở frame gối.
3. **Chốt sớm bảng kích thước cố định cho từng vật tại frame hiệu chỉnh:** Ghi sẵn kích thước chuẩn của các xe đứng yên và các nhóm người đi sát vai vào `QUYET_DINH.md` trước khi tách khúc Phase 1 sẽ loại bỏ phần lớn lỗi lệch kích thước quá 15% (34/55 dòng bất đồng Phase 1 của nhóm).
4. **Thêm checklist riêng cho vật 1-frame và vật bị che kín dài ở Phase 2:** Nhắc thành viên kiểm tra kỹ các vật chỉ xuất hiện đúng tại frame gối (giữ `CUBOID SHAPE` + điền `gid`) và kiểm tra bằng chế độ `Color by → Instance` qua toàn bộ 25 frame sau khi ghép `--track`.
