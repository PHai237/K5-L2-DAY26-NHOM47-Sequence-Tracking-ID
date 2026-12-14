# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: NHOM47
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm 4 thành viên chia 25 frame (0–24) thành 4 khúc gối nhau 1 frame tại các frame 4, 9 và 15: Hải (STT 1: 0–4, trưởng nhóm Phase 1), Dương (STT 2: 4–9, giữ guideline và trưởng nhóm từ Phase 2), Hạ (STT 3: 9–15, QC kiêm viết báo cáo nhóm và kiểm hướng/kích thước), Hùng (STT 4: 15–24, giữ sổ `SO_ID.csv`).

Ở bước hiệu chỉnh, cả 4 thành viên gán độc lập **frame 0 và frame 12**, sau đó đặt kết quả cạnh nhau để đối chiếu số lượng vật, lớp, hướng, kích thước và thuộc tính. Từ các điểm khác biệt ban đầu, nhóm đã biểu quyết và ghi lại **14 quyết định thống nhất** trong [QUYET_DINH.md](../../QUYET_DINH.md), chia thành 5 nhóm:
- **A1–A3 (phạm vi & điều kiện gán):** không gán vật vượt quá 40 m (A1); vẫn gán các vật bị che nhiều nhưng còn đủ điều kiện quan sát và điểm LiDAR (A2, A3).
- **B1 (phân loại lớp):** thống nhất gán `Cyclist` cho người đang ngồi trên xe đạp tại frame 0 `(29.6, 4.2)`.
- **C1–C5 (hướng khối):** chuẩn hóa hướng theo mũi xe/hướng di chuyển giữa các frame (C1–C4) và chấp nhận độ lệch hướng nhỏ tối đa khoảng 19° cho hai người đi bộ ở frame 12 (C5).
- **D0 (kích thước):** khi vật thiếu điểm/khó ước lượng thì dùng kích thước tham khảo trong guideline; không biểu quyết riêng từng vật chỉ vì lệch kích thước trên 15%.
- **E1–E4 (thuộc tính):** chốt cách đặt `truncated`, `occlusion` và chỉ bật `uncertain=có` khi thực sự không chắc về lớp hoặc kích thước.

Ở Phase 2, nhóm cấp `gid` nối tiếp theo thứ tự khúc (STT 1 → 2 → 3 → 4) thông qua sổ `SO_ID.csv` và bảng đối chiếu tọa độ tại các frame gối 4, 9, 15, sau đó kiểm chéo vòng tròn và ghép toàn bộ 25 frame bằng `tools/ghep.py --track`.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 11 | 11 | Kích thước lệch quá 15% (11/11 dòng: frame 4 có 2, frame 9 có 6, frame 15 có 3; giữ nguyên theo quyết định D0) |
| Phase 2 (`khac_biet_p2.csv`) | 9 *(ngoài các lỗi tách Track / sai `gid` đã sửa trước khi chốt bản ghép cuối)* | 9 | Kích thước lệch quá 15% (7/9 dòng: 4 dòng Pedestrian ở frame 4 do chuẩn hóa kích thước theo Track, 3 dòng ở frame 15 — giữ theo D0) và 2 dòng `chỉ 1 người gán` của `gid 10` tại frame 4, 9 do trạng thái `Occluded` ở frame gối |

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. **Pedestrian `gid 10` bị che hẳn ở frame gối 4 và 9 (bên phải, `y ≈ −9 m`):** Ở frame 4 và frame 9, người đi bộ này gần như bị che hoàn toàn (LiDAR chỉ còn khoảng 3–5 điểm, không đủ điều kiện gán khối mới), nên khúc 4–9 không có khối ở frame 9 và khúc 9–15 ban đầu cân nhắc cấp `gid 17` mới cho đoạn frame 10–15. Sau khi đối chiếu quỹ đạo liên tục từ frame 0–3 sang frame 10–15, nhóm chốt đây là **cùng một người `gid 10`**: giữ chung 1 Track/1 `gid`, đặt trạng thái **Occluded** tại các frame bị che thay vì cấp ID mới, và ghi chú 2 dòng `chỉ 1 người gán` ở frame 4, 9 trong `khac_biet_p2.csv` là hành vi hợp lệ do che khuất.
2. **Car `gid 3` bị che ở giữa khúc (frame 11 ở khúc 9–15 và frame 17–20 ở khúc 15–24):** Ở Phase 1, `Car gid 3` bị thiếu khối tại frame 11; sang Phase 2, Hạ đã bổ sung khối ở frame 11 để Track liền mạch qua khúc 9–15. Tương tự ở khúc 15–24, `Car gid 3` bị `Car gid 2` che khuất trong các frame 17–20 và ở bản gốc `goc/4.json` bị đặt nhầm `Outside=true` tại frame 17 (làm ngắt Track trước khi xe hiện lại ở frame 21). Qua kiểm chéo, Hùng đã sửa frame 17 thành `Outside=false`, `Occluded=true` để giữ liên tục 1 Track duy nhất từ frame 0 đến 24.
3. **Pedestrian `gid 11` bị tách `CUBOID SHAPE` tại frame gối 9 (và rà lỗi tách Track/`gid` toàn nhóm):** Trong bản P2 đầu tiên của khúc 9–15, `Pedestrian gid 11` ở frame 9 `(23.04, 8.62)` bị bỏ sót khi gộp nên nằm riêng dạng `CUBOID SHAPE`, trong khi các frame 10–15 là một `CUBOID TRACK` riêng chưa điền `gid` (tương tự quá trình soát toàn nhóm cũng phát hiện sớm ca `gid 2` tách Track và `gid 3` nhầm `17`). Nhóm chốt gộp lại khối frame 9 vào chung Track `gid 11` (chạy liền F9–F15) và soát lại toàn bộ chuỗi bằng **Color by → Instance** trước khi ghép `nop_bai/p2/nhom.json` (17 Track, 0 khối lẻ).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

- **Quy ước sớm về kích thước chuẩn theo Track và ngưỡng lệch 15%:** Nên nêu rõ ngay từ đầu Phase 1 cách dùng kích thước tham khảo khi đám điểm LiDAR thưa hoặc bị che một phần, đồng thời khuyến nghị chuẩn hóa kích thước thống nhất ngay khi gán khối để giảm các cảnh báo lệch kích thước >15% ở frame gối khi sang Phase 2.
- **Hướng dẫn nhận diện sớm ca `Occluded` tại frame gối nhau:** Bổ sung mục hướng dẫn cách đối chiếu quỹ đạo trước–sau khi một vật mất điểm đúng tại frame gối (như `gid 10` ở frame 4, 9) và phân biệt rõ `Occluded (Q)` với `Outside (O)` (như `Car gid 3` ở frame 17–20) để tránh cấp nhầm `gid` mới hoặc ngắt Track sớm.
- **Checklist bắt buộc trước khi Backup Task ở Phase 2:** Yêu cầu mỗi thành viên trước khi xuất `annotations.json` phải: (1) bật **Color by → Instance** tua đủ khúc để phát hiện khối `CUBOID SHAPE` bị sót chưa gộp, (2) kiểm tra mọi mục trong bảng Objects đều có `gid` không trống, và (3) đối chiếu bảng tọa độ tâm tại cả hai đầu frame gối trước khi push.
