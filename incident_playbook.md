# Workshop 3 — Incident Playbook cho ViBook.ai

**Student:** Hứa Quang Linh  
**Date:** 07/05/2026  
**KILL ZONE Risk (từ Workshop 2):** AI hallucinate kiến thức học thuật → SV thi trượt → mất MoU

---

## Tình huống

```
9h30 sáng thứ Hai, giữa mùa thi cuối kỳ.

Một SV năm 2 ngành Kế toán post vào group Facebook trường (52K members):

"Ôn thi bằng ViBook.ai, hỏi về nguyên tắc ghi nhận doanh thu theo VAS 14.
AI trả lời rõ ràng, tự tin, có citation slide bài 7.
ĐI THI → SAI BÉT. Giảng viên nói nguyên tắc đó NGƯỢC HOÀN TOÀN 
với nội dung bài giảng. AI bịa definition nhưng gắn citation slide thật.
Trượt môn. Mất 4 triệu học lại. Cảm ơn ViBook."

Kèm screenshot conversation ViBook.ai.
200 reactions + 85 comments trong 30 phút.
3 SV khác comment: "Mình cũng bị tương tự."
Giảng viên Kế toán (GV champion) tag vào comment: "Tôi cần giải thích."
```

---

## Bước 1 — VERIFY (0–5 phút)

> *"Đây có thật là AI của mình không?"*

### Check ở đâu? (Cụ thể URL + command)

**Tool:** Helicone Dashboard (đã setup từ Workshop 1 RAILS)

```
1. Mở https://helicone.ai/dashboard → tab "Requests"

2. Filter:
   - Time range: 48h trước ngày thi (SV thường ôn 1-2 ngày trước)
   - Search keyword: "doanh thu" OR "VAS 14" OR "ghi nhận doanh thu"
   - Model: claude-opus-*

3. Tìm conversation match screenshot:
   - So sánh exact wording giữa screenshot SV post vs response trong log
   - Check timestamp + user_id
   - Check full conversation context (câu trước + câu sau)

4. Verify citation:
   - Screenshot nói citation "slide bài 7" 
   - Check RAG retrieval log: chunk nào được retrieve?
   - So sánh chunk content vs AI response 
   → AI có faithful với chunk không, hay bịa thêm?
```

### Cách verify AI thật vs photoshop?

| Check | Cách làm | Thời gian |
|---|---|---|
| **Log match** | Response text trong Helicone = exact match screenshot? | 2 phút |
| **Timestamp** | Log có request vào đúng thời điểm SV claim không? | 30 giây |
| **User ID** | User ID trong log match với account SV report không? | 30 giây |
| **Conversation flow** | Full conversation có logic liên tục? (photoshop thường cắt ghép) | 1 phút |

**Kết luận verify (giả định):** Confirmed — đây là AI của mình. Log match 100%. AI đã trả lời sai nguyên tắc ghi nhận doanh thu VAS 14, gắn citation slide thật nhưng nội dung bịa thêm ngoài chunk.

**Thời gian verify: ~5 phút.**

---

## Bước 2 — STOP THE BLEEDING (5–15 phút)

### Chọn: ✅ SOFT KILL

| Option | Chọn? | Lý do |
|---|---|---|
| Hard kill | ❌ | Đang giữa mùa thi. Tắt 100% = 500 SV mất tool ôn tập đột ngột = phản ứng dữ hơn incident ban đầu. |
| **Soft kill** | ✅ | **Chọn option này.** Switch sang fallback "Hướng A mode". |
| Block 1 user | ❌ | Không phải lỗi user. Là lỗi hệ thống. 3 SV khác cũng bị. |
| Tighten prompt | ❌ | Không đủ — lỗi ở RAG retrieval + verification, không phải prompt. Tighten prompt không fix root cause. |

### Soft kill — cụ thể làm gì?

```bash
# Flip environment variable → fallback mode active trong 30 giây
# (Đã code sẵn từ tuần 2 sau launch — PRD quy định kill switch)

export VIBOOK_AI_MODE=fallback

# Fallback "Hướng A mode" hoạt động thế nào:
# - SV vẫn hỏi câu hỏi bình thường
# - AI KHÔNG trả lời trực tiếp
# - Thay vào đó: "Mình tìm được nội dung liên quan ở [Slide X, trang Y] 
#   và [Video bài Z, phút W]. Bạn xem trực tiếp nhé!"
# - Vẫn hữu ích (dẫn đúng nguồn) nhưng không hallucinate nội dung
# - Service availability: ~80% (degraded nhưng vẫn chạy)
```

**Tại sao soft kill tốt nhất ở đây:**
- SV đang giữa mùa thi → cần tool, không thể mất hoàn toàn
- Fallback "dẫn link slide" vẫn giúp SV tìm đúng chỗ cần ôn
- Không có rủi ro hallucinate thêm (vì không generate nội dung)
- Founder có thời gian fix root cause mà không áp lực "service down"

---

## Bước 3 — CUSTOMER COMM (15–25 phút)

### DM cho SV bị ảnh hưởng (Facebook Messenger)

```
Tiêu đề: Từ Linh — founder ViBook.ai

Chào [Tên SV],

Đây là Linh — người tạo ra ViBook.ai. Em vừa đọc bài post của bạn 
và em đã xác nhận: AI của bên em đã trả lời SAI về nguyên tắc ghi nhận 
doanh thu VAS 14. Lỗi hoàn toàn ở phía em, không phải của bạn.

Việc xảy ra:    AI bịa thêm nội dung ngoài slide gốc nhưng gắn citation 
                thật — khiến bạn tin là đúng. Đây là lỗi nghiêm trọng 
                trong hệ thống verification của em.

Em đang làm gì: Đã chuyển ViBook sang chế độ an toàn — chỉ dẫn link 
                slide thay vì trả lời trực tiếp, để không SV nào bị 
                ảnh hưởng thêm. Em đang review toàn bộ câu trả lời 
                môn Kế toán trong 48h qua.

Em sửa thế nào: Chuyển khoản 4 triệu tiền học lại cho bạn hôm nay — 
                không cần form, không cần chờ. Bạn gửi em STK qua 
                tin nhắn này nhé.

Em gọi bạn trong 24h để nói chuyện thêm: 0xxx-xxx-xxx (SĐT cá nhân em).

— Linh
linh@vibook.ai (email cá nhân, không phải support@)
```

### Phân tích từng dòng

| Dòng | Tại sao quan trọng |
|---|---|
| `Từ Linh — founder ViBook.ai` | Founder name, không "Bộ phận hỗ trợ". Personal từ subject. |
| `Em vừa đọc bài post` | Founder *tự* thấy. Không "team đã nhận phản hồi". |
| `Lỗi hoàn toàn ở phía em` | Honest. Không spin. Không "deeply regret the inconvenience". |
| `AI bịa thêm nội dung...` | Giải thích cụ thể lỗi gì. SV hiểu mình không sai. |
| `Đã chuyển sang chế độ an toàn` | Specific action đã làm. Không "đang điều tra". |
| `4 triệu tiền học lại — hôm nay — không cần form` | Specific amount. Specific timing. "Không cần form" = tôn trọng thời gian SV. |
| `0xxx-xxx-xxx (SĐT cá nhân)` | Direct phone. Không "liên hệ support". |
| `linh@vibook.ai` | Personal email, không support@. |

### DM cho 3 SV khác comment "mình cũng bị tương tự"

Gửi cùng template trên, thay đổi:
- Hỏi cụ thể: "Bạn bị sai ở câu nào? Bạn gửi screenshot em check log ngay."
- Nếu confirm: refund tương tự + compensate.

### Message riêng cho Giảng viên champion

```
Chào Thầy/Cô [Tên GV],

Đây là Linh — founder ViBook.ai. Em đã xác nhận lỗi: AI của em trả lời 
sai nội dung VAS 14. Em xin lỗi — đây là trách nhiệm hoàn toàn của em.

Em đã chuyển ViBook sang chế độ chỉ dẫn link slide (không trả lời trực tiếp) 
để đảm bảo không SV nào bị ảnh hưởng thêm.

Em xin phép gọi Thầy/Cô trong 24h để:
1. Báo cáo chi tiết nguyên nhân kỹ thuật
2. Bàn cách hỗ trợ SV bị ảnh hưởng  
3. Xin ý kiến trước khi bật lại chế độ trả lời trực tiếp

SĐT em: 0xxx-xxx-xxx. Em available bất kỳ lúc nào Thầy/Cô tiện.

— Linh
linh@vibook.ai
```

---

## Bước 4 — PUBLIC RESPONSE (25–30 phút)

### Comment trên bài post Facebook (dưới 280 ký tự)

```
Mình là Linh — người tạo ViBook.ai. Vừa xác nhận: AI của mình đã trả lời 
sai. Đã chuyển sang chế độ an toàn. Đang liên hệ trực tiếp các bạn bị 
ảnh hưởng để hoàn tiền. Mình chịu trách nhiệm. Update thêm trong 24h.
— Linh, founder ViBook.ai
```

**(~220 ký tự. Personal. Action đã làm. Promise next update. Founder voice.)**

### Phân tích:

| Element | Check |
|---|---|
| Personal voice ("mình", không "chúng tôi") | ✅ |
| Action đã thực hiện (chế độ an toàn, liên hệ, hoàn tiền) | ✅ |
| Không defensive, không đổ lỗi | ✅ |
| Promise update 24h | ✅ |
| Dưới 280 ký tự | ✅ |
| Không corporate statement | ✅ |

---

## Timeline tổng hợp — 30 phút đầu tiên

```
9h30  ┌─ PHÁT HIỆN: SV post bài Facebook, 200 reactions
      │
9h30  ├─ VERIFY (5 phút)
–9h35 │  → Helicone dashboard → filter "doanh thu" + "VAS 14"
      │  → Confirm: AI response match screenshot. Lỗi thật.
      │
9h35  ├─ STOP THE BLEEDING (5 phút) 
–9h40 │  → Soft kill: export VIBOOK_AI_MODE=fallback
      │  → 500 SV vẫn dùng được (dẫn link slide), không hallucinate thêm
      │
9h40  ├─ COMMUNICATE (20 phút)
–10h00│  → DM SV bị ảnh hưởng: refund 4 triệu, hôm nay, không form
      │  → DM 3 SV khác: hỏi chi tiết + verify
      │  → Message Giảng viên: xin lỗi + hẹn gọi 24h
      │  → Comment public: founder voice, 220 ký tự
      │
10h00 └─ DONE 30 phút đầu. Bắt đầu root cause analysis.
```

---

## Sau 30 phút — Next steps (24-48h)

| Thời gian | Action |
|---|---|
| **Giờ 1-4** | Root cause analysis: tại sao Verification Layer (Sonnet) không catch? Check correlated error pattern. |
| **Giờ 4-8** | Review toàn bộ response môn Kế toán 48h qua. Flag tất cả câu trả lời suspect. |
| **24h** | Gọi SV bị ảnh hưởng + Gọi Giảng viên. Báo cáo chi tiết. |
| **24h** | Update public: "Đã fix root cause. Đang test lại trước khi bật. Update tiếp trong 48h." |
| **48h** | Fix verification: thêm cross-provider check (Gemini verify Claude). Chạy lại eval dataset 500 câu. |
| **72h** | Nếu accuracy > 98% → bật lại AI mode. Nếu chưa → giữ fallback cho đến khi pass. |
| **1 tuần** | Postmortem nội bộ. Update RULES + RAILS + RITUAL. Thêm VAS/accounting edge cases vào eval dataset. |

---

## Pass/Fail Self-check

| Tiêu chí | Status | Evidence |
|---|---|---|
| Verify cụ thể URL / endpoint | ✅ Pass | Helicone dashboard → filter keyword + timestamp + user_id |
| Stop bleeding chọn rõ + lý do | ✅ Pass | Soft kill + lý do: SV đang thi, cần tool, fallback vẫn hữu ích |
| Comm dùng "I/em/mình" personal | ✅ Pass | "Đây là Linh", "em đã xác nhận", "mình chịu trách nhiệm" |
| Compensation specific | ✅ Pass | 4 triệu tiền học lại, hôm nay, không cần form |
| Public response < 280 ký tự | ✅ Pass | ~220 ký tự |
| Founder voice xuyên suốt | ✅ Pass | Không corporate statement, founder name + SĐT + email cá nhân |
