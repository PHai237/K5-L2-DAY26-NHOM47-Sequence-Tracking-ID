# Sổ quyết định

> Các nội dung dưới đây là quyết định cuối của nhóm, được ghi lại từ phiếu đã chọn. Dương (STT 2) phụ trách ghi sổ, không phải người tự quyết. Trong phiếu, người 1 = Hải, người 2 = Dương, người 3 = Hùng (STT 4), người 4 = Hạ (STT 3).

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| A1 | 0, xe tại (41.0, 3.3), cách 41.1 m | Có gán xe vượt giới hạn 40 m không? | Không gán vì vượt giới hạn 40 m; người 3 và 4 xóa khối. | Dương (STT 2), ghi quyết định nhóm |
| A2 | 0, hai Pedestrian tại khoảng (20.9, 8.1) và (20.9, 8.6), `occlusion=2` | Có gán hai người bị che nhiều này không? | Gán cả hai khối; người 4 bổ sung nếu đang thiếu. | Dương (STT 2), ghi quyết định nhóm |
| A3 | 0, Car tại (31.8, 6.4), `occlusion=1` | Có gán xe này không? | Gán khối; người 4 bổ sung nếu đang thiếu. | Dương (STT 2), ghi quyết định nhóm |
| B1 | 0, vật tại (29.6, 4.2) | Vật này thuộc lớp nào? | Gán lớp `Cyclist`; người 3 đổi lớp. | Dương (STT 2), ghi quyết định nhóm |
| C1 | 0, Car tại (23.8, 6.1) | Hướng khối là 0° hay khoảng −177°? | Chọn hướng khoảng −177°; người 4 xoay khối khoảng 180°. | Dương (STT 2), ghi quyết định nhóm |
| C2 | 0, ba Pedestrian khoảng 36 m tại (35.8, −3.9), (36.0, −4.5), (36.0, −5.3) | Hướng khối theo 0° hay khoảng ±180°? | Nhóm chốt hướng khoảng ±180°, theo hướng di chuyển về phía x giảm và đối chiếu frame trước/sau. Phiếu ghi người 1, 3 chọn ±180°, người 2, 4 chọn 0°; người 2 và 4 xoay khối khoảng 180°. | Dương (STT 2), ghi quyết định nhóm |
| C3 | 12, ba Pedestrian tại (32.2, −3.8), (32.4, −4.6), (32.3, −5.2) | Có xoay từ khoảng −10° về khoảng −175° không? | Chọn hướng khoảng −175°; người 3 xoay khối khoảng 180°. | Dương (STT 2), ghi quyết định nhóm |
| C4 | Các vật không rõ hướng | Quy ước xác định hướng khi không rõ mũi vật? | Dùng hướng di chuyển ở frame trước/sau để xác định hướng. | Dương (STT 2), ghi quyết định nhóm |
| C5 | 12, hai Pedestrian tại (23.9, 8.0) và (23.9, 8.6) | Có cần sửa khi hướng hai khối lệch nhau ít không? | Chấp nhận độ lệch nhỏ, tối đa khoảng 19°; không yêu cầu sửa hai khối này. | Dương (STT 2), ghi quyết định nhóm |
| D0 | Các khối thiếu điểm / khó xác định kích thước | Chọn kích thước thế nào khi thiếu điểm? | Dùng kích thước tham khảo trong guideline; không biểu quyết riêng từng vật chỉ vì lệch kích thước trên 15%. | Dương (STT 2), ghi quyết định nhóm |
| E1 | 12, Car tại (15.8, 6.0) | `truncated` là `có` hay `không`? | Đặt `truncated=có`; người 3 cập nhật thuộc tính. | Dương (STT 2), ghi quyết định nhóm |
| E2 | 12, Pedestrian tại (23.9, 8.6) | `occlusion` là 0 hay 1? | Đặt `occlusion=1`; người 3 và 4 cập nhật thuộc tính. | Dương (STT 2), ghi quyết định nhóm |
| E3 | 12, Car tại (31.8, 6.3) | `occlusion` là 1 hay 0? | Đặt `occlusion=0`; người 2 cập nhật thuộc tính. | Dương (STT 2), ghi quyết định nhóm |
| E4 | Các khối đang để `uncertain=có` | Khi nào dùng `uncertain=có`? | Chỉ dùng khi không chắc về lớp hoặc kích thước; mỗi người tự rà lại khối của mình theo quy ước này. | Dương (STT 2), ghi quyết định nhóm |
