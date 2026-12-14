# Wunderite for Claude

Connect Claude to your Wunderite account to review and update agency risk profiles and risk data, fill in forms, manage submissions and signature packets, and see your assigned tasks. Its tools can also send email, share signing links, change collaborator access and delete records; see "What the server's tools can do" below. Access is limited by your Wunderite account, agency settings, and the permissions you approve when connecting. Actions that change records require your confirmation.

## Setup

Install the plugin, then sign in to Wunderite when prompted (OAuth). MCP access must be enabled for your Wunderite account. See the [setup guide](https://support.wunderite.com/en/articles/17706523-connect-ai-apps-to-wunderite-using-mcp).

## What this plugin connects to

This plugin contains no code. It adds one remote MCP server, `https://app.wunderite.com/mcp` (operated by Wunderite), plus instructions and two slash commands. When you use it, your requests and the Wunderite records Claude reads or changes travel between Claude and that server only, authenticated with your own Wunderite sign-in (OAuth). It does not send data anywhere else, read credentials from your machine, or run anything locally.

## What the server's tools can do

The Wunderite server gives Claude read tools and write tools. Claude asks for your confirmation before every write, and some writes cannot be undone from Claude.

**Read only (no changes):** `whoami`, `read-risk-profiles`, `read-risk-data`, `read-forms`, `read-submissions`, `read-signature-packets`, `my-tasks`.

**Send email to other people**
- `write-signature-packets` → `send`: sends a signature packet and, when you choose, emails every signer who has not signed yet (with optional reminders).
- `write-forms` → `assign`, `assign_questions`: assigns a form or questions to collaborators and, when you choose, emails them (with optional reminders).
- `write-risk-data` → `assign`: assigns Risk Data schedules to collaborators and, when you choose, emails them. Sent emails cannot be recalled.
- `write-forms` → `mark_complete`: completing a form can automatically prepare a signature packet and email signers, if your team has that turned on.

**Share and change access**
- `write-signature-packets` → `share_link`: creates a signing link that anyone you give it to can use to open the packet.
- `write-risk-data` → `assign` and `write-forms` → `assign`, `assign_questions`: give collaborators (including customers) access to view or manage those records.

**Delete or remove**
- `write-risk-profiles` → `delete`: deletes a Risk Profile together with its Risk Data, forms, submissions and signature packets.
- `write-risk-data` → `delete`: deletes Risk Data records.
- `write-signature-packets` → `delete`: deletes a draft signature packet.
- `write-forms` → `detach_file`: removes a file attached to a form.

**Create and change records**
- `write-risk-profiles` → `create`, `update`: create or edit Risk Profiles.
- `write-risk-data` → `create`, `update`: add or edit Risk Data records.
- `write-forms` → `add_to_profile`, `make_a_copy`, `fill_by_pdf_keys`, `autofill`, `overflow_add_child`, `upload_file`, `attach_files`, `mark_complete`: add, copy, fill in, attach files to or complete forms. Filling and autofill overwrite existing answers, including ones your customer entered.
- `write-submissions` → `create`, `update`, `add_items`: create or edit submissions, add forms and packets, and close or reopen them.
- `write-signature-packets` → `upload_file`, `create`, `add_files`: build draft signature packets.

**Payments:** none. No tool makes or takes payments.

Wunderite's own permissions still apply: Claude can only use the tools and records that your account, your agency settings and the permissions you approved when connecting allow.

## Try

- `/my-tasks` — your tasks, nearest due date first
- `/risk-profile Acme Co` — summarize a risk profile
- "What forms and submissions can I access?"

## License

Proprietary. Copyright (c) 2026 Wunderite, Inc. All rights reserved. See [LICENSE](LICENSE).

## Links

- [Privacy](https://wunderite.com/privacy-policy/) · [Terms](https://wunderite.com/terms/) · [Support](https://support.wunderite.com/)
