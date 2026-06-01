# How to Connect Telegram to a Local AI Assistant Safely

This guide describes a practical way to use selected Telegram chats as context for a local AI assistant, Codex, Claude Code, or another coding agent without giving that agent unrestricted access to your Telegram account.

It puts extra emphasis on the most confusing setup blocker: obtaining Telegram API `api_id` and `api_hash` from `my.telegram.org` when the application form returns only the vague `ERROR` message without explaining why.

The key idea: let the assistant read scoped work context, but do not expose direct write, edit, delete, contact, group, admin, or raw Telegram tools.

![Preview of my.telegram.org showing the vague ERROR alert while creating a Telegram application](../assets/my-telegram-org-error-preview.png)

## If You Are Stuck At `my.telegram.org says ERROR`

For many builders, this is the hardest part of connecting Telegram to an AI assistant. Before architecture, SQLite, Obsidian, Codex, or Claude Code, you first need `api_id` and `api_hash`, and `my.telegram.org` may respond with only:

```text
ERROR
```

The guide includes a dedicated troubleshooting section for:

- `my.telegram.org says ERROR`;
- `ERROR` when creating a Telegram App;
- getting Telegram API `api_id` and `api_hash`;
- VPN/proxy issues and phone-number-country vs IP-country mismatch;
- temporary `hosts` workaround for `my.telegram.org`;
- why you should not automate repeated POST requests to `/apps/create`.

## The Problem

Telegram often contains real work context: decisions, tasks, agreements, links, files, and status updates. An AI assistant can be much more useful when it can retrieve that context.

Direct access is risky:

- ready-made MCP servers may expose broad Telegram tools;
- an agent may be able to send, edit, or delete messages;
- personal chats and work chats can be mixed accidentally;
- dumping full chat history into prompts is unsafe and inefficient;
- API hashes, session files, raw exports, and local databases can leak through Git or screenshots.

The safer path is to build a narrow read-only layer first.

The pattern is not tied to one tool. You can use it with OpenAI Codex, Claude Code, Cursor, Cline, Roo Code, Aider, Continue, Gemini CLI, OpenCode, GitHub Copilot-style agents, and Obsidian or Markdown workflows.

## Design Principles

1. **Read-only first.** The first version reads only. No sending, editing, deleting, group management, contacts, or profile changes.
2. **Allowlist first.** Index only explicitly selected work chats.
3. **Local first.** Keep SQLite, session files, and generated context local.
4. **No secrets in Git.** Never commit API hashes, session files, tokens, databases, raw exports, attachments, or logs.
5. **No full-history prompt stuffing.** Give the assistant compact context, not the entire Telegram history.
6. **Source references.** Summaries, tasks, and conclusions should point back to chat, date, message ID, or local source ID.
7. **No auto-send.** The assistant may draft replies later, but sending requires explicit human approval.

## Recommended Architecture

```text
Telegram work account
  -> Telethon / MTProto read-only adapter
  -> scope filter: allowlist + blacklist + archive exclusion
  -> SQLite: chats, messages, attachment metadata
  -> compact Markdown / Obsidian context
  -> AI assistant search and summarization
  -> optional draft queue
  -> manual approval before send
```

### Telegram access layer

Use a narrow adapter over MTProto, for example with Telethon. In the read-only MVP it should expose only:

- list selected chats;
- read messages;
- sync recent history;
- store attachment metadata;
- close the connection.

The public assistant-facing contract should not include methods for sending, editing, deleting, contacts, groups, profile changes, admin actions, or arbitrary raw Telegram calls.

### Scope filter

Use conservative defaults:

```yaml
telegram:
  selection_mode: allowlist
  include_archive: false
  allowlist_chat_ids: []
  blacklist_chat_ids: []
```

Even if folder filtering is available, an explicit allowlist is easier to audit.

### Local SQLite index

Store normalized chats, messages, and attachment metadata locally. Start with simple full-text or keyword search and capped result sets. Add vector search only after the read-only layer is safe.

### Compact Markdown / Obsidian context

Do not feed raw Telegram history directly into prompts. Generate a compact context layer instead:

- `Telegram Context/_index.md`;
- one note per selected chat;
- daily notes;
- task candidate review queue.

Generated Markdown should update generated blocks only and preserve user-written text.

### Draft queue and approval

This belongs after the read-only MVP. If you add sending later, the flow should be:

```text
draft -> pending_review -> approved -> countdown -> sent
```

This flow should never be allowed:

```text
draft -> sent
```

## Why Not Bot API

Telegram Bot API is for bot accounts. It is not a safe general solution for reading a user's personal account chats like a normal Telegram client.

For client-level access you usually need MTProto, using a library such as Telethon or TDLib. That power is exactly why your own scope and permission boundaries matter.

## Why Not A Broad Telegram MCP Directly

A ready-made Telegram MCP server can be useful, but broad tool exposure is the risk. If a server exposes message sending, editing, deleting, group management, contact management, profile changes, or raw API calls, do not give those tools directly to an autonomous assistant.

A safer pattern is:

```text
broad Telegram library
  -> your narrow read-only adapter
  -> local index
  -> limited assistant commands
```

If sending is added later, put it behind a dedicated send gateway with a kill switch, approval token, blacklist, rate limits, and audit log.

## Notes For Russia And Similar Environments

Before setup or publication, verify the current availability of Telegram developer endpoints:

- `my.telegram.org` may be unstable from some networks;
- a VPN or proxy may help open the site, but it may also break application creation if the VPN country does not match the Telegram phone number country;
- login may require a QR flow or a code in the Telegram app;
- session files should not be stored in public repositories, shared folders, or screenshots;
- do not publish phone numbers, API ID/hash, real chat IDs, or real work chat names.

This is not legal advice. Network and regulatory conditions change, so verify the current situation yourself.

## Troubleshooting: `my.telegram.org says ERROR` When Creating A Telegram App

To read user chats through an MTProto client such as Telethon or TDLib, you need `api_id` and `api_hash`. The official path is to sign in at `my.telegram.org`, open `API development tools`, and create an application.

In practice, users in Russia and similar network environments often do not get a useful validation message. They only see:

```text
my.telegram.org says ERROR
```

or simply:

```text
ERROR
```

This is confusing because the issue is usually not Telethon, Codex, Claude Code, Python, or your assistant code. The problem often happens earlier: while creating the Telegram application and obtaining `api_id/api_hash`.

Public articles and support threads point to several recurring causes:

- VPN is enabled and the VPN country does not match the Telegram phone number country;
- browser extensions, AdBlock, VPN extensions, stale cookies, or cache interfere with the form;
- `App title` and `Short name` contain spaces, underscores, special characters, or an unusual format;
- the description is too short or the fields look low-quality;
- Telegram temporarily rate-limits the account after repeated attempts;
- `my.telegram.org` is affected by DNS blocking while the HTTPS endpoint itself may still work.

A practical checklist specifically for `my.telegram.org ERROR`:

1. Try a clean browser or incognito mode with extensions disabled.
2. Use simple Latin-only `App title` and `Short name`, for example `WorkAssistant`.
3. Add a real 1-2 sentence description and a normal URL such as `https://example.com`.
4. If you use a Russian phone number, test without a foreign VPN: Telegram may reject application creation when IP country and phone number country do not match.
5. If `my.telegram.org` does not open without VPN, review the community `hosts` workaround only if you understand how to revert it.
6. After obtaining `api_id` and `api_hash`, remove temporary workarounds and keep secrets outside Git.

One community workaround often mentioned is a temporary `hosts` entry:

```text
149.154.167.220 my.telegram.org
```

Important caveats:

- this is not an official Telegram method;
- the IP address can change;
- remove the entry after obtaining `api_id` and `api_hash`;
- do not automate repeated POST requests to `/apps/create`: that can make rate limiting or anti-abuse checks worse;
- never publish your `api_id`, `api_hash`, phone number, or session file.

Useful references:

- [Telegram: Creating your Telegram Application](https://core.telegram.org/api/obtaining_api_id)
- [Habr: getting api_id from Russia without VPN](https://habr.com/ru/sandbox/284878/)
- [Habr: my.telegram.org ERROR guide](https://habr.com/ru/articles/923168/)
- [GitHub discussion: API ID and API hash from Russian IP](https://github.com/Flowseal/zapret-discord-youtube/discussions/11494)
- [Stack Overflow: my.telegram.org sends an ERROR](https://stackoverflow.com/questions/68965496/my-telegram-org-sends-an-error-when-i-want-to-create-an-api-id-hash-in-api-devel)

## Minimal Safe Setup

Example `.env` with fake values:

```env
TELEGRAM_API_ID=123456
TELEGRAM_API_HASH=replace_me
TELEGRAM_SESSION_PATH=/home/you/.local/share/telegram-ai-assistant/work.session
```

Example `config.yaml`:

```yaml
telegram:
  selection_mode: allowlist
  include_archive: false
  initial_history_days: 7
  allowlist_chat_ids:
    - "CHAT_ID_1"
    - "GROUP_CHAT_ID_1"
  blacklist_chat_ids: []

obsidian:
  root_folder: "Telegram Context"

security:
  pause_all_sending: true

privacy:
  llm_context_mode: "summary_only"
```

## Core Commands

The module name below is a placeholder. Replace it with your own project package.

Initialize local DB:

```bash
PYTHONPATH=app/backend ./.venv/bin/python -m telegram_ai_assistant.cli init-db \
  --db ./data/app.sqlite
```

Sync the last N days in read-only mode:

```bash
PYTHONPATH=app/backend ./.venv/bin/python -m telegram_ai_assistant.cli sync-last-days \
  --db ./data/app.sqlite \
  --env-file ./.env \
  --config ./config.yaml \
  --days 2
```

Build compact notes:

```bash
PYTHONPATH=app/backend ./.venv/bin/python -m telegram_ai_assistant.cli build-context-notes \
  --db ./data/app.sqlite \
  --obsidian-root "./Telegram Context" \
  --recent-limit 8
```

Extract task candidates for human review:

```bash
PYTHONPATH=app/backend ./.venv/bin/python -m telegram_ai_assistant.cli extract-task-candidates \
  --db ./data/app.sqlite \
  --obsidian-root "./Telegram Context" \
  --existing-tasks-root "./Tasks" \
  --limit 200
```

The task candidate command should create a review queue, not real tasks automatically.

## Safety Checklist

- [ ] Session files are outside the repository.
- [ ] `.env`, `*.session`, SQLite DB, raw exports, attachments, and logs are gitignored.
- [ ] Default mode is read-only.
- [ ] No send/edit/delete code path is exposed to the assistant in the MVP.
- [ ] The allowlist is explicit.
- [ ] Archived chats are excluded by default.
- [ ] Search results are capped.
- [ ] Generated Markdown updates generated blocks only.
- [ ] Every generated task or summary keeps source references.
- [ ] Public docs and screenshots do not reveal private chats, chat IDs, tokens, phone numbers, or company secrets.

## Future Work

- semantic summaries across chats, meetings, tasks, and decisions;
- a system-wide work digest;
- reply draft queue;
- desktop approval app;
- send gateway with kill switch, approval token, blacklist, rate limits, and audit log;
- per-chat style memory.

## Publication Checklist

Before publishing:

- [ ] scan for real company, chat, and person names;
- [ ] scan for absolute paths that include your username;
- [ ] scan for API keys, hashes, tokens, and phone numbers;
- [ ] verify that SQLite databases, raw exports, attachments, and logs are not included;
- [ ] verify that the text does not recommend unrestricted Telegram write tools;
- [ ] ask someone without your internal context to read it.
