# Wunderite for Claude

Connect Claude to your Wunderite account to review agency Risk Profiles and Risk Data, work on forms, prepare submissions and signature packets, and see your assigned tasks. Access is limited by your Wunderite account, agency settings, and the permissions you approve when connecting. Claude asks for your confirmation before every change.

This plugin is built for licensed insurance agency staff working in Wunderite. It is not for consumers.

## Setup

1. Install the plugin from the Claude directory.
2. Connect Wunderite from the plugin's Connectors tab and sign in with your Wunderite account (OAuth).
3. MCP access must be enabled for your Wunderite account. See the [setup guide](https://support.wunderite.com/en/articles/17706523-connect-ai-apps-to-wunderite-using-mcp).

## What this plugin contains

The plugin has no code of its own. It contains one skill with instructions for working in Wunderite, two slash commands, and one remote MCP server, `https://app.wunderite.com/mcp`, operated by Wunderite. Your requests and the Wunderite records Claude reads or changes travel only between Claude and that server, using your own Wunderite sign-in. The plugin sends data nowhere else and runs nothing on your computer.

## What Claude can do in Wunderite

- **Read:** your identity and permissions, Risk Profiles, Risk Data schedules, forms, submissions, signature packets, and your assigned tasks.
- **Change, after you confirm:** create, update or delete Risk Profiles and Risk Data; add, copy, fill in, attach files to or complete forms; create, update, close or reopen submissions; and prepare or delete draft signature packets.
- **Contact other people, after you confirm:** assign forms or Risk Data to collaborators, with an email to them only if you choose; send a reviewed signature packet to its signers; and create a signing link for a packet. Completing a form can also start Wunderite's own signature preparation and notifications, so Claude checks for this before you confirm.

Some changes cannot be undone from Claude, such as deleting a record or sending an email. Claude shows exactly what will change, and who will be contacted, before it asks you to confirm. Wunderite's own permissions still apply.

## Human review and AI disclosure

Insurance is a high-risk area under Anthropic's Usage Policy, so the plugin keeps a licensed person in charge:

- Claude does not underwrite, price, decide claims, or make coverage or renewal decisions. It reads records, organizes information, and prepares drafts for an agent.
- Anything meant for a customer, carrier or signer, such as a form answer, an email or a signature packet, is prepared for the agent to review and approve before it is sent or finalized.
- When AI-assisted content reaches a customer, your agency is responsible for telling them that AI was used, as Anthropic's Usage Policy and your local rules require.

## Try

- `/my-tasks` shows your tasks, nearest due date first.
- `/risk-profile Acme Co` summarizes a Risk Profile.
- "Brief me on the Acme Co Risk Profile before my client meeting."
- "Find the missing information in this submission."
- "Walk me through the unanswered questions on this application."

## Troubleshooting

- **Wunderite tools don't appear:** connect Wunderite from the plugin's Connectors tab and finish signing in.
- **Access is not enabled:** MCP access is turned off for your account or agency. Ask your Wunderite administrator to enable it.
- **A permission is missing:** disconnect and reconnect Wunderite, then approve the permission you need. Asking Claude "What permissions does my Wunderite connection have?" shows what is granted.
- **You can't see a record:** Claude can only reach records your Wunderite account can open.
- **A write limit is reached:** Wunderite limits how many Risk Profiles you can change per hour through Claude. Wait and try again.
- **Sign-in expired:** reconnect Wunderite from the Connectors tab.

For anything else, contact [Wunderite support](https://support.wunderite.com/).

## License

Proprietary. Copyright (c) 2026 Wunderite, Inc. All rights reserved. See [LICENSE](LICENSE).

## Links

- [Privacy](https://wunderite.com/privacy-policy/) · [Terms](https://wunderite.com/terms/) · [Support](https://support.wunderite.com/)
