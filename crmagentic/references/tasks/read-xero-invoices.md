# Read Xero invoices and payments

From the user guide: Xero invoices and payments with your AI client; Xero invoices and payments.

You ask your AI client about a Xero invoice, a bill or a payment. No tool reads Xero, so your AI client finds the customer in the CRM and hands the Xero part back to you, on the **Xero** (/settings/xero) screen of the CRM.

## Before you start

- Connect your AI client.
- A **read only** key is enough.
- Only an owner or an admin can open the **Xero** (/settings/xero) screen.
- Never give your AI client a Xero password, a code from a Xero sign-in or any other secret.

## AI does through MCP

1. Ask about the customer in the CRM. Tools: `crm_company_list`, `crm_contact_list`, `crm_deal_list`.
   - Your AI client can only search by the customer's name.
   - An invoice an owner or an admin linked from Xero to a deal is never in an answer to your AI client, so it sends you to the deal's **Invoices** card in the app.

## The person does in the app

- Ask about an invoice, a bill or a payment in Xero. No tool reads Xero, so your AI client tells you that it cannot read it. It sends you to **More → Connected accounts → Xero** (/settings/xero), where an owner or an admin reads the sales invoices and the payments on each one.
- Read the invoice in the app. On the **Xero** (/settings/xero) screen, select **Refresh from Xero** under **Sales invoices**, then **Payments** on the row of the invoice. The steps are in Xero invoices and payments.
- Connect Xero in the app, never in the chat. When the **Xero** (/settings/xero) screen says **Not connected** or **Reconnect needed**, select **Connect Xero** or **Reconnect Xero** yourself and sign in at Xero. Your AI client never asks for your Xero sign-in, and it never agrees to Xero's access for you.

### Xero invoices and payments
1. Open **More → Connected accounts → Xero** (/settings/xero).
2. Select **Connect Xero**.
3. Back in the CRM, choose the same organisation and select **Use this organisation**.
4. Under **Sales invoices**, select **Read page 1 from Xero**.
5. Read the line above the table.
6. Select **Payments** on the row of an invoice.
7. Select **Read payments from Xero**.

If a tool refuses, read references/troubleshooting/read-xero-invoices.md.

## Advice

- No tool reads or writes Xero. Never say that you read a Xero invoice, a bill or a payment, and never guess an amount, a status or a date: hand the read to the person in **More → Connected accounts → Xero** (/settings/xero).
- That screen reads one organisation's sales invoices, their payments and their credits, for an owner or an admin. It reads no supplier bills, and nothing in the CRM writes to Xero. When the person asks you to create, change, approve, send or pay an invoice or a bill, say so and send them to Xero.
- Never ask for a Xero password, a sign-in code, a client id or a client secret, and never use one that the person pastes. Tell them not to share it. Connecting Xero is a sign-in at Xero that an owner or an admin does on that screen. When the page says that Xero is not set up, the team that runs their CRM sets it up.
- A Xero invoice is not linked to a contact, a company or a deal. Find the customer by name with `crm_company_list` or `crm_contact_list`, and tell the person that the match is by name only.
