# Discord server layout

## Category: START HERE
- #rules-and-links   (pin: repo, Vercel, Render, Supabase, Figma, deck)
- #announcements

## Category: TEAM
- #general
- #standup           (each person posts: done / next / blocked)
- #decisions         (short log; copy important ones to docs/)

## Category: BUILD
- #frontend
- #backend-ai
- #qa-bugs
- #deploys           (GitHub + Vercel webhook feed)

## Category: PITCH
- #pitch-and-demo
- #resources

## Voice
- Build room
- Demo rehearsal

## Roles
Lead, Frontend, Backend/AI, QA/Docs

## GitHub -> Discord notifications
Channel settings -> Integrations -> Webhooks -> copy URL.
GitHub repo -> Settings -> Webhooks -> Add webhook:
Payload URL = <discord-webhook-url>/github, content type application/json,
events: pushes, pull requests, issues.
Do the same for #deploys with Vercel (Project -> Settings -> Git/Webhooks).
