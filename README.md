# LIGHTING GIS

Bản đồ chiếu sáng · CSKV Trung tâm (Q1 · Q3 · Bình Thạnh · Phú Nhuận).

## Đăng nhập
- **Đồng đội**: mở link app → nhập *tên đăng nhập + mật khẩu* do quản trị cấp. Máy được ghi nhớ 30 ngày.
- **Quản trị**: bấm *“Quản trị · đăng nhập bằng mã gửi qua Gmail”* → nhập mã 6 số nhận trong Gmail (hiệu lực 10 phút, dùng 1 lần).

## Cài máy chủ (làm 1 lần)
1. Tạo Google Sheet mới (vd: *LIGHTING GIS – Quản trị*).
2. **Tiện ích mở rộng › Apps Script** → xóa nội dung mẫu → dán toàn bộ `Code.gs` → Lưu.
3. Chọn hàm **caiDat** → **Chạy** → cấp quyền (Nâng cao › Đi tới… › Cho phép). Sheet sẽ có 4 trang: TaiKhoan, NhatKy, DuLieu, CaiDat (đã có sẵn 14 tài khoản cũ, giữ nguyên mật khẩu).
4. **Triển khai › Tùy chọn triển khai mới** → loại *Ứng dụng web* · Thực thi với tư cách: **Tôi** · Người có quyền truy cập: **Bất kỳ ai** → Triển khai → sao chép link `.../exec`.
5. Mở `config.js` trên GitHub → dán link vào `api: '...'` → Commit.

Sửa `Code.gs` sau này: **Triển khai › Quản lý bản triển khai › Sửa › Phiên bản mới** (giữ nguyên link).

## Quản lý tài khoản
Trong app (đăng nhập quản trị → mục *Quản lý tài khoản*) hoặc sửa trực tiếp sheet **TaiKhoan**:
- Quyền: Chỉ xem / Chỉnh sửa / Quản trị · Quận: `Q1, Q3, QBT, QPN` hoặc `Tất cả` · Trạng thái: Hoạt động / Khóa.
- Đổi mật khẩu: gõ mật khẩu mới vào cột **Đặt mật khẩu mới** – hệ thống tự mã hóa và xóa ô đó; người dùng phải đăng nhập lại.
- Bật/tắt thư báo khi có người đăng nhập: trong app hoặc trang **CaiDat**.

## Tệp
| Tệp | Nội dung |
|---|---|
| index.html | App (bản đồ + đăng nhập) |
| config.js | Link máy chủ Apps Script |
| base.json | Bản đồ nền (bản dự phòng, không nén) |
| pack.gz | Dữ liệu trụ, cáp, tủ, ký hiệu, khung (nén gzip) |
| base.gz | Bản đồ nền nén gzip – app dùng file này |
| sw.js | Bộ nhớ đệm offline (chỉ lưu bản nén) |
| app.html | Chuyển hướng link cũ về app |
| sw.js, manifest.json, icon-*.png | Cài như ứng dụng trên điện thoại |

## Lệnh vẽ nhanh (gõ ở dòng lệnh dưới bản đồ, hoặc bấm nút trên thanh công cụ)
| Lệnh | Việc làm |
|---|---|
| `DT 30 G` | Dải trụ: chọn điểm đầu – cuối, tự đặt trụ cách đều ~30 m, tự đặt tên, nối cáp ngầm (`N`: nổi, `K`: không nối) |
| `DIV 5 G` | Chia đoạn thành 5 khoảng đều, đặt trụ + nối cáp |
| `DS HS_1` | Đánh số trụ vẽ mới: bấm lần lượt → HS_1, HS_2… (trụ hiện hữu giữ nguyên số) |
| Kéo bộ đèn | Trụ 2 đèn trở lên: bấm chọn 1 bộ đèn rồi kéo để xoay riêng (hoặc gõ số độ trong khung thông tin) |
| Tự động | Trụ hiện hữu đã được dời sát mép đường và xoay đèn ra mặt đường/hẻm; trụ vẽ mới (TR, DT) cũng tự vào mép |
| `MEP 0.5` | Dời lại trụ vào mép đường gần nhất (giữ bên trái/phải theo tim đường, trụ giữa đường giữ nguyên), cách mép 0,5 m |
| `M` | Dời trụ hoặc tủ điều khiển (chạm tủ → chạm vị trí mới, hoặc gõ X Y / @dx dy) |
| `W` | Chọn vùng nhiều trụ → đổi đèn, nối cáp, đánh số, thống kê, xuất bản vẽ |
| `LD LED` / `NC G` | Đổi loại đèn / nối cáp cho các trụ đang chọn |
| `TK` | Thống kê trụ, đèn, cáp ngầm/nổi – tải bảng Excel |
| `KT` / `IN` | Khung tên (người lập, ngày, SHBV) / xuất bản vẽ khung 1/1000 |
| `LENH` | Tự tạo lệnh tắt (như LISP): `D30 = DT 30 G` |
| `?` | Danh sách tất cả lệnh · Enter trống: lặp lại lệnh vừa dùng |

## Lệnh kiểu AutoCAD (F1 trong app để xem đầy đủ)
- Vẽ: L, C, A, REC, POL, EL, PL, H, BO
- Sửa: CO/CP, M, E, TR, EX, O, RO, SC, F, CHA, MI, AR, X, MA (quét thuộc tính – cả nền bản đồ, trụ, cáp; S: thiết lập; NEN0: trả nền về gốc)
- Quản lý: LA, OP, UN, PR/Ctrl+1, Z, P, RE
- Kích thước & chữ: D, DLI, DAL, DRA, DDI, MT, DT
- Phím: Ctrl+O/S/Z/Y, F1, F2, F3, F7, F8, F9, F10, ESC
- Đổi tên lệnh cũ: thêm trụ = TRU (hoặc PO); dải trụ = DTR; cáp = CN/CG

## Bản nhẹ cho điện thoại
- `index.html` chỉ còn ~330 KB; dữ liệu nằm trong `pack.gz` (~0,8 MB) và `base.gz` (~2,4 MB).
- Bộ nhớ đệm trên máy chỉ giữ bản nén (~3,5 MB thay vì ~10 MB trước đây); bản cũ tự xóa khi mở app phiên bản mới.

## Chọn đối tượng kiểu CAD
- Bấm chỗ trống → bấm góc đối diện: kéo sang phải = chọn trọn trong khung, sang trái = chọn giao. Esc hủy. Shift + bấm để cộng thêm.
- Nhiều đối tượng chồng nhau: bấm lại đúng chỗ để chọn lần lượt.

## Xuất bản vẽ tủ lớn
- Tủ vừa 1 khung A3 tỉ lệ 1/1000: xuất bản vẽ có khung như trước.
- Tủ lớn hơn khung: không tách bản – xuất 1 bản vẽ tổng thể tỉ lệ 1/1000 (đúng tọa độ VN-2000), khung tên đặt bên phải để người dùng sao chép và tự cắt.

## Sửa đối tượng vẽ như AutoCAD (grip)
- Bấm chọn nét vẽ → hiện ô vuông xanh (grip). Kéo ô, hoặc bấm ô (ô đỏ) rồi bấm điểm mới: kéo dãn đầu mút/đỉnh, dời (ô giữa/tâm), đổi bán kính (ô góc phần tư).
- Nhiều nét chung một điểm được kéo cùng nhau. Esc hủy, Ctrl+Z hoàn tác. Nhấp đúp nét vẽ → bảng thuộc tính.
- Enter / Space: đang có lệnh → kết thúc; không có lệnh → lặp lại lệnh vừa dùng.

## Lệnh con như AutoCAD
- Các lựa chọn trong [ ] hiện thành nút bấm phía trên dòng lệnh (hoặc gõ chữ trong ngoặc).
- PL: A cung (A góc · CE tâm · R bán kính · S điểm thứ 2 · D hướng · L về đoạn thẳng · CL khép bằng cung), L dài, W rộng, H nửa rộng, C khép, U hoàn tác.
- REC: F bo góc, W rộng nét, R xoay, D kích thước. C: 2P, 3P, D đường kính.
- Khi lệnh sửa hỏi chọn đối tượng: ALL tất cả, P lần chọn trước, L vừa vẽ, W cửa sổ, C giao, R bớt, A thêm.
- Vẽ/chép xong, đối tượng mới được chọn sẵn (có grip) để M, CO, RO, SC… ngay không cần chọn lại.

## Bảng lệnh AutoCAD 2D (F1)
- F1 mở bảng lệnh theo nhóm (Vẽ, Hiệu chỉnh, Kích thước & chữ, Lớp & khối, Đo đạc, Chiếu sáng, Phím) có ô tìm kiếm; bấm dòng để chạy lệnh.
- Gõ vài chữ ở dòng lệnh sẽ hiện gợi ý (↑ ↓ chọn rồi Enter, hoặc Tab để điền).
- Lệnh mới: SPL, PO (điểm – thêm trụ dùng TRU), J, S (STRETCH – lưu dùng Ctrl+S), AL, DAN, DCO, ST, T, B, I, BE, LAYISO, LAYON, AA, Ctrl+P.

## Định vị trên bản đồ (vị trí của tôi)
- Mở app (sau khi đăng nhập) app tự lấy GPS và đưa bản đồ về chỗ người dùng đang đứng: chỉ hiện chấm xanh và vòng sai số, không bật tủ, trụ, đèn nào, không mở danh sách tủ.
- Nút "Định vị" ở bảng trái là nút bật/tắt: bấm để bật (nút chuyển màu xanh, chữ "Tắt định vị"), bấm lần nữa để tắt.
- Nút ◎ dưới nút +/−: quay về vị trí của tôi và bám theo khi di chuyển; kéo bản đồ thì thôi bám; bấm ◎ khi đang bám để bật la bàn (điện thoại).
- Điểm định vị có hiệu ứng radar: tia quét xoay tròn và sóng lan tỏa (vẽ trên lớp riêng, không làm nặng bản đồ; tự tắt khi máy bật chế độ giảm chuyển động).
- Thẻ góc dưới trái: "Vị trí của tôi", tọa độ, sai số. Bấm × để tắt định vị.
- Cần mở app qua https (GitHub Pages) và cho phép quyền "Vị trí" trên trình duyệt.

## Nhập tọa độ (mọi định dạng) – chỉ chủ app hoặc tài khoản được duyệt
- Mục **Nhập tọa độ** ở bảng trái chỉ hiện với chủ app, hoặc tài khoản được chủ app tick ô **Nhập tọa độ** trong Quản lý tài khoản (tick ngay trên từng dòng tài khoản, hoặc ô "Cho phép nhập tọa độ" khi Sửa). Bỏ tick là thu quyền ngay.
- Đọc: Excel (.xlsx/.xls/.ods), CSV/TXT (dấu , ; tab | hoặc khoảng trắng, số thập phân dấu phẩy), KML/KMZ, GeoJSON, GPX, DXF (POINT, INSERT kèm thuộc tính tên, CIRCLE), hoặc dán chữ: `10.79225, 106.70396`, độ-phút-giây `10°47'32"N 106°42'14"E`, VN2000 `604225.9 1193577.7`, link Google Maps.
- Tự nhận hệ WGS84 hay VN2000 (TP.HCM, KTT 105°45'), tự nhận cột Tên / Vĩ độ / Kinh độ / X / Y / Tủ / Loại đèn; có thể chọn tay hệ tọa độ, tủ gán, loại trụ, loại đèn. Xem trước dấu + cam trên bản đồ rồi mới thêm; bỏ qua điểm trùng trụ có sẵn; Ctrl+Z hoàn tác cả lần nhập.
- Máy chủ (Code.gs) kiểm tra lại: tài khoản chưa được tick không lưu được trụ nhập từ file, dù có sửa app.
- Cập nhật Code.gs: Apps Script → dán đè Code.gs → Triển khai → Quản lý triển khai → Chỉnh sửa → Phiên bản mới → Triển khai (link /exec giữ nguyên). Sheet TaiKhoan tự thêm cột L "Nhập tọa độ" (Có/Không).

## Nút Bật tất cả / Tắt tất cả
- Luôn hiện ngay dưới ô Tìm tủ (không cần mở danh sách tủ). Ở thẻ "Tất cả" bật/tắt mọi tủ; ở thẻ quận thì bật/tắt tủ của quận đó, kèm nút "Chỉ hiện quận này". Bấm lại thẻ quận để mở/đóng danh sách tủ.

## Nhập tọa độ → tự vẽ thành bản vẽ (nhận dạng dữ liệu)
- Tự nhận dạng cột: Tên trụ, Mã trụ, Vĩ độ/Kinh độ, X/Y (VN2000, kể cả cột "VN2000X/Y"), Tủ điều khiển, Tuyến/nhánh, Thứ tự (STT), Loại trụ, Loại đèn, Công suất, Số đèn, Loại cáp, Ghi chú. Mở "Cột đã nhận dạng – bấm để chỉnh" để đổi tay cột nào là gì.
- Nhận dạng giá trị: loại trụ (STK/thép/kẽm/kim loại → Trụ STK; bê tông/BTLT/điện lực → BTLT; trang trí/gang/nhôm → trang trí; TTC/treo cáp; không trụ/gắn tường), loại đèn (LED, HPS/Sodium/cao áp, MH/Metal Halide, trang trí, không đèn – đọc cả từ cột công suất như "HPS 150W"), số đèn (cột số đèn, hoặc chữ "(2Đ)", "2 đèn", "cần đôi"; nhiều dòng cùng mã trụ/tên trụ được gộp thành 1 trụ nhiều đèn), loại cáp (ngầm/CXV/DSTA → ngầm; nổi/treo/ABC → nổi). Dòng là tủ điều khiển được bỏ qua. Áp dụng cả cho thuộc tính trong KML/GeoJSON, tên block DXF và chữ dán.
- Gán tủ theo cột Tủ (khớp tên tủ có sẵn), không có/không khớp thì tủ gần nhất, hoặc chọn 1 tủ cho tất cả.
- Nối cáp: theo từng tủ + tuyến, theo thứ tự STT (không có STT thì nối điểm gần nhất kế tiếp), bỏ đoạn dài hơn giới hạn (mặc định 80 m); điểm đầu tuyến nối vào trụ có sẵn gần nhất của tủ → bản vẽ nối tiếp vào mạng tủ đã có. Điểm trùng trụ có sẵn (< 1 m) dùng lại trụ đó.
- Xem trước trên bản đồ (+ cam: trụ mới, vòng cam: trụ dùng lại, nét đứt: cáp dự kiến) và bảng tóm tắt trước khi bấm "Vẽ … vào bản đồ"; Ctrl+Z hoàn tác cả lần nhập.

## DXF tổng (.zip) – xuất các tủ đang tick, kèm nền
- Bấm "DXF tổng (.zip)" xuất 1 file DXF gồm trụ, đèn, tên trụ, cáp, kích thước của **các tủ đang tick** (chưa tick tủ nào thì app nhắc).
- Ô "kèm nền" (mặc định bật): thêm nền bản đồ trong hành lang 40 m quanh trụ/cáp của các tủ đó – lớp HTGT_LINE (lề đường), HT_GT_TIM (tim đường), SONG_RACH, RANH_PHUONG_MOI, TEN_DUONG (tên đường). Bỏ tick "kèm nền" để chỉ xuất lưới chiếu sáng.
- Tên file theo số tủ, vd LightingGIS_DXF_tong_3_tu.zip, hoặc tên tủ nếu chỉ tick 1 tủ.

## MATCHPROP (MA) – quét vùng bằng kéo chuột
- Gõ MA → bấm đối tượng nguồn → **nhấn giữ và kéo** để quét vùng (kéo sang phải: chọn trọn trong khung; kéo sang trái: chọn giao), thả chuột là áp thuộc tính. Vẫn dùng được bấm đơn vào từng đối tượng, hoặc bấm 2 góc cửa sổ. S: thiết lập thuộc tính quét; Enter/Esc: kết thúc.

## Cáp nổi / cáp ngầm vẽ mới – đồng nhất kiểu cáp, có kích thước
- Công cụ Cáp nổi / Cáp ngầm (thanh công cụ, mục Ký hiệu, lệnh CN / CG): bấm vào trụ → nối trụ–trụ như cũ; bấm ra ngoài trụ → vẽ tuyến cáp tự do theo nhiều điểm (bắt điểm trụ, A: đoạn cung, U: hoàn tác), Enter/Space kết thúc. Lệnh gõ trực tiếp: CAPNGAM, CAPNOI.
- Tuyến cáp tự do nằm trên lớp CAP_NGAM / CAP_NOI, hiển thị đúng màu, nét (ngầm nét đứt, nổi nét liền), độ dày như cáp trụ–trụ và tự ghi số mét từng đoạn.
- Xuất DXF: bản vẽ khung đưa vào lớp 02_CABLENGAM / CABLENOI + số mét lớp SO_MET; DXF tổng đưa vào lớp _CAPNGAM / _CAPNOI + _DIM của từng tủ (kèm các đối tượng vẽ tay khác của tủ).

## Khóa màn hình admin bằng vân tay / khuôn mặt (chỉ trên điện thoại)
- Sau khi admin đăng nhập trên điện thoại, app hỏi 1 lần "Bật ngay" để đăng ký vân tay / khuôn mặt. Trên máy tính chức năng không hiện. Mở trong Zalo/Facebook thì app báo mở bằng Chrome/Safari.
- Quản lý tài khoản → "Khóa màn hình bằng vân tay / khuôn mặt" → Bật: quét vân tay / khuôn mặt để đăng ký trên máy đang dùng (Touch ID, Face ID, Windows Hello, vân tay/khuôn mặt Android). Mỗi máy đăng ký riêng.
- Sau khi bật: mỗi lần mở app, hoặc rời app / không thao tác quá thời gian chọn (1–60 phút, hoặc chỉ khi mở app), màn hình khóa và mờ đi – mở bằng vân tay / khuôn mặt. Quên/không quét được thì bấm "Đăng xuất" rồi đăng nhập lại bằng mã Gmail.
- Tắt khóa phải xác thực đúng vân tay / khuôn mặt. App không lưu dữ liệu sinh trắc học – việc nhận diện do điện thoại/máy tính làm (chuẩn WebAuthn), app chỉ lưu mã khóa trên máy. Cần mở app qua https (GitHub Pages).
