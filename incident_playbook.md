# Incident Playbook — AI Alumni Networking
**v1.0 | 07/05/2026 | Hoàng Văn Bắc**
*1 trang — founder scan trong 30 giây lúc 3h sáng*

---

## Tình huống kích hoạt playbook

> **9h30 sáng. Có user tweet/post Facebook screenshot:**
> AI Icebreaker của AI Alumni Networking vừa gợi ý câu tiếp cận chứa thông tin SAI về người được gợi ý (sai trường, sai ngành). Post đang có 200 shares trong 30 phút. Signal viral.

---

## 0–5 phút: VERIFY

**Câu hỏi:** Đây có thật là AI của mình không?

**Action — cụ thể:**
1. Mở **Helicone dashboard** → `helicone.ai/dashboard` → filter `service: icebreaker`
2. Tìm theo `timestamp` (giờ trong screenshot) + `user_id` (nếu biết)
3. Xem full conversation: prompt gửi đi + response nhận về
4. So sánh với screenshot → verify đây là output thật, không phải photoshop

**Pass:** Tìm thấy conversation trong log → xác nhận thật → tiếp tục Step 2
**Fail:** Không tìm thấy → có thể fake → tweet: *"Đang verify — sẽ update trong 15 phút"* → tiếp tục verify

---

## 5–15 phút: STOP THE BLEEDING

**Lựa chọn:** Soft kill ← **Đây là lựa chọn mặc định**

**Lý do chọn soft kill:**
- Platform vẫn chạy được (matching + onboarding vẫn hoạt động)
- User không bị mất service hoàn toàn
- Chỉ tắt icebreaker — feature gây ra vấn đề

**Action:**
```bash
# Flip env var — 30 giây, không cần deploy mới
# Trong .env production:
ICEBREAKER_ENABLED=false

# Restart icebreaker service
docker compose restart icebreaker
```

**Fallback tự động:** Khi `ICEBREAKER_ENABLED=false`, UI hiển thị:
> *"Tính năng gợi ý câu mở đầu tạm thời không khả dụng. Bạn vẫn có thể xem danh sách người được gợi ý và tự tiếp cận."*

**Nếu vấn đề nghiêm trọng hơn (matching cũng sai):** Hard kill toàn bộ AI → `AI_ENABLED=false`

---

## 15–30 phút: COMMUNICATE

**Thứ tự liên lạc:**

**1. Customer affected — DM cá nhân (15–18 phút)**

```
Tiêu đề: Từ Bắc (AI Alumni Networking) về việc vừa xảy ra

Chào [Tên],

Đây là Bắc — founder của AI Alumni Networking. Em vừa thấy post của anh/chị.

Việc xảy ra:    AI gợi ý câu tiếp cận với thông tin sai về người được gợi ý.
                Đó là lỗi của hệ thống, không phải lỗi của anh/chị.
Em đang làm gì: Đã tắt tính năng icebreaker. Đang review toàn bộ log.
Em sửa thế nào: Platform miễn phí nên không có refund — nhưng nếu anh/chị
                bị ảnh hưởng (awkward moment, mất kết nối quan trọng),
                em sẽ kết nối trực tiếp anh/chị với người đó qua giới thiệu
                cá nhân từ em — hôm nay, không cần form.
Gọi em:         [SĐT founder — điền trước khi dùng] hoặc Calendly: [link Calendly founder]

-- Bắc
hoangvanbac@aialumni.vn (không phải support@)
```

**2. Team — Slack #all (18–20 phút)**
> *"Có incident với icebreaker. Tôi đang handle. Đã soft kill. Sẽ update sau 1h."*

**3. Public — 1 post Facebook/tweet (20–25 phút)**

```
Bắc đây — founder AI Alumni Networking.

AI Icebreaker vừa sinh thông tin sai về người được gợi ý.
Đã tắt tính năng này. Đang liên hệ trực tiếp người bị ảnh hưởng.
Update trong 24h.

— Bắc
```
*(~200 ký tự ✅. Personal. Action. Promise next update.)*

**4. Organizer pilot — Zalo/DM (25–30 phút)**
> *"Anh/chị ơi, em vừa tắt tính năng icebreaker để fix lỗi. Matching vẫn chạy bình thường. Em sẽ update trong 24h."*

**5. Investor — Email sau 24h** (sau khi đã contain)

---

## Sau 30 phút: INVESTIGATE & FIX

1. Mở Helicone → export toàn bộ icebreaker conversations trong 24h qua
2. Tìm pattern: RAG retrieve sai chunk? Profile data incomplete? Prompt injection?
3. Fix prompt + thêm validation layer
4. Test 50 cases với profile thật trên staging
5. Deploy fix → flip `ICEBREAKER_ENABLED=true`
6. Post update public: *"Đã fix. Icebreaker hoạt động trở lại. Đây là những gì đã xảy ra và cách chúng tôi ngăn tái diễn."*

---

## Checklist 3-AM test

```
[ ] Verify: Mở Helicone, filter icebreaker, tìm conversation trong 5 phút
[ ] Stop: Flip ICEBREAKER_ENABLED=false, restart service trong 30 giây
[ ] Comm 1: DM customer affected — dùng template trên, không edit nhiều
[ ] Comm 2: Slack team — 1 câu
[ ] Comm 3: Public post — dùng template trên, dưới 280 ký tự
[ ] Comm 4: Organizer — Zalo, 1 câu
```

**Nếu mệt mỏi 3h sáng:** Làm đúng thứ tự. Không skip. Không improvise.
