# Bản đồ Việt Nam — 34 tỉnh, thành phố

App bản đồ tương tác cấp tỉnh, cùng bộ với app Quảng Trị 78 xã/phường
(`bathanhtran.github.io/ban-do-quang-tri/`).

## File

- `index.html` — app 1 trang (Leaflet 1.9.4 qua CDN, tile tối CartoDB).
- `viet-nam-34-tinh.geojson` — 199 KB, 34 tỉnh/thành sau đơn giản hóa hình học.

## Dữ liệu

Nguồn: thanglequoc/vietnamese-provinces-database (GitHub, MIT, v5.2.0),
thư mục `json/geojson/<mã>_<tên>/<mã>_<tên>.geojson` — mỗi file là viền
1 tỉnh. Gộp 34 file + đơn giản hóa Douglas-Peucker (dung sai 0,004° ≈ 450 m)
+ làm tròn tọa độ 4 chữ số thập phân bằng script `/tmp/gop-tinh.py`.

Đã kiểm chứng 05/12/2026:

- Đúng 34 đơn vị, tên không trùng: 9 thành phố trực thuộc Trung ương
  (Hà Nội, TP. Hồ Chí Minh, Hải Phòng, Đà Nẵng, Cần Thơ, Huế, Đồng Nai
  lên thành phố 30/4/2026, Quảng Ninh 1/9/2026, Bắc Ninh 20/9/2026)
  + 25 tỉnh.
- Tổng diện tích 331.325,6 km² (cộng từ trường `areaKm2` của dữ liệu gốc).
- Quần đảo Hoàng Sa, Trường Sa có trong dữ liệu (đa giác đảo xa ở kinh độ
  > 111°); khung nhìn mặc định chỉ ôm đất liền để bản đồ chính lớn, rõ —
  xem đảo bằng nút “Hoàng Sa · Trường Sa” hoặc kéo bản đồ sang phải.

## Tính năng

- Bấm vào từng tỉnh xem tên đầy đủ, diện tích, mã tỉnh.
- Tỉnh Quảng Trị có thêm nút “Xem 78 xã, phường →” dẫn tới app chi tiết
  `/ban-do-quang-tri/`; tỉnh khác ghi rõ “chưa có bản đồ xã/phường”.
- Tìm kiếm gõ không dấu; nút “Toàn quốc” về khung cả nước.
- Màu nền các tỉnh chỉ để phân biệt, không mang ý nghĩa số liệu.

## Chạy thử / đưa lên GitHub Pages

Mở qua HTTP(S) (GitHub Pages hoặc `python3 -m http.server`) — `fetch`
GeoJSON không chạy khi mở trực tiếp file HTML. Cần mạng để tải Leaflet,
tile nền và font Google Fonts; không mạng vẫn hiện đủ ranh giới trên nền tối.
