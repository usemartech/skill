# Check how things are going

From the user guide: Check how things are going with your AI client.

You ask your AI client how your sales and your marketing are going. It reads the same numbers as the dashboard and the reports, and it sends you to the screen for a chart or a report that no tool reads.

## Before you start

- Connect your AI client.
- A **read only** key is enough.
- Your AI client reads the numbers of the whole workspace, as the screens do.
- The sales numbers need a key that can read deals.

## AI does through MCP

1. Ask how your sales are going. Tools: `crm_dashboard_summary`, `crm_dashboard_pipeline`, `crm_dashboard_forecast`.
2. Ask what is overdue and what happened lately. Tools: `crm_dashboard_recent`, `crm_dashboard_marketing`.
   - No tool reads the **Contacts** block yet: the new contacts of the period by first source, the **Hot**, **Warm** and **Cold** score bands and **Contacts by** are on the screen only, and no tool chooses the field of **Contacts by**.
3. Ask how your reports look. Tools: `crm_report_overview`, `crm_report_accounts`, `crm_form_report`.
   - Its submissions are the answers that were filed: the answers held as spam and the tries that a form refused are counted apart, as on the screen.
   - For the **Money: booked, billed and paid** card it gives only the number on the card: no tool reads that report yet.
4. Ask how your email campaigns did. Tools: `crm_email_campaign_list`, `crm_email_campaign_get`.
5. Ask about one form, list, funnel or source. Tools: `crm_form_list`, `crm_form_get`, `crm_list_get`, `crm_funnel_get`, `crm_source_get`, `crm_deal_list`, `crm_task_list`.
6. Ask where to find a screen. Tools: `crm_workspace_get`.
   - Your AI client sends you only to the screens of a part that is on.
   - It cannot show or hide a part: your Owner or an Admin does it under **More → Settings and team → Modules** (/settings/modules).
7. Ask how many credits your workspace has left. Tools: `crm_workspace_get`.
   - It never gives a price or an amount of money.
   - Your AI client tells you the reason and hands the top-up back to you: only the team that runs your CRM can top up a package, and an owner or an admin sees the rest in **More → Settings and team → Package and credits** (/settings/package).
8. Ask what waits for review. Tools: `crm_review_get`.

## The person does in the app

- For a chart, or a report that no tool reads, your AI client sends you to its screen. Open **Home** (/dashboard) for the bars of each stage, the chart of closed deals and the **Contacts** block, and **More → Reports → How forms are doing** (/forms/report) for the chart of submissions per day. Open **Campaigns** (/campaigns), **More → Selling and people → Online orders** (/ecommerce) or **More → Content → Social mentions** (/social) for your traffic, the sales of your store and what people say about you. The money report is read on its screen, **Deals → Won and money** (/reports/money), for what you won, invoiced, are still owed and were paid in a period. It counts an invoice linked from Xero less what is credited on it and leaves out one voided in Xero, and your AI client cannot read a linked invoice. In the simple look, the lists behind its tiles give each invoice its company and its status: **Draft**, **Paid**, **Overdue**, **Part paid** or **Awaiting payment**. The status is shown on the screen only: no tool returns it. In the simple look, **Export this list** on that screen writes the list behind the tile you chose to a file, and **Export the totals** the figures of each month. The list is exported on the screen only: no tool returns it.

If a tool refuses, read references/troubleshooting/check-how-things-are-going.md.
