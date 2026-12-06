# VNG Warehouse – Camera Map (web tĩnh)

Không có server. Chỉ cần 3 thứ: `index.html`, `cameras.json`, thư mục `maps/`.

## Đưa lên GitHub Pages
1. Tạo repo, đưa toàn bộ nội dung thư mục này lên (giữ nguyên cấu trúc).
2. Settings -> Pages -> Deploy from branch (main, thư mục root).
3. Link web: https://<tên>.github.io/<repo>/

## Dữ liệu: cameras.json
Mỗi camera: {"id":"CAM-001","block":"B","zone":"A1","pathway":"3","x":0.3,"y":0.4}
(x, y là tỉ lệ 0..1 trên ảnh bản đồ; bạn không cần tự nhập, dùng chế độ chỉnh sửa bên dưới.)

## Thêm / kéo camera (chế độ chỉnh sửa)
Mở  <link web>/?edit   (VD: https://.../repo/?edit)
- "+ Thêm camera" -> click lên bản đồ -> nhập ID, Zone, Pathway -> Lưu.
- Kéo marker để dời tới đúng vị trí; chọn camera -> Sửa / Xoá.
- Bấm "Xuất JSON" -> "Tải cameras.json" (hoặc Sao chép), thay file cameras.json trong repo rồi commit.
- Thay đổi chỉ lưu nháp trong trình duyệt của bạn cho tới khi bạn commit; người xem không thấy chế độ này và không thể làm thay đổi dữ liệu.
- Nếu mở file bằng double-click (file://) trình duyệt chặn đọc cameras.json: dùng nút "Mở JSON" để nạp file, hoặc xem trên GitHub Pages / VS Code Live Server.

## Tuỳ chỉnh
Danh sách Zone gợi ý và đường dẫn ảnh Block nằm đầu script trong index.html (BLOCKS, PRESET_ZONES).
