# ViBook.ai — Now / Next / Later Roadmap

> **Quy tắc:** Không ngày tháng. Mỗi ô là *vấn đề*, không phải *tính năng*. Thứ tự ưu tiên dựa trên RICE + 2x2 Matrix.

---

## NOW

> _Đang code. Chi tiết cao. Rủi ro thấp._

### Vấn đề 1: SV không có cách hỏi-đáp nhanh dựa trên tài liệu giảng viên — phải đọc tuần tự 500+ trang slide mỗi kỳ thi

**Đang code:** AI Tutor Conversational Interface với Multi-layer Verification — biến toàn bộ tài liệu học kỳ (slide, recording, PDF) thành kho kiến thức đối thoại được. SV hỏi thay vì đọc, nhận câu trả lời có cấu trúc (Khái niệm → Giải thích → Ví dụ → Cảnh báo) với accuracy >98%.

**Tại sao NOW?**
- RICE **24,000** — gấp 2.7× feature tiếp theo. Quick Win rõ ràng trên 2x2 Matrix.
- Core value prop của ViBook — không có feature này thì không có sản phẩm.
- Confidence **80%** — đã interview user, SV xác nhận pain "đọc slide quá lâu" là thật.
- Effort tương đối thấp: leverage LLM APIs có sẵn (Claude Opus, GPT-4o), RAG pipeline là kỹ thuật đã mature.
- Đây là feature test được Riskiest Assumption: "SV có dám tin AI đủ để thay thế việc đọc slide gốc không?"

---

## NEXT

> _Sẽ làm sau NOW. Chi tiết medium. Rủi ro trung bình._

### Vấn đề 2: SV ôn tập theo cảm tính, không biết lỗ hổng kiến thức ở đâu — dẫn đến ôn dàn trải, bỏ sót trọng tâm

**Sẽ làm:** Quiz Generator + Knowledge Gap Roadmap — hệ thống tự động phát hiện lỗ hổng kiến thức qua quiz, tạo roadmap ôn tập cá nhân hóa. SV ôn có trọng tâm thay vì ngẫu nhiên.

**Tại sao NEXT (không phải NOW)?**
- RICE **5,000** — giá trị cao nhưng phụ thuộc vào AI Tutor phải hoạt động trước (SV cần hỏi-đáp trước khi test kiến thức).
- Confidence chỉ **50%** — chưa validate liệu SV có dùng roadmap nghiêm túc hay chỉ làm quiz qua loa.
- Cần eval dataset từ giảng viên để tạo quiz chất lượng — dataset này đang build song song với NOW.
- Strategic Bet trên 2x2 Matrix: nếu quiz + roadmap thực sự cải thiện điểm thi → moat cạnh tranh rất mạnh, khó clone.

### Vấn đề 3: SV muốn ôn tập bằng cách xem lại nội dung dưới dạng slide tóm tắt, nhưng không có thời gian tự tổng hợp

**Sẽ làm:** Slide Generator — tự động tạo slide tóm tắt từ nội dung AI Tutor đã trả lời, theo format giảng viên quen dùng. SV có bộ tài liệu ôn tập compact mà không cần tự ghi chép.

**Tại sao NEXT (không phải NOW)?**
- RICE **9,000** — điểm cao thứ 2, nhưng effort cao (complex layout/design generation).
- Phụ thuộc AI Tutor làm xong: cần knowledge base đã indexed + chunked mới generate slide được.
- Strategic Bet: kết hợp với AI Tutor tạo hệ sinh thái học tập khép kín → retention cao, switching cost lớn.

---

## LATER

> _Tầm nhìn dài hạn. Mơ hồ. Rủi ro cao. Có thể bỏ._

### Vấn đề 4: SV muốn ôn tập lặp lại theo khoa học (spaced repetition) nhưng không có tool tích hợp với tài liệu giảng viên

**Có thể làm:** Flashcards & Thuật toán lặp lại ngắt quãng — tích hợp spaced repetition từ nội dung AI Tutor. SV không cần tự tạo flashcard.

**Tại sao LATER?**
- RICE **2,500** — Fill-in trên 2x2 Matrix. Giá trị bổ sung, không phải giá trị cốt lõi.
- Thuật toán spaced repetition là commodity (Anki, Quizlet đã làm tốt). Không tạo moat.
- Chỉ đáng làm khi AI Tutor + Quiz đã chứng minh SV thực sự dùng ViBook như tool ôn tập chính.
- **Có thể bỏ** nếu SV prefer dùng Anki riêng + ViBook riêng.

### Vấn đề 5: SV cần ghi chú nhanh từ phiên hỏi-đáp AI mà không phải gõ tay

**Có thể làm:** Ghi chú từ hỏi đáp + Voice to text — tự động tổng hợp ghi chú từ conversation history, hỗ trợ input bằng giọng nói.

**Tại sao LATER?**
- RICE **2,500** — Fill-in. Nice-to-have, không giải quyết pain cốt lõi.
- Voice to text tiếng Việt vẫn chưa ổn định (accent miền, thuật ngữ chuyên ngành).
- **Có thể bỏ** nếu SV quen dùng text input — chi phí ASR không xứng giá trị thêm.

---

## ĐÃ BỎ (Non-starters từ 2x2 Matrix)

| Feature | RICE | Lý do bỏ |
|---|---|---|
| **Confidence Scoring + Citation Layer** | 500 | RICE thấp nhất. Deep-link slide/timestamp cực kỳ phức tạp (effort cao). Confidence 50%. Impact 0.5. Effort không xứng value. |
| **Mind-map & Infographic** | 2,000 | Visual generation phức tạp, effort cao. Impact chỉ medium. Không giải quyết pain cốt lõi "thay thế đọc". |

---

## Tóm tắt dòng chảy ưu tiên

```
NOW                          NEXT                           LATER
┌──────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
│ AI Tutor         │   │ Quiz + Knowledge Gap │   │ Flashcards & Spaced  │
│ Conversational   │──▶│ Roadmap              │──▶│ Repetition           │
│ Interface        │   │                      │   │                      │
│                  │   │ Slide Generator      │   │ Voice to text +      │
│ RICE: 24,000     │   │                      │   │ Ghi chú tự động      │
│ (Quick Win)      │   │ RICE: 5K + 9K        │   │                      │
│                  │   │ (Strategic Bets)     │   │ RICE: 2,500 each     │
└──────────────────┘   └──────────────────────┘   │ (Fill-ins, có thể bỏ)│
                                                   └──────────────────────┘
```

> **Logic:** NOW giải quyết pain lớn nhất (đọc 500 trang) với effort thấp nhất. NEXT xây moat qua quiz + slide generation. LATER là bonus — chỉ làm khi đã chứng minh PMF.
