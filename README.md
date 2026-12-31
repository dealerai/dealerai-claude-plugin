# DealerAI for Claude

DealerAI is an AI assistant for car dealerships. It answers customers by web chat, SMS, email, phone and social messaging, and passes leads to the store. This plugin is for dealership staff. It connects Claude to your DealerAI account and adds three skills for daily work.

## What it does

| Skill | What you get | Try |
|---|---|---|
| Morning follow-up | Customers who are waiting for an answer, with a draft reply for each | "Who is waiting for an answer from us this morning?" |
| Lead check | New leads that were not sent on, or that show no next step | "Check the leads of the last 7 days. Which ones need someone?" |
| Store info check | Outdated or conflicting hours, holidays, staff, promotions and knowledge base entries | "Is our store information in DealerAI up to date?" |

The lead check only reads. The other two can also make changes, but only after you confirm:

- **Replies** go to real customers and cannot be taken back. Claude shows you the exact text first. You take the conversation over from the AI, and a running follow-up for that customer ends.
- **Store changes** are live at once. Claude shows you the old and the new value first.

## Before you start

1. You need a DealerAI account with access to a store.
2. A store administrator turns the connector on in DealerAI under **Settings > Capabilities > AI Connector (MCP)**.
3. Add the plugin, connect **DealerAI** under its connectors, sign in to DealerAI, and choose your stores and permissions.

Permissions that change data start unticked. Without them, the skills still read and draft. To reply or change store information, you also need the Dealer Admin or Dealer Manager role in that store. If a permission is missing, Claude tells you which one.

## Data

- The plugin contains instructions for Claude, an icon and the address of the DealerAI connector. It runs no code on your computer and stores nothing itself.
- It connects only to `https://mcp.dealerai.com/mcp`, with your own DealerAI sign-in. Claude sends the questions and changes needed for your request there, and gets back records of the stores you approved.
- These records can contain personal information of customers and staff, such as names, contact details and messages. Claude processes them under your agreement with Anthropic.
- DealerAI's handling of the data is described in the [privacy notice](https://dealerai.com/privacy/ai-connector).
- To disconnect, open **Settings > Connected Apps** in DealerAI.

## Good to know

- DealerAI does not show calls, or work done only in your CRM. A customer on the list may already have an answer.
- "Sent" means that DealerAI sent a lead without an error, not that someone read it.
- Claude can make mistakes. Check important answers in DealerAI.

## Help

- Guide: https://docs.dealerai.com/docs/integrations/ai-connector
- Support and security reports: https://dealerai.com/support or contact@dealerai.com

## License

[MIT](LICENSE). The license covers the files of this plugin. The DealerAI service needs its own account and agreement. The DealerAI name and logo are trademarks of Idea Notion Development Inc. and are not covered by the MIT license.
