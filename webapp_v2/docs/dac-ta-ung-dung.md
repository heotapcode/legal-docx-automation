# ĐẶC TẢ ỨNG DỤNG: SOẠN HỒ SƠ ĐĂNG KÝ DOANH NGHIỆP TỰ ĐỘNG

> Tài liệu này dùng để dựng lại ứng dụng trên nền tảng khác (ví dụ Google AI Studio). Nó mô tả **ứng dụng làm gì,
> dữ liệu ra sao, quy tắc nghiệp vụ nào bắt buộc**. Phần "Gợi ý kỹ thuật" ở cuối là đề xuất, không bắt buộc.
> Mọi dữ liệu người trong tài liệu là dữ liệu giả. Các chỗ `<...>` là thông tin chủ dịch vụ tự điền.

---

## 1. Tổng quan

**Mục đích:** Người dùng (chủ doanh nghiệp, kế toán, đơn vị dịch vụ) chọn một thủ tục đăng ký doanh nghiệp,
điền thông tin trên form theo từng bước, rồi tải về **trọn bộ hồ sơ Word (.docx) đã điền sẵn**, nén trong một file
`.zip`, sẵn sàng in, ký và nộp lên Cổng thông tin quốc gia về đăng ký doanh nghiệp.

**Mô hình kinh doanh:**
- Tự soạn hồ sơ: **miễn phí**. Đổi lại, trước khi tải, khách để lại họ tên + số Zalo (khách tiềm năng).
- Nhờ nộp trọn gói: khách chọn gói dịch vụ, đặt cọc qua mã QR chuyển khoản, gửi hồ sơ đã ký (scan qua Zalo hoặc
  bản giấy qua bưu điện), chủ dịch vụ nộp hộ và báo kết quả.
- Đối tác giới thiệu (kế toán, đại lý): có link riêng `?ref=<mã>`, được hoa hồng theo % doanh thu khách mình giới thiệu.

**Người dùng:**
| Vai trò | Làm gì |
|---|---|
| Khách (không đăng nhập) | Xem trang giới thiệu, chọn thủ tục, điền form, tải hồ sơ, chọn nhờ nộp, quét mã QR đặt cọc. |
| Quản trị viên (đăng nhập) | Xem và chăm sóc khách tiềm năng, quản lý đối tác và hoa hồng, sửa bảng giá / Zalo / tài khoản ngân hàng / mã đo lường, sửa thông tin người nhận ủy quyền, quản lý bộ mẫu Word (bản nháp, xem trước, xuất bản, quay lại phiên bản cũ). |

**Ngôn ngữ giao diện:** tiếng Việt toàn bộ. Tiền tệ VNĐ. Ngày dạng `DD/MM/YYYY`.

---

## 2. Sơ đồ trang

| Đường dẫn | Nội dung | Ai xem |
|---|---|---|
| `/` | Trang giới thiệu: tiêu đề, nút "Tạo hồ sơ miễn phí", 3 bước làm, so sánh Tự nộp / Nhờ nộp, bảng giá, danh sách thủ tục theo nhóm, hỏi đáp, kêu gọi cuối trang. | Công khai |
| `/thanh-lap-cong-ty` | Trang đích quảng cáo cho nhóm "Thành lập mới" (cùng bố cục trang giới thiệu, chỉ hiện thủ tục và gói giá của nhóm này, bấm thủ tục vào thẳng form). | Công khai |
| `/thay-doi-dang-ky-kinh-doanh` | Trang đích quảng cáo cho nhóm Thay đổi / Tăng vốn / Giảm vốn / Chuyển nhượng / Cấp lại. | Công khai |
| `/thu-tuc/<id>` | Trang riêng từng thủ tục (tự dựng từ định nghĩa thủ tục): hồ sơ gồm những văn bản nào (kèm ghi chú "tùy trường hợp", "mỗi người một bản"), cần chuẩn bị thông tin gì, các bước sau khi có hồ sơ, gói giá phù hợp, hỏi đáp, thủ tục liên quan, nút vào form. | Công khai |
| `/app#/wizard` | Ứng dụng soạn hồ sơ (wizard 4 bước). `/app#/wizard?t=<id>` mở thẳng thủ tục `<id>`. | Công khai |
| `/app#/admin` | Trang quản trị. | Đăng nhập |
| `/robots.txt`, `/sitemap.xml` | Cho máy tìm kiếm. Chặn `/api/` và `/app`. Sitemap gồm `/`, 2 trang đích, mọi `/thu-tuc/<id>`. | Công khai |

Các trang công khai phải dựng sẵn nội dung ở máy chủ (tốt cho Google), có thẻ tiêu đề, mô tả, đường dẫn chuẩn,
dữ liệu có cấu trúc (Organization, FAQPage, BreadcrumbList), hỗ trợ chế độ sáng/tối, dùng tốt trên điện thoại.

---

## 3. Wizard soạn hồ sơ (4 bước)

Thanh tiến trình: "Bước X/4: ...".

**Bước 1 – Chọn thủ tục.** Danh sách thủ tục chia theo nhóm (`category`), có ô tìm kiếm. Bấm một thủ tục để sang bước 2.

**Bước 2 – Điền thông tin.** Form vẽ tự động từ định nghĩa thủ tục (mục 5): mỗi "bước con" là một thẻ có tiêu đề,
trong đó là các ô nhập. Yêu cầu:
- Ô bắt buộc có dấu `*`; còn trống thì không cho đi tiếp, cuộn tới và tô đỏ ô lỗi, hiện lời nhắn tiếng Việt.
- Ẩn/hiện ô và bước con theo điều kiện `show_if` ngay khi người dùng nhập. Ô đang ẩn không bị kiểm tra.
- Ô kiểu `mst_lookup` có nút "Tra cứu": gọi dịch vụ tra mã số thuế, tự điền tên công ty, địa chỉ (tách số nhà / xã
  phường / tỉnh thành nếu được).
- Ô người (`person`) và phần tử danh sách có họ tên + CCCD: có nút **"Quét CCCD"** (chụp ảnh hoặc chọn ảnh căn cước
  / màn hình VNeID). Đọc được: họ tên, ngày sinh, giới tính, số CCCD, địa chỉ thường trú (tách 3 phần). Ưu tiên đọc
  mã QR trên thẻ; không có QR thì nhận dạng chữ. Kiểm tra chéo: chữ số thứ 4 của CCCD mã hóa giới tính và thế kỷ
  sinh (0/1 = Nam/Nữ thế kỷ 20, 2/3 = Nam/Nữ thế kỷ 21); lệch thì cảnh báo.
- Danh sách thành viên có thanh phân bổ vốn: nhập vốn góp thì tự tính tỷ lệ % = vốn góp / vốn điều lệ; sửa vốn
  điều lệ thì tính lại cả danh sách.
- Ô tiền: tự thêm dấu phân cách hàng nghìn khi gõ, hiện dòng "Bằng chữ: ..." ngay dưới.
- Bên cạnh form có danh sách "Hồ sơ sẽ gồm" (tên các file sẽ sinh, cập nhật theo điều kiện).
- Nếu thủ tục có `shortcut`: hiện nút chuyển sang thủ tục gộp, mang theo dữ liệu đã nhập.
- Lưu nháp dữ liệu form trên trình duyệt để lỡ tải lại trang không mất (trừ số CCCD nếu muốn chặt chẽ hơn).

**Bước 3 – Chọn mã ngành** (chỉ khi thủ tục có `has_nganh: true`, nếu không thì nhảy thẳng bước 4).
- Ô tìm theo mã hoặc theo tên (không dấu vẫn tìm được, ví dụ "ban ca phe"). Kết quả xếp theo độ khớp: trùng mã
  100, mã bắt đầu bằng chuỗi gõ 85, chứa 65, khớp tiểu mục cấp 5 70; theo tên: trùng 100, chứa (càng gần đầu càng
  cao) tối đa 85.
- Gõ mã cũ (VSIC theo QĐ 27/2018) thì gợi ý mã mới (QĐ 36/2025), ví dụ 6201 → 6211, 6219; 4511 → 4661, 4781.
- Có các **gói ngành mẫu** (combo theo lĩnh vực: xây dựng, thương mại, công nghệ…) để thêm nhiều ngành một lần.
- Danh sách đã chọn: đánh dấu đúng **một ngành chính**, sửa được phần "chi tiết" của từng ngành, xóa ngành.

**Bước 4 – Xác nhận và tải.** Tóm tắt thông tin chính, danh sách file, nút **"Tải trọn bộ hồ sơ"**.
Bấm nút → hiện cửa sổ **để lại thông tin** (mục 7) → gửi dữ liệu lên máy chủ → nhận file `.zip` → trình duyệt tự tải.
Lỗi dữ liệu (máy chủ trả 422) thì quay về bước 2 và tô đúng ô lỗi.

---

## 4. Định dạng dữ liệu khi sinh hồ sơ

Yêu cầu gửi lên:
```json
{
  "template_name": "<id thủ tục>",
  "data": { "...các ô của form...": "..." },
  "ma_nganh": [ { "ma": "4632", "ten": "Bán buôn thực phẩm", "is_main": true } ],
  "lead": { "name": "Nguyễn Văn Thử", "phone": "0900000000", "role": "chu_dn", "consent": true,
            "delegated": false, "package": null, "delivery": null, "source": { "utm_source": "google" } }
}
```
Trả về: file `.zip` (tên `Ho_So_<tên thủ tục>.zip`). Đầu đáp có thêm `X-Lead-Package` (gói nên chào) và
`X-Lead-Code` (mã hồ sơ để đặt cọc, chỉ khi nhờ nộp). Dữ liệu sai: mã 422 kèm
`{"detail": "...", "errors": [{"field": "...", "message": "...", "index": 0, "list": "thanh_vien"}]}`.

---

## 5. Định nghĩa một thủ tục (`_schema.json`)

Mỗi thủ tục = một thư mục gồm các file Word mẫu + một file định nghĩa JSON. **Thêm thủ tục mới không phải viết code**,
chỉ thêm thư mục. Cấu trúc:

```json
{
  "id": "tang-von-cong-ty-tnhh-1-tv",
  "name": "Tăng vốn công ty TNHH 1 TV",
  "display_name": "Tăng vốn công ty TNHH 1 TV",
  "category": "Tăng vốn",
  "description": "Hồ sơ tăng vốn điều lệ cho Công ty TNHH Một thành viên",
  "has_nganh": false,
  "steps": [
    { "id": "company", "title": "Thông tin doanh nghiệp", "fields": [
      { "key": "ten_cong_ty_vn", "label": "Tên công ty", "type": "text", "required": true },
      { "key": "ma_so_thue", "label": "Mã số thuế", "type": "mst_lookup", "required": true },
      { "key": "von_cu_so", "label": "Vốn cũ", "type": "money", "required": true },
      { "key": "von_moi_so", "label": "Vốn mới", "type": "money", "required": true,
        "validate": { "greater_than": "von_cu_so", "message": "Vốn mới phải lớn hơn vốn cũ" } },
      { "key": "tinh_dang_ky", "label": "Tỉnh/Thành phố nơi đăng ký", "type": "select",
        "options_source": "tinh_thanh", "default": "Hà Nội", "required": true }
    ]}
  ],
  "documents": [
    { "file": "01. Thông báo thay đổi ĐKKD.docx" },
    { "file": "02. Quyết định.docx", "when": { "field": "ddpl_changed", "equals": true } },
    { "file": "05. Hợp đồng chuyển nhượng.docx", "repeat_for": "chuyen_nhuong", "repeat_with": "giao_dich_chuyen_nhuong" },
    { "file": "03. Danh sách thành viên.docx", "post": ["fill_member_table"] }
  ]
}
```

### 5.1. Kiểu ô nhập
| Kiểu | Hành vi |
|---|---|
| `text`, `number`, `phone`, `email` | Ô nhập thường. `phone`: 10 số bắt đầu bằng 0. |
| `money` | Định dạng `1,000,000` khi gõ, hiện số tiền bằng chữ. |
| `percent` | Số 0–100. |
| `date` | Nhập `DD/MM/YYYY`. |
| `cccd` | 12 chữ số. |
| `mst_lookup` | Ô mã số thuế + nút tra cứu. |
| `select` | Danh sách chọn. Lấy lựa chọn từ `options` (`[{value,label}]`), hoặc `options_source: "tinh_thanh"` (34 tỉnh/thành sau sáp nhập 2025), hoặc `options_from: "<khóa danh sách>"` (chọn một người trong danh sách khác; giá trị lưu là số thứ tự `"0"`, `"1"`…, hiện dạng `#2: NGUYỄN VĂN A`). |
| `checkbox_group` | Chọn nhiều, giá trị là mảng. |
| `person` | Nhóm ô cố định cho một người, sinh các biến phẳng `<key>_ho_ten`, `<key>_gioi_tinh` (Nam/Nữ), `<key>_ngay_sinh`, `<key>_so_cccd`, `<key>_dia_chi_so_nha`, `<key>_dia_chi_xa_phuong`, `<key>_dia_chi_tinh_thanh`. Có nút quét CCCD. |
| `list` | Danh sách lặp, khai báo các ô con trong `item`; nút Thêm/Xóa; `min`/`max` số phần tử. Dữ liệu là mảng object. Có `auto_ratio: {"part":"von_gop","total":"von_dieu_le_so","target":"ty_le"}` thì tự tính tỷ lệ. |

Các khóa khác của ô: `label`, `required`, `placeholder`, `help`, `default`, `show_if`, `validate`, `rules`.

### 5.2. Điều kiện (`show_if` ở ô/bước, `when` ở file)
```json
{ "field": "dkkd_selected", "contains": "A2" }
{ "field": "loai_hinh", "in": ["tnhh_2tv", "cp"] }
{ "field": "ddpl_changed", "equals": true }
{ "field": "tv_moi", "not_empty": false }
{ "all": [ {...}, {...} ] }   { "any": [ {...}, {...} ] }
```
Toán tử: `equals`, `not_equals`, `contains` (mảng chứa giá trị), `in`, `not_empty`. Mỗi điều kiện dùng đúng một
trong `field` / `all` / `any`.

### 5.3. Kiểm tra giá trị
- `validate` trên một ô: `pattern` (biểu thức chính quy), `min`, `max`, `min_age` (đủ tuổi tính từ ngày sinh),
  `greater_than` / `less_than` (so với ô khác), `message`.
- `rules` trên danh sách: `{ "sum": "ty_le", "equals": 100 }`, `{ "sum": "von_gop", "equals": "von_dieu_le_so" }`
  (so với giá trị ô khác), `{ "unique": "so_cccd" }`.
- **Cùng một bộ quy tắc kiểm tra phải chạy ở cả trình duyệt và máy chủ, cho kết quả giống hệt nhau.** Máy chủ luôn
  kiểm tra lại, không tin trình duyệt. Lỗi của phần tử danh sách mang `index` và `list` để giao diện trỏ đúng ô.

### 5.4. Quy tắc sinh file (`documents`)
- `file`: tên file Word mẫu. Đã khai báo `documents` thì phải liệt kê đủ mọi file trong thư mục.
- `when`: chỉ sinh khi điều kiện đúng. Ngoài dữ liệu form, điều kiện dùng được các biến tính sẵn:
  - `ddpl_changed`: `true` khi CCCD người đại diện cũ (`ddpl_cu`) khác người đại diện mới (`ddpl`); thiếu một trong hai → `true`.
  - `tv_moi`: danh sách thành viên (`thanh_vien`) đã chuẩn hóa.
  - `chuyen_nhuong`: danh sách giao dịch chuyển nhượng.
- `repeat_for` + `repeat_with`: sinh **một file cho mỗi phần tử** (mỗi thành viên, mỗi giao dịch). Hàm dựng ngữ
  cảnh và tên file: `xac_nhan_gop_von`, `giao_dich_chuyen_nhuong`, `giao_dich_chuyen_doi`, `giay_chung_nhan_gop_von`.
  Tên file thêm đuôi tên người, ví dụ `06. Hợp đồng chuyển nhượng - NGUYEN VAN A.docx`. Danh sách rỗng → sinh một lần.
- `post`: bước xử lý sau khi điền (điền bảng thành viên, bảng cổ đông sáng lập, bảng chủ sở hữu hưởng lợi, các điều
  khoản vốn trong Điều lệ, các mục biểu quyết trong Biên bản họp…). Xem mục 6.4.
- `fill_nganh_table` (mặc định `true`): mọi bảng trong file có cột "Tên ngành" + "Mã ngành" được điền lại theo danh
  sách ngành đã chọn (STT, tên ngành + chi tiết, mã ngành, đánh dấu ngành chính).
- `shortcut` (cấp gốc): nút chuyển sang thủ tục gộp, `{"template": "<thủ tục đích>", "preset": {...}, "map": {"von_moi_so": "von_dieu_le_so"}}`.
- `prepare` (cấp gốc): hàm dựng dữ liệu riêng chạy trước khi chuẩn hóa. Hiện có `chuyen_doi_1tv_2tv` (mục 6.5).

---

## 6. Quy tắc nghiệp vụ khi điền hồ sơ

### 6.1. Mẫu Word
- Biến trong mẫu: `{{ ten_bien }}`; đoạn văn có điều kiện: `{%p if dieu_kien %} ... {%p endif %}`; dòng bảng lặp:
  `{%tr for tv in thanh_vien %} ... {%tr endfor %}`. (Đây là cú pháp thư viện Python docxtpl. Nền tảng khác phải
  dùng thư viện tương đương hoặc chuyển cú pháp mẫu, xem mục 12.)
- Bộ lọc dùng trong mẫu: `| money` (ra `1,000,000`), `| so_thanh_chu` (ra chữ), `| co_quan_hkd` (từ tên xã/phường
  ra cơ quan đăng ký hộ kinh doanh: phường → "Phòng Kinh tế, Hạ tầng và Đô thị <Phường …>", xã/đặc khu → "Phòng Kinh tế <Xã …>"). Muốn dấu chấm:
  `| money | replace(',', '.')`.
- Chữ có dấu trong file Word có thể lưu dạng tổ hợp: luôn chuẩn hóa Unicode NFC trước khi so sánh chuỗi.
- Giữ nguyên định dạng mẫu (font Times New Roman, cỡ chữ, căn lề). Không chèn thêm câu chữ pháp lý ngoài mẫu.

### 6.2. Chuẩn hóa dữ liệu (chạy trước khi điền)
| Biến tạo ra | Quy tắc |
|---|---|
| `ngay_lap` | `ngày DD tháng MM năm YYYY` từ ô `ngay_lap` (nhận `DD/MM/YYYY` hoặc `YYYY-MM-DD`); trống = hôm nay. |
| `ngay_lap_ngan` | `DD/MM/YYYY`. |
| `noi_lap`, `phong_dkkd` | Từ `tinh_dang_ky`: tên địa danh để ghi "<nơi lập>, ngày…" và mặc định "Phòng Đăng ký kinh doanh <thành phố/tỉnh> <tên>" (tỉnh nào có tên riêng thì lấy từ danh mục). Tỉnh không có trong danh mục 34 tỉnh (ví dụ tên tỉnh cũ trước sáp nhập) → báo lỗi, không in sai địa danh. |
| `<người>_danh_xung` | "Ông" nếu giới tính chứa "nam", "Bà" nếu "nữ", ngược lại "Ông/Bà". |
| `dia_chi_day_du` (và `<người>_dia_chi_day_du`) | Ghép `số nhà, xã/phường, tỉnh/thành`, bỏ phần trống. Ngược lại, nhận địa chỉ một dòng thì tách được thành 3 phần. |
| `von_dieu_le_so`, `von_cu_so` | Định dạng `1.000.000.000` / `1,000,000,000` (theo mẫu); kèm `von_dieu_le_chu`, `von_cu_chu` bằng chữ. |
| `so_luong_cp_moi`, `so_luong_cp_cu` | Công ty cổ phần: vốn / 10.000 (mệnh giá mặc định 10.000đ). |
| `thanh_vien[i]` | Mỗi người thêm `danh_xung`, `dia_chi_day_du`, `von_gop` đã định dạng, `von_gop_chu`, `ty_le`. Thêm `tong_von_gop`, `tong_so_phieu` (1 phiếu biểu quyết = 1.000.000đ). |
| `ddpl_ty_le`, `ddpl_von_gop` | Người đại diện có trong danh sách thành viên (khớp CCCD hoặc họ tên) thì lấy vốn góp, tỷ lệ của họ; thiếu ngày sinh / CCCD / địa chỉ thì bổ sung từ danh sách. |
| `thu_ky_ho_ten` | Thư ký cuộc họp mặc định là thành viên khác người đại diện; không có thì là người đại diện. |
| `so_luong_co_dong` | `n/n` (số thành viên dự họp / tổng). |
| `chuc_danh_ky`, `chuc_vu_ky` | Theo loại hình: "CHỦ SỞ HỮU" / "GIÁM ĐỐC"… |
| `ma_nganh` | Danh sách ngành đã chọn, ngành chính lên đầu. |
| `uq_ho_ten`, `uq_so_cccd`, `uq_ngay_sinh`, `uq_gioi_tinh`, `uq_dia_chi`, `uq_sdt`, `uq_email` | Thông tin **người nhận ủy quyền** (nhân viên của dịch vụ đi nộp hồ sơ), lưu một chỗ, sửa trên trang quản trị, dùng cho mọi Giấy ủy quyền. |
| `options_from` | Số thứ tự được thay bằng bản sao đầy đủ của người được chọn (họ tên, CCCD, ngày sinh, địa chỉ…). |

### 6.3. Định dạng chữ và số
- **Tiền**: chỉ giữ chữ số, thêm dấu phân cách hàng nghìn; số âm giữ dấu `-`.
- **Số thành chữ** (tiếng Việt chuẩn): "Một tỷ năm trăm triệu đồng"; quy tắc: "linh" khi hàng chục = 0 và hàng đơn
  vị > 0 (một trăm linh năm), "mốt" khi đơn vị = 1 và chục ≥ 2 (hai mươi mốt), "lăm" khi đơn vị = 5 và chục ≥ 1
  (mười lăm, hai mươi lăm), "mười" cho chục = 1, "không trăm" cho nhóm có nhóm cao hơn khác 0 (một nghìn không trăm
  linh năm); đơn vị nhóm: nghìn, triệu, tỷ, nghìn tỷ; viết hoa chữ đầu, kết thúc bằng "đồng"; 0 → "Không đồng".
- **Ngày**: "ngày 05 tháng 12 năm 2026".

### 6.4. Bước xử lý sau khi điền (`post`)
| Tên | Việc làm |
|---|---|
| `fill_member_table` | Điền bảng Danh sách thành viên (TNHH 2 TV): mỗi thành viên một dòng (họ tên, ngày sinh, giới tính, CCCD, địa chỉ, vốn góp, tỷ lệ, thời hạn góp). |
| `fill_member_table_tang_von` | Như trên, có thêm cột vốn trước / sau khi tăng. |
| `fill_founders_table` | Bảng cổ đông sáng lập (cổ phần): số cổ phần = vốn / 10.000, giá trị, tỷ lệ. |
| `fill_cshhl_table` / `fill_cshhl_table_cp` | Bảng chủ sở hữu hưởng lợi: thành viên/cổ đông là cá nhân, tỷ lệ sở hữu (cổ phần: ghi vào cột cổ phần có quyền biểu quyết). |
| `fill_dieu_le_tlm_2tv`, `fill_dieu_le_tlm_cp` | Điều lệ thành lập mới: điền điều khoản danh sách thành viên/cổ đông, phần vốn góp. |
| `fill_qd_chuyen_doi`, `fill_dieu_le_chuyen_doi` | Quyết định và Điều lệ khi chuyển đổi 1 TV sang 2 TV. |
| `fill_bbh_tang_von_2tv`, `fill_bbh_tang_von_cp`, `fill_bbh_giam_von_cp`, `fill_bbh_giai_the_cp` | Biên bản họp: danh sách dự họp, số phiếu biểu quyết, tỷ lệ tán thành. |

### 6.5. Chuyển đổi TNHH 1 TV sang 2 TV (`prepare: chuyen_doi_1tv_2tv`)
Từ chủ sở hữu cũ `csh`, hình thức `hinh_thuc_cn` (`mot_phan`: chủ cũ giữ lại `csh_von_giu_lai` / `csh_ty_le`, là
Thành viên 1; `toan_bo`: chủ cũ rút hẳn) và danh sách thành viên mới `thanh_vien`: dựng danh sách thành viên đầy đủ
sau chuyển đổi và mỗi thành viên mới một giao dịch nhận chuyển nhượng từ chủ cũ (sinh Hợp đồng + Biên bản thanh lý
và Giấy chứng nhận góp vốn cho từng người).

### 6.6. Quy ước tên biến (dùng lại khi thêm thủ tục)
`ten_cong_ty_vn`, `ten_cong_ty_en`, `ten_cong_ty_viet_tat`, `ma_so_thue`, `dia_chi_so_nha|xa_phuong|tinh_thanh`
(trụ sở), `sdt_cong_ty`, `email_cong_ty`, `ddpl_…` (người đại diện theo pháp luật), `ddpl_cu_…` (người đại diện cũ),
`chu_tich_…` / `csh_…` (người ký quyết định / chủ sở hữu), `von_dieu_le_so`, `von_cu_so`, `thanh_vien` (danh sách
thành viên/cổ đông), `tv_cu` (thành viên trước thay đổi), `chuyen_nhuong` (giao dịch), `tinh_dang_ky`.
Hộ kinh doanh: `chu_ho_…`, `ten_hkd`, `hkd_dia_chi_…`, `hkd_sdt`, `von_kinh_doanh_so`, `thue_dia_chi_…`.

---

## 7. Phễu khách: để lại thông tin trước khi tải

Khi bấm "Tải trọn bộ hồ sơ", hiện cửa sổ:
1. **Họ tên** (bắt buộc), **Số Zalo** (bắt buộc; chấp nhận `+84…`, `84…`, có dấu cách/chấm; chuẩn hóa về 10 số bắt đầu
   bằng 0), **Bạn là**: Chủ doanh nghiệp / người sáng lập (mặc định) hoặc Kế toán / đơn vị dịch vụ.
2. Ô đồng ý (bắt buộc): "Tôi đồng ý để <tên đơn vị> lưu họ tên và số Zalo để liên hệ hỗ trợ hồ sơ này." Lưu nguyên
   văn câu đồng ý cùng bản ghi.
3. Hai nút: **"Tự nộp – tải hồ sơ"** và **"Nhờ nộp hộ"**.
   - Nhờ nộp → màn hình chọn gói: các gói giá (gói phù hợp thủ tục xếp đầu, gắn nhãn "Phù hợp hồ sơ này", hiện tiền
     cọc) và cách gửi hồ sơ đã ký: "Scan / chụp gửi qua Zalo" hoặc "Gửi bản giấy qua bưu điện" (hiện địa chỉ nhận).
4. Tải xong → màn hình cảm ơn:
   - Tự nộp: các bước tiếp theo theo nhóm thủ tục (mục 7.3), gợi ý gói nhờ nộp, nút nhắn Zalo.
   - Nhờ nộp: **mã QR VietQR đặt cọc** (số tiền = giá gói × tỷ lệ cọc, mặc định 50%, làm tròn), ngân hàng, số tài khoản,
     chủ tài khoản, nội dung chuyển khoản `<MÃ HỒ SƠ> <SỐ ZALO>`, các bước ký và gửi hồ sơ.

**Máy chủ lưu khách** (bảng `leads`): thời điểm, họ tên, số Zalo, vai trò, có nhờ nộp không, thủ tục, tên công ty,
số thành viên, điểm ưu tiên, gói, cách gửi, giá, tiền cọc, mã hồ sơ, nguồn khách, mã đối tác, câu đồng ý, trạng thái,
doanh thu, ghi chú. **Tuyệt đối không lưu số CCCD, địa chỉ hay dữ liệu hồ sơ của khách.**

Khách không lưu được (lỗi CSDL) vẫn cho tải hồ sơ. Sau khi lưu, gửi **email báo khách mới** cho chủ dịch vụ (chạy
nền, không làm chậm việc tải): họ tên, số Zalo (link `https://zalo.me/<số>`), thủ tục, nhờ nộp hay tự nộp, gói, cọc,
mã hồ sơ, nguồn khách, đối tác giới thiệu.

### 7.1. Nhóm thủ tục, gói nên chào, điểm ưu tiên
| Nhóm | Nhận biết theo `id` | Gói nên chào | Điểm cơ sở |
|---|---|---|---|
| thanh_lap | bắt đầu `thanh-lap-moi-cong-ty` | Khởi nghiệp (gói 2: Cơ bản) | 80 |
| ho_kd | `thanh-lap-ho-kinh-doanh` | Hộ kinh doanh | 65 |
| thay_doi | còn lại | Thay đổi đăng ký doanh nghiệp | 70 |
| giai_the | bắt đầu `giai-the`, `huy-bo` | Khác (báo giá) | 75 |
| tam_dung | bắt đầu `tam-dung`, `hoat-dong-lai` | Khác | 60 |
| khac | chứa `dia-diem` | Khác | 60 |

Điểm = điểm cơ sở + 15 nếu nhờ nộp + 5 nếu là kế toán, tối đa 100.

### 7.2. Tờ hướng dẫn đầu file .zip
Thêm file `00. Hướng dẫn nộp hồ sơ và bảng giá dịch vụ.docx` vào đầu .zip: các bước còn phải làm, cách ký (ký bút
mực xanh, không cần đóng dấu), **văn bản nào ai ký**, các gói dịch vụ, thông tin đặt cọc (nếu nhờ nộp), số Zalo.
Quy tắc "ai ký" theo tên file (so khớp không phân biệt hoa thường, thứ tự ưu tiên từ trên xuống):
| Tên file chứa | Người ký |
|---|---|
| danh sách thành viên / danh sách cổ đông | từng thành viên / cổ đông ký ô của mình; người đại diện theo pháp luật ký cuối trang |
| chủ sở hữu hưởng lợi | người đại diện theo pháp luật |
| điều lệ | tất cả thành viên / cổ đông sáng lập (hoặc chủ sở hữu) và người đại diện theo pháp luật |
| biên bản họp | chủ tọa và thư ký cuộc họp (và các thành viên dự họp nếu có chỗ ký) |
| quyết định | chủ sở hữu / Chủ tịch HĐTV / Chủ tịch HĐQT (người có tên ở chỗ ký) |
| ủy quyền | Bên ủy quyền (Bên A) ký; Bên nhận ủy quyền (Bên B) do dịch vụ ký khi nhận hồ sơ |
| hợp đồng chuyển nhượng / biên bản thanh lý | bên chuyển nhượng và bên nhận chuyển nhượng |
| góp vốn | người đại diện theo pháp luật |
| giấy đề nghị / thông báo | người đại diện theo pháp luật (hoặc người có chức danh in ở chỗ ký) |
| khác | người có tên in dưới chỗ ký |

### 7.3. Các bước tiếp theo theo nhóm
- **thanh_lap**: kiểm tra và ký đủ; người nộp có tài khoản định danh điện tử mức 2 (VNeID); nộp trên Cổng, theo dõi,
  sửa khi có yêu cầu; sau khi có Giấy chứng nhận: khắc dấu, mở tài khoản ngân hàng, chữ ký số, hóa đơn điện tử, khai thuế ban đầu.
- **ho_kd**: chủ hộ ký Giấy đề nghị; nộp tới cơ quan đăng ký hộ kinh doanh cấp xã nơi đặt trụ sở; sau khi có giấy:
  đăng ký thuế, kê khai và nộp thuế theo phương pháp đã chọn.
- **thay_doi**: ký đủ quyết định, biên bản, thông báo; nộp trên Cổng; chuyển nhượng vốn thì kê khai thuế TNCN; cập
  nhật ngân hàng, thuế, hóa đơn điện tử khi đổi tên/địa chỉ.
- **tam_dung**: gửi thông báo chậm nhất 03 ngày làm việc trước ngày tạm ngừng / tiếp tục; nộp trên Cổng; hoàn thành
  nghĩa vụ thuế trong thời gian tạm ngừng.
- **giai_the**: hoàn thành nghĩa vụ thuế, thanh toán nợ, chấm dứt hiệu lực mã số thuế; ký quyết định, biên bản, báo
  cáo thanh lý; nộp hồ sơ giải thể trên Cổng.
- **khac**: kiểm tra, ký đủ; nộp trên Cổng, theo dõi.

### 7.4. Tra cứu thông tin đặt cọc
`GET /api/public/thanh-toan/<mã hồ sơ>?phone=<số Zalo>`: chỉ trả khi mã + số Zalo khớp và khách có nhờ nộp (sai → 404).
Trả: gói, giá, số tiền, tiền cọc, tỷ lệ cọc, cách gửi, địa chỉ nhận hồ sơ, ngân hàng, nội dung chuyển khoản, mã QR (SVG).

### 7.5. Mã QR VietQR
Chuỗi theo chuẩn EMVCo (Napas 247): mã BIN ngân hàng + số tài khoản + số tiền + nội dung; kết thúc bằng CRC16-CCITT.
Nội dung chuyển khoản chỉ gồm chữ không dấu, số, dấu cách (bỏ ký tự khác, gộp dấu cách), tối đa 50 ký tự.
Danh sách ngân hàng cho chọn (ví dụ: 970436 Vietcombank, 970422 MB Bank, 970407 Techcombank, 970418 BIDV,
970415 VietinBank, 970405 Agribank, 970416 ACB, 970432 VPBank, 970423 TPBank, 970403 Sacombank, 970441 VIB, 970443 SHB, 970437 HDBank…).

---

## 8. Bảng giá và cấu hình kinh doanh

Lưu dạng cấu hình, sửa được trên trang quản trị (giá trị đã lưu ở quản trị ưu tiên hơn giá trị mặc định):
```json
{
  "ten_don_vi": "<tên thương hiệu>",
  "zalo": "<số Zalo 10 số>",
  "email_nhan_bao": "<email nhận báo khách mới>",
  "cam_ket": "Hồ sơ bị trả do lỗi soạn thảo của chúng tôi: sửa và nộp lại miễn phí.",
  "thoi_gian_luu_thang": 24,
  "ty_le_coc": 50,
  "dia_chi_nhan_ho_so": "<địa chỉ nhận hồ sơ giấy>",
  "ga4_id": "G-XXXXXXX", "google_ads_id": "AW-XXXXXXXXX", "google_ads_nhan_lead": "<nhãn chuyển đổi>",
  "ngan_hang": { "ma_bin": "970436", "so_tk": "<số tài khoản>", "chu_tk": "<TÊN CHỦ TÀI KHOẢN>" },
  "goi": [
    { "ma": "khoi_nghiep", "ten": "Gói Khởi nghiệp", "gia": "3.200.000đ",
      "mo_ta": "Gói Cơ bản + chữ ký số 1 năm + hóa đơn điện tử + khai thuế ban đầu" },
    { "ma": "co_ban", "ten": "Gói Cơ bản", "gia": "1.200.000đ",
      "mo_ta": "Soạn hồ sơ, nộp trên Cổng thông tin quốc gia về đăng ký doanh nghiệp, nhận kết quả" },
    { "ma": "thay_doi", "ten": "Thay đổi đăng ký doanh nghiệp", "gia": "1.000.000đ",
      "mo_ta": "Soạn, nộp và nhận kết quả hồ sơ thay đổi (tên, địa chỉ, vốn, ngành nghề, thành viên, người đại diện)" },
    { "ma": "ho_kd", "ten": "Hộ kinh doanh", "gia": "800.000đ",
      "mo_ta": "Đăng ký hộ kinh doanh mới hoặc chuyển hộ kinh doanh lên doanh nghiệp" },
    { "ma": "khac", "ten": "Tạm ngừng, giải thể, địa điểm kinh doanh", "gia": "Báo giá theo hồ sơ",
      "mo_ta": "Soạn, nộp và theo dõi đến khi có kết quả" }
  ]
}
```
Kiểm tra khi lưu: Zalo 10 số; email hợp lệ; tỷ lệ cọc 0–100; `ga4_id` dạng `G-[A-Z0-9]{4,15}`; `google_ads_id` dạng
`AW-\d{6,15}`; nhãn chuyển đổi `[A-Za-z0-9_-]{6,40}` và chỉ đặt được khi đã có `google_ads_id`. Giá không phải số
("Báo giá theo hồ sơ") thì không có tiền cọc, hiện "Báo giá qua Zalo".

---

## 9. Đối tác giới thiệu

- Link đối tác: bất kỳ trang nào kèm `?ref=<mã>`. Mã: chữ thường, số, gạch ngang, 3–30 ký tự, bắt đầu bằng chữ/số.
- Trình duyệt **giữ mã 30 ngày** (khách quay lại sau vẫn tính cho đối tác); link đối tác mới nhất thắng.
- Mã gửi kèm thông tin khách, lưu vào cột `ref` (chữ thường).
- Quản trị: thêm đối tác (mã, tên, Zalo, % hoa hồng 0–100, ghi chú, đang hoạt động); **mã không sửa được sau khi tạo**;
  trùng mã báo lỗi. Nút sao chép link đối tác.
- Báo cáo mỗi đối tác: số khách, số khách nhờ nộp, số khách đã mua (trạng thái Đã nhận cọc / Đã mua / Đã ký kế toán),
  doanh thu (tổng doanh thu nhập tay trên từng khách), hoa hồng = làm tròn(doanh thu × % / 100), đã trả, còn nợ, lần
  gần nhất. Liệt kê riêng các mã ref lạ (khách có mã nhưng chưa có đối tác).

---

## 10. Trang quản trị (`/app#/admin`)

- **Đăng nhập**: tên đăng nhập + mật khẩu (tối thiểu 10 ký tự, lưu băm an toàn). Phiên đăng nhập bằng cookie
  HttpOnly, hết hạn sau 12 giờ. Sai 5 lần trong 15 phút với một tên đăng nhập thì tạm khóa. Ghi nhật ký thao tác. Tạo tài khoản đầu tiên bằng lệnh
  dòng lệnh (không có trang đăng ký công khai).
- **Khách tiềm năng**: bảng khách mới nhất trước: thời gian, họ tên, Zalo (bấm mở Zalo), vai trò, thủ tục, tên công ty,
  điểm, gói, nhờ nộp / cách gửi, mã CK, cọc / tổng, nguồn (utm, "Quảng cáo Google" nếu có gclid, tên đối tác nếu có
  ref), trạng thái (Mới / Đã nhắn / Đã báo giá / Đã nhận cọc / Đã mua / Đã ký kế toán / Không mua), doanh thu, ghi chú.
  Sửa trạng thái, doanh thu, ghi chú tại chỗ; xóa khách. Lọc theo trạng thái, tìm theo tên/số.
- **Đối tác**: mục 9.
- **Kinh doanh**: sửa cấu hình mục 8 (gồm chọn ngân hàng từ danh sách).
- **Người nhận ủy quyền**: họ tên, giới tính, ngày sinh, CCCD, địa chỉ, điện thoại, email (dùng cho mọi Giấy ủy quyền).
- **Bộ mẫu**: danh sách thủ tục; tạo bản nháp từ bản đang chạy; tải lên / xóa file Word trong bản nháp; sửa
  `_schema.json` (có kiểm tra cú pháp); **quét mẫu** (báo biến trong Word không có nguồn dữ liệu, file thiếu trong
  `documents`, dữ liệu người thật bị viết cứng, cú pháp mẫu sai); gợi ý ô nhập từ các biến tìm thấy trong file Word;
  **xem trước** (sinh thử bằng dữ liệu giả); **xuất bản** (tăng số phiên bản, ghi căn cứ pháp lý, ngày áp dụng, ghi
  chú); xem lịch sử phiên bản và **quay lại** phiên bản cũ.

---

## 11. Đo lường và quảng cáo

- Ghi **nguồn khách** một lần mỗi phiên: `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `ref`, `gclid`, trang
  vào đầu tiên, trang giới thiệu bên ngoài (mỗi giá trị tối đa 200 ký tự). Gửi kèm khi khách để lại thông tin.
- Google Analytics 4 và Google Ads chỉ nạp khi đã đặt mã trong cấu hình. Ứng dụng một trang tự gửi `page_view` khi đổi
  trang (trừ trang quản trị).
- Sự kiện: `cta_click` (vị trí nút, thủ tục, trang), `begin_form` (chọn thủ tục), `tai_ho_so`, `generate_lead`
  (thủ tục, tự nộp/nhờ nộp, gói, cách gửi) — sự kiện này gửi thêm chuyển đổi Google Ads nếu có nhãn — và
  `contact_zalo` (bấm link Zalo).
- **Không bao giờ gửi họ tên, số điện thoại, CCCD hay dữ liệu hồ sơ lên công cụ đo lường.** Lỗi đo lường không được làm hỏng trang.

---

## 12. Yêu cầu phi chức năng

- **Bảo mật dữ liệu cá nhân**: dữ liệu hồ sơ (CCCD, địa chỉ…) chỉ dùng để sinh file rồi bỏ, không lưu ở máy chủ, không
  ghi vào log. Ảnh CCCD tải lên chỉ để đọc, không lưu.
- **Không viết khóa bí mật vào mã nguồn** (mật khẩu email, khóa API): đọc từ biến môi trường.
- **Giới hạn tần suất** theo địa chỉ IP mỗi phút: sinh hồ sơ 30, quét CCCD 20, gửi yêu cầu tư vấn 5.
- **Lỗi**: lỗi do dữ liệu người dùng thì báo nguyên văn tiếng Việt; lỗi hệ thống thì ghi log đầy đủ, chỉ báo
  "Không tạo được hồ sơ do lỗi hệ thống. Vui lòng thử lại…" — không lộ chi tiết kỹ thuật.
- **Câu chữ pháp lý trong mẫu Word do chủ dịch vụ quyết định.** Phần mềm chỉ điền dữ liệu, không tự sinh hay sửa nội dung pháp lý.
- Giao diện dùng tốt trên điện thoại (chụp CCCD bằng camera), có chế độ tối, chữ dễ đọc, nút lớn.
- Kiểm thử: dữ liệu giả sinh tự động từ định nghĩa thủ tục; mỗi thủ tục sinh hồ sơ thành công; ảnh chụp chuẩn nội dung
  hồ sơ (so văn bản sinh ra với bản chuẩn đã duyệt) để phát hiện thay đổi ngoài ý muốn; cùng bộ ca kiểm tra dữ liệu
  chạy cho bản trình duyệt và bản máy chủ.

---

## 13. Dữ liệu dùng chung (chuẩn bị kèm)

| Dữ liệu | Định dạng |
|---|---|
| Danh mục mã ngành VSIC 2025 (QĐ 36) | `[{ "ma": "4632", "ten": "...", "cap1": "...", "sub_items": [{ "ma": "46321", "ten": "..." }] }]` |
| Gói ngành mẫu | `[{ "id": "xay_dung", "name": "Xây dựng & Kiến trúc", "description": "...", "danh_sach_nganh": [{ "ma": "4102", "is_main": true, "chi_tiet": "..." }] }]` |
| 34 tỉnh/thành (Nghị quyết 202/2025/QH15) | `{ "mac_dinh": "Hà Nội", "tinh_thanh": [{ "ten": "Hà Nội", "loai": "thành phố", "noi_lap": "Hà Nội", "phong_dkkd": "(tùy chọn)" }] }` |
| Người nhận ủy quyền | `{ ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi, sdt, email }` |
| Bộ mẫu Word | 25 thư mục thủ tục (mục 14), mỗi thư mục gồm các `.docx` + `_schema.json`. |

Dịch vụ ngoài: tra cứu mã số thuế qua `https://api.vietqr.io/v2/business/<mst>` (trả `name`, `address`,
`internationalName`, `shortName`; thử lại tối đa 3 lần, chờ 15 giây mỗi lần).

---

## 14. Danh mục 25 thủ tục hiện có

Ký hiệu: `*` bắt buộc; `[a,b,c]` là các ô con của danh sách; `{giá trị=nhãn}` là lựa chọn; "khi" là điều kiện sinh
file; "lặp" là sinh một file cho mỗi phần tử. Kiểu `person` sinh các ô người chuẩn (mục 5.1).


### Nhóm: Thành lập mới

#### 14.1. Thành lập hộ kinh doanh  
`id`: `thanh-lap-ho-kinh-doanh` · có bước chọn mã ngành  
Hồ sơ đăng ký hộ kinh doanh do một cá nhân thành lập: Giấy đề nghị đăng ký hộ kinh doanh, Giấy ủy quyền

Các bước nhập:
- **Chủ hộ kinh doanh**: `chu_ho` Chủ hộ kinh doanh (địa chỉ: địa chỉ liên hệ, in ở Giấy ủy quyền) — person*; `chu_ho_sdt` Điện thoại của chủ hộ (nếu có) — phone; `chu_ho_email` Thư điện tử của chủ hộ (nếu có) — email
- **Thông tin hộ kinh doanh**: `ten_hkd` Tên hộ kinh doanh (tiếng Việt) — text*; `ten_hkd_nn` Tên viết bằng tiếng nước ngoài (nếu có) — text; `ten_hkd_viet_tat` Tên viết tắt (nếu có) — text; `hkd_dia_chi_so_nha` Trụ sở: Số nhà/phòng, ngách/hẻm, ngõ/kiệt, đường/phố, tổ/xóm/ấp/thôn — text*; `hkd_dia_chi_xa_phuong` Trụ sở: Xã/Phường/Đặc khu (ghi cả chữ Xã/Phường/Đặc khu) — text*; `hkd_dia_chi_tinh_thanh` Trụ sở: Tỉnh/Thành phố trực thuộc trung ương — text*; `tinh_dang_ky` Nơi lập hồ sơ (tỉnh/thành phố) — select(danh mục tinh_thanh)*; `hkd_sdt` Điện thoại của hộ kinh doanh — phone*; `hkd_email` Thư điện tử của hộ kinh doanh (nếu có) — email; `kd_tai_tru_so` Kinh doanh tại trụ sở — select{co=Có, khong=Không (không có địa điểm kinh doanh cố định)}; `von_kinh_doanh_so` Vốn kinh doanh (VNĐ) — money*
- **Thông tin đăng ký thuế**: `so_lao_dong` Tổng số lao động (dự kiến) — number*; `pp_thue_gtgt` Phương pháp tính thuế GTGT — select{ke_khai=Phương pháp kê khai, khoan=Phương pháp khoán}; `ngay_bat_dau_hd` Ngày bắt đầu hoạt động (để trống nếu bắt đầu từ ngày được cấp Giấy chứng nhận) — date; `thue_dia_chi_so_nha` Địa chỉ nhận thông báo thuế (chỉ khi khác trụ sở): Số nhà, đường — text; `thue_dia_chi_xa_phuong` Địa chỉ nhận thông báo thuế: Xã/Phường/Đặc khu — text; `thue_dia_chi_tinh_thanh` Địa chỉ nhận thông báo thuế: Tỉnh/Thành phố — text

File sinh ra:
- `01. Giấy đề nghị đăng ký hộ kinh doanh.docx` — tự dựng bảng ngành (fill_nganh_table: false)
- `02. Giấy ủy quyền.docx`

#### 14.2. Thành lập mới công ty Cổ Phần  
`id`: `thanh-lap-moi-cong-ty-co-phan` · có bước chọn mã ngành  
Bộ hồ sơ trọn gói thành lập mới Công ty Cổ Phần (tối thiểu 3 cổ đông)

Các bước nhập:
- **Thông tin Công ty**: `ten_cong_ty_vn` Tên công ty (tiếng Việt) — text*; `ten_cong_ty_en` Tên công ty (tiếng Anh) — text; `ten_cong_ty_viet_tat` Tên viết tắt — text; `dia_chi_so_nha` Số nhà, tên đường — text*; `dia_chi_xa_phuong` Xã/Phường — text*; `dia_chi_quan_huyen` Quận/Huyện (nếu có) — text; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text*; `von_dieu_le_so` Vốn điều lệ (VNĐ) — money*; `sdt_cong_ty` Số điện thoại liên hệ — phone*; `email_cong_ty` Email công ty — email; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*
- **Danh sách cổ đông sáng lập**: `thanh_vien` Cổ đông sáng lập — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]

File sinh ra:
- `01. Giấy đề nghị.docx`
- `02. Điều lệ.docx` — sau khi điền: fill_dieu_le_tlm_cp
- `03. Danh sách cổ đông sáng lập.docx` — sau khi điền: fill_founders_table
- `04. Giấy ủy quyền.docx`
- `05. Danh sách chủ sở hữu hưởng lợi.docx` — sau khi điền: fill_cshhl_table_cp

#### 14.3. Thành lập mới công ty TNHH 1 TV  
`id`: `thanh-lap-moi-cong-ty-tnhh-1-tv` · có bước chọn mã ngành  
Bộ hồ sơ trọn gói thành lập mới Công ty TNHH Một thành viên

Các bước nhập:
- **Thông tin Công ty**: `ten_cong_ty_vn` Tên công ty (tiếng Việt) — text*; `ten_cong_ty_en` Tên công ty (tiếng Anh) — text; `ten_cong_ty_viet_tat` Tên viết tắt — text; `dia_chi_so_nha` Số nhà, tên đường — text*; `dia_chi_xa_phuong` Xã/Phường — text*; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text*; `von_dieu_le_so` Vốn điều lệ (VNĐ) — money*; `sdt_cong_ty` Số điện thoại liên hệ — phone*; `email_cong_ty` Email công ty — email; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Chủ sở hữu & Người đại diện theo pháp luật**: `ddpl` Thông tin Chủ sở hữu kiêm ĐDPL — person*

File sinh ra:
- `01. Giấy đề nghị.docx`
- `02. Điều lệ.docx`
- `03. Giấy ủy quyền.docx`
- `04. Danh sách chủ sở hữu hưởng lợi.docx` — sau khi điền: fill_cshhl_table

#### 14.4. Thành lập mới công ty TNHH 2 TV  
`id`: `thanh-lap-moi-cong-ty-tnhh-2-tv` · có bước chọn mã ngành  
Bộ hồ sơ trọn gói thành lập mới Công ty TNHH Hai thành viên trở lên

Các bước nhập:
- **Thông tin Công ty**: `ten_cong_ty_vn` Tên công ty (tiếng Việt) — text*; `ten_cong_ty_en` Tên công ty (tiếng Anh) — text; `ten_cong_ty_viet_tat` Tên viết tắt — text; `dia_chi_so_nha` Số nhà, tên đường — text*; `dia_chi_xa_phuong` Xã/Phường — text*; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text*; `von_dieu_le_so` Vốn điều lệ (VNĐ) — money*; `sdt_cong_ty` Số điện thoại liên hệ — phone*; `email_cong_ty` Email công ty — email; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*
- **Danh sách thành viên góp vốn**: `thanh_vien` Thành viên công ty — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]

File sinh ra:
- `01. Giấy đề nghị.docx`
- `02. Điều lệ.docx` — sau khi điền: fill_dieu_le_tlm_2tv
- `03. Danh sách thành viên.docx` — sau khi điền: fill_member_table
- `04. Giấy ủy quyền.docx`
- `05. Danh sách chủ sở hữu hưởng lợi.docx` — sau khi điền: fill_cshhl_table


### Nhóm: Thay đổi ĐKKD

#### 14.5. Thay đổi nội dung ĐKKD  
`id`: `thay-doi-noi-dung-dkkd` · có bước chọn mã ngành  
Một bộ hồ sơ cho nhiều nội dung thay đổi đăng ký doanh nghiệp cùng lúc (tên, địa chỉ, thành viên, vốn, ngành nghề, thuế, chủ sở hữu hưởng lợi), cho TNHH 1 TV, TNHH 2 TV và Cổ phần

Các bước nhập:
- **Thông tin doanh nghiệp**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `loai_hinh` Loại hình doanh nghiệp — select{tnhh_1tv=Công ty TNHH một thành viên, tnhh_2tv=Công ty TNHH hai thành viên trở lên, cp=Công ty cổ phần}*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*; `sdt_cong_ty` Điện thoại công ty — phone; `email_cong_ty` Email công ty — email
- **Các nội dung cần thay đổi**: `dkkd_selected` Chọn các nội dung thay đổi (có thể chọn nhiều) — checkbox_group{A1=A1: Đổi tên doanh nghiệp, A2=A2: Đổi địa chỉ trụ sở chính, A3=A3: Thay đổi thành viên (chỉ TNHH 2 TV), A4=A4: Thay đổi vốn điều lệ, A5=A5: Thay đổi ngành, nghề kinh doanh (bổ sung / bỏ ngành), A6=A6: Thay đổi thông tin đăng ký thuế, A7=A7: Thay đổi chủ sở hữu hưởng lợi, A8=A8: Đổi người đại diện theo pháp luật}*
- **A1. Tên doanh nghiệp sau khi thay đổi** _(hiện khi {"field": "dkkd_selected", "contains": "A1"})_: `ten_moi_vn` Tên tiếng Việt — text*; `ten_moi_nn` Tên tiếng nước ngoài — text; `ten_moi_viet_tat` Tên viết tắt — text
- **A2. Địa chỉ trụ sở chính sau khi thay đổi** _(hiện khi {"field": "dkkd_selected", "contains": "A2"})_: `dia_chi_moi_so_nha` Số nhà, đường — text*; `dia_chi_moi_xa_phuong` Xã/Phường/Đặc khu — text*; `dia_chi_moi_tinh_thanh` Tỉnh/Thành phố — text*
- **A4. Vốn điều lệ** _(hiện khi {"field": "dkkd_selected", "contains": "A4"})_: `hinh_thuc_thay_doi_von` Hình thức — select{tang=Tăng vốn điều lệ, giam=Giảm vốn điều lệ}*; `von_cu_so` Vốn điều lệ đã đăng ký (VNĐ) — money*; `von_dieu_le_so` Vốn điều lệ sau khi thay đổi (VNĐ) — money*; `ngay_thay_doi_von` Thời điểm thay đổi vốn — date; `menh_gia_co_phan` Mệnh giá cổ phần (VNĐ) — text (hiện khi {"field": "loai_hinh", "equals": "cp"})
- **Thành viên TRƯỚC khi thay đổi (dự họp Hội đồng thành viên)** _(hiện khi {"all": [{"field": "loai_hinh", "equals": "tnhh_2tv"}, {"field": "dkkd_selected", "contains": "A3"}]})_: `tv_cu` Thành viên hiện tại — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_day_du]
- **Thành viên / cổ đông / chủ sở hữu hưởng lợi** _(hiện khi {"any": [{"field": "loai_hinh", "in": ["tnhh_2tv", "cp"]}, {"field": "dkkd_selected", "contains": "A7"}]})_: `thanh_vien` Thành viên / cổ đông / chủ sở hữu hưởng lợi — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]
- **A3. Các giao dịch chuyển nhượng phần vốn góp** _(hiện khi {"all": [{"field": "loai_hinh", "equals": "tnhh_2tv"}, {"field": "dkkd_selected", "contains": "A3"}]})_: `chuyen_nhuong` Giao dịch chuyển nhượng — list[ben_a, ben_b, gia_tri_so, ty_le]
- **A5. Ngành, nghề bỏ khỏi danh sách đã đăng ký** _(hiện khi {"field": "dkkd_selected", "contains": "A5"})_: `nganh_bo` Ngành bỏ — list[ma, ten]
- **A6. Thông tin đăng ký thuế** _(hiện khi {"field": "dkkd_selected", "contains": "A6"})_: `ktt` Kế toán trưởng / Phụ trách kế toán — person; `ktt_sdt` Điện thoại kế toán trưởng — phone; `dia_chi_thue_so_nha` Địa chỉ nhận thông báo thuế: số nhà, đường — text; `dia_chi_thue_xa_phuong` Địa chỉ nhận thông báo thuế: xã/phường — text; `dia_chi_thue_tinh_thanh` Địa chỉ nhận thông báo thuế: tỉnh/thành phố — text
- **A8. Người đại diện theo pháp luật trước khi thay đổi** _(hiện khi {"field": "dkkd_selected", "contains": "A8"})_: `ddpl_cu` Người đại diện theo pháp luật cũ — person*
- **Người ký Quyết định / chủ tọa cuộc họp**: `chu_tich` Chủ sở hữu / Chủ tịch Hội đồng thành viên / Chủ tịch Hội đồng quản trị — person*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*

File sinh ra:
- `01. Thông báo bổ sung cập nhật.docx` — khi {"any": [{"field": "dkkd_selected", "contains": "A1"}, {"field": "dkkd_selected", "contains": "A2"}, {"field": "dkkd_selected", "contains": "A3"}, {"field": "dkkd_selected", "contains": "A4"}, {"field": "dkkd_selected", "contains": "A5"}, {"field": "dkkd_selected", "contains": "A6"}, {"field": "dkkd_selected", "contains": "A7"}]}
- `02. Giấy ủy quyền.docx`
- `03. Quyết định.docx` — khi {"any": [{"field": "dkkd_selected", "contains": "A1"}, {"field": "dkkd_selected", "contains": "A2"}, {"field": "dkkd_selected", "contains": "A3"}, {"field": "dkkd_selected", "contains": "A4"}, {"field": "dkkd_selected", "contains": "A5"}, {"field": "dkkd_selected", "contains": "A8"}]}
- `04. Biên bản họp.docx` — khi {"all": [{"field": "loai_hinh", "in": ["tnhh_2tv", "cp"]}, {"any": [{"field": "dkkd_selected", "contains": "A1"}, {"field": "dkkd_selected", "contains": "A2"}, {"field": "dkkd_selected", "contains": "A3"}, {"field": "dkkd_selected", "contains": "A4"}, {"field": "dkkd_selected", "contains": "A5"}, {"field": "dkkd_selected", "contains": "A8"}]}]}
- `05. Danh sách thành viên.docx` — khi {"all": [{"field": "loai_hinh", "equals": "tnhh_2tv"}, {"any": [{"field": "dkkd_selected", "contains": "A3"}, {"field": "dkkd_selected", "contains": "A4"}]}]} — sau khi điền: fill_member_table
- `06. Danh sách chủ sở hữu hưởng lợi.docx` — khi {"field": "dkkd_selected", "contains": "A7"} — sau khi điền: fill_cshhl_table
- `07. Thông báo thay đổi người đại diện theo pháp luật.docx` — khi {"field": "dkkd_selected", "contains": "A8"}
- `08. Hợp đồng chuyển nhượng.docx` — khi {"all": [{"field": "loai_hinh", "equals": "tnhh_2tv"}, {"field": "dkkd_selected", "contains": "A3"}]} — lặp theo `chuyen_nhuong` (giao_dich_chuyen_nhuong)
- `09. Biên bản thanh lý.docx` — khi {"all": [{"field": "loai_hinh", "equals": "tnhh_2tv"}, {"field": "dkkd_selected", "contains": "A3"}]} — lặp theo `chuyen_nhuong` (giao_dich_chuyen_nhuong)


### Nhóm: Thay đổi

#### 14.6. Thay đổi ngành nghề kinh doanh TNHH 1 TV  
`id`: `thay-doi-nganh-nghe-kinh-doanh-tnhh-1-tv` · có bước chọn mã ngành  
Bộ hồ sơ thông báo bổ sung, thay đổi ngành nghề kinh doanh cho Công ty TNHH Một thành viên theo Nghị định 168/2025/NĐ-CP

Các bước nhập:
- **Thông tin doanh nghiệp & hồ sơ**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_tru_so` Địa chỉ trụ sở — text*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl_ho_ten` Họ và tên ĐDPL / Chủ sở hữu — text*; `ddpl_ngay_sinh` Ngày sinh ĐDPL — text*; `ddpl_so_cccd` Số CCCD ĐDPL — text*; `ddpl_gioi_tinh` Giới tính ĐDPL — text

File sinh ra:
- `01. Thông báo bổ sung ngành nghề kinh doanh.docx`
- `02. Quyết định của Chủ sở hữu công ty.docx`
- `03. Giấy ủy quyền.docx`

Lối tắt: sang `Thay đổi nội dung ĐKKD`, đặt sẵn {"loai_hinh": "tnhh_1tv", "dkkd_selected": ["A5"]}, đổi tên ô {}.

#### 14.7. Thay đổi địa chỉ & Cập nhật thuế TNHH 2 TV  
`id`: `thay-doi-dia-chi-va-thue-tnhh-2-tv`  
Bộ hồ sơ thay đổi địa chỉ trụ sở chính và bổ sung cập nhật thông tin đăng ký thuế cho Công ty TNHH Hai thành viên trở lên

Các bước nhập:
- **Thông tin doanh nghiệp & hồ sơ**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_cu` Địa chỉ trụ sở cũ — text*; `dia_chi_moi_so_nha` Trụ sở mới: số nhà, đường — text*; `dia_chi_moi_xa_phuong` Trụ sở mới: Xã/Phường/Đặc khu — text*; `dia_chi_moi_tinh_thanh` Trụ sở mới: Tỉnh/Thành phố — text*; `ngay_lap` Ngày họp / ngày lập văn bản — text; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl_ho_ten` Họ tên ĐDPL / Chủ tịch HĐTV — text*; `ddpl_so_cccd` Số CCCD ĐDPL — text*; `ddpl_ngay_sinh` Ngày sinh ĐDPL — text*
- **Thành viên Hội đồng thành viên**: `thanh_vien` Thành viên dự họp (gồm cả Chủ tịch HĐTV) — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh]
- **Kế toán trưởng**: `ktt_ho_ten` Họ tên Kế toán trưởng — text*; `ktt_ngay_sinh` Ngày sinh Kế toán trưởng — date; `ktt_gioi_tinh` Giới tính Kế toán trưởng — select{Nam=Nam, Nữ=Nữ}; `ktt_so_cccd` Số CCCD Kế toán trưởng — text*; `ktt_ngay_cap` Ngày cấp CCCD KTT — text; `ktt_sdt` Số điện thoại KTT — text*
- **Thư ký cuộc họp**: `thu_ky_ho_ten` Họ tên Thư ký cuộc họp — text

File sinh ra:
- `01. Thông báo thay đổi ĐKKD và thông tin thuế.docx`
- `02. Quyết định của Hội đồng thành viên.docx`
- `03. Biên bản họp Hội đồng thành viên.docx`
- `04. Giấy ủy quyền.docx`

Lối tắt: sang `Thay đổi nội dung ĐKKD`, đặt sẵn {"loai_hinh": "tnhh_2tv", "dkkd_selected": ["A2", "A6"]}, đổi tên ô {}.


### Nhóm: Tăng vốn

#### 14.8. Tăng vốn công ty Cổ Phần  
`id`: `tang-von-cong-ty-co-phan`  
Bộ hồ sơ đăng ký tăng vốn điều lệ Công ty Cổ Phần

Các bước nhập:
- **Thông tin Doanh nghiệp & Vốn**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_so_nha` Số nhà, đường — text; `dia_chi_xa_phuong` Xã/Phường — text; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text; `von_cu_so` Vốn điều lệ cũ (VNĐ) — money*; `von_dieu_le_so` Vốn điều lệ mới sau khi tăng (VNĐ) — money*; `sdt_cong_ty` Số điện thoại liên hệ — phone; `email_cong_ty` Email công ty — email; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*
- **Danh sách cổ đông công ty**: `thanh_vien` Cổ đông công ty — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]

File sinh ra:
- `01. Thông báo thay đổi ĐKKD.docx`
- `02. Thông báo bổ sung cập nhật.docx`
- `03. Quyết định.docx`
- `04. Biên bản họp.docx` — sau khi điền: fill_bbh_tang_von_cp
- `05. Giấy ủy quyền.docx`

Lối tắt: sang `Thay đổi nội dung ĐKKD`, đặt sẵn {"loai_hinh": "cp", "dkkd_selected": ["A4"], "hinh_thuc_thay_doi_von": "tang"}, đổi tên ô {}.

#### 14.9. Tăng vốn công ty TNHH 1 TV  
`id`: `tang-von-cong-ty-tnhh-1-tv`  
Hồ sơ tăng vốn điều lệ cho Công ty TNHH Một thành viên

Các bước nhập:
- **Thông tin doanh nghiệp & hồ sơ**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `von_cu_so` Vốn cũ (số) — money*; `von_moi_so` Vốn mới (số) — money*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl_ho_ten` Họ tên ĐDPL — text*; `ddpl_gioi_tinh` Giới tính ĐDPL — text; `ddpl_ngay_sinh` Ngày sinh ĐDPL — text*; `ddpl_so_cccd` Số CCCD ĐDPL — text*
- **Chủ sở hữu / Chủ tịch Hội đồng thành viên**: `csh_ho_ten` Họ tên Chủ sở hữu — text*

File sinh ra:
- `01. Thông báo thay đổi ĐKKD.docx`
- `02. Quyết định của Chủ sở hữu.docx`
- `03. Giấy ủy quyền.docx`

Lối tắt: sang `Thay đổi nội dung ĐKKD`, đặt sẵn {"loai_hinh": "tnhh_1tv", "dkkd_selected": ["A4"], "hinh_thuc_thay_doi_von": "tang"}, đổi tên ô {"von_moi_so": "von_dieu_le_so", "csh_ho_ten": "chu_tich_ho_ten"}.

#### 14.10. Tăng vốn công ty TNHH 2 TV  
`id`: `tang-von-cong-ty-tnhh-2-tv`  
Bộ hồ sơ đăng ký tăng vốn điều lệ Công ty TNHH Hai thành viên trở lên

Các bước nhập:
- **Thông tin Doanh nghiệp & Vốn**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_so_nha` Số nhà, tên đường — text; `dia_chi_xa_phuong` Xã/Phường — text; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text; `von_cu_so` Vốn cũ (VNĐ) — money*; `von_dieu_le_so` Vốn mới sau khi tăng (VNĐ) — money*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*
- **Danh sách thành viên sau khi tăng vốn**: `thanh_vien` Thành viên công ty — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]

File sinh ra:
- `01. Thông báo thay đổi ĐKKD.docx`
- `02. Biên bản họp.docx` — sau khi điền: fill_bbh_tang_von_2tv
- `03. Quyết định.docx`
- `04. Giấy ủy quyền.docx`
- `05. Danh sách chủ sở hữu hưởng lợi.docx` — sau khi điền: fill_cshhl_table
- `06. Danh sách thành viên.docx` — sau khi điền: fill_member_table_tang_von
- `07. Giấy chứng nhận góp vốn.docx` — lặp theo `tv_moi` (giay_chung_nhan_gop_von)

Lối tắt: sang `Thay đổi nội dung ĐKKD`, đặt sẵn {"loai_hinh": "tnhh_2tv", "dkkd_selected": ["A4"], "hinh_thuc_thay_doi_von": "tang"}, đổi tên ô {}.


### Nhóm: Giảm vốn

#### 14.11. Giảm vốn công ty Cổ Phần  
`id`: `giam-von-cong-ty-co-phan`  
Bộ hồ sơ đăng ký giảm vốn điều lệ Công ty Cổ Phần theo quy định tại Điều 112 Luật Doanh nghiệp 2020

Các bước nhập:
- **Thông tin Doanh nghiệp & Vốn**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_so_nha` Số nhà, đường — text; `dia_chi_xa_phuong` Xã/Phường — text; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text; `von_cu_so` Vốn điều lệ trước khi giảm (VNĐ) — money*; `von_dieu_le_so` Vốn điều lệ mới sau khi giảm (VNĐ) — money*; `sdt_cong_ty` Số điện thoại liên hệ — phone; `email_cong_ty` Email công ty — email; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*
- **Danh sách cổ đông công ty**: `thanh_vien` Cổ đông công ty — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]

File sinh ra:
- `01. Thông báo thay đổi ĐKKD.docx`
- `02. Thông báo bổ sung cập nhật.docx`
- `03. Quyết định.docx`
- `04. Biên bản họp.docx` — sau khi điền: fill_bbh_giam_von_cp
- `05. Giấy ủy quyền.docx`

Lối tắt: sang `Thay đổi nội dung ĐKKD`, đặt sẵn {"loai_hinh": "cp", "dkkd_selected": ["A4"], "hinh_thuc_thay_doi_von": "giam"}, đổi tên ô {}.


### Nhóm: Chuyển nhượng & Chuyển đổi

#### 14.12. Chuyển nhượng Công ty TNHH 2 TV  
`id`: `chuyen-nhuong-cong-ty-tnhh-2-tv`  
Bộ hồ sơ chuyển nhượng phần vốn góp giữa các thành viên Công ty TNHH 2 thành viên

Các bước nhập:
- **Thông tin Doanh nghiệp**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật CŨ**: `ddpl_cu` ĐDPL cũ — person*
- **Thành viên CŨ (bên chuyển nhượng)**: `tv_cu` Thành viên cũ — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_day_du]
- **Người đại diện theo pháp luật MỚI**: `ddpl` ĐDPL mới (giữ nguyên nếu không đổi) — person*
- **Danh sách thành viên MỚI sau chuyển nhượng**: `thanh_vien` Thành viên sau chuyển nhượng — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]
- **Thông tin Hợp đồng chuyển nhượng**: `chuyen_nhuong` Giao dịch chuyển nhượng — list[ben_a, ben_b, gia_tri_so, ty_le]

File sinh ra:
- `01. Thông báo bổ sung cập nhật.docx`
- `02. Thông báo thay đổi người đại diện theo pháp luật.docx` — khi {"field": "ddpl_changed", "equals": true}
- `03. Danh sách thành viên.docx` — sau khi điền: fill_member_table
- `04. Danh sách chủ sở hữu hưởng lợi.docx` — sau khi điền: fill_cshhl_table
- `05. Giấy ủy quyền.docx`
- `06. Hợp đồng chuyển nhượng.docx` — lặp theo `chuyen_nhuong` (giao_dich_chuyen_nhuong)
- `07. Biên bản thanh lý.docx` — lặp theo `chuyen_nhuong` (giao_dich_chuyen_nhuong)
- `08. Quyết định.docx` — khi {"field": "ddpl_changed", "equals": true}
- `09. Xác nhận góp vốn 1.docx` — lặp theo `tv_moi` (xac_nhan_gop_von)
- `10. Xác nhận góp vốn 2.docx` — khi {"field": "tv_moi", "not_empty": false}

#### 14.13. Chuyển nhượng công ty TNHH 1 TV  
`id`: `chuyen-nhuong-cong-ty-tnhh-1-tv`  
Bộ hồ sơ chuyển nhượng toàn bộ vốn chủ sở hữu Công ty TNHH Một thành viên

Các bước nhập:
- **Thông tin Doanh nghiệp**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `von_dieu_le_so` Vốn điều lệ (VNĐ) — money*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Bên Chuyển nhượng (Chủ sở hữu CŨ)**: `ddpl_cu` Chủ sở hữu cũ — person*
- **Bên Nhận chuyển nhượng (Chủ sở hữu kiêm ĐDPL MỚI)**: `ddpl` Chủ sở hữu / ĐDPL mới — person*

File sinh ra:
- `01. Thông báo thay đổi chủ sở hữu.docx`
- `02. Quyết định.docx` — khi {"field": "ddpl_changed", "equals": true}
- `03. Thông báo thay đổi người đại diện theo pháp luật.docx`
- `04. Danh sách chủ sở hữu hưởng lợi.docx` — sau khi điền: fill_cshhl_table
- `05. Hợp đồng chuyển nhượng.docx` — lặp theo `chuyen_nhuong` (giao_dich_chuyen_nhuong)
- `06. Biên bản thanh lý.docx` — lặp theo `chuyen_nhuong` (giao_dich_chuyen_nhuong)
- `07. Giấy ủy quyền.docx`
- `08. Giấy ủy quyền 02.docx` — khi {"field": "ddpl_changed", "equals": true}

#### 14.14. Chuyển đổi loại hình 1TV sang 2 TV  
`id`: `chuyen-doi-loai-hinh-1tv-sang-2-tv` · có bước chọn mã ngành · `prepare`: `chuyen_doi_1tv_2tv`  
Bộ hồ sơ chuyển đổi loại hình doanh nghiệp từ Công ty TNHH 1 TV sang Công ty TNHH 2 TV trở lên

Các bước nhập:
- **Công ty TNHH 1 TV hiện tại**: `ma_so_thue` Mã số thuế hiện tại — mst_lookup*; `ten_cong_ty_vn_cu` Tên công ty hiện tại (tiếng Việt) — text*; `dia_chi_so_nha` Số nhà, tên đường — text*; `dia_chi_xa_phuong` Xã/Phường — text*; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text*; `von_dieu_le_so` Vốn điều lệ (VNĐ) — money*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Chủ sở hữu cũ (bên chuyển nhượng vốn)**: `csh` Chủ sở hữu cũ — person*
- **Hình thức chuyển nhượng của chủ sở hữu cũ**: `hinh_thuc_cn` Hình thức chuyển nhượng — select{mot_phan=Chuyển nhượng MỘT PHẦN vốn (chủ sở hữu cũ giữ lại vốn, là Thành viên 1), toan_bo=Chuyển nhượng TOÀN BỘ vốn (chủ sở hữu cũ rút khỏi công ty)}*; `csh_von_giu_lai` Số vốn chủ sở hữu cũ giữ lại (VNĐ) — money* (hiện khi {"field": "hinh_thuc_cn", "equals": "mot_phan"}); `csh_ty_le` Tỷ lệ vốn chủ sở hữu cũ giữ lại (%) — percent* (hiện khi {"field": "hinh_thuc_cn", "equals": "mot_phan"})
- **Công ty TNHH 2 TV sau chuyển đổi**: `ten_cong_ty_vn` Tên công ty sau chuyển đổi (tiếng Việt) — text; `ten_cong_ty_nn` Tên tiếng nước ngoài — text; `ten_cong_ty_viet_tat` Tên viết tắt — text; `sdt_cong_ty` Số điện thoại — phone; `email_cong_ty` Email — email
- **Thành viên mới (nhận chuyển nhượng từ chủ sở hữu cũ)**: `thanh_vien` Thành viên mới — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]
- **Người đại diện theo pháp luật của công ty sau chuyển đổi**: `ddpl` Người đại diện theo pháp luật — person*

File sinh ra:
- `01. Quyết định.docx` — sau khi điền: fill_qd_chuyen_doi
- `02. Điều lệ.docx` — sau khi điền: fill_dieu_le_chuyen_doi
- `03. Giấy đề nghị.docx`
- `04. Danh sách thành viên.docx` — sau khi điền: fill_member_table
- `04. Giấy ủy quyền.docx`
- `05. Danh sách chủ sở hữu hưởng lợi.docx` — sau khi điền: fill_cshhl_table
- `07. Hợp đồng chuyển nhượng + Biên bản thanh lý.docx` — lặp theo `chuyen_nhuong` (giao_dich_chuyen_doi)
- `Giấy chứng nhận góp vốn.docx` — lặp theo `tv_moi` (giay_chung_nhan_gop_von)


### Nhóm: Cấp lại & Thay đổi

#### 14.15. Cấp lại giấy đăng ký kinh doanh  
`id`: `cap-lai-giay-dang-ky-kinh-doanh`  
Bộ hồ sơ xin cấp lại Giấy chứng nhận đăng ký doanh nghiệp bị mất, cháy, rách hoặc tiêu hủy

Các bước nhập:
- **Thông tin Doanh nghiệp**: `ten_cong_ty_vn` Tên công ty (tiếng Việt) — text*; `ma_so_thue` Mã số thuế / Mã số DN — mst_lookup*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*

File sinh ra:
- `Giấy đề nghị cấp lại giấy chứng nhận dkdn.docx`
- `Văn bản ủy quyền.docx`


### Nhóm: Tạm dừng & Hoạt động lại

#### 14.16. Hoạt động lại trước thời hạn  
`id`: `hoat-dong-lai-truoc-thoi-han`  
Thông báo đăng ký tiếp tục kinh doanh trước thời hạn đã thông báo

Các bước nhập:
- **Thông tin Doanh nghiệp**: `ten_cong_ty_vn` Tên công ty (tiếng Việt) — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*

File sinh ra:
- `Thông báo hoạt động trở lại trước thời hạn tạm dừng.docx`
- `Văn bản ủy quyền.docx`

#### 14.17. Tạm dừng công ty Cổ Phần  
`id`: `tam-dung-cong-ty-co-phan`  
Hồ sơ tạm dừng kinh doanh đối với công ty Cổ Phần

Các bước nhập:
- **Thông tin Doanh nghiệp**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*

File sinh ra:
- `01. Thông báo tạm ngừng.docx`
- `02. Quyết định.docx`
- `03. Giấy ủy quyền.docx`

#### 14.18. Tạm dừng công ty TNHH 1 TV  
`id`: `tam-dung-cong-ty-tnhh-1-tv`  
Hồ sơ tạm dừng kinh doanh đối với công ty TNHH 1 TV

Các bước nhập:
- **Thông tin Doanh nghiệp**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*

File sinh ra:
- `01. Thông báo tạm ngừng.docx`
- `02. Quyết định.docx`
- `03. Giấy ủy quyền.docx`

#### 14.19. Tạm dừng công ty TNHH 2 TV  
`id`: `tam-dung-cong-ty-tnhh-2-tv`  
Hồ sơ tạm dừng kinh doanh đối với công ty TNHH 2 TV theo Nghị định 168/2025/NĐ-CP

Các bước nhập:
- **Thông tin doanh nghiệp & hồ sơ**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl_ho_ten` Họ và tên ĐDPL — text*; `ddpl_ngay_sinh` Ngày sinh ĐDPL — text; `ddpl_gioi_tinh` Giới tính ĐDPL — text; `ddpl_so_cccd` Số CCCD ĐDPL — text*; `ddpl_dia_chi_so_nha` Địa chỉ liên lạc (Số nhà) — text; `ddpl_dia_chi_xa_phuong` Phường/Xã — text; `ddpl_dia_chi_tinh_thanh` Quận/Huyện, Tỉnh/Thành — text

File sinh ra:
- `01. Thông báo tạm ngừng.docx`
- `02. Quyết định.docx`
- `03. Giấy ủy quyền.docx`


### Nhóm: Địa điểm kinh doanh

#### 14.20. Chấm dứt hoạt động địa điểm kinh doanh  
`id`: `cham-dut-hoat-dong-dia-diem-kinh-doanh`  
Thông báo chấm dứt hoạt động địa điểm kinh doanh của doanh nghiệp

Các bước nhập:
- **Thông tin Doanh nghiệp & Địa điểm**: `ten_cong_ty_vn` Tên công ty (tiếng Việt) — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_so_nha` Địa chỉ địa điểm kinh doanh (số nhà, đường) — text*; `dia_chi_xa_phuong` Xã/Phường — text*; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text*; `sdt_cong_ty` Điện thoại công ty — phone; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*

File sinh ra:
- `01. Văn bản ủy quyền.docx`
- `02. Thông báo chấm dứt hoạt động địa điểm - 0002.docx`

#### 14.21. Thành lập mới địa điểm kinh doanh  
`id`: `thanh-lap-moi-dia-diem-kinh-doanh` · có bước chọn mã ngành  
Bộ hồ sơ đăng ký thành lập địa điểm kinh doanh mới

Các bước nhập:
- **Thông tin Công ty chủ quản**: `ten_cong_ty_vn` Tên công ty chủ quản — text*; `ma_so_thue` Mã số thuế công ty — mst_lookup*; `dia_chi_so_nha` Số nhà, tên đường (Trụ sở chính) — text*; `dia_chi_xa_phuong` Xã/Phường (Trụ sở chính) — text*; `dia_chi_tinh_thanh` Tỉnh/Thành phố (Trụ sở chính) — text*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Địa chỉ Địa điểm kinh doanh**: `ddkd_dia_chi_so_nha` Số nhà/phòng, ngách/ngõ, đường/phố (Địa điểm KD) — text*; `ddkd_dia_chi_xa_phuong` Xã/Phường/Đặc khu (Địa điểm KD) — text*; `ddkd_dia_chi_tinh_thanh` Tỉnh/Thành phố trực thuộc TW (Địa điểm KD) — text*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*

File sinh ra:
- `01. Thông Báo lập địa điểm.docx`
- `02. Giấy ủy quyền.docx`


### Nhóm: Giải thể

#### 14.22. Giải thể công ty Cổ Phần  
`id`: `giai-the-cong-ty-co-phan`  
Hồ sơ thủ tục giải thể doanh nghiệp đối với công ty Cổ Phần

Các bước nhập:
- **Thông tin Doanh nghiệp**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_so_nha` Số nhà, tên đường — text; `dia_chi_xa_phuong` Xã/Phường — text; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*
- **Danh sách cổ đông dự họp**: `thanh_vien` Cổ đông tham dự — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le]

File sinh ra:
- `01. Biên bản họp + Quyết định.docx` — sau khi điền: fill_bbh_giai_the_cp
- `03. Thông báo giải thể.docx`
- `04. Báo cáo thanh lý tài sản.docx`
- `05. Danh sách chủ nợ.docx`
- `06. Danh sách người lao động.docx`
- `07. Văn bản ủy quyền.docx`

#### 14.23. Giải thể công ty TNHH 1 TV  
`id`: `giai-the-cong-ty-tnhh-1-tv`  
Hồ sơ thủ tục giải thể doanh nghiệp đối với công ty TNHH 1 TV

Các bước nhập:
- **Thông tin Doanh nghiệp**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_so_nha` Số nhà, tên đường — text; `dia_chi_xa_phuong` Xã/Phường — text; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text; `von_dieu_le_so` Vốn điều lệ (VNĐ) — money*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl` Thông tin người ĐDPL — person*

File sinh ra:
- `01. Thông báo giải thể.docx`
- `02. Quyết định giải thể.docx`
- `03. Báo cáo thanh lý tài sản.docx`
- `05. Danh sách chủ nợ.docx`
- `06. Danh sách người lao động.docx`
- `07. Văn bản ủy quyền.docx`

#### 14.24. Giải thể công ty TNHH 2 TV  
`id`: `giai-the-cong-ty-tnhh-2-tv`  
Bộ hồ sơ thủ tục thông báo và giải thể doanh nghiệp đối với Công ty TNHH Hai thành viên trở lên

Các bước nhập:
- **Thông tin doanh nghiệp & hồ sơ**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_so_nha` Số nhà, tên đường — text*; `dia_chi_xa_phuong` Xã/Phường — text*; `dia_chi_quan_huyen` Quận/Huyện (nếu có) — text; `dia_chi_tinh_thanh` Tỉnh/Thành phố — text*; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl_ho_ten` Họ và tên ĐDPL / Chủ tịch HĐTV — text*; `ddpl_ngay_sinh` Ngày sinh ĐDPL — text*; `ddpl_gioi_tinh` Giới tính ĐDPL — text; `ddpl_so_cccd` Số CCCD ĐDPL — text*; `ddpl_dia_chi_so_nha` Địa chỉ thường trú ĐDPL — text*; `ddpl_dia_chi_xa_phuong` Phường/Xã ĐDPL — text*; `ddpl_dia_chi_tinh_thanh` Tỉnh/Thành ĐDPL — text*
- **Thành viên Hội đồng thành viên**: `thanh_vien` Thành viên công ty (gồm cả Chủ tịch HĐTV) — list[ho_ten, gioi_tinh, ngay_sinh, so_cccd, dia_chi_so_nha, dia_chi_xa_phuong, dia_chi_tinh_thanh, von_gop, ty_le, so_gcn, ngay_gcn]

File sinh ra:
- `01. Quyết định giải thể.docx`
- `02. Biên bản họp.docx`
- `03. Thông báo giải thể.docx`
- `04. Báo cáo thanh lý tài sản.docx`
- `05. Danh sách chủ nợ.docx`
- `06. Danh sách người lao động.docx`
- `07. Văn bản ủy quyền.docx`

#### 14.25. Hủy bỏ quyết định giải thể  
`id`: `huy-bo-quyet-dinh-giai-the`  
Hồ sơ hủy bỏ quyết định giải thể doanh nghiệp (tiếp tục hoạt động kinh doanh)

Các bước nhập:
- **Thông tin doanh nghiệp & hồ sơ**: `ten_cong_ty_vn` Tên công ty — text*; `ma_so_thue` Mã số thuế — mst_lookup*; `dia_chi_day_du` Địa chỉ trụ sở — text*; `so_qd_huy` Số Quyết định hủy bỏ — text; `ngay_qd_huy` Ngày Quyết định hủy bỏ — text; `so_qd_giai_the_cu` Số Quyết định giải thể cũ — text; `ngay_qd_giai_the_cu` Ngày Quyết định giải thể cũ — text; `so_thong_bao` Số Thông báo — text; `ly_do_huy` Lý do hủy bỏ — text; `tinh_dang_ky` Tỉnh/Thành phố nơi đăng ký — select(danh mục tinh_thanh)*
- **Người đại diện theo pháp luật**: `ddpl_ho_ten` Họ tên ĐDPL — text*; `ddpl_chuc_danh` Chức danh ĐDPL — text; `ddpl_gioi_tinh` Giới tính ĐDPL — text; `ddpl_ngay_sinh` Ngày sinh ĐDPL — text*; `ddpl_so_cccd` Số CCCD ĐDPL — text*; `ddpl_sdt` Điện thoại người đại diện (in ở Giấy ủy quyền) — phone; `ddpl_email` Thư điện tử người đại diện (in ở Giấy ủy quyền) — email; `ddpl_dia_chi_day_du` Địa chỉ ĐDPL — text*
- **Chủ sở hữu / Chủ tịch Hội đồng thành viên**: `csh_ho_ten` Họ tên Chủ sở hữu/Chủ tịch HĐTV — text*

File sinh ra:
- `01. Thông báo hủy bỏ quyết định giải thể.docx`
- `02. Quyết định hủy bỏ giải thể.docx`
- `03. Giấy ủy quyền.docx`

---

## 15. Gợi ý kỹ thuật khi dựng lại trên Google AI Studio

Google AI Studio (chế độ Build) sinh ứng dụng web **React + TypeScript** chạy trên trình duyệt, gọi được Gemini API,
triển khai lên Cloud Run. Ứng dụng hiện tại viết bằng Python (FastAPI + docxtpl). Những điểm cần quyết định:

1. **Sinh file Word.** Mẫu Word hiện dùng cú pháp Jinja của docxtpl (`{{ }}`, `{%p if %}`, `{%tr for %}`). Hai cách:
   - (a) **Giữ máy chủ Python hiện tại làm API sinh hồ sơ** (`POST /api/documents/generate`), giao diện mới chỉ gọi API.
     Ít rủi ro nhất: 25 bộ mẫu và các quy tắc điền bảng giữ nguyên, đã có kiểm thử.
   - (b) Sinh trên trình duyệt bằng `docxtemplater` + `pizzip`: phải **chuyển cú pháp mọi file mẫu** (`{#thanh_vien}…{/thanh_vien}`,
     `{#dieu_kien}…{/dieu_kien}`, bộ lọc viết lại bằng JS) và **viết lại toàn bộ** quy tắc mục 6.2–6.5. Đóng .zip bằng `jszip`.
2. **Đọc CCCD**: có thể thay bằng Gemini (gửi ảnh, yêu cầu trả JSON `{ho_ten, ngay_sinh, gioi_tinh, so_cccd, dia_chi}`),
   vẫn ưu tiên đọc mã QR trên thẻ (thư viện `zxing` bản JS) vì chính xác hơn. Không lưu ảnh. Báo rõ cho khách ảnh được
   gửi tới dịch vụ AI nếu dùng Gemini.
3. **Tra mã ngành theo mô tả**: có thể thêm Gemini gợi ý mã ngành từ mô tả tự do ("mở quán cà phê"), nhưng **chỉ được trả
   mã có trong danh mục** (lọc lại theo danh mục trước khi hiện).
4. **Lưu khách, đối tác, cấu hình, tài khoản quản trị**: cần CSDL phía máy chủ (Firestore / Cloud SQL hoặc giữ SQLite
   của máy chủ Python). Không lưu trên trình duyệt.
5. **Email báo khách mới**: gửi từ máy chủ (SMTP Gmail với mật khẩu ứng dụng đặt trong biến môi trường).
6. **Trang công khai cho Google**: nên dựng sẵn ở máy chủ (SSR) hoặc dựng tĩnh; ứng dụng một trang thuần không tốt cho SEO.
7. **Kiểm thử bắt buộc trước khi dùng thật**: với mỗi thủ tục, sinh hồ sơ bằng dữ liệu giả và so nội dung từng file với
   hồ sơ do ứng dụng cũ sinh ra (cùng dữ liệu). Chỉ chuyển sang ứng dụng mới khi 25/25 thủ tục khớp.

### Thứ tự dựng đề xuất
1. Đọc định nghĩa thủ tục → vẽ form → kiểm tra dữ liệu (mục 3, 5).
2. Sinh hồ sơ (gọi API cũ hoặc docxtemplater) → tải .zip.
3. Chọn mã ngành (mục 3, bước 3).
4. Phễu khách + email + tờ hướng dẫn (mục 7).
5. Nhờ nộp + QR đặt cọc (mục 7, 8).
6. Trang quản trị: khách, cấu hình, đối tác, người nhận ủy quyền (mục 9, 10).
7. Trang giới thiệu, trang đích, trang thủ tục, đo lường (mục 2, 11).
8. Quản lý bộ mẫu trên quản trị (mục 10).

### Câu lệnh mở đầu gợi ý cho AI Studio
> Dựng ứng dụng web tiếng Việt theo file đặc tả đính kèm. Bắt đầu với phần 1 của "Thứ tự dựng đề xuất": wizard đọc định
> nghĩa thủ tục dạng JSON (mục 5), vẽ form nhiều bước, kiểm tra dữ liệu theo `required`, `show_if`, `validate`, `rules`.
> Dùng 3 định nghĩa thủ tục mẫu tôi dán kèm. Chưa làm phần sinh file Word. Giao diện dùng tốt trên điện thoại, có chế độ tối.
> Không gửi dữ liệu form đi đâu ngoài máy chủ của ứng dụng.

---

*Tài liệu sinh từ mã nguồn ứng dụng ngày 05/12/2026. Danh mục thủ tục (mục 14) lấy trực tiếp từ các file `_schema.json`.*
