# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 3–7, xe buýt chạy phía trước (chỉ thấy mặt đuôi) | Guideline không có lớp xe buýt, gán lớp nào? | Gán `Van` (xe chở người cỡ lớn, gần nhất với "minibus" trong guideline), đặt `uncertain = có`. Cả nhóm gán `Van` đồng loạt ở mọi khúc; chờ Coach xác nhận | Lê Ngọc Dũng |
| 2 | Frame 3–7, xe buýt | Chỉ thấy mặt đuôi, chiều dài lấy thế nào? | Theo guideline "vẽ theo kích thước thật": cả nhóm dùng kích thước 8,0 × 2,85 × 2,63 m (dài × rộng × cao) cho xe buýt ở mọi khúc, mặt đuôi và đáy đặt đúng đám điểm | Lê Ngọc Dũng |
| 3 | Frame 3–7, 2 người áo trắng giữa xe B và vị trí xe C | Thấy rõ trong ảnh nhưng có gán không? | Không gán: dưới 10 điểm LiDAR trên thân người (đám điểm ở độ cao 2,2–2,8 m là tán cây) | Lê Ngọc Dũng |
| 4 | Mọi frame, vật phía sau xe ghi hình | Có đủ điểm nhưng không có trong ảnh camera, có gán không? | Không gán: chỉ gán vật nhìn thấy trong ảnh camera (góc nhìn khoảng ±41° phía trước) | Lê Ngọc Dũng |
| 5 | Frame 3–7, xe đỗ bên trái (xe A, B, D) | Vị trí và kích thước xe đứng yên có được đổi giữa các frame? | Mỗi xe đỗ dùng một vị trí, một kích thước, một hướng cho mọi frame | Lê Ngọc Dũng |
| 6 | Frame 3–7, xe D ở xa | Tâm xe cách xe ghi hình 38–42 m, gán từ frame nào? | Chỉ gán ở frame có tâm khối ≤ 40 m và ≥ 10 điểm: frame 5–7 | Lê Ngọc Dũng |
| 7 | Frame 3–7, xe C (phía sau xe B, bị xe van che dần) | Khối chỉ có khoảng 8–18 điểm sát thân xe, có gán không? | Không gán xe C ở mọi frame. Đã thống nhất với người 1 ở bước đối chiếu frame gối 3 (người 1 cũng không gán) | Lê Ngọc Dũng |
| 8 | Frame 3–7, người đi bộ | Ít điểm, không đoán được mặt người, đặt hướng thế nào? | Hướng theo chiều di chuyển giữa các frame (nhóm 5 người bên phải: 0°; 3 người ở xa đi ngược chiều: 180°) | Lê Ngọc Dũng |
| 9 | Frame 3–7, các cặp người đi sát vai | Hai khối 0,6 m chồng lên nhau, xử lý thế nào? | Giảm bề rộng khối (0,55 m hoặc 0,48 m) để không chồng, vẫn trong dung sai 0,2 m của người đi bộ; giữ cố định cả Track | Lê Ngọc Dũng |
| 10 | Frame 4, người áo trắng gần cột | Bị cột che, chỉ còn 4 điểm | Phase 1: không gán ở frame 4. Phase 2: giữ một Track, bật `Occluded (Q)` ở frame 4 | Lê Ngọc Dũng |
| 11 | Frame 3–7, cọc gỗ bên lề, xe đạp dựng trên vỉa hè | Có gán không? | Không gán: không thuộc 5 lớp (xe đạp dựng không người không gán theo guideline) | Lê Ngọc Dũng |
| 12 | Frame 3–7, 2 người đi sát vai trên vỉa hè sau xe A | Thân dưới bị xe A che, lúc đầu bị bỏ sót, có gán không? | Gán đủ 2 người: mỗi người 38–93 điểm/frame, cao 1,72 và 1,81 m; `occlusion = 1`, rộng 0,5 m để không chồng khối, hướng theo chiều đi (0°) | Lê Ngọc Dũng |
| 13 | Frame 3–7, xe thùng màu xanh đi ngược chiều (cao khoảng 2 m, đầu bằng) | Gán `Car` hay `Van`? | Gán `Car`, theo thống nhất với người 1 để hai khúc kề nhau cùng một lớp tại frame gối 3 (lúc đầu người 2 gán `Van`: thân hộp, cao khoảng 2,0 m). Kích thước 4,8 × 1,9 × 2,0 m, hướng 180° | Lê Ngọc Dũng |
| 14 | Frame 3–7, xe B (xe đỗ bên trái, gần xe A) | Hướng xe B cùng chiều hay ngược chiều với xe ghi hình? | Ngược chiều: hướng 180° (xe A hướng 0°). Hai người 1 và 2 lệch nhau 180° tại frame 3, chốt theo bản người 2; người 1 sửa lại hướng và kích thước 4,0 × 1,8 × 1,62 m | Lê Ngọc Dũng |
