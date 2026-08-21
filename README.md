# Meta Ads API + MCP

This repo wires up [`meta-ads-mcp`](https://github.com/pipeboard-co/meta-ads-mcp) — a Model
Context Protocol server for the Meta Marketing API — so Claude Code can create, manage, and
analyze Facebook/Instagram ad campaigns directly from a session in this repo.

The server is declared in [`.mcp.json`](./.mcp.json) as a project-scoped MCP server. Claude Code
picks it up automatically when you open a session in this repo, once the auth token below is set.

## 1. Get Meta Ads API access

You need a Meta ad account you can manage (`act_XXXXXXXXX`) and API credentials with
`ads_management` permission. The simplest path is via Pipeboard, which handles the Meta OAuth
flow and token refresh for you (no need to create your own Meta Developer App):

1. Go to https://pipeboard.co and sign up.
2. Connect your Meta (Facebook) account and grant access to the ad account(s) you want to manage.
3. Generate an API token at https://pipeboard.co/api-tokens.

**Alternative (no Pipeboard):** create your own app at https://developers.facebook.com/apps,
add the Marketing API product, request `ads_management` + `ads_read` permissions, and generate a
long-lived access token for it. See the
[meta-ads-mcp local installation notes](https://github.com/pipeboard-co/meta-ads-mcp) for the
env vars this path uses instead of `PIPEBOARD_API_TOKEN`.

## 2. Set the token

Export the token in your shell before starting a session (Claude Code substitutes
`${PIPEBOARD_API_TOKEN}` in `.mcp.json` from your environment):

```bash
export PIPEBOARD_API_TOKEN="your-token-here"
```

Don't commit the token itself — only the `${PIPEBOARD_API_TOKEN}` placeholder belongs in
`.mcp.json`.

## 3. Requirements

- [`uv`](https://docs.astral.sh/uv/) installed, so `uvx` is on your `PATH` (`.mcp.json` runs the
  server via `uvx meta-ads-mcp`, which fetches/runs it without a separate `pip install` step).

## 4. Verify

Start Claude Code in this repo and run `/mcp` — `meta-ads` should show as connected. Ask it
something like "list my Meta ad accounts" to confirm the token works.

Available tools cover campaigns, ad sets, ads, creatives (image upload), targeting search,
budget scheduling, and performance insights. New campaigns are created paused by default.
