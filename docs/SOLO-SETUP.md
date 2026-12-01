# Using this fork with Claude Code

This fork is for one job: keep coding when Claude Code hits its usage limit
mid-task, by routing it to free models from other providers until the limit
resets.

## Read this first

- **It is not Claude.** FreeLLMAPI answers Claude Code's requests with free
  models from other providers (Groq, Google, Mistral, OpenRouter and others).
  Model names like `claude-opus-*` in the dashboard are just labels that map
  to those free models. Expect weaker results on hard tasks.
- **Your prompts and code go to those providers.** Many free tiers let the
  provider use what you send to improve their models. Check each provider's
  terms before adding its key. Don't send client records, customer details,
  API keys or anything covered by the Privacy Act 1988.
- **Keep reviews on Claude.** Use free models for drafting and routine code.
  Run anything that must be right (brand and compliance reviews, security
  checks, anything you will publish) on Claude itself.

## Set it up

1. Run the router on a computer, with Docker or the desktop app. See
   [Quick start](../README.md#quick-start). The dashboard is at
   http://localhost:3001.
2. On the **Keys** page, add free provider keys and copy your unified API key.

## Use it with Claude Code

**Recommended: one session at a time.** This leaves your Claude Code settings
untouched. The CLI also strips your Anthropic credentials from the session, so
they never reach the router.

```bash
npx freellmapi launch --url http://localhost:3001 --api-key <unified-key>
```

**Permanent: rewrite your settings.** Every Claude Code session then goes
through the router until you undo it. Preview first:

```bash
npx freellmapi setup-claude --url http://localhost:3001 --api-key <unified-key> --dry-run
npx freellmapi setup-claude --url http://localhost:3001 --api-key <unified-key>
```

It backs up the file it changes next to the original, named
`settings.json.backup-<timestamp>-<id>`.

## Undo the permanent setup

Copy the backup back over `~/.claude/settings.json`, or delete the
`ANTHROPIC_BASE_URL` line from its `env` block. If Claude Code still routes to
the router, check for `ANTHROPIC_BASE_URL` in your shell environment and in
`.claude/settings.json` or `.claude/settings.local.json` in the project.
