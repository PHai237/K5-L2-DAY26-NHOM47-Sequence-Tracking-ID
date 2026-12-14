# Báo cáo cá nhân — Lê Trần Phi Hùng (2A202603353)

## 1. Thông tin thành viên

- Họ tên: Lê Trần Phi Hùng
- MSSV: 2A202603353
- Email: 26ai.hungltp@vinuni.edu.vn.
- STT trong nhóm: 4
- Khúc phụ trách: frame 15–24
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

Tôi phụ trách gán và theo dõi các object trong khúc frame 15–24, nối `gid` qua các frame và chỗ giao với khúc trước, cập nhật sổ ID chung, đồng thời lưu bản gốc và bản sau chỉnh sửa của Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh và thống nhất:** Tham gia chốt các trường hợp được ghi trong `QUYET_DINH.md`, gồm lớp `Cyclist` cho object tại khoảng (29.6, 4.2), hướng xe Car tại khoảng (23.8, 6.1), và hướng của ba pedestrian ở khoảng 36 m. Các quyết định giúp thống nhất cách gán lớp và hướng giữa các thành viên.
- **Phase 1:** Lưu kết quả cá nhân tại `nop_bai/p1/4.json`; tệp hiện có 92 shape gồm Car, Pedestrian, Cyclist và Van, trên các frame hiệu chỉnh 0, 12 và khúc phụ trách 15–24.
- **Kiểm chéo và chỉnh sửa:** Với Car GID 3, frame 17 được sửa thành `Outside=false`, `Occluded=true` vì xe bị Car GID 2 che trong các frame 17–20. Không thay đổi vị trí hay kích thước khối. Bản P2 đầu tiên được giữ riêng để đối chiếu.
- **Phase 2 và sổ ID:** Duy trì GID chung tại các object ở phần nối, gộp track Car GID 3 và ghi thêm Car GID 17 (xe xa bên trái, x≈39; frame 18–24). Cập nhật `frame_cuoi` trong `SO_ID.csv` theo kết quả theo dõi, giữ nguyên `frame_dau` hiện có.

## 4. Bằng chứng

- Phase 1: `nop_bai/p1/4.json`
- P2 sau chỉnh sửa: `nop_bai/p2/4.json`
- Bản P2 đầu tiên trước chỉnh sửa: `nop_bai/p2/goc/4.json`
- Sổ ID: `SO_ID.csv`
- Các quyết định và kiểm chéo của nhóm: `QUYET_DINH.md`, `KIEM_CHEO.md`
- Backup task P2 cuối cùng được xuất từ CVAT: `P2_labelled_round2.zip` (không đưa ZIP này vào Git).

## 5. Tự đánh giá và bài học rút ra

Qua phần việc này, tôi củng cố cách nối track bằng GID chung và cập nhật sổ ID theo phạm vi frame thực tế. Tôi cũng phân biệt rõ `Outside` với `Occluded`: object vẫn còn trong cảnh nhưng bị che thì cần đánh dấu occlusion, không kết thúc track. Việc giữ bản gốc riêng giúp truy lại trạng thái trước chỉnh sửa và đối chiếu kết quả cuối.