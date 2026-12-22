# P3. Nhãn chạy đi đâu, ai nằm trên ở trang khu vui chơi

## 1. Bảng phân tích vị trí và kiểm tra phần tử

| Câu hỏi | Kết quả và lý do | Kết quả kiểm tra |
|---|---|---|
| Điểm tựa của `.badge-hot`, vị trí | `.game-card` đầu tiên. Thẻ trò chơi có `position: relative`; nhãn có `position: absolute`, `top: 0.5rem` và `right: 0.5rem`. Với cỡ chữ mặc định 16px, nhãn cách mép trong phía trên và bên phải 8px. | Xác định từ quy tắc CSS: `article.game-card`, trên 8px, phải 8px. |
| Điểm tựa của `.badge-new`, vị trí | `.game-card` đầu tiên. Nhãn có `position: absolute`, `bottom: 0.5rem` và `left: 0.5rem`; cách mép trong phía dưới và bên trái 8px. | Xác định từ quy tắc CSS: `article.game-card`, dưới 8px, trái 8px. |
| Điểm tựa của `.price-tag`, vị trí | Không có tổ tiên nào của nhãn được định vị. Vì vậy, `.price-tag` lấy initial containing block làm điểm tựa, nằm ở góc trên bên phải của trang (top: 0; right: 0), thay vì góc trên bên phải của `.ticket-box`. | Xác định từ cấu trúc HTML và CSS: điểm tựa là initial containing block; trên 0px, phải 0px. |
| Nhấn chuột phải vào giữa nút “Hỏi giá vé” | Nút có `position: fixed`, nằm cách cạnh phải và cạnh dưới viewport 16px. | Phần tử được chọn là liên kết `a.chat-link`. |
| Nhấn chuột phải vào góc trên bên phải của khung giá vé, nơi nhãn giảm giá cần xuất hiện | Nhãn giảm giá đang bị đặt ở góc trên bên phải viewport, không nằm trong khung giá vé. Tại vị trí dự kiến trong `.ticket-box`, phần tử được chọn là nội dung thực sự nằm tại tọa độ đó, không phải `.price-tag`. | Cần kiểm tra trực tiếp bằng Inspect trên trình duyệt để xác nhận phần tử nằm đúng tại điểm bấm trên màn hình. |
| Nhấn vào nhãn “Đông khách” khi thẻ trò chơi nằm dưới thanh đầu trang cố định | `.badge-hot` có `z-index: 50`, nhưng nó nằm trong ngữ cảnh xếp chồng của `.game-card` (`z-index: 1`). Ngữ cảnh này thấp hơn `.site-header` (`z-index: 5`), nên nhãn không thể vượt lên trên thanh đầu trang khi hai vùng chồng lấp. | Khi nhãn bị thanh đầu trang che, Inspect tại vùng chồng lấp sẽ chọn phần tử thuộc thanh đầu trang. Nếu cuộn đến cuối trang, thẻ trò chơi đầu tiên có thể đã ra khỏi viewport nên không thể bấm trực tiếp vào nhãn ở vị trí cũ. |

## 2. Vị trí của `.ribbon` và ảnh hưởng đến đoạn văn tiếp theo

Quy tắc của `.ribbon` là:

- `position: relative`
- `top: 10px`
- `left: 10px`

Vì vậy, phần tử được vẽ dịch xuống 10px và sang phải 10px so với vị trí ban đầu. Tuy nhiên, `position: relative` không loại phần tử khỏi luồng tài liệu. Khoảng trống ban đầu của `.ribbon` vẫn được giữ nguyên, nên đoạn văn ngay sau nó không bị đẩy xuống hoặc dịch sang phải theo nhãn.

## 3. Giải thích thứ tự lớp và ngữ cảnh xếp chồng

- `.site-header` có `position: sticky`, `top: 0` và `z-index: 5`. Khi cuộn trang, thanh đầu trang bám ở cạnh trên viewport và tạo ngữ cảnh xếp chồng.
- `.game-card` có `position: relative` và `z-index: 1`, nên mỗi thẻ trò chơi tạo ngữ cảnh xếp chồng riêng.
- `.badge-hot` có `z-index: 50`, nhưng giá trị này chỉ có tác dụng so sánh bên trong ngữ cảnh xếp chồng của `.game-card`. Nó không thể đưa nhãn vượt khỏi ngữ cảnh cha để phủ lên `.site-header` có thứ tự lớp cao hơn.
- `.chat-link` có `position: fixed` nhưng không khai báo `z-index`. Vì vậy, không nên kết luận chỉ dựa vào việc nó là phần tử fixed rằng nó luôn nằm trên mọi thành phần khác. Với cấu trúc hiện tại, cần kiểm tra thứ tự vẽ thực tế nếu có vùng chồng lấp.
- `.price-tag` có `position: absolute` nhưng không có tổ tiên được định vị. Vì thế nó được định vị theo initial containing block, không theo khung giá vé.

## 4. Cách sửa ít dòng nhất

Thêm `position: relative` vào quy tắc `.ticket-box` để khung giá vé trở thành điểm tựa của `.price-tag`. Đồng thời thêm `z-index: 10` vào `.chat-link` để nút hỏi giá vé nằm trên các thẻ trò chơi có `z-index: 1` và thanh đầu trang có `z-index: 5`.

```css
.chat-link {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
  z-index: 10;
  /* Giữ nguyên các khai báo còn lại */
}

.ticket-box {
  position: relative;
  /* Giữ nguyên các khai báo còn lại */
}
```

Không cần sửa `.badge-hot` chỉ để xử lý việc nhãn bị thanh đầu trang che. Nguyên nhân là ngữ cảnh xếp chồng của phần tử cha `.game-card`, không phải do giá trị `z-index: 50` của chính nhãn quá thấp. Nếu yêu cầu là nhãn phải luôn phủ lên thanh đầu trang, cần thay đổi thứ tự xếp chồng ở cấp phần tử cha hoặc đưa nhãn ra khỏi ngữ cảnh xếp chồng đó.

## 5. Phạm vi kiểm tra

Các vị trí, điểm tựa và thứ tự ngữ cảnh xếp chồng ở trên được xác định bằng cách đọc trực tiếp `index.html` và `css/style.css`. Đây là kết quả phân tích quy tắc mã nguồn; các thao tác nhấn chuột phải/Inspect và số đo thực tế trên viewport 390 × 844 px vẫn cần được xác nhận trong trình duyệt. Không ghi nhận thao tác trình duyệt chưa thực hiện là kết quả đo thực tế.
