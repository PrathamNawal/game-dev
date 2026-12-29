# Phase 0: test on a second account

Goal: a second account installs the plugin and calls the dummy tool on a phone.

## Before testing (owner, once)

1. Deploy the Worker. In the Cloudflare dashboard, under Workers & Pages, create an application from the private `detective-server` repository. The Worker name must be `detective-server`. Or run `npx wrangler login && npm run deploy` in that repository.
2. Put the deployed address, ending in `/mcp`, into `plugins/detective/.mcp.json`.
3. Merge to the repository's default branch.

## Test (second account)

Do steps 1–3 in a browser on a computer, at claude.ai.

1. Open Customize > Plugins, then Add > Add marketplace.
2. Enter `PrathamNawal/game-dev`.
3. Add the `detective` plugin.
4. On the plugin's page, check Connectors. If `detective` is not connected, connect it.
5. On the phone, with the same account, open a new chat and send: `Start a detective case`.

Pass: the reply shows "Detective server connected" and a server time.

## Record

| Step | Worked? | Extra taps or prompts |
|---|---|---|
| Add marketplace | | |
| Add plugin | | |
| Connect connector | | |
| Skill starts on the phone | | |
| Tool permission prompt on the phone | | |
