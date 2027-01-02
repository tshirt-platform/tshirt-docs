# Đặt áo nhóm

Nghiên cứu cho DP12.9, ngày 02/01/2027. Mười câu ở mục 12 chốt theo đề xuất. Giai đoạn 1, 2 và 3 đã làm (DP13); mục 13 ghi những chỗ làm khác bản nghiên cứu. Giai đoạn 4 chưa làm.

## 1. Kết luận

**Nên làm, và làm theo thứ tự này:**

| Giai đoạn | Nội dung | Cỡ việc |
|---|---|---|
| 1 | Nền chung, và **một thiết kế nhiều size** | Vừa |
| 2 | **Áo gia đình**: mỗi người một hình, cùng vị trí | Vừa đến lớn |
| 3 | **Áo đội, áo lớp**: mỗi người một tên và số, dán từ Excel | Vừa |
| 4 | Gửi link cho từng người tự điền | Lớn, để sau |

Năm quyết định chính:

1. **"Cùng vị trí" = mép trên của phần có mực cách mép cổ áo một khoảng bằng nhau, tâm hình nằm đúng giữa áo, và mọi hình nằm gọn trong cùng một khung tối đa.** Hình cao thấp khác nhau thì canh theo cạnh trên.
2. **Khung giữ chỗ khoá vị trí là cách đúng.** Khách thả hình vào, máy tự đặt. Khách không kéo được hình trong khung, nên không thể lệch.
3. Mọi size trong cùng một mẫu áo dùng đúng cùng số mm. **Áo trẻ em là sản phẩm riêng, có khung nhỏ hơn theo tỉ lệ.** Dùng chung số mm với áo bố thì hoặc hình tràn áo bé, hoặc hình bé xíu trên áo bố.
4. **Mỗi áo vẫn là một dòng trong giỏ**, thêm nhãn "thuộc nhóm nào, của ai". Giá, giảm theo số lượng, thanh toán và lệnh in chạy tiếp như cũ.
5. Phần xưởng quan trọng ngang phần khách. Đơn 30 áo in hai mặt hiện là 60 lần bấm "Tải file in". Nhóm phải tải được **một gói duy nhất**, kèm bảng tổng để đếm áo và chống giao nhầm.

## 2. Các từ dùng trong bài

| Từ | Nghĩa |
|---|---|
| Mép cổ áo | Chỗ thấp nhất của đường cổ, ở giữa áo. Thợ đặt thước từ đây |
| Khung in | Vùng lớn nhất được phép in trên một sản phẩm. Áo thun hiện là 350 × 500 mm, bắt đầu dưới mép cổ 40 mm |
| Khung nhóm | Khung nhỏ hơn nằm trong khung in, dùng chung cho cả nhóm. Đây là thứ mới |
| Phần có mực | Hình sau khi bỏ viền trong suốt quanh nó |
| DTF | In hình lên phim, rồi ép nhiệt từ phim sang áo |
| Gang sheet | Một tấm phim xếp nhiều hình sát nhau để đỡ phí phim |
| Ngang ngực | Bề rộng áo khi trải phẳng, bằng nửa vòng ngực |

## 3. Vị trí in cho áo gia đình

### 3.1 Luật

Một khung nhóm có bốn số: **cách mép cổ**, **lệch tâm** (luôn bằng 0), **rộng tối đa**, **cao tối đa**.

Máy đặt mỗi hình theo đúng bốn bước:

1. Cắt bỏ viền trong suốt. Không làm bước này thì hai hình "cùng vị trí" vẫn lệch nhau đúng bằng phần viền thừa.
2. Phóng hoặc thu đều hai chiều cho tới khi chạm bề rộng hoặc chiều cao của khung, cái nào chạm trước thì dừng. Không kéo méo.
3. Cạnh trên của hình đặt sát cạnh trên của khung.
4. Tâm ngang của hình đặt ở giữa áo.

Khách được đổi hình, cắt bớt hình và xoay 90°. Khách không được kéo, không chỉnh cỡ riêng từng áo. Có một thanh "cỡ hình" cho **cả nhóm**.

### 3.2 Số mm đề xuất

| Áo | Ngang ngực size nhỏ nhất | Cách mép cổ | Khung nhóm (rộng × cao) |
|---|---|---|---|
| Người lớn S–XXL | 48 cm | 60 mm | 270 × 320 mm |
| Trẻ em số 4–6 | 39 cm | 50 mm | 220 × 260 mm |
| Trẻ em số 1–3 | 30 cm | 40 mm | 170 × 200 mm |

- Số đo người lớn là bảng mặc định trong code. Số đo trẻ em lấy từ [bảng size của một xưởng](https://dongphuchot.com/huong-dan-chon-size/): số 1 ngang ngực 30 cm, dài 42 cm; số 6 là 45 cm và 57 cm. Cổ áo bé sâu 6 cm là số tôi giả định. Shop phải đo áo của mình.
- Ba khung trên đều chiếm khoảng 77% bề rộng khung in mà code tính ra cho từng loại (350, 284 và 218 mm). Shop chưa chỉnh gì thì dùng tỉ lệ này làm mặc định.
- Các hướng dẫn nước ngoài đặt hình người lớn cách cổ [khoảng 2–3 inch](https://www.vistaprint.com/hub/t-shirt-design-placement-guide) (5–7,5 cm). Với áo trẻ em họ đặt [cao hơn và thu hình 15–20%](https://blog.transferexpress.com/tips-for-printing-on-youth-shirts/). Áo bé ở đây nhỏ hơn nhiều so với "youth" của Mỹ nên phải thu nhiều hơn.
- Rộng 270 mm để xếp được hai hình cạnh nhau trên phim khổ 60 cm: 270 + 10 + 270 = 550 mm, trong khi phim này có nơi chỉ [in được 56 cm](https://garmentprinting.com.au/page/products/gang-sheets-dtf-transfers).

### 3.3 Ví dụ một nhà bốn người

| Người | Áo | Hình gốc | Cỡ in ra | Mép trên cách cổ | Mép dưới cách cổ |
|---|---|---|---|---|---|
| Bố | Người lớn, L | Ảnh đứng 3:4 | 240 × 320 mm | **60 mm** | 380 mm |
| Mẹ | Người lớn, S | Ảnh ngang 16:9 | 270 × 152 mm | **60 mm** | 212 mm |
| Con lớn | Trẻ em, số 5 | Hình vuông | 220 × 220 mm | **50 mm** | 270 mm |
| Bé út | Trẻ em, số 2 | Ảnh đứng 3:4 | 150 × 200 mm | **40 mm** | 240 mm |

### 3.4 Vì sao canh cạnh trên

Nếu canh theo tâm khung, hình của mẹ bắt đầu ở 144 mm trong khi hình của bố bắt đầu ở 60 mm. Hai người đứng cạnh nhau thấy lệch hơn 8 cm. Canh theo đáy còn lệch hơn. Canh cạnh trên thì mắt thấy một hàng thẳng dưới cổ, và thợ chỉ cần một con số trên thước.

Nhược điểm là hình ngang trông nhỏ hơn hình đứng. Màn hình xem cả nhóm phải cho thấy điều đó, và gợi ý khách cắt các hình về cùng tỉ lệ bằng nút "Cắt mọi hình thành vuông".

### 3.5 Khi áo khác loại

| Trường hợp | Cách xử lý |
|---|---|
| S và XXL cùng mẫu | Cùng số mm. Hình rộng 270 mm chiếm 56% ngang ngực áo S và 48% áo XXL, nhìn vẫn cân |
| Người lớn và trẻ em | Hai sản phẩm, hai khung theo bảng 3.2. **Không gộp bảng size trẻ em vào áo người lớn**: code tính khung theo size nhỏ nhất, nên khung áo bố tụt từ 350 × 500 xuống 219 × 240 mm |
| Trẻ em số 1 đến số 6 | Nên tách thành hai sản phẩm, 1–3 và 4–6. Gộp chung thì áo số 6 phải dùng hình 170 mm của áo số 1 |
| Áo nam và áo nữ | Cùng số mm tính từ mép cổ. Cổ nữ khoét sâu hơn thì hình xuống thấp theo cổ, đúng cách thợ đo. Bảng size áo nữ phải nhập riêng |
| Áo thun và hoodie | Lấy phần chung. Mặt trước hoodie hiện là 264 × 292 mm, cách cổ 50 mm, nên khung nhóm còn 264 × 282 mm ở mốc 60 mm |
| Áo thun và polo | Mặt trước polo mặc định chỉ in logo 90 × 90 mm lệch về ngực trái vì vướng hàng nút. Không có vị trí chung: báo khách chọn in mặt sau hoặc đổi áo |

Máy tính phần chung theo khoảng cách từ **mép cổ**. Phần chung hẹp hơn 150 mm thì không cho ghép và nói rõ lý do. Trong code hiện có hai mốc đo: `top_mm` tính từ mép cổ, còn `top_offset_mm` tính từ đỉnh vai. Nhóm chỉ dùng mốc mép cổ, vì độ sâu cổ mỗi áo một khác.

### 3.6 Kiểm lại lúc in

Service `tshirt-render` đã đo phần có mực thật và phiếu A4 đã ghi khoảng cách từ cổ. Với đơn nhóm chỉ cần thêm một bước: so số đo với khung nhóm, lệch quá 2 mm thì hiện khung vàng trên phiếu. Bước này cần có vì dữ liệu giỏ nằm ở trình duyệt và khách sửa được.

File đúng chưa bảo đảm áo đúng. Thợ ép lệch 5 mm thì phần mềm không biết. Xưởng nên kẻ vạch hoặc dùng thước chữ T, và phiếu phải in con số này thật to.

### 3.7 Ba chỗ dễ sai

- **Ảnh JPG nền trắng.** Với máy, cả tấm nền trắng là mực, nên vị trí tính theo tấm nền chứ không theo người trong ảnh. Code chưa có công cụ xoá nền. Giai đoạn 2 cần ít nhất một cảnh báo.
- **Ảnh nhỏ.** Trình thiết kế hiện tự thu ảnh mờ về cỡ còn nét (`addImage` trong `lib/canvas/add.ts`). Trong khung nhóm phải tắt việc này, nếu không hình của một người sẽ tự nhỏ đi. Thay bằng cảnh báo ở người đó: in rộng 270 mm ở mức 150 DPI cần ảnh rộng khoảng 1.600 px.
- **Tên có dấu.** Chữ canh theo **chân chữ**, không theo cạnh trên của mực. Chữ "ẤN" cao hơn chữ "AN" vì có dấu; canh cạnh trên thì tên của hai người nhảy lên xuống.

## 4. Các nơi khác đang làm thế nào

**Về nguồn:** mạng của phiên này không mở được trang nào của các hãng. Những điều dưới đây đến từ **đoạn trích do công cụ tìm kiếm trả về**, tôi chưa xem trang gốc và chưa bấm thử luồng nào. Cần người mở link kiểm lại trước khi dùng để chào hàng.

| Nơi | Điều đọc được |
|---|---|
| Custom Ink, "Group Order Form" | Trưởng nhóm lưu thiết kế, tạo form, đặt ngày đóng. Từng người chọn size và trả tiền riêng. Mặc định mở 14 ngày, [gia hạn tới 90 ngày](https://www.customink.com/help_center/gof-close-form-extend). Đóng xong mà [14 ngày không đặt thì đơn bị huỷ](https://www.customink.com/help_center/gof-how-do-i-place-my-group-order-form-order). Ít người hơn dự kiến thì [phải trả thêm phần chênh](https://www.customink.com/help_center/gof-estimate-on-order). Có [thêm tên và số](https://www.customink.com/help_center/gof-can-i-add-names-and-numbers), nhưng hai đoạn trích nói khác nhau về lúc nhập: trước khi tạo form, hoặc lúc từng người trả tiền |
| Vistaprint, "Names" | Đặt khung giữ chỗ cho tên, số, chức danh, rồi nhập tay hoặc [tải .xls, .xlsx, .csv](https://www.vistaprint.com/promotional-products/groups-teams). [Xem trước từng áo](https://www.vistaprint.co.uk/promotional-products/groups-teams) trước khi bỏ vào giỏ |
| Rush Order Tees, "Names & Numbers" | Nhập tên, số, size từng áo, từ 3 áo. [4 USD một tên, 3 USD một số, 6 USD cả hai](https://www.rushordertees.com/help-center/adding-names-numbers/). Ảnh xem trước chỉ hiện chữ mẫu, không hiện tên thật |
| Spreadshirt | Mỗi áo được khác size, kiểu, màu và **khác thiết kế**, [vẫn cộng chung để giảm giá](https://www.spreadshirt.com/custom/group), từ 6 món ở bản Mỹ |
| Printful | In cùng cỡ trên mọi size, trừ vài sản phẩm có vùng in nhỏ hơn ở size nhỏ thì [thu hình theo tỉ lệ](https://help.printful.com/hc/en-us/articles/20835112874908-How-is-my-design-scaled-for-different-garment-sizes) |
| Canva | Có tạo hàng loạt từ [CSV](https://www.canva.com/help/bulk-create/) và có bán áo in. Không tìm thấy chỗ nào nói hai việc này nối với nhau |
| Zazzle | Chỉ thấy trang sản phẩm áo gia đình sửa được chữ và ảnh. Không tìm thấy luồng đặt nhóm |

**Ở Việt Nam**

- Áo gia đình: [Familylove](https://familylove.vn/) nhận đổi tên, năm sinh và hình riêng từng người, size từ bé 4 kg tới 3XL. Trang áo Tết khuyên khách nhắn tin để được tư vấn mẫu. Áo thun có mẫu niêm yết khoảng 81.000–143.000 ₫.
- Áo lớp: phí in tên [thêm 10.000 ₫ một áo](https://dongphucgiaminh.com/dat-may-ao-thun/) ở một xưởng, [9.000–12.000 ₫](https://dongphucnacat.com/dat-ao-lop-bien-hoa/) ở xưởng khác, nơi này cọc 30–50% và nhận in tên từ 10 áo.
- Cách chốt danh sách [ARES khuyên](https://aressport.vn/ao-lop-in-ten/): một bảng chung, mỗi bạn một dòng gồm tên in, số, size và một cột tự xác nhận. Họ cảnh báo Excel tự biến "07" thành "7".

**Chỗ khách hay than phiền** (đánh giá trên Trustpilot, qua đoạn trích): [đơn nhóm giao thiếu áo, bù trễ và sai màu](https://ie.trustpilot.com/review/amcustomclothing.co.uk?page=2), nhận sai size, tên sai chính tả hoặc thiếu. Không tìm thấy than phiền nào nói riêng về vị trí in lệch giữa các áo.

**Suy đoán của tôi, chưa có nguồn:**

- Shop Việt Nam làm áo gia đình chủ yếu qua tin nhắn, nên web cho khách tự xếp cả nhà lên một màn hình là điểm để chào bán.
- Chưa hãng nào ở trên cho thấy tính năng "mỗi người một hình, khoá cùng vị trí" có sẵn. Spreadshirt cho đặt khác hình, nhưng tôi không biết họ có giữ vị trí hay không.

## 5. Luồng khách hàng

### 5.1 Lối vào

Trang sản phẩm thêm nút "Đặt cho nhóm" cạnh "Thiết kế ngay". Bấm vào hỏi một câu:

- **Mỗi người một hình** (gia đình, nhóm bạn)
- **Chung một hình, nhiều size**
- **Chung một hình, thêm tên và số** (áo lớp, áo đội)

### 5.2 Áo gia đình

1. Chọn mặt in và màu áo chung. Từng người đổi màu riêng được.
2. Thêm người: tên gọi, loại áo, size. Có sẵn mẫu "Bố, Mẹ, 1 bé".
3. Thả hình vào từng ô. Máy tự đặt vào khung.
4. Xem cả nhà đứng cạnh nhau, áo vẽ đúng tỉ lệ, có đường kẻ ngang ở cạnh trên của hình.
5. Chỉnh cỡ chung nếu muốn, tích "Tôi đã xem từng áo", rồi cho cả nhóm vào giỏ.

Điện thoại:

```
┌──────────────────────────┐
│ ‹  Áo nhóm · Mặt trước   │
│                          │
│    Bố      Mẹ     Bé     │
│   ┌──┐    ┌──┐   ┌─┐     │
│ ┄┄│▓▓│┄┄┄┄│▓▓│┄┄┄│▓│┄┄   │  vuốt ngang để
│   │▓▓│    └──┘   └─┘     │  xem thêm người
│   └──┘                   │
│ Cỡ hình cả nhóm  ──●──   │
├──────────────────────────┤
│ 1 Bố   Người lớn · L   › │
│ 2 Mẹ   Người lớn · S   › │
│   ⚠ Ảnh hơi nhỏ, in mờ   │
│ 3 Bé   Trẻ em · số 2   › │
│        + Thêm người      │
├──────────────────────────┤
│ 3 áo          537.000 ₫  │
│ [   Xem từng áo     ]    │
└──────────────────────────┘
```

Máy tính:

```
┌─────────────────────────────────────────────────────────────────┐
│ Áo nhóm "Nhà mình"          Mặt trước | Mặt sau     537.000 ₫   │
├───────────────────────────┬─────────────────────────────────────┤
│ NGƯỜI MẶC                 │     Bố         Mẹ         Bé        │
│ 1 Bố  [Người lớn▾] [L▾]   │   ┌─────┐    ┌─────┐    ┌───┐       │
│   [ảnh] Đổi · Cắt · Xoá   │   │┌───┐│    │┌───┐│    │┌─┐│       │
│ 2 Mẹ  [Người lớn▾] [S▾]   │ ┄┄││▓▓▓││┄┄┄┄││▓▓▓││┄┄┄┄││▓││┄┄     │
│   [ảnh] ⚠ Ảnh hơi nhỏ     │   ││▓▓▓││    │└───┘│    │└─┘│       │
│ 3 Bé  [Trẻ em▾]   [2▾]    │   │└───┘│    │     │    └───┘       │
│   [ảnh] Đổi · Cắt · Xoá   │   └─────┘    └─────┘                │
│ + Thêm người              │  Hình cách cổ 6 cm, áo bé 4 cm      │
│ Cỡ hình cả nhóm ──●──     │  [Cắt mọi hình thành vuông]         │
├───────────────────────────┴─────────────────────────────────────┤
│ 3 áo. Thêm 2 áo được giảm 5%.        [ Cho cả nhóm vào giỏ ]    │
└─────────────────────────────────────────────────────────────────┘
```

Giá trong phác thảo chỉ để minh hoạ.

### 5.3 Một thiết kế, nhiều size

Khách thiết kế như bây giờ. Ở màn hình xem trước, ô size và số lượng đổi thành bảng. File chỉ xuất và tải lên một lần.

```
 Màu Trắng    S [ 2 ]   M [ 5 ]   L [ 8 ]   XL [ 1 ]   XXL [ 0 ]
 + Thêm màu                     16 áo · giảm 10%
```

Ô "ghi chú người nhận" là tuỳ chọn. Không điền thì các áo cùng size nằm chung một dòng giỏ như hiện nay.

### 5.4 Tên và số

Khách đặt khung tên và khung số lên thiết kế, thường ở lưng, rồi điền bảng:

```
┌──────────────────────────────────────────────────────┐
│ [Dán từ Excel] [Tải CSV] [Nhập tay]     30 người     │
│  #   Tên in        Số    Size    Xem                 │
│  1   MINH ANH      07    M       [áo]                │
│  2   BẢO           10    L       [áo]                │
│  3   PHƯƠNG THẢO   10    S       [áo]  ⚠ trùng số 10 │
│  4   NguyÔn An     12    —       ✖ lỗi font, thiếu size│
└──────────────────────────────────────────────────────┘
```

- **Dán từ Excel là cách chính.** Ô copy ra giữ nguyên dấu tiếng Việt và chạy được trên điện thoại. CSV là cách phụ vì Excel hay lưu sai bảng mã. File đọc ra không phải UTF-8 thì báo khách dán trực tiếp, không đoán. File .xlsx để sau vì cần thêm thư viện.
- Máy đoán cột theo tiêu đề (tên, số, size) và cho khách sửa. Số luôn giữ dạng chữ để "07" không thành "7". Nếu file đã mất số 0 thì máy không thể biết, nên phải nhắc khách nhìn lại.
- **Dấu tiếng Việt.** Chuẩn hoá về Unicode dựng sẵn (NFC). Mười font đang bán đều có bộ chữ Việt. Ký tự lạ kiểu "NguyÔn" thường do font TCVN3 cũ: báo đỏ và bắt sửa. Emoji hoặc chữ mà font không có thì báo, vì trình duyệt sẽ lặng lẽ thay font khác.
- **Tên dài.** Mọi tên cùng cỡ chữ. Tên nào vượt bề rộng thì thu riêng tên đó, tối đa còn 60%. Quá mức này thì yêu cầu rút gọn, ví dụ "P. Thảo". Không bóp méo chữ.
- **Cỡ gợi ý** từ [một nhà bán phim DTF](https://ninjatransfers.com/pages/names-numbers-ninja-gang-sheet-builder): tên cao 38–51 mm, số trên lưng cao khoảng 203 mm. Áo trẻ em thu theo tỉ lệ như mục 3.2. Cần xưởng xác nhận.
- **Xem từng áo** phải hiện tên thật, không hiện chữ mẫu. Trùng số chỉ cảnh báo, trùng tên thì nhắc nhẹ, thiếu size thì chặn.

### 5.5 Sau khi đặt

Giỏ hàng gom nhóm thành một khối gập mở, sửa hoặc xoá từng áo bên trong. Email và trang theo dõi đơn liệt kê theo người: "Bố, size L, Trắng". Khách sửa được tới khi đặt đơn. Sau đó phải nhắn shop.

## 6. Link cho từng người tự điền: để sau

Nên làm, nhưng ở giai đoạn 4. Lý do:

- Áo gia đình không cần: một người biết size cả nhà. Áo lớp có thể gom bằng Google Sheet hoặc Zalo rồi **dán vào bảng** của giai đoạn 3. Làm xong giai đoạn 3 là có phần lớn lợi ích.
- Đây là phần đắt nhất: cần bảng dữ liệu riêng trên server, mã bí mật trong link, hạn chót, nhắc hạn, màn hình duyệt, chặn phá.
- Người lạ tải hình lên kho của shop, và hình có thể là ảnh trẻ em. [Luật Bảo vệ dữ liệu cá nhân](https://hatinh.gov.vn/vi/bai-viet/luat-bao-ve-du-lieu-ca-nhan-chinh-thuc-co-hieu-luc-thi-hanh-tu-ngay-112026) có hiệu lực từ 01/01/2026. Tôi chưa đọc phần về trẻ em, cần người hiểu luật xem trước khi mở tính năng này.

Khi làm: trưởng nhóm đặt hạn chót và gửi **một link chung**. Từng người điền tên, số, size. Hết hạn thì form khoá, trưởng nhóm duyệt từng dòng rồi **trả tiền một lần**. Không thu tiền từng người: tiền vào nhiều lần, người rút, người thiếu đều rơi vào shop. Bản đầu chưa cho thành viên tải hình.

## 7. Phía xưởng

### 7.1 Một gói cho cả nhóm

```
order_1001-nhom1.zip
  BANG-TONG.html                 in ra A4: đếm áo, vị trí chung, ô tích
  danh-sach.csv                  để mở bằng Excel
  TEM.html                       tem dán túi, mỗi áo một tem
  file-in/
    1001-N1-01-BO-L-TRANG-front_artwork.png
    1001-N1-01-BO-L-TRANG-front_underbase.png
    1001-N1-02-ME-S-TRANG-front_artwork.png
  phieu/
    1001-N1-01-BO-front.html     phiếu A4 như hiện nay
  mau/
    1001-N1-01-BO-front.jpg
```

- Mọi file in nằm trong một thư mục phẳng, để kéo cả loạt vào phần mềm xếp phim của xưởng.
- Số thứ tự trong nhóm đứng trước tên. "Bố" và "Bo" bỏ dấu ra giống nhau, số thì không. Số này cố định từ lúc đặt, áo bị huỷ thì bỏ trống số chứ không dồn lại.
- Nhiều áo cùng hình thì chỉ có **một file in** kèm số bản cần in. Vẫn có tem cho từng áo.

### 7.2 Bảng tổng

```
ĐƠN 1001 · NHÓM 1 "Nhà mình" · 4 ÁO · DTF · MẶT TRƯỚC
VỊ TRÍ   Người lớn: cách mép cổ 6 cm, chính giữa
         Trẻ em:    cách mép cổ 4 cm (số 1–3), 5 cm (số 4–6)
LẤY ÁO   Người lớn Trắng: S×1  L×1     Trẻ em Trắng: 2×1  5×1

 #  Hình   Người     Áo             Cỡ hình        In  Ép  Gói
 1  [ảnh]  Bố        Người lớn L    24 × 32 cm     ☐   ☐   ☐
 2  [ảnh]  Mẹ        Người lớn S    27 × 15,2 cm   ☐   ☐   ☐
 3  [ảnh]  Con lớn   Trẻ em số 5    22 × 22 cm     ☐   ☐   ☐
 4  [ảnh]  Bé út     Trẻ em số 2    15 × 20 cm     ☐   ☐   ☐
```

### 7.3 Chống giao nhầm

Mỗi áo một túi, dán tem có: số thứ tự to, tên, size, màu, ảnh nhỏ và "áo 2/4". Người đóng gói đếm đủ số túi mới dán thùng. Than phiền đọc được ở mục 4 là giao thiếu và sai size, nên ba ô tích và tem đáng giá hơn phần mềm phức tạp. Mã QR quét để đánh dấu để sau.

### 7.4 Gang sheet

Chưa tự ghép ở các giai đoạn đầu. Nhiều xưởng đã có phần mềm xếp phim, gọi là RIP (đây là hiểu biết chung, cần hỏi lại xưởng). Thư mục file phẳng ở trên đủ dùng. Nếu shop cần, `tshirt-render` có thể ghép sau: khổ in được 56 cm do shop chỉnh, khoảng hở giữa các hình 10 mm, in mã `N1-02` cạnh mỗi hình. Nguồn nước ngoài khuyên hở từ [6 mm](https://www.gelato.com/connect/article/dtf-gang-sheet-batch-production-guide) tới [25 mm](https://ninjatransfers.com/pages/challenges-and-solutions-designing-dtf-gang-sheets). Tôi không tìm thấy quy định của xưởng Việt Nam.

## 8. Mô hình dữ liệu

### 8.1 Chọn: mỗi áo một dòng giỏ, thêm nhãn nhóm

`designs[]` và `garment` giữ nguyên. Thêm `group` vào `CartLineItemMetadata` (`tshirt-shared/src/types/design.types.ts`):

```jsonc
"group": {
  "id": "3f0c…",            // giống nhau ở mọi áo trong nhóm
  "kind": "pictures",       // pictures | sizes | names
  "label": "Nhà mình",
  "no": 2,                  // số thứ tự cố định trong nhóm
  "member": "Mẹ",
  "print_name": null,       // chỉ dùng cho áo in tên
  "print_number": null,     // dạng chữ, để giữ "07"
  "slot": {                 // khung nhóm của sản phẩm này lúc đặt
    "front": { "below_collar_mm": 60, "width_mm": 270, "height_mm": 320 }
  }
}
```

| | Mỗi áo một dòng (chọn) | Cả nhóm một dòng |
|---|---|---|
| Size, màu, sản phẩm khác nhau | Chạy sẵn, mỗi dòng có mã hàng riêng | Phải tự làm lại |
| Giảm theo số lượng, tồn kho | Chạy sẵn | Phải sửa |
| Huỷ, đổi một áo | Theo từng dòng | Rất khó |
| Giỏ dài | Giao diện phải gom lại | Gọn sẵn |

Hai áo giống hệt nhau nhưng khác `member` không bị Medusa gộp dòng, vì nó so cả metadata. Kiểu `sizes` không ghi tên người thì vẫn gộp, đúng ý muốn.

### 8.2 Lưu khung nhóm ở sản phẩm

Thêm `group_slots` vào `print_config`, mỗi mặt ba số. Để trống thì suy ra từ khung in: rộng 77% khung in, cách cổ và chiều cao theo bảng 3.2. `parsePrintConfig` bỏ qua trường lạ nên phải sửa nó, tức là **phải phát hành bản `@tshirt-platform/shared` mới** trước khi làm store và backend.

Thiết kế của từng người vẫn là một scene Fabric bình thường, chỉ khác là vị trí do máy đặt. Vì thế file PNG, việc làm nét ảnh AI và phiếu A4 chạy tiếp mà không cần đường riêng.

## 9. Tác động lên code

### tshirt-shared

| File | Việc |
|---|---|
| `types/design.types.ts`, `types/print.types.ts` | Kiểu `group`, `group_slots` |
| `print/print-config.ts` | Đọc và kiểm `group_slots` |
| `print/group-slot.ts` (mới) | Khung mặc định, phần chung giữa các sản phẩm, đặt hình vào khung. Store và backend dùng chung một công thức |

### tshirt-store

| File | Việc |
|---|---|
| `app/(store)/group/[productId]/` (mới) | Màn hình nhóm |
| `lib/canvas/add.ts` | Thêm cách đặt vào khung, không tự thu ảnh nhỏ. `makeText` đang chia theo chiều cao có cả dấu nên "Ế" ra nhỏ hơn "AN"; khung tên cần cỡ chữ cố định |
| `lib/design/save.ts`, `hooks/useSaveDesign.ts` | Xuất lần lượt từng áo, báo tiến độ, tải lại được khi đứt giữa chừng. Mặt giống nhau thì tải lên một lần và dùng chung địa chỉ |
| `lib/design/draft.ts` | Nháp hiện lưu theo sản phẩm. Nhóm có nhiều sản phẩm nên cần khoá riêng |
| `lib/cart/line-item.ts` (`editDesignHref`), `components/cart/CartItem.tsx` | Dòng thuộc nhóm phải mở màn hình nhóm. Mở trình thiết kế thường là mất khoá vị trí |
| `components/preview/OrderPanel.tsx` | Bảng size và số lượng cho trường hợp 2 |
| `components/orders/OrderItems.tsx` | Gom theo nhóm, hiện tên người |

Ảnh áo mẫu dùng được cho áo trẻ em vì `toMockupRect` giữ hình theo tỉ lệ thân áo, nhưng người trong ảnh là người lớn. Màn hình nhóm nên vẽ áo phẳng theo bảng size.

### tshirt-backend

| File | Việc |
|---|---|
| `api/store/carts/[id]/group/route.ts` (mới) | Thêm, thay, xoá cả nhóm trong một lần. Hiện mỗi dòng một lần gọi: 30 áo là 30 lần tính lại giảm giá, và đứt mạng thì còn nửa nhóm |
| `workflows/steps/extract-design-data.ts`, `create-print-job.ts` | Chép nhãn nhóm sang lệnh in |
| `modules/print-order/models/print-job.ts` | Cột mới `group_id`, `group_no`, `member_name`, cho phép trống; cần migration |
| `modules/print-order/file-names.ts` | Tên file theo nhóm. Số món hiện suy từ thứ tự tạo lệnh in, không đủ chắc cho nhóm |
| `modules/print-order/print-package.ts`, `work-order.ts`, `print-warnings.ts` | Gói nhóm, bảng tổng, tem, cảnh báo lệch vị trí |
| `api/admin/print-board/[orderId]/package/` (mới) | Tải cả nhóm |
| `admin/components/print-orders/OrderPrints.tsx` | Gập nhóm lại, một nút tải |
| `lib/emails/order.ts` | Dòng món thêm tên người, đi qua `shortWords` như các chữ khác do khách gõ |
| `lib/order-tracking/lookup.ts` | Trả thêm nhãn nhóm |

`tshirt-render` không phải sửa cho giai đoạn 1 đến 3.

### Những chỗ sẵn có sẽ vướng

- **Giới hạn tải lên**: 60 file mỗi 10 phút cho một địa chỉ mạng (`api/store/designs/.../route.ts`). Mỗi mặt 3 file, nên nhóm 10 người in hai mặt là vừa chạm trần. Nên đếm riêng cho nhóm.
- **Thời gian làm gói**: DTF mất 2–6 giây một mặt, ảnh chụp 6–11 giây, ảnh AI khoảng 20 giây một ảnh. 30 người in hai mặt có thể mất nhiều phút, không chờ trong một lần bấm được. Cần chạy nền và báo "đã xong". Áo cùng hình, cùng màu thì chỉ làm một lần.
- **Bộ nhớ**: `zipSync` giữ cả gói trong RAM, mà file một áo ảnh kín khung in có thể tới 40–60 MB. Gói nhóm phải ghi dần ra file.
- **Một dòng hỏng làm mất cả đơn**: `extractDesignItems` gặp dòng thiếu thiết kế thì báo lỗi, và subscriber chỉ ghi log. Đơn 30 áo sẽ không có lệnh in nào. Phải kiểm đủ trước khi cho đặt đơn.
- **Giới hạn số lượng**: 100 áo cho **mỗi dòng**, không có giới hạn tổng. Thêm "số áo tối đa của một nhóm", đề xuất 50. Nhiều hơn thì liên hệ shop.
- **Dọn file**: file của áo nằm trong giỏ hoặc đơn đã được giữ, vì việc dọn đọc toàn bộ metadata. Bảng dữ liệu mới ở giai đoạn 4 **phải thêm vào `PLACES`** trong `lib/design-cleanup/references.ts`, nếu không hình của thành viên bị xoá theo lịch dọn, mặc định là sau 30 ngày.

### Giá

- Giảm theo số lượng đếm tổng số áo, không phân biệt thiết kế. Nhóm được giảm ngay, không phải sửa gì.
- Code hiện **không tính thêm tiền cho mặt thứ hai**, dù `docs/business.md` ghi áo thun Basic 199.000 ₫ một mặt và 279.000 ₫ hai mặt. Áo lớp in ngực và tên ở lưng sẽ chịu giá một mặt. Nên xử lý trước giai đoạn 3.
- Phí in tên phải do backend tính. Trình duyệt chỉ gửi danh sách, không gửi giá.

### Huỷ hoặc sửa một áo

- Trong giỏ: như xoá một dòng. Giảm giá được tính lại. Nhóm 5 áo bỏ 1 còn 4 thì **mất mức giảm 5% của cả nhóm**, phải báo trước khi xoá.
- Sau khi đặt: sửa đơn trong Medusa tính lại tiền nhưng **không đụng tới lệnh in**; không có đoạn code nào nối hai việc này. Áo đã bỏ khỏi đơn vẫn nằm trong danh sách in. Cần nút "Bỏ áo này" làm cả hai, và chỉ cho dùng trước khi bắt đầu in.

## 10. Chia giai đoạn

| | Gồm gì | Vì sao ở đây | Repo |
|---|---|---|---|
| **1. Nền và nhiều size** (vừa) | Nhãn nhóm, thêm nhóm một lần, gói zip nhóm, bảng tổng, tem, bảng chọn size, email và giỏ gom nhóm | Mọi giai đoạn sau đều dựa vào. Bán được ngay cho công ty, sự kiện. Chưa đụng trình thiết kế nên ít rủi ro | shared, backend, store |
| **2. Áo gia đình** (vừa đến lớn) | Khung nhóm trong admin, màn hình nhóm, đặt hình tự động, áo trẻ em, kiểm vị trí lúc in | Yêu cầu trực tiếp. Phần khó là màn hình trên điện thoại và xuất nhiều file | shared, store, backend |
| **3. Tên và số** (vừa) | Khung tên và số, dán Excel, CSV, kiểm dấu, xem từng áo, phí in tên | Dùng lại màn hình và khung của giai đoạn 2 | store, backend |
| **4. Link tự điền** (lớn) | Bảng dữ liệu mới, link, hạn chót, duyệt | Chỉ làm khi có shop đòi | backend, store |
| Để ngỏ | Ghép gang sheet, quét QR khi đóng gói, đọc .xlsx | Chờ xưởng thật nói cần | render, backend |

Nếu muốn đưa áo gia đình cho shop xem sớm nhất, làm giai đoạn 2 ngay sau phần nhãn nhóm và gói zip, bỏ bảng chọn size lại sau.

## 11. Rủi ro

| Rủi ro | Cách giảm |
|---|---|
| Áo in tên hoặc ảnh riêng, khách không nhận thì shop không bán lại được | Nhóm từ một số áo trở lên phải cọc |
| Khách gõ sai tên rồi đòi đổi | Xem từng áo với tên thật, bắt tích xác nhận, ghi trong trang Đổi trả |
| Số đo áo trẻ em nhập sai, hình tràn | Shop đo áo thật. `printSetupProblems` đã báo khi khung lớn hơn áo |
| Điện thoại hết bộ nhớ khi xuất nhiều áo | Xuất từng áo một, lưu tiến độ. Thử trên máy Android rẻ với 10 áo ảnh chụp trước khi chốt giai đoạn 2 |
| Khách mong hình to bằng nhau trong khi chỉ cùng vị trí | Màn hình cả nhóm vẽ đúng tỉ lệ, có nút cắt về cùng tỉ lệ |
| Xưởng ép lệch | Con số to trên bảng tổng. In thử một áo mỗi cỡ khung và đo lại |

## 12. Câu đã quyết

Tất cả chốt theo cột "Tôi khuyên".

| # | Câu hỏi | Tôi khuyên |
|---|---|---|
| 1 | Áo bé và áo bố: cùng số cm từ cổ, hay thu theo cỡ áo? | **Thu theo cỡ áo**: 6, 5 và 4 cm. Trong cùng một mẫu áo thì mọi size bằng nhau tuyệt đối. Nếu muốn cùng số cm cho tất cả thì làm được, nhưng phải dùng khung áo bé 17 × 20 cm cho cả nhà |
| 2 | Hình cao thấp khác nhau canh theo đâu? | **Cạnh trên** |
| 3 | Khách có được kéo riêng hình của một người không? | **Không**. Chỉ chỉnh cỡ chung cả nhóm |
| 4 | Làm "nhiều size" trước hay "áo gia đình" trước? | **Nhiều size trước**, vì nó dựng phần nền mà áo gia đình cần |
| 5 | Có bán áo trẻ em không, bảng size nào? | **Có**, tách hai sản phẩm số 1–3 và 4–6. Cần bảng đo thật từ nơi cung cấp áo |
| 6 | Đơn nhóm có cho trả tiền khi nhận hàng không? | **Từ 5 áo trở lên phải cọc**, shop đổi được con số này |
| 7 | Phí in tên và số? In mặt thứ hai có thêm tiền không? | **Shop tự đặt, gợi ý 10.000 ₫ một áo**, và tính thêm tiền mặt thứ hai trước khi bán áo lớp |
| 8 | Sai size với áo có tên hoặc ảnh riêng có được đổi không? Hiện cho đổi trong 3 ngày | **Không**, trừ lỗi của shop. Cần ghi rõ trước khi đặt |
| 9 | Một nhóm tối đa bao nhiêu áo? | **50**, shop đổi được |
| 10 | Link tự điền: làm luôn hay để sau? | **Để sau**, chờ shop đầu tiên đòi |

## 13. Đã làm khác ở đâu

- Giỏ có một route thay cả nhóm một lần (`PUT /store/carts/:id/groups/:groupId`). Sửa nhóm là gửi lại cả nhóm, nên không có lúc nào giỏ chứa nửa nhóm cũ nửa nhóm mới.
- Áo mẫu trẻ em là "Áo thun bé" (2, 4, 6 tuổi) và "Áo thun thiếu nhi" (8 đến 14 tuổi). Số đo trong dữ liệu mẫu là số ước lượng: **đo áo thật của nơi cung cấp rồi sửa trước khi bán.**
- Túi và sản phẩm phẳng không vào được nhóm áo gia đình, vì không có cổ áo để đo.
- Phí mặt thứ hai mặc định là 0 ₫ cho tới khi shop đặt con số trong Nội dung > Mở bán, giao hàng. Phí tên và số mặc định 10.000 ₫.
- Tên dài quá thì riêng tên đó thu nhỏ, tới 60% là hết. Dài hơn nữa phải viết ngắn lại hoặc thu nhỏ khung.
- File `.xlsx` chưa đọc thẳng được; khách dán ô từ Excel. CSV phải là UTF-8 hoặc "Unicode Text" của Excel.
- Chưa thử trên máy Android rẻ với 10 áo ảnh chụp (rủi ro ở mục 11).
