# Multi-App Integration Lab: Telegram + Airtable

## What this is

n8n workflow that automatically logs incoming Telegram bot messages as rows in an Airtable base.

## How to run

1. Import the workflow into n8n (or recreate it manually)
2. Add Telegram credentials (bot token from BotFather)
3. Add Airtable credentials (Personal Access Token with `data.records:write` and `schema.bases:read`)
4. Set the Airtable base to **Support Intake Log** and table to **Table 1**
5. Publish the workflow
6. Send a message to the bot and verify the row appears in Airtable

## Repo contents

| File | Description |
|---|---|
| `lab_summary.md` | Real-world justification and technical write-up |
| `screenshot_workflow.png` | n8n canvas showing Telegram Trigger → Edit Fields → Airtable |
| `screenshot_airtable.png` | Airtable table with two or more successful rows |
| `README.md` | This file |