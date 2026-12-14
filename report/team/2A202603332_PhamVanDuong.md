# Báo cáo cá nhân — PhamVanDuong-2A202603332

## 1. Thông tin thành viên

- Họ tên: Phạm Văn Dương
- MSSV: 2A202603332
- Email:
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`); trưởng nhóm từ Phase 2

## 2. Phần việc phụ trách

Tôi restore dữ liệu trên CVAT 2.83.0, làm việc với Task ID 7 và Job ID 7, hiệu chỉnh frame 0 và 12, rồi gán cuboid Phase 1 cho khúc frame 4–9. Khúc của tôi gối với Hải tại frame 4 và Hạ tại frame 9. Tôi giữ guideline và ghi 14 quyết định nhóm vào `QUYET_DINH.md`. Từ Phase 2, tôi đảm nhiệm vai trò trưởng nhóm; commit setup `470df71` do Hải tạo.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Ban đầu, do đọc nhầm guideline, tôi gán thừa các vật phía sau xe (x < 0). Khi đọc lại yêu cầu chỉ gán vật nhìn thấy trong ảnh camera hướng ra phía trước, tôi bỏ các vật đó. Đây là lần sửa riêng với việc bỏ vật cách 41 m vì vượt giới hạn 40 m. Tôi cũng đổi nhãn một xe từ `Car` sang `Van` và giữ `uncertain=có` cho trường hợp còn chưa chắc chắn. Ban đầu có 38 khối; sau khi chốt còn 27 khối: 15 ở frame 0 và 12 ở frame 12.
- **Phase 1 (cuboid):** Bản đầu khúc 4–9 có 80 khối. Sau góp ý của lead và hai lượt chỉnh sửa, mỗi lượt đều Save, tôi lưu bản v2 với 81 khối. Khi đối chiếu, tôi dời vị trí khối Car ở frame 7 để số điểm LiDAR bên trong khối tăng từ 6 lên 10. Sau khi nhóm thống nhất frame 0 và 12, tôi cập nhật phần việc theo các bản v3–v6; nhóm nộp Phase 1 bằng commit `6fa01c6` (`Phase 1`). Commit `1a69b4d` là lần nộp P1 cá nhân trước đó.
- **Kiểm chéo & sửa lỗi:** Tôi kiểm khúc frame 9–15 của Hạ (STT 3), ghi 8 mục frame 9 vào `KIEM_CHEO.md` và đối chiếu backup sửa lại của Hạ. Các thuộc tính khớp chốt; hình học các khối không đổi. Trong kiểm tra Phase 2 toàn nhóm, tôi phát hiện `gid 11` bị tách thành SHAPE, `gid 2` bị tách thành Track và `gid 3` bị cấp nhầm thành `17`.
- **Phase 2 (tracking & `gid`):** Tôi gán 15 Track cho khúc 4–9; các `gid` tại frame gối 4 khớp 14 cặp. `gid 10` bị che ở frame 4 và frame 9 nên tôi đặt trạng thái Occluded. Tôi nộp/cập nhật khúc bằng các commit `5437860` và `0b56260`, sau đó ghép Phase 2 của nhóm bằng commit `998adb0`.

## 4. Bằng chứng

- Bản gốc Phase 1: `nop_bai/p1/goc/2.json`
- Bản sau sửa Phase 1: `nop_bai/p1/2.json`
- Bản gốc Phase 2: `nop_bai/p2/goc/2.json`
- Bản sau sửa Phase 2: `nop_bai/p2/2.json`
- Commit: Phase 1 cá nhân `1a69b4d`; nộp Phase 1 nhóm `6fa01c6`; Phase 2 cá nhân `5437860`, `0b56260`; ghép Phase 2 nhóm `998adb0`. Commit setup `470df71` do Hải tạo; commit `1284056` cập nhật trưởng nhóm từ Phase 2.
- Ghi nhận khác: 14 mục quyết định nhóm trong `QUYET_DINH.md`; 8 mục kiểm chéo Phase 1 trong `KIEM_CHEO.md`.

## 5. Tự đánh giá và bài học rút ra

Tôi rút kinh nghiệm phải đọc đúng điều kiện trong guideline trước khi gán, kiểm tra vật theo từng tiêu chí riêng và ghi quyết định thống nhất để cả nhóm dùng chung. Khi chưa chắc lớp hoặc kích thước, cần thể hiện rõ bằng `uncertain` thay vì phỏng đoán. Ở Phase 1 và kiểm chéo, việc so tọa độ, số điểm và thuộc tính giúp phát hiện sai khác cụ thể mà không làm thay đổi khối ngoài phạm vi đã thống nhất. Ở Phase 2, cần kiểm tra tính liên tục của Track và đối chiếu `gid` ở frame gối cũng như các frame bị che; các lỗi `gid` tìm thấy là lời nhắc phải rà cả chuỗi sau khi ghép. Từ Phase 2, tôi đảm nhiệm điều phối nhóm và hoàn tất các phần việc được ghi nhận trong báo cáo.
