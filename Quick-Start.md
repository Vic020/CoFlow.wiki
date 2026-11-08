# Quick start

[English](Quick-Start) · [简体中文](Quick-Start-zh-CN)

Current release 0.4.3 · Skill 1.4.0.

## Try CoFlow

Open the [public demo](https://vic020.github.io/CoFlow/) with no sign-in — it runs on synthetic data only — or run the local sample-data mode with Node.js 24 and Go 1.25:

```sh
npm ci
npm run dev:demo
```

In a second terminal, run `npm run dev`, then open `http://127.0.0.1:3000/`. Public demo data resets on refresh; local demo data stays on your own machine and never calls a real API.

## Use a real team

Follow the [deployment guide](https://github.com/Vic020/CoFlow/blob/main/docs/DEPLOYMENT.md) or [development guide](https://github.com/Vic020/CoFlow/blob/main/docs/DEVELOPMENT.md) for PostgreSQL-backed team mode.

1. The instance operator configures `COFLOW_BOOTSTRAP_TOKEN` and privately shares the one-time initialization URL: `https://coflow.example.com/?token=<setup-token>`.
2. Enter the team name, your team nickname, email, and a password of at least 8 characters. Missing or invalid setup tokens cannot initialize an instance.
3. Use the team menu to switch teams or create another team, with its own nickname.
4. In **Team settings → Invitations**, enter a member’s email and share the generated link privately. The page identifies the inviter and expected email suffix.

Invitation links are single-use and expire after 7 days. Invitations are shared manually; automatic invitation emails and password recovery are not available. Existing accounts join using their existing password.

After upgrading to 0.4.3, open **Collaboration guide** in the sidebar for static Docs and the bundled Skill viewer. **Calendar** adds Progress, Schedule and Gantt views; the **AI assistant** button on the right edge opens the panel. Model and web-service configuration lives under the account menu's Personal AI settings, while workspace settings keep shared configuration. See the [complete guide](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md).
