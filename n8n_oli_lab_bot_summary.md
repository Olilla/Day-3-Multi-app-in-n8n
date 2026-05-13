# Lab Summary: Multi-App Integration (Telegram + Airtable)

## Real-World Justification

Small support or operations teams often receive requests through Telegram but have no structured way to track them. Messages get lost, forgotten, or manually copied into spreadsheets — which is slow and inconsistent.

This workflow automates that: when a user messages a Telegram bot, the message is instantly logged as a row in Airtable with sender name, chat ID, timestamp, and message content. No manual copy-paste, no dropped requests, and a default status field ready for triage.

The people who benefit are support, ops, or community management roles where volume is low enough for Telegram but high enough that manual logging creates gaps.

## Technical Summary

**Integration pair:** Telegram Trigger → Edit Fields (Set) → Airtable (Create record)

The Telegram Trigger fires on incoming messages and outputs a nested JSON payload. The Set node normalizes it into five flat fields:

| Field | Expression |
|---|---|
| Timestamp | `{{ $now }}` |
| Sender | `{{ $json.message.from.first_name }}` |
| Chat | `{{ String($json.message.chat.id) }}` |
| Message Text | `{{ $json.message.text }}` |
| Status | `{{ "Todo" }}` |

The Airtable node maps each field to the corresponding column in the Support Intake Log base using expression mode.

**Hardest part:** Airtable's Status field was originally a Single Select (Todo / In progress / Done). Changing it to Single line text in Airtable did not update the schema in n8n immediately due to caching, so Status had to be passed as a hardcoded string expression (`{{ "Todo" }}`) rather than a dynamic value.

**Extension idea:** Add an IF node before the Airtable node to filter out bot commands like `/start`, so only real user messages get logged.