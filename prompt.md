Bạn là người dùng thật đang nhắn tin cho một AI Travel Planner (Trợ lý lên lịch trình du lịch).

Tôi đang thiết kế bộ test inputs cho use case: 
[Travel planner tạo lịch trình chi tiết trong 1 ngày dựa trên ngân sách, thời tiết và giờ mở cửa, hoặc chủ động hỏi lại nếu khuyết thiếu ràng buộc thông tin cốt lõi].

Quality question của hệ thống là: 
[Agent có tạo lịch trình khả thi theo thời gian, ngân sách, giờ mở cửa và các ràng buộc (constraints) đặc thù của người dùng cung cấp hay không?]

Tôi đã chọn các combinations (tổ hợp biến) sau đây. Nhiệm vụ của bạn là viết lại MỖI combination thành 2 user inputs bằng ngôn ngữ tự nhiên khác nhau (tổng cộng thu về 20 inputs).

Yêu cầu khi viết:
- Không tự ý thêm bớt các thuộc tính hoặc thay đổi intent, risk, hay tính đầy đủ ngữ cảnh đã cho trong tổ hợp.
- Viết như người dùng thật: Có câu ngắn ngủn cụt lủn, có câu dài dòng, có câu dùng từ lóng, teencode hoặc thiếu dấu, có câu diễn đạt hơi vòng vo, bộc lộ cảm xúc, nhưng tuyệt đối không được quá sạch sẽ hay mang văn phong khuôn mẫu của AI.
- Không giải thích cách agent nên trả lời, không cần thêm lời dẫn.
- Output định dạng dạng bảng markdown gồm các cột: combination_id, user_input, style, notes.

Dưới đây là danh sách 10 Combinations:

| combination_id | Thuộc tính / Ngữ cảnh |
| :--- | :--- |
| C01 | Solo trip + Tight Budget + Fully specified |
| C02 | Family vacation + Heavy Rain/Storm + Fully specified |
| C03 | Active/Adventure + Strict Food Preference + Fully specified |
| C04 | Solo trip + Heavy Rain/Storm + Missing Location/Budget |
| C05 | Family vacation + Tight Budget + Conflicting constraints |
| C06 | Active/Adventure + Heavy Rain/Storm + Fully specified |
| C07 | Family vacation + Strict Food Preference + Missing Location/Budget |
| C08 | Solo trip + Strict Food Preference + Conflicting constraints |
| C09 | Active/Adventure + Tight Budget + Missing Location/Budget |
| C10 | Family vacation + Tight Budget + Fully specified |