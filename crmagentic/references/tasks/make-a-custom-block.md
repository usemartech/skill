# Make a custom block

From the user guide: Make a custom block with your AI client; Custom blocks.

You ask your AI client to make a custom block for your emails or your landing pages when no block in the designer fits a part, such as an agenda, a price list or a timeline. The block is kept in your workspace, shows in the designer under **Custom**, and your AI client and your team use it again.

## Before you start

- Connect your AI client with a **read + write** key.
- An email custom block needs a key that can edit email templates, and a page custom block a key that can edit landing pages.

## AI does through MCP

1. Ask your AI client which custom blocks you have. Tools: `crm_custom_block_list`, `crm_custom_block_get`, `crm_email_template_block_catalog`.
2. Ask for a new block when no block fits. Tools: `crm_custom_block_create`.
   - `crm_custom_block_create` makes it from the email blocks: rows with columns, text, images and buttons, never an **HTML** block.
3. For a landing page, `crm_custom_block_create` with kind **PAGE** makes one of two shapes: Tools: `crm_custom_block_create`, `crm_page_block_catalog`.
   - Markup with nothing left, or a field on the wrong part, is refused and nothing is saved.
4. Ask your AI client to use it in an email. Tools: `crm_email_template_patch`.
5. Ask your AI client to use a page block on a landing page. Tools: `crm_page_patch`, `crm_page_set_design`.
6. Ask your AI client to rebuild a block of a landing page when no setting, layout or colour of it gives the look you want, such as buttons with an outline and no fill. Tools: `crm_page_block_catalog`, `crm_custom_block_create`, `crm_page_patch`, `crm_page_restore_revision`.
7. Ask for a change. Tools: `crm_custom_block_update`.
8. Ask your AI client to take a block out of use. Tools: `crm_custom_block_archive`, `crm_custom_block_restore`.

Example request: *Which custom blocks do we have for emails?*

## The person does in the app

### Custom blocks — **More → Content → Saved blocks** (/marketing/custom-blocks), **Pages and forms → Landing pages** (/marketing/pages)
1. Open an email in the designer.
2. In **Content**, find the group **Custom**.
3. Drag the custom block onto the email, to the place you want it, or select it to add it after the selected block.
4. To use a custom block on a landing page, open the page in the designer.
5. Select the custom block on the page.
6. To look after your custom blocks, in **Email templates**, select **Custom blocks**.
7. To rename a block, select **Rename**, type the new name and select **Save name**.
8. To take a block out of the designer, select **Archive**.

If a tool refuses, read references/troubleshooting/make-a-custom-block.md.
