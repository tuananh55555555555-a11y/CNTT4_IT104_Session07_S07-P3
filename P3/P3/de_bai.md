## P3. Nhãn chạy đi đâu, ai nằm trên ở trang khu vui chơi

- Mức: Phân tích (nâng cao, tùy chọn)
- Mức AI: AI-0
- Kiến thức: `relative`, `absolute` và điểm tựa, `fixed`, `sticky`, `z-index`, ngữ cảnh xếp chồng (Lesson 03)

**Bối cảnh.** Trang của khu vui chơi Cầu Trượt sửa nhiều lần, giờ có chuyện lạ: nhãn "Giảm 20%" không thấy đâu, nút "Hỏi giá vé" có lúc bị thẻ trò chơi che, nhãn "Đông khách" có `z-index: 50` mà vẫn chui dưới phần đầu trang.

**Yêu cầu.** Đọc `index.html` và `css/style.css`, chưa mở trình duyệt. Mọi câu xét ở chế độ thiết bị 390 x 844 px.

1. Với từng nhãn `.badge-hot`, `.badge-new`, `.price-tag`: điểm tựa là phần tử nào, nhãn nằm ở đâu (cách viền nào bao nhiêu px).
2. `.ribbon` dời đi đâu? Đoạn văn ngay sau nó có dời theo không?
3. Mới mở trang (chưa cuộn): chuột phải vào giữa nút "Hỏi giá vé" và giữa chỗ nhãn "Giảm 20%" lẽ ra hiện, chọn Kiểm tra: phần tử được chọn là gì? Cuộn hết trang, làm vậy với nhãn "Đông khách".
4. Mở trang, đo lại từng dự đoán; giải thích chỗ lệch bằng điểm tựa, thứ tự lớp, ngữ cảnh xếp chồng.
5. Đề xuất cách sửa ít dòng nhất để nhãn "Giảm 20%" ở góc trên bên phải khung giá vé, nút "Hỏi giá vé" luôn nằm trên; vì sao không cần sửa nhãn "Đông khách"?

Tệp phát: `P3.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `index.html`, `css/style.css`.

**Đầu ra.** `tra_loi.md` gồm bảng dưới (dòng 1 là mẫu, đã đo) và câu trả lời ý 2, 5.

| Câu hỏi | Dự đoán, lý do | Đo được | Đúng/Sai |
|---|---|---|---|
| Điểm tựa của `.badge-hot`, vị trí | Thẻ trò chơi đầu (`position: relative`); cách viền trên 8 px, viền phải 8 px | `article.game-card`; 8 px, 8 px | Đúng |
| Điểm tựa, vị trí của `.badge-new`, `.price-tag`; phần tử được chọn ở ba chỗ của ý 3 | ... | ... | ... |
