# n8n Outreach Playbook (SMB – Cafes/Hotels/Travel)

**Goal**: Use your HR database + n8n to run a clean, low-effort outreach for SMBs (cafes, restaurants, small hotels, travel agents), book discovery calls, and line up pilots.

---

## 0) Files You’ll Use
- `leads_master_*.csv` – cleaned, standardized master.
- `leads_smb_priority_*.csv` – filtered for Food/ Hospitality/ Travel with email/phone.
- Create a Google Sheet from `leads_smb_priority_*.csv` named **Outreach_Leads** with columns at least:
  - `company_name, key_contact, designation, industry, category, city, state, email, phone, status, last_touch, notes`

---

## 1) Accounts/Creds to set in n8n
- **SMTP** (Gmail or SES or your domain): for Email node.
- **WhatsApp Cloud API** (Meta dev): `ACCESS_TOKEN`, `PHONE_NUMBER_ID`, and a message template.
- **Google Sheets**: for reading and updating lead status.
- **Google Calendar** (optional): create call slots automatically.
- (Optional) **Notion/Airtable** if you prefer them as CRM.

Store creds as n8n credentials and inject via env vars for safety.

---

## 2) Workflow A – Email Drip (Daily 30–60 mails)
**Nodes (in order):**
1. **Cron** (daily 08:30 IST)
2. **Google Sheets → Read** (sheet: `Outreach_Leads`, filter `status is blank OR status = "new"`)
3. **Split In Batches** (size 30)
4. **IF** (has `email`)
5. **Send Email** (SMTP) – use template by `category`
6. **Google Sheets → Update**: set `status = "sent_1"`, `last_touch = now()`
7. **Wait** (2 days)
8. **IF** (no reply yet → `status` still `sent_1`)
9. **Send Email** follow-up
10. **Google Sheets → Update**: `status = "sent_2"`
11. **Loop** back to Split In Batches for next 30

**Reply Sync (optional):**
- Add **IMAP Email** node (watch inbox label `Outreach`) → when reply detected, **Google Sheets → Update** `status = "replied"` and attach snippet to `notes`.

**Rate Limit Tips:**
- New domain? Keep to 20–40/day for 3–5 days, then 80–120/day.
- Always include a one-line opt-out: “If not relevant, reply ‘No’ and I won’t ping again.”

---

## 3) Workflow B – WhatsApp/SMS Fallback
Trigger from Workflow A when no email present or bounce:

**Nodes:**
1. **IF** (no `email` OR bounced)
2. **HTTP Request** → WhatsApp Cloud API

   - Method: POST

   - URL: `https://graph.facebook.com/v17.0/{PHONE_NUMBER_ID}/messages`

   - Headers: `Authorization: Bearer {ACCESS_TOKEN}`, `Content-Type: application/json`

   - Body (JSON):

```json
{
  "messaging_product": "whatsapp",
  "to": "{phone}",
  "type": "template",
  "template": {
    "name": "intro_outreach",
    "language": { "code": "en" },
    "components": [{ "type": "body", "parameters": [{ "type": "text", "text": "{company_name}" }] }]
  }
}
```
3. **Google Sheets → Update** `status = "wa_sent"`

(If SMS via Twilio: use **Twilio** node similarly.)

---

## 4) Workflow C – Call Queue + Calendar
- When `email` missing or no reply after 2nd follow-up → **Google Sheets → Append** to `Call_Queue` (columns: `company_name, phone, best_time, notes`).
- **Google Calendar** node → create 10–15 min call blocks for next day; title: `Cold Call – {company_name}`.
- Export `Call_Queue` daily for dialing.

---

## 5) Workflow D – Lead Capture (Form → CRM)
- **Webhook** (public URL) → connect Google Form / Tally / Typeform.
- On submit: push to `Outreach_Leads`, send auto-ack email, and create Calendar invite if they pick a slot.

---

## 6) What You’ll Say (Templates)

### Cold Email – Cafe/Restaurant
**Subject:** Quick win: automate online orders for {company_name}

Hi {first_name},

I’m testing a lightweight n8n-based workflow that auto-collects online orders (WhatsApp, web form, Zomato/Swiggy CSV) into one sheet, prints KOT, and pings the staff.

Pilot scope: 1 outlet | 1 week | No code changes.

If it saves you 30–60 mins/day, we roll out; if not, I’ll offboard cleanly.

Up for a 15-min chat this week?

— KRISHAN


### Cold Email – Small Hotel/Hostel
**Subject:** Reduce booking chaos at front desk (quick pilot)

Hi {first_name},

I can unify OTA bookings + WhatsApp inquiries into a single dashboard, auto-reply FAQs, and block inventory in Sheets.

Happy to set up a 7-day pilot. Worth a short call?

— KRISHAN


### Cold Email – Travel Agency
**Subject:** Faster quotes + follow-ups (micro-automation)

Hi {first_name},

We automate inquiry intake → quote drafts → follow-ups. No new software; runs on GSheets + n8n.

Can we try with your top 2 packages for 1 week?

— KRISHAN


### WhatsApp (short)
Hi {first_name}, main Krishan. Ek chhota pilot chalana hai (free) jisse aapke orders/queries auto-manage ho jayenge (n8n + GSheet). 15-min call kar lein?

### Cold Call Opener (Hindi/English)
“Namaste {first_name}, main Krishan bol raha hoon. Main small businesses ke liye chhote automations set karta hoon jisse daily 30–60 min bachte hain. Aapke yahan online orders / inquiries kaise manage hote hain? Agar 1-week pilot me value na bani to main khud offboard kar dunga. 15 min kal?”

---

## 7) 7-Day Sprint
- **D1:** Import leads, set up Sheet + statuses; set SMTP; send 20 emails.
- **D2:** Add WhatsApp fallback; 20–40 more emails; build Call_Queue.
- **D3:** Start 5–10 cold calls from queue; capture replies via IMAP node.
- **D4:** Stand up 1 landing form + webhook (Workflow D).
- **D5:** First follow-ups auto-send; book 2–3 demos.
- **D6–D7:** Run a pilot with 1 cafe or agency; collect metrics.

**Metrics:** Sent, Delivered, Replied, Demo Booked, Pilot Live, Time Saved (mins/day).

---

## 8) Safety & Deliverability
- Warm domain, SPF/DKIM, and small daily volumes.
- Personalize first line: `{industry}/{city}` mention.
- Always include opt-out; stop after 2 follow-ups.
- Log everything in Sheets (status, last_touch, notes).

---

## 9) Nice-to-Have (Later)
- Sequence branching per category.
- Simple dashboard (Looker Studio over the Sheet).
- Auto-enrich leads via Clearbit-like APIs (if available) before emailing.
