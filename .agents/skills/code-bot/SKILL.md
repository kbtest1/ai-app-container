---
name: code-bot
description: Use when you change or review the Slack Bolt bot in this repository, or when you install, run, or check it.
---

# Slack Bolt bot

`app.js` is the entry point. It starts a Bolt `App` with `socketMode: true` and
replies `Hey there <@user>!` to a message whose text contains `hello`
(case-sensitive).

## Install and run

Use Node.js 22, from the image in `.devcontainer/devcontainer.json`.

```bash
npm install
SLACK_BOT_TOKEN=xoxb-... \
SLACK_APP_TOKEN=xapp-... \
node app.js
```

- `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` are required. The app token needs the
  `connections:write` scope.
- `app.js` also passes `SLACK_SIGNING_SECRET`, but Socket Mode does not verify
  signatures, so you do not need it.
- `PORT` is optional and has no effect. Its default is the fallback on the
  `port` option in `app.js`; Bolt uses the port only for an OAuth flow that
  this app does not have.

## Check a change

1. `node --check app.js` checks the syntax and needs no credentials.
2. With valid `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN`, `node app.js` must print
   `⚡️ Bolt app is running!` and stay running. Without `SLACK_APP_TOKEN`,
   startup stops with `AppInitializationError`; that error only proves that the
   code loads.
3. Send a message that contains `hello` in a channel where the bot is
   installed. The bot must reply `Hey there <@user>!`. If `app.js` calls
   `app.start()` more than once, each connection answers, so one message gets
   several identical replies; that is the duplicate in Known code problems, not
   a second handler. This step also needs the Slack app to subscribe to
   `message.channels`, or to `message.im` for DMs.

There are no tests. `npm test` prints `Error: no test specified` and exits 1 by
design. Do not cite it as a passing check.

## Known code problems

If `app.js` calls `app.start()` more than once, each extra call opens another
Socket Mode connection. Keep one call, and fix a duplicate only when the task
is about that code.

The `main` field in `package.json` does not control `node app.js`: if `main`
names a file other than `app.js`, `node app.js` still runs `app.js`.
