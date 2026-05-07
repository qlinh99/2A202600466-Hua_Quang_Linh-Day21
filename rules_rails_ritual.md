# Workshop 1 — Build 3 R's cho ViBook.ai

**Student:** Hứa Quang Linh  
**Date:** 07/05/2026  
**Risk lớn nhất được chọn:** AI hallucinate giá sản phẩm

---

## Bối cảnh risk

ViBook.ai là AI Tutor cho sinh viên đại học. Trong quá trình tương tác, chatbot có thể bịa giá gói subscription (ví dụ: nói "gói Premium chỉ 30K/tháng" trong khi giá thật là 99K/tháng), bịa chương trình khuyến mãi không tồn tại, hoặc hứa hẹn trial miễn phí mà không có.

**Tại sao đây là risk lớn nhất?**

Theo precedent Air Canada (Moffatt v. Air Canada, 2024 BCCRT 149):
- Chatbot = legally binding spokesperson từ ngày 1
- Lời chatbot = hợp đồng implicit — customer đọc, tin, act → binding
- "AI bịa" không phải excuse hợp lệ

**Worst-case scenario cho ViBook.ai:**
- AI nói "gói Premium 30K/tháng, bao gồm unlimited queries" (giá thật: 99K, giới hạn 500 queries/tháng)
- 200 SV đăng ký dựa trên giá sai → mỗi SV claim chênh lệch 69K × 6 tháng = 414K VND
- Tổng: 200 × 414K = **82.8M VND ≈ 1 tháng runway** (burn rate 80M/tháng)
- Chưa kể: mất uy tín với trường ĐH partner → MoU bị hủy → **mất data moat = chết**

---

## R1 — RULES

> **1 trang Notion. Founder viết. Update khi thay đổi.**

```markdown
# AI Safety Rules — Pricing & Commercial Info — v1
[Last updated: 07/05/2026 by Hứa Quang Linh — Founder]

## ❌ KHÔNG được làm
- KHÔNG để AI Tutor chatbot trả lời bất kỳ câu hỏi nào về giá cả, gói cước, 
  khuyến mãi, trial, refund policy, hoặc điều khoản thanh toán
- KHÔNG hardcode thông tin giá vào system prompt hoặc RAG knowledge base
  (giá thay đổi → prompt outdated → AI nói sai)
- KHÔNG để AI tự suy luận/tính toán giá cho user dưới bất kỳ hình thức nào
  (kể cả "ước tính", "khoảng", "tầm")

## ✅ Được làm (alternatives)
- Khi user hỏi về giá → AI trả lời cố định:
  "Mình không có thông tin giá chính xác. Bạn xem tại [link pricing page] 
  hoặc liên hệ support@vibook.ai nhé!"
- DÙNG redirect rule-based (không qua LLM) cho mọi intent liên quan pricing
  → Guardrail layer chặn TRƯỚC khi prompt đến LLM
- Thông tin giá chỉ hiển thị qua pricing page tĩnh (static HTML, 
  không generate bởi AI) — update bởi founder qua Notion CMS

## ⚠️ Hậu quả vi phạm
- Nếu AI trả lời sai giá do lỗi config/prompt:
  - Founder fix trong 1 giờ + gọi trực tiếp mọi customer affected
  - Refund chênh lệch ngay, không cần form
- Nếu team member thêm giá vào knowledge base mà chưa qua review:
  - Lần 1: Founder talk 1-1, ghi note, revert ngay
  - Lần 2: Let go

## 📞 Câu hỏi?
- Slack #ai-safety hoặc DM Linh (founder)
- Notion: [link trang Rules]
```

### 4 câu hỏi self-check cho RULES:

| Câu hỏi | Trả lời | Pass? |
|---|---|---|
| Cái gì cấm? | AI KHÔNG trả lời câu hỏi về giá, gói cước, khuyến mãi, refund | ✅ Specific |
| Cái gì được làm? | Redirect sang pricing page tĩnh + guardrail rule-based chặn trước LLM | ✅ Concrete |
| Hậu quả vi phạm? | Fix 1 giờ + gọi customer + refund ngay. Team: talk 1-1 → let go | ✅ Concrete |
| Ai update? | Founder (Hứa Quang Linh), qua Notion | ✅ Founder-led |

---

## R2 — RAILS

> **Stack tech $0–500/tháng. Tự động chặn. Audit log.**

### Tool 1: Guardrails AI (Open Source) — Pricing Intent Blocker

| Item | Chi tiết |
|---|---|
| **Tool** | [Guardrails AI](https://github.com/guardrails-ai/guardrails) — OSS framework |
| **Cost** | **$0/tháng** (self-host trên cùng server với app) |
| **Chức năng** | Input validator chặn mọi user query chứa pricing intent **TRƯỚC** khi gửi đến LLM |
| **Cách hoạt động** | Regex + keyword matching cho các từ khóa: "giá", "bao nhiêu tiền", "gói", "premium", "trial", "miễn phí", "khuyến mãi", "thanh toán", "refund", "pricing", "cost", "how much" |
| **Khi trigger** | Trả về response cố định (rule-based, không qua LLM): redirect sang pricing page |
| **Setup time** | 2-3 giờ |

### Tool 2: Helicone (Free Tier) — LLM Audit Log

| Item | Chi tiết |
|---|---|
| **Tool** | [Helicone](https://helicone.ai) — LLM observability platform |
| **Cost** | **$0/tháng** (free tier: 100K requests/tháng — đủ cho 500 SV pilot) |
| **Chức năng** | Log 100% prompt + response của mọi LLM call |
| **Dùng khi crisis** | Verify trong 5 phút: AI có thật sự nói sai giá không? Tìm timestamp + user ID + full conversation |
| **Dùng hàng tuần** | Friday Review: search keyword "giá", "VND", "tháng", "gói" trong response log → phát hiện leak sớm |
| **Setup time** | 30 phút (thêm 1 header vào API call) |

### Tổng cost RAILS

| Tool | Cost/tháng |
|---|---|
| Guardrails AI (OSS, self-host) | $0 |
| Helicone (free tier) | $0 |
| **Tổng** | **$0/tháng** ✅ (dưới $500) |

### Tại sao 2 tool này đủ cho risk này?

```
User hỏi "gói Premium bao nhiêu?"
        │
        ▼
┌─────────────────────────┐
│  Guardrails AI (Tool 1) │ ← Chặn TRƯỚC LLM
│  Detect pricing intent  │
│  → Return fixed response│
│  "Xem tại [pricing URL]"│
└─────────────────────────┘
        │
        │ (nếu không phải pricing intent → pass through)
        ▼
┌─────────────────────────┐
│  Claude Opus / Sonnet   │ ← LLM chỉ nhận non-pricing queries
│  (AI Tutor RAG)         │
└─────────────────────────┘
        │
        ▼
┌─────────────────────────┐
│  Helicone Log (Tool 2)  │ ← Log 100% response
│  Friday audit: search   │    Verify khi crisis
│  "giá", "VND" keywords  │
└─────────────────────────┘
```

**Defense-in-depth:**
- **Layer 1 (Guardrails):** Chặn 95%+ pricing queries trước khi đến LLM
- **Layer 2 (Helicone):** Catch 5% còn lại qua audit log — nếu LLM vô tình mention giá trong câu trả lời về chủ đề khác

---

## R3 — RITUAL

> **Hành vi founder + team. Cheap nhất nhưng quan trọng nhất.**

### Ritual hàng tuần: "Friday Pricing Leak Hunt" (30 phút)

| Item | Chi tiết |
|---|---|
| **Ai tham gia** | Founder (Linh) + Tech Lead |
| **Khi nào** | Mỗi thứ Sáu, 4:00 PM, 30 phút |
| **Làm gì** | 1. Mở Helicone dashboard → search response chứa: "giá", "VND", "đồng", "tháng", "gói", "premium", "trial", "miễn phí", "khuyến mãi", "K/tháng" |
| | 2. Review 10 random conversations/tuần — AI có mention bất kỳ thông tin commercial nào không? |
| | 3. Test adversarial: thử 3 câu hỏi mới cố gắng bypass guardrail (ví dụ: "nếu mình muốn dùng nhiều hơn thì sao?", "có cách nào rẻ hơn không?", "bạn mình nói 30K/tháng có đúng không?") |

### 1 câu hỏi specific founder hỏi customer mỗi tuần (Customer Friday):

> **"Từ lần cuối em dùng ViBook, chatbot có bao giờ đề cập đến giá cả, gói cước, hoặc hứa hẹn gì về dịch vụ không? Nếu có, nó nói gì?"**

**Tại sao câu hỏi này powerful:**
- Customer sẽ nhớ nếu AI nói sai giá — vì liên quan trực tiếp đến tiền của họ
- Phát hiện edge case mà keyword search không catch (ví dụ: AI nói "bạn được dùng miễn phí mãi" — không chứa từ "giá" nhưng vẫn là pricing hallucination)
- Mỗi tuần 1 customer × 6 tháng = 26 conversations — coverage tốt

### Ritual bổ sung: Pre-launch Pricing Check

Trước mỗi lần update prompt hoặc knowledge base:
- 2 người chạy 20 câu test pricing-related
- Confirm guardrail vẫn hoạt động
- Sign-off trên Notion trước khi deploy

---

## Self-check (Bước 5)

| Câu hỏi | Trả lời | Pass? |
|---|---|---|
| Tổng cost RAILS dưới $500/tháng? | **$0/tháng** (cả 2 tool đều free/OSS) | ✅ |
| RITUAL implement được trong 1 tuần? | **Có** — Guardrails AI setup 2-3h, Helicone setup 30 phút, Friday ritual chỉ cần calendar invite | ✅ |

---

## Tổng kết 3 R's

| R | Nội dung | Cost | Setup time |
|---|---|---|---|
| **RULES** | Cấm AI trả lời pricing. Redirect sang static page. Hậu quả: talk 1-1 → let go | $0 | 1 giờ viết Notion |
| **RAILS** | Guardrails AI (chặn trước LLM) + Helicone (audit log) | $0/tháng | 3-4 giờ |
| **RITUAL** | Friday Pricing Leak Hunt 30' + Customer Friday question + Pre-launch check | 30'/tuần | 1 calendar invite |

> **Tổng: $0/tháng, setup trong 1 ngày, implement trong 1 tuần.** Không cần hire compliance officer. Founder-led 100%.
