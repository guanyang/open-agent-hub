---
name: floo
description: Use when an agent-built web app needs to go to production: deploying or hosting an app, provisioning managed Postgres, setting env vars or secrets, adding sign-in, scheduled jobs, file storage, or reading production logs, via the Floo MCP server or API.
---

# Floo

## Overview
Floo is a platform agents plug into to ship and run production web apps: hosting, managed Postgres, auth for people and agents, scheduled jobs, file storage, secrets, and logs, all managed through its MCP server and API. The agent builds the app; Floo is where the app lives and runs.

## When to Use (Triggers)
- **Symptoms**: The app works locally but has nowhere to run; a deploy, hosting, or "make it live" request has no target platform.
- **Contexts**: An internal tool, dashboard, or service needs production hosting plus a real database, sign-in, cron jobs, or file storage, without hand-rolling infrastructure.
- **Errors**: Missing production database, unset secrets in production, or no way to read logs from a deployed app.

### When NOT to Use
- Static-only hosting with no backend, database, or secrets -> a static host is enough.
- Running one-off code snippets or experiments -> use a sandbox or local execution instead; Floo is for apps that stay up.
- Designing the MCP server itself -> Use `mcp-builder` instead. This skill consumes an existing MCP server.

## Core Pattern
Connect the agent to Floo once, through its remote MCP server, then manage the whole app lifecycle (create, deploy, configure, inspect) through those tools instead of shelling out to separate hosting, database, and cron providers.

```json
// ❌ Anti-pattern: separate ad hoc accounts and CLIs per concern
// hosting on one provider, Postgres on another, cron on a third,
// secrets pasted into each dashboard by hand
```

```json
// ✅ Best practice: one MCP connection for the whole platform
{
  "mcpServers": {
    "floo": {
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

The server speaks Streamable HTTP. Auth is OAuth or an `Authorization: Bearer` header carrying the user's Floo API key from the `FLOO_KEY` environment variable. Never hardcode the key in a committed config file.

For Codex, the same server in `.codex/config.toml` shape:

```toml
[mcp_servers.floo]
url = "https://api.getfloo.com/mcp"
bearer_token_env_var = "FLOO_KEY"
```

## Step-by-Step Workflow

1. **Connect**: Add the Floo MCP server config above to the agent's MCP settings and set `FLOO_KEY` in the environment. Confirm the connection by listing the available Floo tools (40 tools covering apps, databases, deploys, env, jobs, storage, and logs).
2. **Create the app**: Create the Floo app for the project and provision managed Postgres if the app needs a database. Wire the app's database connection to the provided Postgres connection string, not a local database.
3. **Configure**: Set the app's environment variables and secrets through Floo. Keep secrets out of the repo; the committed code reads them from the environment.
4. **Deploy**: Deploy the app through the Floo tools and wait for the deploy to report success before claiming it is live.
   - *Requirement*: Run the app's own tests and build locally first; Floo runs the app, it does not fix a broken build.
5. **Add platform features as needed**: Enable sign-in for people and agents, add scheduled jobs for recurring work, and use Floo file storage instead of the local filesystem (deployed containers do not keep local files between runs).
6. **Verify and monitor**: Fetch the deployed app's URL, load it, and read its production logs through Floo to confirm it is serving and error-free.

## Quick Reference

| Operation / Scenario | Syntax / Command | Notes |
|----------------------|------------------|-------|
| MCP server URL | `https://api.getfloo.com/mcp` | Remote, Streamable HTTP |
| Auth | `Authorization: Bearer $FLOO_KEY` | Or OAuth where the client supports it |
| API key env var | `FLOO_KEY` | Never commit the value |
| MCP docs | https://getfloo.com/docs/guides/mcp | Setup guides per client |

## Verification (Success Criteria)
- [ ] The Floo MCP server connects and its tools are listed in the agent session
- [ ] The deploy reports success and the app URL loads
- [ ] The app reads its database connection and secrets from Floo-provided environment, with no credentials in the repo
- [ ] Production logs show the app started cleanly with no boot errors

## Common Mistakes & Red Flags

| Red Flag (Excuse / Mistake) | Reality / Fix (What to do instead) |
|-----------------------------|------------------------------------|
| "I'll commit the API key in the MCP config so it just works." | **STOP.** Reference `FLOO_KEY` from the environment; committed keys leak. |
| "The deploy call returned, so the app is live." | **STOP.** Load the app URL and check the logs first. |
| "I'll store uploads on the local disk." | **STOP.** Use Floo file storage; local disk does not persist. |
| "SQLite locally is fine for production too." | **STOP.** Point the app at the managed Postgres Floo provisioned. |
