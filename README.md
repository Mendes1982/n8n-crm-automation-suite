# 🚀 n8n CRM Automation Suite

This project contains a production-ready n8n workflow designed to synchronize customer data between **HubSpot CRM** and a **PostgreSQL** database.

## 🛠️ Key Features
- **Webhook Trigger:** Real-time updates from CRM.
- **JavaScript Node:** Custom data transformation and sanitization logic.
- **Error Handling:** Robust logic to handle API failures.
- **Database Sync:** Upsert logic (Insert or Update) to prevent duplicates in Postgres.
- **Slack Notifications:** Real-time alerts for high-value customers.

## 💻 Tech Stack
- **Workflow Engine:** n8n
- **Scripting:** JavaScript (ES6)
- **Database:** PostgreSQL
- **Integrations:** HubSpot, Slack API

## 🔄 Workflow Logic
1. Webhook receives payload.
2. JS Function cleans and formats data.
3. SQL Query inserts data into DB (with conflict handling).
4. Conditional Logic checks if user is a "Paying Customer".
5. Alerts team via Slack if condition is met.# n8n-crm-automation-suite
A robust n8n workflow for syncing HubSpot contacts with PostgreSQL, including error handling and retry logic."
