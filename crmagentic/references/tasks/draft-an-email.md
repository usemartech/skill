# Draft an email

From the user guide: Write an email with your AI client; Draft a campaign with your AI client; Sources and the content calendar with your AI client; Email templates; Send a campaign.

You ask your AI client to draft or change an email template, see it the way a recipient gets it, and send yourself a test. Your AI client works on the same template you open in the email designer. You send the campaign from the app. You ask your AI client to make a campaign from a ready-made set, or a draft email campaign from a template and a list, change it, undo a change, test the subject, and put a draft in the trash. You publish, schedule and send from the app. You ask your AI client to keep your sources and to plan your content calendar. A source is a UTM campaign that a visit, a contact or a deal comes from, the same one you open in **Campaigns and sources**. A calendar entry is a planned email, blog post or social post on the **Content calendar**.

## Before you start

- Connect your AI client with a **read + write** key.
- Inside the app, the AI assistant writes templates too, from **Write with AI** on **Email templates** and its panel in the designer.
- Your AI client needs a **read + write** key.
- Have the email template ready.
- Have the list of contacts ready.
- Your AI client needs a **read + write** key.

## AI does through MCP

1. Ask to see a template as a recipient gets it. Tools: `crm_email_template_list`, `crm_email_template_render`.
   - Your AI client can ask it for only the templates your team shares, or for only the ones made for one email, such as the email's own copy of a template.
2. Ask for a new template. Tools: `crm_email_template_create`, `crm_email_template_block_catalog`, `crm_field_list`, `crm_email_template_patch`, `crm_email_template_set_design`, `crm_custom_block_create`.
   - Your AI client cannot put a new email, or a part of one, in an **HTML** block.
   - If it tries, `crm_email_template_patch` or `crm_email_template_set_design` refuses the change, saves nothing, and tells it to build that part from the blocks in the catalogue.
3. Ask for a footer or a header that names your business. Tools: `crm_workspace_get`.
4. Ask for changes. Tools: `crm_email_template_patch`, `crm_email_template_get`, `crm_email_template_get_design`, `crm_email_template_set_design`, `crm_email_template_update`.
5. Ask for a test. Tools: `crm_email_template_send_test`.
6. Ask your AI client to tidy up. Tools: `crm_email_template_move`, `crm_email_template_archive`, `crm_email_template_restore`.
7. Ask your AI client to keep the folders of the template library. Tools: `crm_email_template_folder_list`, `crm_email_template_folder_create`, `crm_email_template_folder_rename`, `crm_email_template_folder_move`, `crm_email_template_folder_remove`.
   - `crm_email_template_folder_remove` removes a folder only when it is empty, and your AI client can make it again with the same name.
8. Ask your AI client to undo a change. Tools: `crm_email_template_list_revisions`, `crm_email_template_restore_revision`.
9. Give the four answers. Tools: `crm_source_sets`.
10. Ask for the campaign. Tools: `crm_source_plan`.
11. Ask how it stands. Tools: `crm_source_overview`.
12. Ask to add or take out an item. Tools: `crm_source_attach`, `crm_source_take_out`.
13. Ask what campaigns you have. Tools: `crm_email_campaign_list`, `crm_email_campaign_get`.
14. Ask for a new draft. Tools: `crm_email_campaign_create`.
   - The list must be a list of contacts that is yours or shared with your team.
15. Ask for a change. Tools: `crm_email_campaign_update`.
16. Undo a change. Tools: `crm_email_campaign_restore_values`.
17. Set up an A/B test of the subject. Tools: `crm_email_campaign_create_ab_test`.
   - Variant A has the subject of the template, so the subject of variant B must be different.
   - You cannot remove a test from a draft, so to undo it, your AI client puts the draft in the trash.
18. Ask your AI client to remove a draft that you do not need. Tools: `crm_email_campaign_archive`, `crm_email_campaign_restore`.
19. If your workspace has review on, ask your AI client to send the draft campaign for review. Tools: `crm_review_request`, `crm_review_get`, `crm_review_withdraw`.
   - Your AI client never approves: a person with **Approve content** approves it in the app.
20. Ask for a source. Tools: `crm_source_create`, `crm_source_list`, `crm_source_get`.
21. Ask for a change. Tools: `crm_source_update`, `crm_source_restore_values`.
22. Ask for a calendar entry. Tools: `crm_calendar_entry_create`, `crm_calendar_entry_list`, `crm_calendar_entry_get`.
23. Move or change an entry. Tools: `crm_calendar_entry_update`, `crm_calendar_entry_restore_values`.
24. Ask your AI client to remove what you do not need. Tools: `crm_source_archive`, `crm_calendar_entry_archive`, `crm_source_restore`, `crm_calendar_entry_restore`.

Worked example (render-a-template): `crm_email_template_list` → `crm_email_template_render`.

Example request: *Show me the welcome email the way a new contact gets it.*
Example request: *Plan a spring open day campaign for the Webinar guests list, 40 sign-ups, first set.*
Example request: *Make a source Spring webinar for utm_campaign spring-webinar from the newsletter, from 1 to 31 March.*

## The person does in the app

### Email templates
1. Select **More → Content → Email designs** (/marketing/templates).
2. Select **New template**.
3. When you leave the designer, you are on the template's page.
4. Check the **Ready to send** card.
5. Check the preview on the right.
6. Under **Send a test**, enter an address in **Send to** and select **Send test** to get one copy of the email.

### Send a campaign
1. Select **Emails → Your emails** (/marketing/campaigns).
2. Select **New campaign**.
3. Select **Create campaign**.
4. Check **Set up the campaign**.
5. Select **Send campaign**.

If a tool refuses, read references/troubleshooting/draft-an-email.md.
