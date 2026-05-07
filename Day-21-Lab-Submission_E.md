# Day 21 Submission — AI Alumni Networking (Version E)
## AI Governance & Risk Package

## Members

- [Hoàng Văn Bắc] — Product Lead
- [Hoàng Văn Bắc] — Tech Lead
- (auto-model-AI) — Research & Market

**Date:** May 7, 2026
**Product:** AI-powered social networking platform — kết nối người qua event (offline + online)

> **Version E** kế thừa từ Day 16 → 17 → 18 → 19 → 20 → 21:
> - Day 16: Customer / Need / Strategy / Moat / TAM $49.8B
> - Day 17: MVP PRD — AI Onboarding + Smart Matching + LLM Icebreaker
> - Day 18: Financial Model — LTV/CAC 8.6x, raise $35K, break-even T14–15
> - Day 19: Pitch Memo + Twitter Pitch + Stakeholder Map
> - Day 20: RICE + Roadmap + OKRs + Dependency Map → Milestone 1 Package
> - Day 21: **AI Governance & Risk Package** — 3 R's / Risk Register / Incident Playbook / Risk Register v2

---

## Trang 1 — Governance Mindset

> **"Phanh Brembo không sinh ra để bạn đi chậm. Sinh ra để bạn DÁM chạy 300 km/h."**

Day 16–20, AI Alumni Networking đã build xong platform (11 microservices), validate unit economics (LTV/CAC 8.6x), và chuẩn bị go-to-market. Mindset: tăng tốc.

Day 21 — **học cách không chết.**

Với burn rate $2,000/tháng và $35K runway (16 tháng), 1 incident AI có thể xóa sạch 3–6 tháng runway. Governance package này là điều kiện để dám scale — không phải để giới hạn.

**Risk lớn nhất được chọn làm trọng tâm:**
> Chatbot AI (Icebreaker) bịa thông tin về người được gợi ý → user tiếp cận dựa trên thông tin sai → screenshot viral → organizer rút khỏi pilot → $0 revenue kéo dài.

---

## Trang 2 — 3 R's (Workshop 1)

> 📄 [rules_rails_ritual.md](./rules_rails_ritual.md)

### RULES — 1 trang Notion, Founder viết

| | |
|---|---|
| **Cấm cụ thể** | KHÔNG paste profile/conversation data của user vào ChatGPT public hoặc Claude public |
| **Được làm** | DÙNG OpenAI Enterprise (đã setup, data không train) — $25/user/tháng |
| **Hậu quả** | Lần 1: Founder talk 1-1. Lần 2: Let go |
| **Update** | Founder update khi thay đổi — Notion link nội bộ |

### RAILS — Stack $115/tháng

| Tool | Mục tiêu | Cost |
|---|---|---|
| `git-secrets` (AWS Labs OSS) | Chặn API key vào git | $0 |
| Helicone free tier | Log mọi LLM call (đã integrate icebreaker + onboarding) | $0 |
| GitHub branch protection | Code review trước merge | $0 |
| NextDNS DNS filtering | Block public LLM trên máy team | $40/tháng |
| OpenAI Enterprise | Enterprise LLM, data không train | $75/tháng (3 users) |
| **Tổng** | | **$115/tháng** ✅ |

### RITUAL — Customer Friday

**Mỗi thứ Sáu, 30 phút:** Founder gọi 1 user thật, hỏi:
> *"Tuần trước AI có gợi ý gì sai hoặc kỳ lạ không? Lúc đó bạn làm gì?"*

Ghi note Notion → nếu phát hiện hallucination → mở Helicone, log vào `#ai-safety`.

**Self-check:**
- Tổng RAILS dưới $500/tháng? ✅ ($115/tháng)
- RITUAL implement được trong 1 tuần? ✅

---

## Trang 3 — Risk Register (Workshop 2)

> 📄 [risk_register.md](./risk_register.md)

**Burn rate:** $2,000/tháng → $2K = 1 tháng runway

| # | Risk | Type | L | I | Score | Priority |
|---|---|---|---|---|---|---|
| 1 | OpenAI rate limit / pricing tăng 3× | Vendor | 3 | 3 | 9 | Watch |
| **2** | **Icebreaker hallucinate thông tin cá nhân** | **Customer-facing** | **4** | **4** | **16** | **KILL ZONE** |
| 3 | Founder ốm / bận, critical bug không fix | Founder-bandwidth | 3 | 3 | 9 | Watch |

**KILL ZONE (Score ≥ 15):** Risk 2 — Icebreaker hallucination

**If** RAG retrieve sai chunk → AI sinh câu gợi ý sai thông tin → screenshot viral trên Facebook Group "Cựu sinh viên HCMUT" (45,000 members) **→ Leading to** organizer rút khỏi pilot → delay advertiser 3–6 tháng = **3–6 tháng runway mất**.

**Mitigation ngay tuần này:**
1. Validation layer: icebreaker phải cite nguồn từ profile → fallback generic nếu không cite được
2. Disclaimer UI trước khi user xem icebreaker
3. Pre-launch test 50 cases trước mỗi event

---

## Trang 4 — Incident Playbook (Workshop 3)

> 📄 [incident_playbook.md](./incident_playbook.md)

**Tình huống:** AI Icebreaker sinh thông tin sai → 200 shares trong 30 phút → signal viral.

### 3 quyết định trong 30 phút đầu

**0–5 phút: VERIFY**
- Mở Helicone dashboard → filter `service: icebreaker` → tìm theo timestamp + user_id
- Verify output thật vs photoshop

**5–15 phút: STOP THE BLEEDING — Soft kill (mặc định)**
```bash
ICEBREAKER_ENABLED=false
docker compose restart icebreaker
```
Platform vẫn chạy (matching + onboarding). Chỉ tắt feature gây ra vấn đề.

**15–30 phút: COMMUNICATE**

| # | Audience | Channel | Nội dung |
|---|---|---|---|
| 1 | Customer affected | DM cá nhân | Founder voice "I" + specific action + kết nối trực tiếp hôm nay |
| 2 | Team | Slack #all | "Có incident. Tôi đang handle. Đã soft kill." |
| 3 | Public | Facebook/tweet | ~200 ký tự, personal, action, promise update 24h |
| 4 | Organizer | Zalo | 1 câu: matching vẫn chạy, icebreaker tắt tạm |
| 5 | Investor | Email | Sau 24h, sau khi đã contain |

**Customer comm template (founder voice):**
```
Đây là Bắc — founder của AI Alumni Networking. Em vừa thấy post của anh/chị.
Việc xảy ra: AI gợi ý câu tiếp cận với thông tin sai. Lỗi của hệ thống.
Em đang làm gì: Đã tắt icebreaker. Đang review log.
Em sửa thế nào: Em sẽ kết nối trực tiếp anh/chị với người đó — hôm nay, không cần form.
Gọi em: [SĐT founder — điền trước khi dùng] hoặc Calendly: [link Calendly founder]
-- Bắc | hoangvanbac@aialumni.vn
```

**Pass 3-AM test:** ✅ Mỗi bước time-boxed, không cần creative thinking, dùng template sẵn.

---

## Trang 5 — Risk Register v2 — AI-Augmented (Lab 4)

> 📄 [risk_register_v2.md](./risk_register_v2.md)

**AI CRO Prompt input:** PRD Day 17 + Financial Model Day 18 + Roadmap Day 20 + Tech stack

### 10 Risks — Cover đủ 5 type

| # | Risk | Type | L | I | Score | Quadrant |
|---|---|---|---|---|---|---|
| 1 | OpenAI ToS thay đổi cấm profiling | Vendor | 2 | 4 | 8 | Watch |
| **2** | **Icebreaker hallucinate thông tin cá nhân** | **Customer-facing** | **4** | **4** | **16** | **KILL ZONE** |
| 3 | Founder ốm / bận, critical bug không fix | Founder-bandwidth | 3 | 3 | 9 | Watch |
| 4 | pgvector / Redis down trong event | Vendor (Infra) | 3 | 3 | 9 | Watch |
| **5** | **Nghị định 13/2023 — consent flow không đủ** | **Regulatory** | **3** | **5** | **15** | **KILL ZONE** |
| **6** | **Advertiser không thấy ROI → $0 revenue** | **Reputational (Business Model)** | **3** | **5** | **15** | **KILL ZONE** |
| 7 | Prompt injection vào AI Onboarding | Reputational | 3 | 4 | 12 | Watch |
| 8 | EU AI Act classify matching là high-risk | Regulatory | 2 | 4 | 8 | Watch |
| 9 | Auth provider downtime trong event | Vendor | 2 | 3 | 6 | Watch |
| 10 | Face Recognition data breach | Regulatory + Reputational | 2 | 5 | 10 | Watch |

### 3 KILL ZONE — Mitigation Plan

| Risk | Best Action | Cost | Timeline |
|---|---|---|---|
| Risk 2 — Icebreaker hallucination | Validation layer: cite nguồn → fallback generic | $0 (dev 1 ngày) | Tuần này |
| Risk 5 — Nghị định 13/2023 | Legal review consent flow + DPA template | $200 | 1 tuần |
| Risk 6 — Advertiser ROI | Approach 10 HR manager từ tháng 6–9 + per-event fee bridge | $0 | Tháng 6 |

### AI Augmentation Evidence

5 risks AI tìm ra mà founder miss:
- **Risk 4** — pgvector/Redis: assume "AWS stable" → miss single point of failure trong event
- **Risk 7** — Prompt injection: focus happy path → miss user malicious
- **Risk 8** — EU AI Act: nghĩ "chưa apply với startup VN" → miss online event không có biên giới
- **Risk 9** — Auth downtime: auth là "solved problem" → hoàn toàn miss
- **Risk 10** — Face Recognition breach: biết risk nhưng chưa quantify theo runway

---

## Story Continuity (Day 16 → 17 → 18 → 19 → 20 → 21)

| Day | Output | Kế thừa vào Day 21 |
|---|---|---|
| Day 16 | Customer / Need / Strategy / Moat / TAM $49.8B | Context cho AI CRO Prompt; product-specific risks |
| Day 17 | MVP PRD: AI Onboarding + Smart Matching + LLM Icebreaker | Risk 2 (icebreaker hallucination), Risk 7 (prompt injection) |
| Day 18 | Financial Model: burn $2,000/tháng, raise $35K, break-even T14–15 | Quy đổi $ → tháng runway; Risk 6 (advertiser ROI) |
| Day 19 | Pitch Memo + Stakeholder Map | Risk 5 (Nghị định 13/2023 — consent flow) |
| Day 20 | Roadmap + Dependency Map (OpenAI, Nghị định 13, AWS) | Risk 1, 4, 5, 9, 10 — dependencies đã identify |
| Day 21 | **Governance Package** — 3 R's / Risk Register / Playbook / v2 | — |

---

## Self-Assessment — Rubric Checklist (Day 21)

- [x] **3 R's lightweight (20đ):** RULES có vendor name + cost cụ thể; RAILS $115/tháng < $500; RITUAL có câu hỏi cụ thể founder hỏi; implement được trong 1 tuần; founder-led
- [x] **Risk Register theo runway (20đ):** 3 risks từ 3 type khác nhau (Vendor/Customer-facing/Founder-bandwidth); If-Then-Leading to chuẩn; impact đo bằng tháng runway; có 1 risk ở KILL ZONE (Risk 2, score 16)
- [x] **Incident Playbook actionable (20đ):** Verify cụ thể URL Helicone; soft kill chọn rõ + lý do; comm dùng "I" personal; compensation specific (kết nối trực tiếp hôm nay, không cần form); pass 3-AM test
- [x] **AI Augmentation evidence (20đ):** 10 risks (tăng từ 3); cover đủ 5 type; 5 risks AI tìm ra; top 3 KILL ZONE có 3 mitigation options; mitigation < $500/tháng
- [x] **Founder voice xuyên suốt (20đ):** RULES viết bằng founder voice; customer comm dùng "I"; public tweet personal; mitigation có "I will"; toàn bộ package đọc như founder talk to founder

**Kết quả: 5/5 tiêu chí ✅**

---

## Files nộp

| File | Nội dung |
|---|---|
| `rules_rails_ritual.md` | 3 R's cho risk icebreaker hallucination |
| `risk_register.md` | 3 risks (Vendor / Customer-facing / Founder-bandwidth) |
| `incident_playbook.md` | 1 trang founder always-on-call |
| `risk_register_v2.md` | 10 risks AI-augmented + mitigation plan |
| `Day-21-Lab-Submission_E.md` | File tổng hợp (file này) |
