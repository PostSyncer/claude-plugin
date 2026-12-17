# PostSyncer Plugin

Schedule, publish, and analyze social media posts from Claude across 14 platforms: X (Twitter), Instagram, Facebook, LinkedIn, TikTok, YouTube, Threads, Bluesky, Mastodon, Pinterest, Telegram, Google Business Profile, Slack, and Discord.

The plugin bundles the official PostSyncer remote MCP server plus a skill that teaches Claude the full PostSyncer workflow: workspaces, brand voice, connected accounts, posts (publish now, schedule, draft, repeat, evergreen, batch videos), threads, first comments and scheduled follow-up comments, approvals and client sign-off, connect links, media library and brand watermarks, saved snippets and hashtag groups, UTM presets and short links, campaigns, labels, comments, Google reviews, webhooks, performance analytics, client reports and video retention, the team, notifications, blog-to-social feeds, and products.

## Authenticate

Sign in with OAuth through the PostSyncer connector in Claude. You log in to PostSyncer once in the browser, and Claude stores and refreshes the session for you.

## Try it

- "List my connected social accounts"
- "Schedule a post to LinkedIn and X for tomorrow at 9am announcing our new feature"
- "Draft an Instagram carousel with the link in a first comment"
- "How did last week's posts perform across all my workspaces?"
- "Repeat this post every Monday for a month"
- "Show me the posts waiting for my approval"

## What's included

- **PostSyncer MCP server**: remote HTTP MCP server exposing PostSyncer's API v1 actions as tools (172 today).
- **PostSyncer skill**: workflow guidance covering brand voice, account discovery, media library, posting rules, threads, first comments, scheduling, repeats, evergreen recycling, batch videos, approvals and client sign-off, connect links, snippets, UTM presets, short links, comments, Google reviews, webhooks, analytics, client reports, team management, and plan limits.

## AI features

A few tools pass your request to an AI model that writes the answer. These models are PostSyncer's, not the Claude you are chatting with: PostSyncer runs them on its own account, with Anthropic as its main provider.

- `analyze-twitter-post`: answers a question about a public X post and its replies.
- `analyze-video`: watches a video and returns its transcript, on-screen text, scenes, and an answer to your question.
- `update-post-comment-moderation`: with AI checks switched on, reads a post's new comments and evaluates them against your rules.
- `get-brand`: returns a workspace's brand profile and weekly learnings.
- `create-blog-source` and `update-blog-source`: generates draft or scheduled posts from new blog articles on paid plans.

## Permissions and safety

This plugin ships no scripts, hooks, or local binaries. Its only component besides the skill file is the remote PostSyncer MCP server using OAuth 2.0 sign-in, scoped to the workspaces your signed-in account can access. Most tools are read-only; tools that publish immediately, email people, or delete data ask for your confirmation first.

## License

MIT
