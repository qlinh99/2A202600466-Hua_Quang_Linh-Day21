# Workshop 2 — Risk Register cho ViBook.ai

**Student:** Hứa Quang Linh  
**Date:** 07/05/2026  
**Product:** ViBook.ai — AI Tutor cho sinh viên đại học

---

## Thông số cơ bản

| Metric | Giá trị |
|---|---|
| **Burn rate** | ~80M VND/tháng (~$3,200) |
| **Seed round** | 500M VND |
| **Runway hiện tại** | ~6 tháng |
| **Team size** | 5 người |
| **Tech stack** | Claude Opus (RAG + Ingestion), Sonnet (Verification), Whisper (Audio) |
,
### Bảng quy đổi VND → tháng runway

```
80M VND mất   = 1 tháng runway
160M VND mất  = 2 tháng runway
240M VND mất  = 3 tháng runway  (= nửa runway)
400M VND mất  = 5 tháng runway  (= gần hết runway)
500M VND mất  = 6 tháng runway  (= hết sạch = chết)
```

---

## Risk 1 — Vendor Risk: Anthropic tăng giá Claude API 2x

### If-Then-Leading to

```
If      Anthropic tăng giá Claude Opus API từ $15/M input → $30/M input 
        (hoặc giảm rate limit 50%) — giống pattern OpenAI đã tăng giá 
        GPT-4 Turbo 30% vào Q4/2024 và Replika bị vendor đổi ToS đột ngột

Then    API cost/user tăng từ ~$3 → ~$6/tháng. Với 500 SV pilot, 
        chi phí API tháng tăng từ ~37.5M → ~75M VND.
        Burn rate từ 80M → ~117.5M VND/tháng.
        Không thể hạ cấp model (PRD quy định "KHÔNG hạ cấp model khi quá tải, 
        thà báo hệ thống bận còn hơn trả lời bằng model yếu")

Leading to  Runway rút từ 6 tháng → ~4 tháng. 
            MẤT 2 THÁNG RUNWAY.
            Nếu chưa raise Series A, không đủ thời gian chứng minh PMF.
```

### Scoring

| Dimension | Score | Reasoning |
|---|---|---|
| **Likelihood** | **4** | LLM providers đã tăng giá nhiều lần (OpenAI GPT-4 Turbo tăng 30% Q4/2024). Anthropic chưa profitable, áp lực tăng giá cao. ViBook phụ thuộc 100% Claude Opus — không có plan B active. Xác suất xảy ra trong 1 quý: **cao**. |
| **Impact** | **2** | Mất ~2 tháng runway (160M VND tổng chi phí tăng thêm trong 6 tháng). Impact = 2 theo bảng (1–2 tháng). |
| **Score** | **4 × 2 = 8** | **Watch / Mitigate** — đưa vào roadmap, fix gradually |

### Mitigation sơ bộ

- Build abstraction layer cho phép switch Claude ↔ GPT-4o ↔ Gemini (đã có trong dependency map Day 20)
- Implement caching layer giảm 60-70% API calls (đã plan)
- Monitor Anthropic pricing changelog hàng tuần

---

## Risk 2 — Customer-facing AI Risk: AI hallucinate kiến thức học thuật → SV thi trượt

### If-Then-Leading to

```
If      AI Tutor trả lời sai nội dung học thuật quan trọng 
        (ví dụ: giải thích sai công thức kế toán, đảo ngược định nghĩa 
        kinh tế vi mô, bịa số liệu trong case study) — mà Verification Layer 
        (Sonnet check Opus) bỏ sót do "correlated error" 
        (cả 2 model cùng sai cùng loại lỗi)

Then    SV tin tưởng câu trả lời (Primary Usage Rate target >70% = SV 
        không mở slide verify), ôn tập theo kiến thức sai, thi cuối kỳ 
        trượt hoặc điểm thấp. 5-10 SV report lên giảng viên. 
        Giảng viên champion phản đối → MoU trường ĐH bị đình chỉ.
        1 SV post review tiêu cực lên group Facebook trường 50K members.

Leading to  MoU bị hủy = mất data moat (tài liệu giảng viên) = 
            mất eval dataset = không thể chứng minh accuracy >98% cho investor.
            Refund 50 SV pilot × 6 tháng × 75K = 22.5M VND (refund).
            Chi phí PR recovery + giảng viên outreach: ~20M VND.
            Tổng trực tiếp: ~42.5M VND ≈ 0.5 tháng runway.
            NHƯNG gián tiếp: mất MoU = mất product = 
            KHÔNG THỂ RAISE Series A = MẤT TOÀN BỘ 6 THÁNG RUNWAY = CHẾT.
```

### Scoring

| Dimension | Score | Reasoning |
|---|---|---|
| **Likelihood** | **3** | ViBook có Verification Layer (Sonnet check Opus) + eval dataset 500 câu + kill switch. Nhưng "correlated error" giữa 2 model cùng Anthropic là rủi ro thật (PRD đã identify, chưa giải quyết). Hallucination rate target <1% nhưng chưa chứng minh được trên tài liệu tiếng Việt phức tạp. Xác suất: **trung bình**. |
| **Impact** | **5** | Mất MoU = mất data moat = mất lý do tồn tại của product. Không phải mất $, mà mất khả năng hoạt động. >6 tháng runway = **chết**. |
| **Score** | **3 × 5 = 15** | **🔴 KILL ZONE** — Mitigate ngay tuần này. Founder block 4-5h/tuần. |

### Mitigation sơ bộ

- Thêm cross-provider verification: dùng Gemini làm verifier thay vì chỉ Sonnet (giảm correlated error)
- Tăng human-in-the-loop: 10% câu trả lời/ngày được giảng viên review (thay vì 5%)
- Kill switch tự động: nếu accuracy tụt dưới 96% liên tiếp 2 ngày → fallback "Hướng A mode" (chỉ dẫn link slide, không trả lời trực tiếp)

---

## Risk 3 — Founder-bandwidth Risk: Founder nghỉ 1 tuần → AI quality incident không ai handle

### If-Then-Leading to

```
If      Founder (Linh) ốm / đi công chuyện / burnout nghỉ 1 tuần.
        Cùng lúc đó, Claude API update model version (Anthropic đã 
        update Opus từ 4.5 → 4.6 → 4.7 không báo trước đầy đủ) 
        → output quality thay đổi → accuracy tụt từ 98% → 93%.
        Không ai trong team 5 người có context đủ để:
        (a) detect vấn đề qua Helicone log,
        (b) quyết định flip kill switch hay không,
        (c) communicate với giảng viên partner.

Then    5 ngày SV dùng AI chất lượng thấp. 
        Accumulate 200-300 câu trả lời không đạt chuẩn.
        Giảng viên nhận phản hồi từ SV → gọi founder → không liên lạc được.
        Giảng viên tự quyết định cấm SV trong lớp dùng ViBook.

Leading to  Mất 1-2 giảng viên champion = mất 1-2 môn trong pilot.
            Pilot từ 2 môn → 0-1 môn → insufficient data cho PMF proof.
            Chi phí: outreach lại giảng viên + rebuild trust ~40M VND.
            Delay pilot 2 tháng → delay fundraising 2 tháng.
            MẤT 2 THÁNG RUNWAY (delay cost, không phải cash loss trực tiếp).
```

### Scoring

| Dimension | Score | Reasoning |
|---|---|---|
| **Likelihood** | **4** | Founder startup 5 người = single point of failure ở MỌI function (CEO + PM + IC + customer success + PR). Ốm 1 tuần trong 6 tháng là xác suất rất cao. Anthropic update model không báo trước = trigger thực tế đã xảy ra nhiều lần. **Cao.** |
| **Impact** | **2** | Mất ~2 tháng runway (delay). Nghiêm trọng nhưng có thể recover nếu xử lý nhanh sau khi founder quay lại. Impact = 2 (1-2 tháng). |
| **Score** | **4 × 2 = 8** | **Watch / Mitigate** — đưa vào roadmap, fix gradually |

### Mitigation sơ bộ

- **Designate backup:** Tech Lead phải biết cách flip kill switch + check Helicone log (cross-train 2 giờ)
- **Auto kill switch:** Nếu accuracy < 96% liên tiếp 48h → tự động flip sang fallback mode, không cần người quyết định
- **Founder OOO protocol:** Khi founder nghỉ → Slack auto-reply + Tech Lead được quyền quyết định stop-the-bleeding (hard kill / soft kill). Escalate chỉ khi cần communicate external.

---

## 2×2 KILL ZONE Matrix

```
                    Likelihood
              Low (1-2)         High (3-5)
           ┌────────────────┬──────────────────────┐
  High     │                │  🔴 RISK 2           │
  Impact   │   (trống)      │  AI hallucinate      │
  (≥3 mo)  │                │  kiến thức → SV      │
  Score 5  │                │  trượt → mất MoU     │
           │                │  Score: 15 = KILL ZONE│
           ├────────────────┼──────────────────────┤
  Low      │                │  ⚠️ RISK 1 (Score 8) │
  Impact   │   (trống)      │  Anthropic tăng giá  │
  (<3 mo)  │                │                      │
  Score 1-2│                │  ⚠️ RISK 3 (Score 8) │
           │                │  Founder bandwidth   │
           └────────────────┴──────────────────────┘
```

### Priority tổng hợp

| Rank | Risk | Type | Score | Quadrant | Action |
|---|---|---|---|---|---|
| **#1** | AI hallucinate kiến thức → SV trượt → mất MoU | Customer-facing | **15** | 🔴 **KILL ZONE** | Mitigate **ngay tuần này**. Cross-provider verification + tăng human review + auto kill switch. → Priority cho Workshop 3 (Incident Playbook) |
| **#2** | Anthropic tăng giá API 2x | Vendor | **8** | ⚠️ Watch/Mitigate | Build abstraction layer Sprint 2-3. Caching layer. Monitor pricing. |
| **#3** | Founder nghỉ 1 tuần + model update | Founder-bandwidth | **8** | ⚠️ Watch/Mitigate | Cross-train Tech Lead. Auto kill switch. OOO protocol. |

---

## Pass/Fail Self-check

| Tiêu chí | Status | Evidence |
|---|---|---|
| Đo bằng tháng runway (không phải $ hay %) | ✅ Pass | Risk 1: 2 tháng, Risk 2: >6 tháng (chết), Risk 3: 2 tháng |
| Có Founder-bandwidth risk | ✅ Pass | Risk 3: founder ốm + model update đồng thời |
| Vendor risk specific (rate limit / ToS / pricing) | ✅ Pass | Risk 1: Anthropic tăng giá Claude Opus API 2x, cụ thể $15→$30/M input |
| Likelihood realistic (không phải tất cả = 5) | ✅ Pass | L = 4, 3, 4 — phân bố hợp lý |
| Có ít nhất 1 risk ở KILL ZONE (Score ≥ 15) | ✅ Pass | Risk 2: Score = 15, KILL ZONE |
