# 🚗 Ultimate Car Dealership Automation — n8n + HubSpot + Slack + Gmail

A full-funnel car dealership automation system built with **n8n**, **HubSpot CRM**, **Slack**, **Gmail (SMTP)**, and **Google Calendar**. Covers the entire customer journey — from first inquiry to post-sale review request — with zero manual effort.

---

## 🎯 What It Does

This workflow handles 4 complete automation pipelines triggered by webhooks:

1. **Lead Capture** — Instant email response + HubSpot CRM entry + Slack alert + 24hr follow-up
2. **Test Drive Booking** — Calendar event + confirmation email + day-before reminder
3. **Post Test Drive** — Hot leads get a quote immediately; warm/cold leads get a 3-day nurture email
4. **Sale Closed** — Welcome email + Slack celebration + 30-day review request + 60-day service reminder

---

## 🔁 Workflow Architecture

### Pipeline 1 — Lead Capture (`/lead-capture`)
```
Webhook → Lead Source Router
    ├── Send Instant Email Response
    └── HubSpot - Upsert Contact
            ├── Notify Sales Team (Slack #sales-leads)
            │       └── Webhook Response (200 OK)
            └── HubSpot - Search Contact
                    └── If Still Uncontacted
                            └── Send Follow-up Email
```

### Pipeline 2 — Test Drive Booking (`/test-drive-booked`)
```
Webhook → Create Google Calendar Event
    ├── HubSpot - Update Contact (interest_level: Hot)
    └── Send Test Drive Confirmation Email
            └── Wait Until Day Before
                    └── [Reminder — connect your own node here]
```

### Pipeline 3 — Post Test Drive (`/test-drive-completed`)
```
Webhook → HubSpot - Update Contact (interest_level)
    └── Check Interest Level
            ├── Hot  → Send Quote Email (immediate)
            └── Warm/Cold → Wait 3 Days → Send Nurture Email
```

### Pipeline 4 — Sale Closed (`/deal-closed`)
```
Webhook → HubSpot - Create Deal (closedwon)
    ├── Send Welcome Package Email
    └── Celebrate in Slack (#sales-wins)
            └── Wait 30 Days
                    └── Request Review Email
                            └── Wait 60 Days
                                    └── Service Reminder Email
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** | Workflow automation engine |
| **HubSpot CRM** | Contact & deal management (HTTP Request nodes, v3 API) |
| **Gmail / SMTP** | All transactional emails |
| **Slack** | Real-time team alerts (`#sales-leads`, `#sales-wins`) |
| **Google Calendar** | Test drive appointment scheduling |

> **Note:** All HubSpot operations use HTTP Request nodes with the v3 API (`/crm/v3/objects/contacts/batch/upsert`). The native n8n HubSpot node was intentionally avoided due to connectivity issues.

---

## 📋 Lead Routing Logic

| Trigger | Condition | Action |
|---|---|---|
| Lead Source | `source == "website"` | Instant email + CRM + Slack |
| Lead Source | Any other source | Same path (both routes merged) |
| Post Test Drive | `interest_level == "Hot"` | Immediate quote email |
| Post Test Drive | Warm / Cold | Wait 3 days → Nurture email |
| Contact Status | Still uncontacted after 24hrs | Automated follow-up email |

---

## 📦 Webhook Payloads

### 1. Lead Capture — `POST /lead-capture`
```json
{
  "name": "Ahmed Khan",
  "email": "customer@example.com",
  "phone": "+923001234567",
  "vehicle_interest": "Toyota Corolla",
  "source": "website"
}
```

### 2. Test Drive Booking — `POST /test-drive-booked`
```json
{
  "customer_name": "Ahmed Khan",
  "email": "customer@example.com",
  "phone": "+923001234567",
  "vehicle": "Toyota Corolla",
  "appointment_date": "2026-06-10T15:00:00",
  "appointment_time": "3:00 PM",
  "lead_id": "abc123"
}
```

### 3. Test Drive Completed — `POST /test-drive-completed`
```json
{
  "customer_name": "Ahmed Khan",
  "email": "customer@example.com",
  "vehicle": "Toyota Corolla",
  "interest_level": "Hot",
  "notes": "Wants financing options",
  "lead_id": "abc123"
}
```

### 4. Sale Closed — `POST /deal-closed`
```json
{
  "customer_name": "Ahmed Khan",
  "email": "customer@example.com",
  "vehicle": "Toyota Corolla 2025",
  "sale_price": "2500000",
  "sales_rep": "Ali Raza",
  "delivery_date": "2026-06-15"
}
```

---

## ⚙️ Setup Instructions

### 1. Import Workflow
- Download the `.json` file
- In n8n: **Workflows → Import from File**

### 2. Configure Credentials

| Credential | Used By |
|---|---|
| HubSpot Private App Token | All HTTP Request (HubSpot) nodes |
| SMTP Account | All email sending nodes |
| Slack OAuth2 | `#sales-leads` and `#sales-wins` notifications |
| Google Calendar OAuth2 | Test drive calendar events |

### 3. Set Your HubSpot API Key
Replace the Bearer token in all HubSpot HTTP Request nodes:
```
Authorization: Bearer YOUR_HUBSPOT_PRIVATE_APP_TOKEN
```
> ⚠️ **Never commit your real API token to GitHub.** Replace before pushing.

Required HubSpot Private App scopes:
- `crm.objects.contacts.read` / `crm.objects.contacts.write`
- `crm.objects.deals.read` / `crm.objects.deals.write`

### 4. Create HubSpot Custom Contact Properties
In HubSpot → Settings → Properties → Contact Properties, create:

| Property Name | Type |
|---|---|
| `vehicle_interest` | Single-line text |
| `interest_level` | Dropdown: `Hot`, `Warm`, `Cold` |
| `appointment_date` | Date |
| `test_drive_notes` | Multi-line text |
| `lead_source_detail` | Single-line text |

### 5. Configure Slack Channels
Create two channels in your Slack workspace:
- `#sales-leads` — new lead alerts
- `#sales-wins` — sale closed celebrations

### 6. Replace Placeholders in Email Nodes
Search for and replace these in all email body fields:

| Placeholder | Replace With |
|---|---|
| `[YOUR_PHONE_NUMBER]` | Your dealership phone |
| `[YOUR_NAME]` | Your name |
| `[YOUR_DEALERSHIP_NAME]` | Dealership name |
| `[YOUR_ADDRESS]` | Dealership address |
| `[DEALERSHIP_ADDRESS]` | Same as above |
| `[BOOKING_LINK]` | Your online booking URL |
| `[REVIEW_LINK]` | Your Google review link |
| `[PORTAL_LINK]` | Customer portal URL |
| `sales@yourdealership.com` | Your real from-email |

### 7. Activate & Test
Test each webhook endpoint using Postman or Hoppscotch with the payloads above, then toggle the workflow to **Active**.

---

## 📁 Files

```
├── Ultimate_Car_Dealership_Automation.json   # n8n workflow export
└── README.md
```

---

## 🚀 Business Impact

- **Lead Response Time** — Instant automated email vs industry average of 47 hours
- **No-Shows Reduced** — Day-before reminders keep appointment rates high
- **Post-Sale Revenue** — Automated service reminders drive repeat business
- **Team Visibility** — Real-time Slack alerts keep sales team in sync
- **Zero Manual Data Entry** — All contacts and deals logged to HubSpot automatically

---

## 👤 Author

Built by **Hanabb** — n8n Automation & AI Workflow Specialist  
📬 Open to freelance automation projects on [Upwork](https://www.upwork.com)
