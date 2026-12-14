# Báo cáo cá nhân — NguyenNhatHa-2A202603325

## 1. Thông tin thành viên

- Họ tên: Nguyễn Nhật Hạ
- MSSV: 2A202603325
- Email:
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 9–15
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`), kiêm viết báo cáo nhóm (`report/team/group_report.md`) và kiểm hướng/kích thước

## 2. Phần việc phụ trách

Tôi phụ trách gán cuboid Phase 1 và gộp Track, nhận/cấp `gid` Phase 2 cho khúc frame 9–15 trên CVAT local. Khúc của tôi gối với Dương (STT 2) tại frame 9 và Hùng (STT 4) tại frame 15. Ngoài phần gán nhãn cá nhân, tôi giữ vai trò QC cho nhóm 4 người: phụ trách sổ kiểm chéo `KIEM_CHEO.md`, đối chiếu frame gối 15 và kiểm chéo khúc 15–24 của Hùng ở Phase 2, rà soát sai lệch hướng/kích thước trong `khac_biet_p1.csv` và `khac_biet_p2.csv`, và tổng hợp báo cáo nhóm `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập frame 0 và frame 12 rồi so sánh cùng cả nhóm để chốt 14 quyết định trong `QUYET_DINH.md`. Sau buổi hiệu chỉnh, tôi cập nhật các khối theo đúng quy ước chung: bỏ vật vượt giới hạn 40 m (A1), bổ sung các vật bị che nhiều nhưng vẫn đủ điều kiện gán (A2, A3), chỉnh hướng khối theo hướng di chuyển (C1, C2, C4) và chuẩn hóa thuộc tính `occlusion`/`uncertain` (E2, E4).
- **Phase 1 (cuboid):** Gán hoàn chỉnh 90 khối cuboid trong `nop_bai/p1/3.json` (gồm 15 khối ở frame hiệu chỉnh 0 và 75 khối trải đều khúc 9–15: F9 có 12 khối, F10 có 12 khối, F11 có 11 khối, F12 có 12 khối, F13 có 10 khối, F14 có 9 khối, F15 có 9 khối). Sau kiểm chéo frame 9 với Dương, tôi chỉnh đúng 8 thuộc tính (`occlusion`, `uncertain`) trên 8 khối ở frame 9 mà giữ nguyên toàn bộ vị trí, hướng và kích thước khối, đồng thời lưu bản gốc tại `nop_bai/p1/goc/3.json`.
- **Kiểm chéo & sửa lỗi:**
  - *Phase 1:* Tiếp nhận và hoàn tất 8 mục kiểm chéo thuộc tính ở frame 9 do Dương ghi trong `KIEM_CHEO.md`.
  - *Phase 2:* Sau khi Dương kiểm bản P2 đầu tiên của tôi, tôi đã gộp khối `CUBOID SHAPE` ở frame 9 vào Track `gid 11` (chạy liền F9–F15) và điền `gid 10` cho Pedestrian bên phải (F10–F15) thay vì cấp số mới. Tiếp theo, tôi kiểm chéo khúc 15–24 của Hùng (`nop_bai/p2/4.json` so với `nop_bai/p2/goc/4.json`), xác nhận 9/9 vật ở frame gối 15 khớp `gid` (`2, 3, 10–16`) và xác nhận `Car gid 3` tại frame 17–20 đã được sửa từ `Outside=true` sang `Occluded=true`, `Outside=false`, rồi cập nhật `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Tạo task `P2` từ `nhom_p1.zip`, gộp thành 13 `CUBOID TRACK` hoàn chỉnh cho toàn bộ khúc 9–15 (0 khối lẻ), nhận đủ 12 `gid` tại frame gối 9 từ Dương (`1–6, 11–16`), gán `gid 10` cho người đi bộ xuất hiện lại từ frame 10–15, bổ sung khối cho `Car gid 3` ở frame 11 bị che, bật **Color by → Instance** kiểm xuyên suốt khúc và nộp qua commit `da1c5ba` (`"STT3 P2 khuc 9-15"`). Tổng hợp số liệu `khac_biet_p1.csv`, `khac_biet_p2.csv` và hoàn thiện `report/team/group_report.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Commit nộp Phase 2 cá nhân: `da1c5ba` (`STT3 P2 khuc 9-15`)
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

Qua bài lab này, tôi nắm chắc quy trình gán cuboid 3D trên nhiều hình chiếu (Top, Side, Front kết hợp ảnh camera) và cách quản lý chuỗi đối tượng bằng Track và `gid` chung giữa nhiều thành viên. Bài học quan trọng nhất ở Phase 2 là phải kiểm tra kỹ tính liên tục của Track bằng **Color by → Instance** để tránh bỏ sót 1 frame đầu/cuối thành `CUBOID SHAPE` riêng (như ca `gid 11` ở frame 9) và phân biệt rõ vật bị che hoàn toàn rồi xuất hiện lại (`gid 10` ở frame 4, 9 hay `Car gid 3` ở frame 11, 17–20) để giữ cùng `gid` và đặt `Occluded` thay vì cấp ID mới hoặc ngắt Track bằng `Outside`. Việc kiểm chéo chéo vòng và lưu riêng bản gốc trong `goc/` giúp phát hiện lỗi cụ thể mà vẫn truy vết rõ lịch sử chỉnh sửa.
