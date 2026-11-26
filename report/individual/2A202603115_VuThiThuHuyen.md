# Báo cáo Day 13 — Vũ Thị Thu Huyền - 2A202603115

## 1. Kết luận trước
- MSSV: 2A202603115.
- Task: `D13-2A202603115`.
- Hệ điều hành: Windows.
- Trình duyệt: Chrome.
- Phiên bản CVAT: 2.82.0.
- Username CVAT: `thhuyen`.
- 10 frame: s01f04, s01f48, s02f10, s02f53, s03f08, s03f58, s04f26, s04f59, s05f10, s05f25.

Tôi đã gán **54 cuboid**: 50 Car, 2 Bus, 1 Truck và 1 Cyclist. Frame s01f04 có 8 cuboid, s01f48 có 6; tám frame còn lại mỗi frame có 5. Lần `sync` gần nhất ghi **0/54 cuboid có cảnh báo**. Tôi tự tin hơn với các vật có cụm điểm rõ và ở gần; phần tôi còn cần chú ý là xác định kích thước chính xác của vật xa hoặc cụm điểm thưa.

Cách sử dụng CVAT:
- Dùng Top View để quan sát từ trên xuống, thay đổi góc nhìn và căn tâm, chiều dài, chiều rộng và yaw của cuboid.
- Chọn Shape, nháy đúp để đặt cuboid rồi chỉnh chiều cao và đáy ở Side View hoặc Front View.
- Bật **Cuboid orientation** để kiểm tra hướng đầu xe và dùng lệnh preview để đối chiếu cuboid với ảnh camera.

## 2. Đọc frame (Bước 2)

Ảnh: `t1-s01f04-3d.png`, `t1-s01f04-top.png`, `t1-s01f48-3d.png`, `t1-s01f48-top.png`

| Frame | Phía trước và các trục trên ảnh Top | Mặt đường | Vật xa nhất đã gán | Loại vật trong Bảng A | Vật phía sau/hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f04 | Phía trước hướng xuống ảnh; `+x` sang phải, `+y` lên trên | Nhìn tương đối phẳng trong ảnh; cao độ đường ước khoảng 1,7 m dưới LiDAR. Đây là ước lượng, chưa đo mặt đường độc lập. | Car #5, 35,30 m | Car, Truck | Ảnh 3D cho thấy các xe ở nhiều vị trí quanh vùng quét, gồm cả hai phía. | Có một số điểm nhỏ ở rìa/vùng xa chưa tạo thành vật thể rõ. |
| s01f48 | Phía trước hướng xuống ảnh; `+x` sang phải, `+y` lên trên | Nhìn tương đối phẳng trong ảnh; cao độ đường ước khoảng 1,7 m dưới LiDAR. Đây là ước lượng, chưa đo mặt đường độc lập. | Car #4, 22,60 m | Car, Cyclist | Ảnh 3D cho thấy nhiều xe ở các vị trí khác nhau; có thêm một cụm Cyclist trong cuboid xanh. | Một số điểm xa/thưa khó xác định hình dạng chỉ từ point cloud. |

**Ba điều chỉ camera cho biết:**

- Màu sắc, chất liệu và chi tiết bên ngoài của xe, hỗ trợ nhận biết kiểu hoặc class.
- Đầu, đuôi, đèn và đặc điểm hình dạng xe, giúp xác định yaw.
- Người hoặc xe hai bánh có thể hiện rõ hơn trên camera khi point cloud ở dạng cụm điểm thưa.

**Ba điều chỉ LiDAR cho biết:**

- Khoảng cách và vị trí chính xác của vật trong không gian 3D.
- Chiều dài, chiều rộng, chiều cao và quan hệ cuboid với mặt đường.
- Mật độ điểm, vùng che khuất và các cụm điểm rời rạc không thể quan sát đầy đủ qua camera.

**Tám frame lướt:**

| Frame | Phía trước ở ảnh Top | Điều đáng chú ý |
|---|---|---|
| s02f10 | Cạnh dưới; +x sang phải, +y lên trên | Cảnh đường đô thị có nhiều phương tiện; thấy vạch qua đường và xe buýt ở một trong các camera. |
| s02f53 | Cạnh dưới; +x sang phải, +y lên trên | Đường có hàng cây và dải chắn ven đường; có xe ở nhiều vị trí, các cụm điểm nằm dọc theo mặt đường. |
| s03f08 | Cạnh dưới; +x sang phải, +y lên trên | Giao thông đông, nhiều xe gần nhau; các cụm điểm xe khá sát nhau nên cần phân biệt kỹ biên từng vật. |
| s03f58 | Cạnh dưới; +x sang phải, +y lên trên | Có xe buýt và nhiều xe con; dải chắn đường hiện rõ trong ảnh camera. |
| s04f26 | Cạnh dưới; +x sang phải, +y lên trên | Đường đô thị nhiều làn, có dải chắn ở giữa và xe ở nhiều khoảng cách. |
| s04f59 | Cạnh dưới; +x sang phải, +y lên trên | Có dải chắn dài ven đường và nhiều xe; một số cụm xe nằm xa hơn các xe ở tiền cảnh. |
| s05f10 | Cạnh dưới; +x sang phải, +y lên trên | Cảnh giao lộ rộng, xe xuất hiện ở nhiều hướng; cần quan sát toàn cảnh thay vì chỉ nhìn camera phía trước. |
| s05f25 | Cạnh dưới; +x sang phải, +y lên trên | Cảnh đường rộng/giao lộ với nhiều xe phân bố quanh vùng quét; có xe ở các hướng khác nhau. |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`

| Vật mẫu | Frame, idx, class | Hướng và đáy theo Bảng A/phiếu tự kiểm | Kích thước L × W × H (m) | Nhận xét sau khi đối chiếu |
|---|---|---|---|---|
| (a) Xe con gần | s03f08, #5, Car | yaw 270,9°; z đáy −1,774 m; ground gap −0,01 m | 5,579 × 2,265 × 1,515 | Ảnh cho thấy cuboid được kiểm ở Top, Side và Front. Hướng gần 270°. Kích thước dài và rộng hơi vượt mốc tham khảo cho sedan và SUV/minivan trong Bảng 4.3; cần đối chiếu độ khít với vật thật, không tự sửa chỉ để ép vào khoảng. |
| (b) Xe tải | s01f04, #7, Truck | yaw 87,8°; z đáy −1,919 m; ground gap 0,08 m | 5,957 × 2,137 × 2,977 | Kích thước nằm trong khoảng tham khảo của xe tải hộp/xe tải nhẹ. Ảnh minh chứng cho thấy cuboid trong khung 3D; cần xác nhận thêm Top, Side, Front và hướng đầu xe trong camera nếu chưa kiểm tra đủ các góc. |
| (c) Xe hai bánh có người | s01f48, #6, Cyclist | yaw 274,3°; z đáy −1,325 m; ground gap −0,00 m | 1,607 × 0,791 × 1,703 | Ảnh cho thấy cuboid xanh đứng quanh một cụm điểm nhỏ và có các khung Top, Side, Front. Kích thước phù hợp hơn với xe máy có người về rộng/cao, nhưng chiều dài hơi dưới mốc 1,8 m; nếu đây là xe đạp có người thì chiều rộng hơi lớn hơn mốc tham khảo. Xác nhận loại xe bằng ảnh camera. |

Tôi chưa có ghi chép đủ về các cuboid và số đo đối chiếu trong vòng hiệu chuẩn để xác định mình lệch ở tâm, kích thước, yaw hay đáy

## 4. Bốn hiện tượng ảnh hưởng đến gán nhãn

Ảnh: `t4-1-bong-che.png`, `t4-2-thua-o-xa.png`, `t4-3-phan-xa-thap.png`, `t4-4-diem-la.png`

| Hiện tượng | Frame / ảnh / nguồn | Nguyên nhân (giả thuyết) | Quan sát trên point cloud | Ảnh hưởng khi gán nhãn |
|---|---|---|---|---|
| Bóng che | s02f53, `t4-1-bong-che.png`, task cá nhân | Vật ở gần có thể chắn tia LiDAR tới khu vực phía sau. | Trong cảnh có nhiều cuboid; một số vùng điểm phía sau vật gần khó quan sát rõ. | Đối chiếu phần điểm nhìn thấy với camera; bật Occluded khi phù hợp và không mở rộng hộp vào vùng không đủ cơ sở. |
| Thưa ở xa | s02f10, `t4-2-thua-o-xa.png`, task cá nhân | Khoảng cách có thể làm giảm số điểm LiDAR phản hồi trên vật. | Điểm trong vùng cuboid lớn xuất hiện thưa và không liên tục; ảnh chưa cho biết khoảng cách cụ thể. | Biên và kích thước khó xác định. Chỉ gán khi đủ cơ sở theo guideline; nếu không thì bỏ qua hoặc ghi LOW_VISIBILITY. |
| Phản xạ thấp / ít điểm bất thường | s02f10, `t4-3-phan-xa-thap.png`, task cá nhân | Có thể liên quan đến vật liệu hoặc góc tia chiếu; đây chỉ là giả thuyết. | Điểm trong vùng hộp phân bố không đều. Ảnh không hiển thị cường độ phản xạ nên chưa thể xác nhận nguyên nhân. | Không kết luận là phản xạ thấp chỉ từ ảnh; cần đối chiếu vật và khoảng cách tương tự, không đoán class hoặc kích thước nếu thiếu cơ sở. |
| Điểm lạ | s03f58, `t4-4-diem-la.png`, task cá nhân | Có thể do nhiễu hoặc phản xạ bất thường. | Có một số điểm rời rạc, chưa tạo thành hình dạng vật thể rõ. | Không tạo cuboid từ các điểm rời rạc nếu chưa xác định được vật thể. |

## 5. Số liệu và tự kiểm

Nguồn: `submission/D13-2A202603115-bangA.csv`, `submission/D13-2A202603115-tukiem.csv`

| Cuboid | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw_deg | Nhận xét |
|---|---:|---:|---:|---:|---:|---:|---|
| s03f08 #5, Car — gần nhất | −1,016 | 1,515 | −1,774 | 4,48 | 4,59 | 270,9° | ground gap −0,01 m |
| s01f04 #7, Truck | −0,431 | 2,977 | −1,919 | 12,36 | 12,36 | 87,8° | ground gap 0,08 m |
| s03f58 #5, Car — xa nhất | −1,091 | 1,429 | −1,806 | 37,44 | 37,45 | 268,2° | ground gap 0,05 m |

Cuboid gần nhất là s03f08 #5, Car: `dist_m = 4,48 m`, khoảng cách 3D `r = 4,59 m`. Cuboid xa nhất là s03f58 #5, Car: `dist_m = 37,44 m`, `r = 37,45 m`.

Yaw của s03f08 #5 là 270,9°, gần hướng tham chiếu 270° cho xe cùng chiều. Yaw của s02f53 #1 là 89,8°, gần hướng tham chiếu 90° cho xe ngược chiều.

**So sánh kích thước:**

| Cuboid | L × W × H (m) | Nhận xét |
|---|---|---|
| s03f08 #5, Car | 5,579 × 2,265 × 1,515 | Chiều dài và rộng vượt mốc tham khảo của sedan và SUV/minivan; chiều cao nằm trong mốc sedan. Cần đối chiếu lại độ khít với vật thật, không tự sửa chỉ để ép số vào khoảng tham khảo. |
| s01f04 #7, Truck | 5,957 × 2,137 × 2,977 | Ba kích thước nằm trong khoảng tham khảo của xe tải hộp/xe tải nhẹ. |
| s01f48 #6, Cyclist | 1,607 × 0,791 × 1,703 | Nếu là xe đạp có người, chiều rộng vượt mốc 0,50–0,70 m; nếu là xe máy có người, chiều dài thấp hơn mốc 1,80–2,30 m. Cần xác nhận loại xe qua ảnh camera trước khi kết luận kích thước bất thường. Ground gap là −0,00 m. |

**Mật độ theo khoảng cách:**

| Cuboid | dist_m (m) | points_in |
|---|---:|---:|
| s01f04 #1, Car | 6,70 | 2256 |
| s01f04 #2, Car | 15,73 | 550 |
| s02f53 #2, Car | 22,79 | 294 |
| s03f58 #5, Car | 37,44 | 83 |

Trong các ví dụ này, khoảng cách tăng khoảng 5,59 lần, còn số điểm giảm từ 2256 xuống 83 (khoảng 3,7%). Đây là các cuboid khác nhau nên chỉ minh họa xu hướng, không phải so sánh cùng một vật. Số điểm nhìn chung giảm theo khoảng cách, phù hợp với xu hướng trong slide: trung vị xe con khoảng 1968 điểm ở 0–10 m, 718 ở 10–20 m, 214 ở 20–30 m và 72 ở 30–40 m. Sai khác giữa các ví dụ có thể do kích thước và hướng của từng vật.

**Tự kiểm:** lần `sync` gần nhất ghi 0/54 cuboid có cảnh báo. Riêng `ground_gap` của s02f53 #5 không có giá trị, nên tôi không dùng phiếu để kết luận đáy hộp đó chạm đường; cần tự kiểm tra trên Side/Front và point cloud.

Sau khi xem preview/selfcheck, tôi đã chỉnh s02f10 #2 và s02f10 #4 để cuboid khớp hơn với cụm điểm. Chiều dài lần lượt thay đổi từ 3,088 m lên 4,707 m và từ 3,357 m lên 4,904 m. Tôi kiểm tra lại các hộp trên point cloud; phiếu tự kiểm cuối không còn cảnh báo.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Nhãn 3D dùng mét để mô tả vị trí và kích thước vật thể trong không gian thực; kích thước theo pixel thay đổi theo khoảng cách và góc nhìn camera nên không thể thay thế trực tiếp số đo 3D. Vật thưa điểm cần quy tắc riêng vì dữ liệu thiếu có thể khiến người gán nhãn xác định sai class, vị trí hoặc kích thước nếu suy đoán vượt quá bằng chứng.

Tôi đã dùng Copilot Chat để giải thích lệnh và quy trình CVAT, xem xét ảnh chụp, đối chiếu một số số liệu và hỗ trợ soạn báo cáo. Tôi dùng CSV do lab tạo để kiểm tra các số liệu định lượng và tự quyết định nhãn cuối cùng dựa trên point cloud, ảnh camera và guideline.

Tôi còn cần xem lại kích thước của s03f08 #5 (Car): Bảng A ghi dài 5,579 m và rộng 2,265 m, lớn hơn mốc tham khảo cho sedan và SUV/minivan trong Bảng 4.3, dù selfcheck không gắn cờ. Tôi cũng cần xác nhận loại xe của s01f48 #6 (Cyclist) qua ảnh camera vì kích thước tham khảo khác nhau giữa xe đạp và xe máy có người. Ngoài ra, phiếu selfcheck không có giá trị `ground_gap` cho s02f53 #5, nên tôi không dùng phiếu này để kết luận đáy cuboid đó đã chạm đường.