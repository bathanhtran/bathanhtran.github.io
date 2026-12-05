# Bản đồ Quảng Trị — 78 xã, phường (app 1 trang)

App tương tác hiển thị bản đồ tỉnh Quảng Trị theo cấu trúc hành chính mới
từ 01/07/2025: 69 xã + 8 phường + 1 đặc khu Cồn Cỏ (không còn cấp huyện).

## File

- `index.html` — app 1 trang, Leaflet 1.9.4 qua CDN, nền tile tối CartoDB
  dark_matter, phong cách Brand Kit A (nền #0B1220, cyan #22D3EE).
- `quang-tri-78.geojson` (237 KB) — 78 xã/phường, hình học đơn giản hóa +
  thuộc tính đầy đủ (code, fullName, level, areaKm2). Đã kiểm: 78 feature,
  tên không trùng, tổng diện tích 12.700,0 km².
- `quang-tri-tinh.geojson` (308 KB) — viền toàn tỉnh (1 feature), vẽ đè
  1 lớp riêng.

## Tính năng

- Bấm vào từng đơn vị: panel bên hiện tên đầy đủ, diện tích (km²), mã đơn vị.
- Tìm kiếm tên xã/phường, gõ không dấu cũng tìm được.
- Nút "Toàn tỉnh" zoom về viền tỉnh; nút "Đảo Cồn Cỏ" phóng to riêng đảo
  (chỉ 2,30 km², có chấm đánh dấu màu hồng trên biển).
- Màu nền phân biệt theo cấp: xã = mint, phường = hổ phách, đặc khu = hồng đỏ.
- Không có thêm số liệu nào ngoài diện tích + mã đơn vị từ nguồn gốc.

## Đưa lên GitHub Pages

Copy cả thư mục `app/` vào repo `bathanhtran.github.io` (ví dụ thư mục
`ban-do-quang-tri/`), commit + push. App chạy tại
`https://bathanhtran.github.io/ban-do-quang-tri/` (mở qua HTTP(S), không
mở trực tiếp file HTML vì `fetch` GeoJSON cần máy chủ web).

## Nguồn dữ liệu

thanglequoc/vietnamese-provinces-database (MIT, v5.2.0). Ranh giới chỉ
dùng để trình bày, không dùng cho pháp lý/địa chính.
