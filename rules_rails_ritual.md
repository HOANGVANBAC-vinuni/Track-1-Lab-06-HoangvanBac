# AI Safety Rules — AI Alumni Networking
**v1.0 | Last updated: 07/05/2026 by Hoàng Văn Bắc (Founder)**

---

## Risk lớn nhất được chọn

> **Chatbot AI bịa thông tin về event hoặc người dùng → user tin và hành động sai → khiếu nại hoặc viral incident**
>
> Ví dụ: AI Icebreaker sinh câu gợi ý sai thông tin về người được gợi ý (sai trường, sai ngành, sai kinh nghiệm) → user tiếp cận dựa trên thông tin sai → người kia phủ nhận → screenshot viral → brand damage.

---

## R1 — RULES (1 trang Notion — Founder viết)

### ❌ KHÔNG được làm

- **KHÔNG** paste profile data của user (tên, email, trường, ngành, mục tiêu nghề nghiệp) vào ChatGPT public hoặc Claude public để test icebreaker
- **KHÔNG** paste conversation log của user vào bất kỳ LLM public nào để debug
- **KHÔNG** deploy AI feature mới (matching rule, icebreaker prompt, onboarding flow) mà chưa qua pre-launch review với ít nhất 1 người khác
- **KHÔNG** tắt audit log Helicone kể cả khi đang debug — log phải luôn chạy
- **KHÔNG** hardcode API key OpenAI/Anthropic trong source code — phải dùng `.env` và `git-secrets` chặn

---

### ✅ Được làm (alternatives)

- **DÙNG** OpenAI Enterprise (đã setup, data không train model) → Login: [Notion: AI Tools > OpenAI Enterprise]
- **DÙNG** Claude for Work cho long-form analysis → Login: [Notion: AI Tools > Claude for Work]
- **DÙNG** Cursor + Copilot trong IDE (đã setup, không gửi data ra ngoài) → Setup guide: [Notion: Onboarding > Dev Setup]
- **DÙNG** Helicone free tier để log mọi LLM call → Dashboard: helicone.ai/dashboard
- **DÙNG** môi trường staging với data fake để test prompt mới trước khi deploy production

---

### ⚠️ Hậu quả vi phạm

- **Lần 1:** Founder talk 1-1, ghi note vào Notion
- **Lần 2:** Let go — không có exception

---

### 📞 Câu hỏi?

- Slack `#ai-safety` hoặc DM trực tiếp Hoàng Văn Bắc
- Notion: AI Safety Rules > AI Alumni Networking (link nội bộ — điền sau khi tạo Notion page)

---

## R2 — RAILS (Stack tự động chặn)

> *Don't trust humans to remember rules. Build cheap rails.*

| Mục tiêu | Tool | Cost | Setup |
|---|---|---|---|
| **Chặn secrets vào git** | `git-secrets` (AWS Labs OSS) | $0 | Pre-commit hook — setup trong 30 phút |
| **Log mọi LLM call** (prompt + response + latency) | Helicone free tier (100K req/tháng) | $0 | Đã integrate vào `icebreaker:8004` và `ai-onboarding:8001` |
| **Chặn public LLM** trên máy team | NextDNS DNS filtering — block `chat.openai.com`, `claude.ai` (public) | $40/tháng | Admin setup 1 lần |
| **Enterprise LLM** (data không train) | OpenAI Enterprise | $25/user/tháng × 3 = $75/tháng | Đã setup |
| **Code review** trước merge | GitHub branch protection — require 1 reviewer | $0 | Đã setup |

**Tổng stack:** $0 + $40 + $75 = **$115/tháng** ✅ (dưới $500/tháng)

**Setup priority:**
- **Tuần 1 (free tier first):** `git-secrets` + Helicone + GitHub branch protection
- **Tuần 2:** NextDNS + OpenAI Enterprise

---

## R3 — RITUAL (Hành vi founder + team)

> *Rules là giấy. Rails là code. Ritual là behavior.*

### Ritual hàng tuần: Customer Friday

**Mỗi thứ Sáu, 30 phút:**

1. **Gọi 1 user thật** (sinh viên hoặc alumni đã dùng platform tại pilot event)
2. **Hỏi 1 câu cụ thể:**
   > *"Tuần trước AI có gợi ý gì sai hoặc kỳ lạ không? Lúc đó bạn làm gì?"*
3. **Ghi note vào Notion** — không cần format, chỉ cần ghi lại
4. **Nếu phát hiện hallucination:** mở Helicone, tìm conversation đó, log vào `#ai-safety`

**Tại sao câu hỏi này?**
Sinh viên VN thường không chủ động report bug — họ chỉ bỏ qua hoặc không dùng nữa. Founder gọi trực tiếp = họ nói thật. Câu hỏi cụ thể về "AI nói sai" = capture được hallucination mà NPS survey không bao giờ thấy.

### Ritual pre-launch: Review trước mỗi event

**Trước mỗi pilot event (1 ngày trước):**
- Chạy 10 test icebreaker với profile fake → check có hallucinate thông tin không
- Verify Helicone log đang chạy
- Confirm fallback chatbot (rule-based) đang hoạt động

**Implement được trong 1 tuần:** ✅
**Tổng cost:** $0 (chỉ cần thời gian founder)
