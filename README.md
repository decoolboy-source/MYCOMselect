# MYCOMselect — Chọn máy nén MYCOM (PWA)

Ứng dụng web (PWA) chọn máy nén trục vít **MYCOM (Mayekawa)** theo điều kiện
vận hành, chạy **offline** sau lần mở đầu tiên. Song ngữ Việt/Anh. Có giỏ chọn
thiết bị và xuất phiếu yêu cầu báo giá (CSV / PDF / Word).

Tách từ [MCselect](https://decoolboy-source.github.io/MCselect/) (tra cứu đa hãng):
cùng giao diện và tính năng, chỉ giữ dữ liệu MYCOM, bỏ bước chọn hãng.

- Địa chỉ: https://decoolboy-source.github.io/MYCOMselect/
- Dữ liệu: 26 series, 646 điểm vận hành, môi chất NH3 (R717):
  - 2 cấp: 1610SLC, 1612SSC, 1612MSC, 1612LSC, 2016SSC, 2016MSC, 2016LSC, 2520SSC, 2520MSC, 2520LSC
  - 1 cấp SCV: N160VSD, N160VMD, N160VLD, N200VSD, N200VMD, N200VLD, N250VSD, N250VMD,
    N250VLD, N250VLLD
  - 1 cấp J2 (chỉ tầng cao, −8…+2 °C): N170J2S, N170J2M, N170J2L, N220J2S, N220J2M, N220J2L

## Cấu trúc thư mục

```
index.html      Giao diện (bộ lọc + kết quả + trang Báo cáo)
nasa-ui.css     Giao diện CHUNG các app chọn thiết bị (giống hệt ECselect/EEselect/MCselect)
icons.js        Bộ icon CHUNG (trích từ Lucide, chạy offline)
data-io.js      Xuất/Nhập dữ liệu JSON (chuẩn chung)
oil.js          Bảng dầu nạp máy nén (lít/bộ, Không Eco / Có Eco)
handbook.js     Engine tab Sổ tay (thẻ, tìm kiếm, máy tính mốc bảo trì, checklist) — dùng lại được cho app khác
handbook-data.js Nội dung Sổ tay của MYCOM (song ngữ) — sửa/thêm thẻ ở đây
style.css       Phần riêng của app
app.js          Logic lọc, hiển thị, song ngữ, giỏ chọn, xuất phiếu
data.json       Dữ liệu máy nén MYCOM (cùng cấu trúc với MCselect, chỉ 1 hãng)
manifest.json   Khai báo PWA
sw.js           Service Worker — cache offline
icon-*.png      Icon app
```

## Chạy thử trên máy

App là file tĩnh, không cần cài gói. Mở bằng một web server bất kỳ, ví dụ:

```
python -m http.server 8080
```

rồi vào http://localhost:8080/. (Không mở trực tiếp bằng `file://` vì
`fetch("data.json")` và Service Worker không chạy.)

## Triển khai

Repo GitHub `decoolboy-source/MYCOMselect`, bật GitHub Pages từ nhánh `main`
(thư mục gốc). App chạy tại `/MYCOMselect/` trên cùng origin với site chính và
các PWA khác.

Quy ước chung origin:

- Service worker đăng ký tương đối: `register('./sw.js', { scope: './' })`.
- Cache tên `MYCOMselect-v<số>`; khi kích hoạt chỉ xóa cache có tiền tố này.
- Khóa localStorage có tiền tố `MYCOMselect:` (`lang`, `cart`, `projectInfo`,
  `commercialTerms`). Không dùng chung khóa với MCselect.
- File xuất dữ liệu: `MYCOMselect_YYYYMMDD.json` (`app: "MYCOMselect"`,
  `schemaVersion: 1`). File xuất từ MCselect **không** nhập được vào đây (khác `app`).

Cập nhật bản mới: tăng `CACHE_NAME` trong `sw.js` và `BUILD_VERSION` trong
`app.js`, push lên `main`. Người dùng đóng hẳn app rồi mở lại; dòng "build ..."
cuối trang phải khớp bản mới.

## Luồng sử dụng

1. Môi chất lạnh
2. Nhiệt độ ngưng tụ
3. Nhiệt độ bay hơi
4. Tra theo **Model** hoặc theo **Năng suất lạnh (kW)** — theo công suất sẽ
   hiện 10 model gần nhất, bấm để xem chi tiết
5. Kết quả có ô **Dầu nạp** (lít/bộ, Không Eco / Có Eco) lấy từ bảng dầu theo series.
6. Nhập số lượng → "Thêm vào báo cáo" → trang Báo cáo: thông tin dự án, điều
   kiện thương mại, xuất CSV / In-PDF / Word (.doc là HTML có namespace `mso`,
   không phải `.docx`).

Màn hình **Dầu nạp** (nút trên thanh đầu / thanh dưới): chọn model, cấu hình Eco, số máy,
% dự phòng → tổng lít dầu cần mua; kèm bảng đủ 24 model.

Màn hình **Sổ tay** (nút trên thanh đầu / thanh dưới, link thẳng `index.html#so-tay`): các thẻ
kiến thức thu gọn được, tìm không dấu, lọc theo Trục vít / Piston / Chung:

- Đọc tên model trục vít; giới hạn vận hành trục vít và piston; giới hạn khởi động/dừng.
- Dầu bôi trơn (lịch thay/phân tích, thang màu ASTM, rò đệm kín), lọc, cân đồng trục, dây đai.
- Theo dõi hằng ngày kèm nguyên nhân bất thường; bảng bảo dưỡng định kỳ đến 48 tháng.
- Máy tính mốc bảo trì: nhập số giờ chạy → mốc vừa qua / kế tiếp / còn lại của từng việc.
- Ký hiệu thông số MyPro Touch; checklist chạy thử trục vít (tick lưu trong máy).
- Bộ điều khiển MyPro Touch; điểm mạnh MYCOM.

Nguồn: tài liệu tiếng Việt của Mayekawa Việt Nam (bảo dưỡng trục vít / piston, cập nhật 2020),
form ghi thông số vận hành, checklist chạy thử. App chỉ tóm tắt số liệu, không kèm file gốc.
Khóa localStorage: `MYCOMselect:hbMaint` (loại máy, giờ chạy), `MYCOMselect:hbChecks` (checklist).

## Cập nhật dữ liệu

Bảng dầu nạp nằm trong `oil.js` (nguồn: `Compressor_Lubricant.csv`). Cột `sel` ghép mã đặt
hàng MCN… với mã series trong `data.json` — hai mã là cùng một máy (vd. `MCN 200S-L/51` ↔
`N200VSD`, `MCN2016LSC-L/51` ↔ `2016LSC`). Một mã dầu ứng với nhiều series thì `sel` là mảng
(vd. `MCN170J-L/51` ↔ `["N170J2S","N170J2M","N170J2L"]`). Model chưa có dữ liệu chọn máy để `sel: null`.

Dữ liệu chọn máy tra bằng phần mềm MYCOMW 29_Ver.4.1 (nút Output to Excel), theo quy ước:

| Loại máy | Cổng | Tc (°C) | Te (°C) | Eco |
|---|---|---|---|---|
| SCV 1 cấp | H | 35 | −35…−31 | có |
| SCV 1 cấp | M | 35 | −30…−25 | có |
| SCV 1 cấp | L | 35 | −8…+2 | không |
| SCV booster | MB | 2 | −47…−37 | có |
| SCV booster | LB | 2 | −36…−35 | có |
| J2 (cổng V, Vi tự chỉnh) | V | 35 | −8…+2 | không |
| 2 cấp SSC/MSC/LSC | theo khuyến nghị từng Te (MBM/MBL/LBM/LBL…) | 35 | −47…−25 | có |

Luôn lấy đúng **cổng khuyến nghị** của hãng ở từng Te. Dòng J/J2 chỉ hợp tầng cao, nhiệt độ bay
hơi cao — không đưa điểm booster hay −35…−25 °C. N1610SLC có cổng cố định MB/L và hộp số tăng tốc;
dữ liệu có 3 tỉ số 50 Hz (cổng `MBL-52`, `MBL-53`, `MBL-54`, tốc độ máy nén ≈ 2610 / 3220 / 3870 v/ph).


Tên series 2 cấp theo chiều dài rotor: chữ đầu là rotor cấp 1, chữ thứ hai là rotor cấp 2
(vd. N2016MSC = cấp 1 200M, cấp 2 160S). Bảng dầu `oil.js` chưa có mã MCN cho các máy SSC/MSC
nên app không hiện ô dầu nạp cho các series này [CẦN XÁC NHẬN theo catalogue dầu].

`data.json` được duy trì trực tiếp trong repo này (MCselect đã ngừng và khóa trên GitHub từ
12/2026, không còn là nguồn dữ liệu). Mỗi điểm mới tra bằng MYCOMW, xuất Excel, rồi ghép vào
`data.json` theo quy ước trên; sau khi ghép phải cập nhật `meta.total_records`, `meta.total_series`.

## Giới hạn

- Không nội suy — chỉ tra đúng các mức nhiệt độ có trong dữ liệu nguồn.
- Dữ liệu chỉ để **tham khảo sơ bộ**; đối chiếu catalogue/phần mềm chính hãng
  trước khi chọn máy cho dự án thực tế.

## Công nghệ

HTML/CSS/JavaScript thuần, không framework, không thư viện ngoài, không
backend; không gửi dữ liệu đi đâu.

## Lịch sử phiên bản

### 1.2.0 — thêm 6 model 2 cấp SSC/MSC (24/12/2026)

- Thêm N1612SSC, N1612MSC, N2016SSC, N2016MSC, N2520SSC, N2520MSC (Tc 35, −47…−25 °C, có Eco,
  23 điểm mỗi model). Cổng khuyến nghị: LBM ở dải thấp, LBL từ −43/−42 °C (MSC) hoặc −38/−37 °C
  (SSC) trở lên. Tổng 26 series, 646 điểm. Cache `MYCOMselect-v14`.
- Bảng dầu chưa có mã cho các máy này (xem mục Cập nhật dữ liệu).

### 1.1.0 — thêm 10 model MYCOM (22/12/2026)

- Thêm N160VSD, N160VMD (SCV, cổng H/M/L/MB/LB), N170J2S/M/L, N220J2S/M/L (J2, chỉ −8…+2 °C),
  N1612LSC và N1610SLC (2 cấp, Tc 35, −47…−25 °C). Tổng 20 series, 508 điểm.
- Bảng dầu: ghép MCN 160S/160M, MCN170J/220J, MCN1610LSC/1612LSC với series mới; cột `sel`
  nhận mảng khi một mã dầu ứng với nhiều series.
- Cache `MYCOMselect-v13`.

### 1.0.0 — phát hành chính thức lần đầu (10/12/2026)

Đánh số lại phiên bản. Các bản trước ghi theo ngày (`YYYY-MM-DD.n`); từ bản này dùng `1.x.y`:
sửa lỗi tăng số cuối (1.0.1), thêm tính năng tăng số giữa (1.1.0). Số `CACHE_NAME` trong `sw.js`
vẫn tăng riêng mỗi lần cập nhật.

### 2026-12-09.1 — giao diện chung nasa-ui v2

Màu chủ đạo xanh chung cho mọi công cụ (màu nhóm máy nén chỉ còn ở ô icon), font Be Vietnam Pro tự host, chữ không nhỏ hơn 13px, thanh tab trên PC, menu ⋯ (Giao diện theo máy/sáng/tối, Cài đặt app, Các công cụ khác). Lựa chọn sáng/tối lưu ở khóa chung `nasa-ui:theme`.

### 2026-11-27 — `MYCOMselect-v4`, build 2026-11-27.3

Thêm tab **Sổ tay** (handbook.js + handbook-data.js): 18 thẻ kiến thức vận hành – bảo dưỡng máy
trục vít và piston, máy tính mốc bảo trì theo giờ chạy, checklist chạy thử. Thanh dưới thành 4 mục.

### 2026-11-27 — `MYCOMselect-v2`, build 2026-11-27.1

Chuyển công cụ "Lubricant Mycom" từ Toolkits (AppThermoEngine) sang đây: màn hình Dầu nạp và ô
dầu nạp trong kết quả chọn máy. Bỏ chức năng nạp CSV của bản cũ (dữ liệu đã nằm sẵn trong `oil.js`).

### 2026-11-26 — bản đầu `MYCOMselect-v1`

Tách từ MCselect build 2026-11-20.1: chỉ dữ liệu MYCOM, ẩn bước chọn hãng (tự
chọn MYCOM), đánh số lại các bước 1–5, khóa lưu trữ/cache/xuất dữ liệu riêng
tiền tố `MYCOMselect`.
