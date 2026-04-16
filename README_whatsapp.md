# AI WhatsApp Business Bot — n8n + GPT-4o-mini

Automated WhatsApp Business bot that handles customer messages 24/7 using AI. Responds instantly, qualifies leads, handles FAQs, and escalates complex cases to your team on Slack — all without human involvement.

## How It Works

```
Customer Message → WhatsApp Webhook → Parse → GPT-4o-mini → Reply → Escalate if needed
```

1. Customer sends message to your WhatsApp Business number
2. n8n receives it via webhook
3. GPT-4o-mini generates a contextual reply in customer's language
4. Bot sends reply instantly via WhatsApp Cloud API
5. If escalation needed → team notified on Slack

## Features

- Auto-responds in customer's language (multilingual)
- Handles product questions, pricing, appointments, complaints
- Detects when human agent is needed and escalates
- Slack notification for escalations
- Works 24/7 without human involvement

## Quick Start

### 1. Set Up WhatsApp Business API
- Create Meta Developer account at [developers.facebook.com](https://developers.facebook.com)
- Create a new app → Add WhatsApp product
- Get your **Phone Number ID** and **Access Token**
- Set webhook URL to your n8n webhook URL
- Subscribe to `messages` webhook field

### 2. Import Workflow
- Go to your n8n instance
- Click **+** → **Import workflow**
- Upload `ai-whatsapp-bot.json`

### 3. Configure Nodes

**Send WhatsApp Reply node:**
- Replace `YOUR_PHONE_NUMBER_ID` with your WhatsApp Phone Number ID
- Replace `YOUR_WHATSAPP_ACCESS_TOKEN` with your permanent access token

**Generate AI Response node:**
- Add OpenAI API key
- Replace `[REPLACE WITH YOUR BUSINESS DESCRIPTION]` in system prompt with your actual business info

**Notify Team on Slack node (optional):**
- Replace `YOUR_SLACK_WEBHOOK_URL` with your Slack incoming webhook URL

### 4. Customize System Prompt

Edit the system prompt in **Generate AI Response** node:
```
You are a WhatsApp assistant for [YOUR BUSINESS NAME].
We sell [YOUR PRODUCTS/SERVICES].
Our prices range from [PRICE RANGE].
Working hours: [YOUR HOURS].
For appointments, ask for their preferred date and time.
```

### 5. Activate
- Toggle workflow to **Active**
- Test by sending a message to your WhatsApp Business number

## Use Cases

| Business | What Bot Does |
|----------|---------------|
| E-commerce | Product info, order status, returns |
| Restaurant | Menu, reservations, delivery info |
| Clinic/Salon | Appointment booking, services, pricing |
| Real Estate | Property inquiries, viewing bookings |
| Any SME | FAQs, lead capture, support |

## Webhook Verification

WhatsApp requires webhook verification. Add a second webhook in n8n with GET method at the same path to handle verification:

```javascript
// Return the hub.challenge value
return [{ json: { challenge: $json.query['hub.challenge'] } }]
```

## Requirements

- n8n instance (cloud or self-hosted)
- Meta Developer account + WhatsApp Business API
- OpenAI API key
- Slack webhook (optional, for escalations)

## Tech Stack

- **n8n** — workflow automation
- **WhatsApp Cloud API** — messaging
- **OpenAI GPT-4o-mini** — AI responses
- **Slack** — team escalation alerts

---

Built by [Nurmuhammad Adkhamjonov](https://github.com/nurikk-66) — AI Automation Engineer
