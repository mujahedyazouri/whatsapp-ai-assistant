# WhatsApp AI Assistant on the official WhatsApp Cloud API

An AI assistant that answers a business's customers on WhatsApp, in **Arabic or English**, around the clock. It runs on the **official WhatsApp Business (Cloud) API** and is orchestrated with **n8n**, so there are no unofficial WhatsApp Web tricks and no risk of the number being banned for using them.

This repository documents how the system works and what it can do. The working build is set up per business as a service: see the contact link at the end.

---

## What it can do

### 1. Answer customers instantly
- Replies in seconds, day and night, including weekends and holidays.
- Detects the customer's language and answers in the same one: Arabic (including Levantine and Gulf dialects) or English, and switches if the customer switches.
- Answers **only from the business's own information**: products, prices, opening hours, delivery areas and fees, location, return policy, FAQs. It never invents a price, a discount or a promise.
- Keeps replies short and friendly, in the tone the business chooses (formal, casual, playful).

### 2. Understand more than text
- Text messages, quick-reply buttons and list selections.
- Location pins (e.g. "do you deliver here?").
- Voice notes can be transcribed and answered like text (optional).
- Images can be acknowledged and routed to a person (e.g. a photo of a damaged item).

### 3. Take orders and bookings
- Collects what is needed step by step: item, size or quantity, name, area, preferred time.
- Confirms the details back to the customer before saving.
- Sends each new order or booking to the owner instantly (WhatsApp, email, Google Sheets or Notion).
- Works for shops, restaurants, clinics, salons, gyms, tutors and service businesses.

### 4. Hand over to a human when it should
- Complaints, refunds, custom requests or anything outside the business info go to a person.
- The customer is told a team member will reply, so nobody is left waiting in silence.
- The owner gets an alert with the conversation so far.
- While a human is handling a chat, the assistant stays quiet in that chat.

### 5. Keep a clean customer record
- Every new number is saved automatically with name, first message, date and what they asked about.
- Records go to a data table, Google Sheets or Notion, never shared with anyone else.
- Repeat customers are recognised, so the assistant can greet them back.

### 6. Respect WhatsApp's rules
- Free-form replies are used inside WhatsApp's 24-hour customer-service window.
- Any message the business starts outside that window uses a **Meta-approved template**.
- A stop word ("stop" / «إيقاف») removes a customer from any future business-initiated messages, permanently, with a confirmation.
- Only people who contacted the business, or agreed to hear from it, are ever messaged.

### 7. Reports for the owner
- Daily or weekly summary: new contacts, most asked questions, orders taken, chats handed to a human.
- The most common unanswered questions show what to add to the business info next.

---

## How it works

```
Customer ──► WhatsApp Cloud API ──► webhook (n8n)
                                       │
                                       ├─ understand the message (text / button / location / voice)
                                       ├─ stop word?  ──► opt out + confirm
                                       ├─ save / update the customer record
                                       ├─ order or booking flow ──► notify the owner
                                       ├─ needs a human? ──► hand over + alert
                                       └─ AI reply grounded in the business info ──► sent from the business number
```

| Part | What it does |
|---|---|
| WhatsApp Cloud API | Official Meta channel. The business keeps its own number and its own Meta account. |
| n8n | Runs every step, logs every message, retries on errors. Self-hosted or cloud. |
| AI model | Writes the reply from the business info only (Gemini by default; can be swapped). |
| Storage | Data table, Google Sheets or Notion for contacts, orders and logs. |
| Templates | Meta-approved messages for anything the business sends first. |

## What a business needs

- A phone number for the business (it can also keep using the WhatsApp Business app on the phone, depending on setup).
- A Meta business account. Guidance through verification is included.
- Its information: price list, hours, delivery, FAQs, and the tone it wants.

## Who it is for

Shops, restaurants and cafés, clinics, salons, gyms, training centres, real estate, car services, and any business that gets the same WhatsApp questions every day.

---

Built by **Mujahed Yazouri**: AI automation (n8n, AI agents, chatbots in Arabic and English) and cinematic AI video.
Want this for your business? [mujahedyazouri.com](https://mujahedyazouri.com)
