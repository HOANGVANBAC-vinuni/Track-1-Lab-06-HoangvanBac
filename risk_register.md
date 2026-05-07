# Risk Register — AI Alumni Networking
**v1.0 | 07/05/2026 | Hoàng Văn Bắc**

> **Burn rate:** $2,000/tháng (Base) | $2,280/tháng (Pessimistic)
> **Runway hiện tại:** $35,000 pre-seed = ~16 tháng (Pessimistic)
>
> **Quy đổi $ → tháng runway (Base $2,000/tháng):**
> - $2,000 mất = 1 tháng runway
> - $10,000 mất = 5 tháng runway
> - $20,000 mất = 10 tháng runway
> - $35,000 mất = 17 tháng runway (= chết)

---

## Risk 1 — Vendor Risk: OpenAI rate limit hoặc pricing tăng đột ngột

**Type:** Vendor

```
If    OpenAI tăng giá API 3× hoặc áp rate limit nghiêm ngặt hơn (như đã làm với GPT-4 năm 2023),
Then  COGS/organizer tăng từ $50 → $150/tháng, Gross Margin giảm từ 72% → 17%,
      platform không còn unit economics khả thi,
Leading to  cần raise thêm hoặc pivot model → mất 3–4 tháng runway để tái cấu trúc
            = 3–4 tháng runway mất.
```

| | |
|---|---|
| **Likelihood** | 3/5 — OpenAI đã thay đổi pricing nhiều lần; GPT-4 → GPT-4o có thay đổi tier |
| **Impact** | 3/5 — 3 tháng runway |
| **Score** | **9** — Watch / Mitigate |

**Mitigation hiện tại:**
- LangGraph abstraction layer đã implement → có thể switch sang Anthropic Claude trong 1 ngày
- Redis caching icebreaker output → giảm 40–60% API calls
- Cohere embed-multilingual-v3 là Plan B cho embedding

**Action cần làm tuần này:** Test Anthropic Claude 3 Haiku với 20 icebreaker samples → verify quality tương đương GPT-4o.

---

## Risk 2 — Customer-facing AI Risk: Icebreaker hallucinate thông tin cá nhân

**Type:** Customer-facing

```
If    AI Icebreaker sinh câu gợi ý chứa thông tin sai về người được gợi ý
      (sai trường, sai ngành, sai kinh nghiệm — vì RAG retrieve sai chunk),
Then  user tiếp cận dựa trên thông tin sai → người kia phủ nhận → awkward/offensive,
      1 screenshot viral trên Facebook Group "Cựu sinh viên HCMUT" (45,000 members),
Leading to  organizer rút khỏi pilot → mất 2–3 organizers đầu tiên → không đủ user density
            cho advertiser → $0 revenue kéo dài thêm 3–6 tháng
            = 3–6 tháng runway mất (Impact: 4/5).
```

| | |
|---|---|
| **Likelihood** | 4/5 — RAG hallucination là known issue; profile data thường incomplete |
| **Impact** | 4/5 — 3–6 tháng runway |
| **Score** | **16 — KILL ZONE** ⚠️ |

**Mitigation cần làm ngay tuần này:**
1. Thêm validation layer: icebreaker output phải cite nguồn từ profile data → nếu không cite được → fallback generic
2. Thêm disclaimer UI: *"Gợi ý dựa trên thông tin profile — hãy verify trước khi tiếp cận"*
3. Pre-launch test: 50 icebreaker với profile thật → manual review trước mỗi event

---

## Risk 3 — Founder-bandwidth Risk: Founder ốm hoặc bận, critical bug không fix

**Type:** Founder-bandwidth

```
If    Founder (Hoàng Văn Bắc) ốm 3–5 ngày hoặc bận việc cá nhân khẩn cấp
      trong tuần diễn ra pilot event,
Then  critical bug (matching service down, icebreaker timeout) không có người fix,
      event diễn ra với AI không hoạt động → organizer mất tin tưởng,
Leading to  organizer cancel event tiếp theo → mất 2 organizers → delay advertiser approach
            thêm 2–3 tháng → NPV về âm
            = 2–3 tháng runway mất.
```

| | |
|---|---|
| **Likelihood** | 3/5 — Founder là single point of failure thực sự với team 1–2 người |
| **Impact** | 3/5 — 2–3 tháng runway |
| **Score** | **9** — Watch / Mitigate |

**Mitigation cần làm:**
1. Viết runbook 1 trang cho mỗi service critical (matching, icebreaker) → dev part-time có thể follow
2. Fallback rule-based chatbot đã build → flip 1 env var `AI_ENABLED=false` → service vẫn chạy
3. Không schedule pilot event trong tuần có sự kiện cá nhân quan trọng

---

## 2×2 KILL ZONE Matrix

```
              Likelihood
          Low (1-2)    High (3-5)
        ┌─────────────┬──────────────┐
   High │   Watch     │  KILL ZONE   │
   (>3mo)│             │ Risk 2 (16)  │
        │             │ Risk 1 (9)   │
   Imp. ├─────────────┼──────────────┤
   Low  │  Accept     │  Mitigate    │
   (<1mo)│             │ Risk 3 (9)   │
        └─────────────┴──────────────┘
```

> Risk 1 (L=3, I=3): High Likelihood / High Impact → Watch (gần KILL ZONE, score 9)
> Risk 3 (L=3, I=3): High Likelihood / Impact 3 tháng → Mitigate (score 9)
> Cả hai cùng score 9 — Risk 1 ưu tiên hơn vì impact trực tiếp lên unit economics

**KILL ZONE (Score ≥ 15):** Risk 2 — Icebreaker hallucination → **Mitigate ngay tuần này**

**Watch / Mitigate (Score 5–14):** Risk 1 (OpenAI pricing, score 9), Risk 3 (Founder bandwidth, score 9) → Đưa vào roadmap, fix trong 2 tuần

---

## Summary

| # | Risk | Type | L | I | Score | Priority |
|---|---|---|---|---|---|---|
| 1 | OpenAI rate limit / pricing tăng | Vendor | 3 | 3 | 9 | Watch |
| 2 | Icebreaker hallucinate thông tin cá nhân | Customer-facing | 4 | 4 | **16** | **KILL ZONE** |
| 3 | Founder ốm / bận, critical bug không fix | Founder-bandwidth | 3 | 3 | 9 | Watch |
