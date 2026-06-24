# 🚀 AI Customer Support Escalator

An AI-powered customer support automation workflow built using n8n.

This project automatically receives customer support requests, classifies urgency using AI, sends automated email responses, escalates urgent cases to Slack, and tracks support tickets.

---

## 📌 Project Overview

Manual customer support takes time and delays urgent issues.

This workflow automates support operations by:

- Receiving customer tickets through Webhooks
- Classifying urgency using AI
- Sending automatic email acknowledgements
- Escalating urgent tickets to Slack
- Generating Ticket IDs
- Tracking support requests

---

## ⚙️ Workflow Architecture

```text
Customer
   ↓
Webhook
   ↓
AI Agent
   ↓
Edit Fields (Ticket ID + Timestamp)
   ↓
IF Node
 ↙           ↘
Email        Slack Alert
```

---

## 📥 Input

Customer submits request:

```json
{
  "name": "Samridhi",
  "email": "samridhi@gmail.com",
  "message": "URGENT! Payment failed and account locked!"
}
```

---

## ⚡ Processing

### 1. Webhook
Receives customer request.

### 2. AI Classification
Categorizes ticket into:
- High
- Medium
- Low

### 3. Ticket Generation
Creates:
- Ticket ID
- Timestamp

### 4. Escalation Logic
High Priority:
→ Slack Alert

Medium / Low Priority:
→ Automated Email

---

## 📤 Output

### Email Response

Subject:
```

Support Ticket Received

```

Customer receives acknowledgement email.

---

### Slack Escalation

Example:

```

🚨 HIGH PRIORITY SUPPORT TICKET

Customer: Samridhi
Priority: High

```

---

## 🛠 Tech Stack

- n8n
- OpenAI
- Gmail API
- Slack API
- Webhooks
- JSON

---

## ✨ Features

- AI-based ticket classification
- Automated customer responses
- Slack escalation
- Ticket tracking
- Real-time workflow automation

---

## 🚀 Future Improvements

- Google Sheets Logging
- CRM Integration
- Dashboard Analytics
- WhatsApp Alerts
- Multi-agent Assignment

---

## 📷 Demo

Add screenshots of:
- Workflow
- Slack Alert
- Email Output

---

## 👨‍💻 Author

Samridhi Sharma
