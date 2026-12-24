# PostSyncer Plugin

Schedule, publish, and analyze social media posts from Claude, and answer the comments, mentions, reviews and direct messages they bring in, across 14 platforms: X (Twitter), Instagram, Facebook, LinkedIn, TikTok, YouTube, Threads, Bluesky, Mastodon, Pinterest, Telegram, Google Business Profile, Slack, and Discord.

The plugin bundles the official PostSyncer remote MCP server plus a skill that teaches Claude the full PostSyncer workflow: workspaces, brand voice, connected accounts, posts (publish now, schedule, draft, repeat, evergreen, batch videos), threads, first comments and scheduled follow-up comments, approvals and client sign-off, connect links, media library and brand watermarks, saved snippets and hashtag groups, UTM presets and short links, campaigns, labels, comments, Google reviews, the Inbox (comments, mentions, Google reviews and direct messages in one list), Comment to DM automations, webhooks, performance analytics, client reports and video retention, the team, notifications, blog-to-social feeds, and products.

## Authenticate

Sign in with OAuth through the PostSyncer connector in Claude. You log in to PostSyncer once in the browser, and Claude stores and refreshes the session for you.

## Try it

- "List my connected social accounts"
- "Schedule a post to LinkedIn and X for tomorrow at 9am announcing our new feature"
- "Draft an Instagram carousel with the link in a first comment"
- "How did last week's posts perform across all my workspaces?"
- "Repeat this post every Monday for a month"
- "Show me the posts waiting for my approval"
- "Go through my inbox and draft replies to what needs an answer"
- "Set up a Comment to DM automation for my launch post, and keep it off until I check it"

## What's included

- **PostSyncer MCP server**: remote HTTP MCP server exposing PostSyncer's API v1 actions as tools.
- **PostSyncer skill**: workflow guidance covering brand voice, account discovery, media library, posting rules, threads, first comments, scheduling, repeats, evergreen recycling, batch videos, approvals and client sign-off, connect links, snippets, UTM presets, short links, comments, Google reviews, the Inbox, Comment to DM automations, webhooks, analytics, client reports, team management, and plan limits.

## AI features

A few tools pass your request to an AI model that writes the answer. These models are PostSyncer's, not the Claude you are chatting with: PostSyncer runs them on its own account, with Anthropic as its main provider.

- `analyze-twitter-post`: answers a question about a public X post and its replies.
- `analyze-video`: watches a video and returns its transcript, on-screen text, scenes, and an answer to your question.
- `draft-inbox-reply` and `draft-inbox-replies`: write a draft reply to a comment, mention or review in the Inbox. A draft waits in PostSyncer for a person to send; it is never sent on its own.
- `list-inbox` and `get-inbox-item`: on paid plans, each item comes with the tags (question, lead, complaint, praise, spam) an AI model gave it.
- `update-post-comment-moderation`: with AI checks switched on, reads a post's new comments and evaluates them against your rules.
- `get-brand`: returns a workspace's brand profile and weekly learnings.
- `create-blog-source` and `update-blog-source`: generates draft or scheduled posts from new blog articles on paid plans.

## Permissions and safety

This plugin ships no scripts, hooks, or local binaries. Its only component besides the skill file is the remote PostSyncer MCP server using OAuth 2.0 sign-in, scoped to the workspaces your signed-in account can access. Many tools only read data. Tools that publish immediately, send a public reply or a direct message, turn on an automation, email people, or delete data ask for your confirmation first.

## License

MIT
