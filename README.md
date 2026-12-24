# PostSyncer Plugin

Schedule, publish, and analyze social media posts from Claude Code, Claude Cowork, Cursor, Codex, Gemini CLI, Grok Build, Grok Bot and Hermes Agent, and answer the comments, mentions, reviews and direct messages they bring in, across **14 platforms**: X (Twitter), Instagram, Facebook, LinkedIn, TikTok, YouTube, Threads, Bluesky, Mastodon, Pinterest, Telegram, Google Business Profile, Slack, and Discord.

The plugin bundles the official **PostSyncer MCP server** (`https://postsyncer.com/mcp`) plus a skill that teaches Claude the full PostSyncer workflow: workspaces, their settings and brand voice, connected accounts, posts (publish now / schedule / draft / repeat / evergreen / batch videos), threads, first comments and scheduled follow-up comments, approvals and client sign-off, connect links, media library and brand watermarks, saved snippets and hashtag groups, UTM presets and short links, campaigns, labels, comments, Google reviews, the Inbox (comments, mentions, Google reviews and direct messages in one list), Comment to DM automations, webhooks, performance analytics, client reports and video retention, the team, notifications, blog-to-social feeds and products.

## Install

From the Claude plugin directory:

```bash
claude plugin install postsyncer
```

Or directly from this repo:

```bash
claude plugin marketplace add PostSyncer/claude-plugin
claude plugin install postsyncer@postsyncer
```

### Cursor

Clone this repo into `~/.cursor/plugins/local/postsyncer` and run **Developer: Reload Window**. The manifest lives in `.cursor-plugin/plugin.json`.

To add only the MCP server, open this one-click link in your browser. It opens Cursor's install screen with PostSyncer filled in:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=PostSyncer&config=eyJ1cmwiOiJodHRwczovL3Bvc3RzeW5jZXIuY29tL21jcCJ9
```

### Codex

```bash
codex plugin marketplace add PostSyncer/claude-plugin
```

The Codex manifest lives in `.codex-plugin/plugin.json`. PostSyncer is also in the [plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6a632759aaf08191bf66f22649ac22cd) that ChatGPT and Codex share.

### Gemini CLI

```bash
gemini extensions install https://github.com/PostSyncer/claude-plugin
```

### Any MCP client

Point your client at `https://postsyncer.com/mcp` (Streamable HTTP). The server is published in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.PostSyncer/postsyncer`.

### Grok Build

Pending in the [xAI plugin marketplace](https://github.com/xai-org/plugin-marketplace) (`postsyncer`). The Claude-format manifest in `.claude-plugin/plugin.json` is used as-is.

### Grok Bot

In the Grok Bot desktop app, open **Connect apps** and choose **Add a custom connector** at the bottom. Name it `PostSyncer`, pick **Remote HTTPS**, paste `https://postsyncer.com/mcp` as the **Server URL** and choose **Add plugin**. When Grok Bot asks you to authorize PostSyncer, approve it in your browser. If sign-in doesn't finish, choose **Reconnect**.

### Hermes Agent

Add the MCP server, then the skill from this repo:

```bash
hermes mcp add postsyncer --url https://postsyncer.com/mcp --auth oauth
hermes skills install PostSyncer/claude-plugin/skills/postsyncer
```

Hermes prints a sign-in link and opens it in your browser when it can. If sign-in doesn't finish, run `hermes mcp login postsyncer`.

## Authenticate

Sign in with OAuth: run `/mcp` inside Claude Code, select `postsyncer`, and click authenticate. You log in to PostSyncer once in the browser, and Claude stores and refreshes the session for you.

## Try it

- *"List my connected social accounts"*
- *"Schedule a post to LinkedIn and X for tomorrow at 9am announcing our new feature"*
- *"Upload these product shots and draft an Instagram carousel with the link in a first comment"*
- *"How did last week's posts perform across all my workspaces?"*
- *"Repeat this post every Monday for a month"*
- *"Invite sam@example.com to my workspace as a Content Creator"*
- *"Show me the posts waiting for my approval"*
- *"Go through my inbox and draft replies to what needs an answer"*
- *"Set up a Comment to DM automation for my launch post, and keep it off until I check it"*

## What's included

| Component | Description |
|---|---|
| MCP server | Remote HTTP server at `postsyncer.com/mcp` with PostSyncer's API v1 actions as tools |
| `postsyncer` skill | Workflow guidance: brand voice first, discovery, media prep and watermarks, posting rules, threads, first comments and scheduled follow-ups, scheduling, repeats, evergreen recycling, batch videos, approvals and client sign-off, connect links, snippets, UTM presets and short links, comments, Google reviews, the Inbox, Comment to DM automations, webhooks, analytics and client reports, the team, plans |

## AI features

A few tools pass your request to an AI model that writes the answer. These models are PostSyncer's, not the Claude you are chatting with: PostSyncer runs them on its own account, with Anthropic as its main provider.

- `analyze-twitter-post`: an AI model answers your question about a public X post and its replies.
- `analyze-video`: an AI model watches a video and returns its transcript, on-screen text, scenes and an answer to your question.
- `update-post-comment-moderation`: with AI checks switched on, an AI model reads a post's new comments and judges them against your rules, AI slop and bot spam included.
- `draft-inbox-reply` and `draft-inbox-replies`: write a draft reply to a comment, mention or review in the Inbox. A draft waits in PostSyncer for a person to send; it is never sent on its own.
- `list-inbox` and `get-inbox-item`: on paid plans, each item comes with the tags (question, lead, complaint, praise, spam) an AI model gave it.
- `get-brand`: the brand profile and the weekly learnings it returns are written by an AI model.
- `create-blog-source` and `update-blog-source`: a blog feed's posts are written from each new article by an AI model, from the workspace owner's AI credits, on paid plans.

## What the tools can change

Many tools only read. These change things in PostSyncer or on your social accounts. The server and the skill tell Claude to confirm with you before publishing right away, sending a public reply or a direct message, turning on an automation, or deleting.

- **Publish and schedule:** `create-post`, `update-post` and `batch-schedule-videos` publish or schedule posts on your connected accounts. `recycle-evergreen-post` clones and queues an evergreen post. `approve-post` publishes or schedules a post that waits for approval, and `override-approval` sends one on without the approval it waits for. `put-back-account-posts` puts a reconnected account back on its scheduled posts.
- **Approvals:** `reject-post` sends a waiting post back to its writer, who is emailed the reason. `change-post-reviewers` and `send-post-back-for-team-check` ask the people they name to check a post. `send-post-to-client`, `send-post-back-to-client` and `resend-client-review-link` email a client. `withdraw-approval-request` takes a waiting post back to a draft. `add-client-reviewer`, `update-client-reviewer` and `remove-client-reviewer` add a client who signs posts off from a review link, turn their link off or on, or remove them. `accept-comment-suggestion` changes a post's words as a team comment suggested, `dismiss-comment-suggestion` closes a suggestion, and `resolve-comment` resolves a team thread.
- **Post in public:** `create-comment`, answering a comment from the network, posts a reply there. `reply-to-review` posts a public reply to a Google review and replaces any earlier one. `update-post-auto-plug` posts a follow-up reply once a post reaches a number you set. `update-post-scheduled-comments` schedules delayed follow-up comments under a post.
- **Inbox:** `reply-to-mention` posts a public reply from the account someone mentioned, and `reply-to-message` sends a direct message to the person who wrote to you. `update-inbox-item` marks an item done or opens it again, gives it to a teammate or saves a draft reply, `mark-inbox-done` marks many done at once, and `add-inbox-note` adds a note only your team reads. `draft-inbox-reply` and `draft-inbox-replies` write drafts that wait for a person to send.
- **Automations:** `create-automation` and `update-automation` set up a Comment to DM automation and turn it on or off. While it is on, it sends a direct message to people who comment a word you picked, and can reply under their comment.
- **Hide and delete:** `hide-comment` hides a comment on its network. Each `delete-*` tool removes what it names for good: posts, media, folders, labels, campaigns, snippets, comments, review replies, webhooks, workspaces (with their posts, accounts and analytics), API keys, notification channels, blog feeds, products, contacts, contact notes, contact lists, automations (with their people lists), client analytics reports, UTM presets and short links. `delete-account` disconnects a social account, and `remove-team-member` takes someone out of a workspace or cancels an invitation.
- **Comments, brand and settings:** `update-post-comment-moderation` sets rules that hide, delete or flag comments. `update-post-contact-collection` adds a post's commenters to a contact list. `update-post-evergreen` turns evergreen recycling on or off for a post. `update-account-defaults` sets the settings an account's new posts start from (including closing CTA text). `update-watermark-settings` and `apply-watermark` configure and stamp a workspace brand watermark onto media. `update-brand` and the other `update-*` tools change what they name.
- **Access and outside addresses:** `create-account-connect-link` makes a link where someone connects social accounts to your workspace without a PostSyncer login, and `revoke-account-connect-link` takes one back. `create-analytics-report` and `update-analytics-report` manage shareable read-only client analytics links. `create-short-link`, `shorten-post-links`, `create-utm-preset` and `update-utm-preset` build tracked `postsyncer.com/l/{code}` links and UTM presets. `create-webhook`, `update-webhook` and `test-webhook` send events to an https address you choose. `create-media-upload-link` makes an upload page (below).
- **Team:** `invite-team-member` emails an invitation to the address you give; the membership, and an account for an address with none, come only when they accept. `update-team-member` changes a role, or emails the invitation again. A role change or a removal that leaves a waiting post with nobody who can approve it asks the workspace's approvers instead.
- **Workspaces:** `create-workspace` makes a workspace you own. `update-workspace-settings` changes its name, time zone, posting times and what new posts start with.
- **Notifications:** `create-notification-connect-link` makes a link to connect Slack, Discord or Telegram. `create-notification-destination` sends the workspace's notifications to a Slack channel, and `test-notification-destination` sends a test message there. `delete-notification-destination` stops them; PostSyncer's Discord webhook then leaves the channel and its bot leaves a Telegram group.
- **Blog feeds:** `create-blog-source` turns a blog's new articles into posts on the accounts you pick, saved as drafts or scheduled on their own (`DAILY` or `AUTO_QUEUE`).
- **Contacts, products and your profile:** `update-contact` and `update-contact-lists` change the team's notes and lists, `merge-contacts` joins two contacts who are the same person, `create-product` and `update-product` change the products posts can promote, and `update-profile` changes your name.

## Network and permissions

This plugin ships no scripts, hooks, or local binaries. Its only component besides the skill file is a remote MCP server. These are the addresses it uses:

| Endpoint | Purpose |
|---|---|
| `https://postsyncer.com/mcp` | The PostSyncer MCP server (Streamable HTTP). All tool calls go here. |
| `https://postsyncer.com/oauth/*` | OAuth 2.0 sign-in. |
| `https://app.postsyncer.com/upload/*` | An upload link's page, made by the `create-media-upload-link` tool for a file Claude can't pass to PostSyncer. The user opens it in their browser and picks the files to add to their PostSyncer media library. It needs no PostSyncer sign-in, only uploads, and works for 1 hour and up to 10 files. `*` is the link's code. |
| `https://postsyncer.com/api/media-upload-links/*/files` | Where an upload link takes files. Only in an app that can run commands, like Claude Code, the skill may send the file the user chose here with `curl`, instead of the user opening the page. The file goes to the user's PostSyncer media library and nowhere else. It needs no PostSyncer sign-in; `*` is the link's code. |

Sign-in is OAuth only. The MCP server only accesses the PostSyncer workspaces the signed-in account can see.

Privacy policy: https://postsyncer.com/privacy-policy

## Links

- Website: https://postsyncer.com
- Docs: https://postsyncer.com/docs
- Support: support@postsyncer.com

## License

MIT
