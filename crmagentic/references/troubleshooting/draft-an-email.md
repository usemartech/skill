# If something goes wrong: Draft an email

What a refusal means, and what to do next. Tell the person what happened in plain words.

- **The render lists warnings.** They say what to fix. Ask your AI client to fix them and to render it again.
- **The test is refused.** Outgoing mail is not set up, or the address is not valid. Check the address, or ask your admin about outgoing mail.
- **Your AI client says the design changed since it read it.** Someone saved the template in the meantime. Ask your AI client to read it again and to patch only the blocks it needs.
- **Your AI client cannot find a template.** The template is archived. Ask your AI client to include archived templates and to restore it.
- **Your AI client says an HTML block was refused.** The change added an **HTML** block, or changed the code in one. Ask your AI client to build that part from the blocks in the catalogue.
- **A campaign is refused.** Only a draft changes or goes to the trash. Do the rest in **Email campaigns**.
- **A set is refused with not-allowed.** Only an admin's key can use a set. Ask an admin, or start with nothing and add the emails.
- **The set does not fit.** Each set fits some goals only. `crm_source_sets` lists the sets that fit the goal you chose.
- **Won deals is not offered as a goal.** `crm_source_sets` offers won deals only where your workspace shows **Deals and pipeline**. Your Owner or an Admin chooses which parts your workspace shows; your AI client cannot.
- **Your AI client says a campaign is held, or that the package has no credits left.** Nothing more goes out to contacts until the package is topped up and a person resumes the campaign. Your AI client cannot do either.
- **You want to know how many credits are left.** Ask your AI client: `crm_workspace_get` gives the credits left and the end date. An owner or an admin sees the rest in **More → Settings and team → Package and credits** (/settings/package); see Your package and credits.
