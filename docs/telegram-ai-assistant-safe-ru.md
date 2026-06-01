# Как безопасно подключить Telegram к локальному AI-ассистенту

Эта инструкция описывает практический подход для людей, которые используют Telegram как рабочий контекст и хотят подключить его к локальному AI-ассистенту, Codex или coding agent.

Главная идея: Telegram можно читать как источник контекста, но агенту не нужно давать unrestricted доступ к отправке сообщений, секретам, личным чатам и полной истории.

## Проблема

В Telegram часто остаются задачи, решения, договоренности, ссылки, файлы и статусы. AI-ассистенту полезно видеть этот контекст, иначе он работает вслепую.

Но прямое подключение Telegram к агенту опасно:

- готовые MCP-интеграции могут открывать слишком широкие tools;
- агент может получить возможность отправлять, редактировать или удалять сообщения;
- личные и рабочие чаты легко смешать;
- полный history dump быстро превращается в небезопасный prompt stuffing;
- secrets, session files и raw exports легко случайно закоммитить.

Безопасный путь: сначала сделать узкий read-only слой, который читает только выбранные чаты и превращает их в компактный локальный контекст.

## Принципы

1. **Read-only first.** Первый MVP только читает. Нет отправки, редактирования, удаления, управления группами или контактами.
2. **Allowlist first.** Индексируются только явно выбранные рабочие чаты.
3. **Local first.** SQLite, session files и generated context лежат локально.
4. **No secrets in Git.** API hash, session files, tokens, базы, raw exports и attachments не попадают в репозиторий.
5. **No full-history prompt stuffing.** Агенту нужен компактный context layer, а не вся история Telegram.
6. **Source references.** Любое резюме, задача или вывод должны ссылаться на источник: chat, date, message ID или локальный source ID.
7. **No auto-send.** Ответы можно готовить как drafts, но отправка только после ручного подтверждения.

## Рекомендуемая архитектура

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

### Компоненты

**Telegram access layer**

Узкий adapter поверх MTProto, например на Telethon. В MVP он должен уметь только:

- list selected chats;
- read messages;
- sync recent history;
- store attachment metadata;
- close connection.

В public interface read-only клиента не должно быть методов для send, edit, delete, contacts, groups, profile, admin actions или raw arbitrary Telegram calls.

**Scope filter**

Минимальная модель:

- `selection_mode: allowlist`;
- `include_archive: false`;
- `allowlist_chat_ids`;
- `blacklist_chat_ids`.

Даже если Telegram folder filtering доступен, allowlist проще проверять и безопаснее объяснять.

**Local SQLite index**

Хранит нормализованные chats, messages и metadata. Для MVP достаточно обычного полнотекстового поиска и ограниченных выборок. Vector search можно добавить позже, когда read-only контур уже безопасен.

**Compact Markdown / Obsidian context**

Вместо raw history создавайте generated notes:

- `Telegram Context/_index.md`;
- one note per selected chat;
- daily notes;
- review queue для task candidates.

Важно: generated blocks должны обновляться без удаления пользовательского текста.

**Draft queue and approval**

Это не часть read-only MVP. Когда появится отправка, поток должен быть таким:

```text
draft -> pending_review -> approved -> countdown -> sent
```

Запрещенный поток:

```text
draft -> sent
```

## Почему не Bot API

Telegram Bot API работает для bot accounts. Он не дает обычному пользователю безопасный способ читать все свои user chats как Telegram client.

Для client-level доступа обычно нужен MTProto client, например Telethon или TDLib. Это мощнее, поэтому scope и permissions нужно ограничивать на своей стороне.

## Почему не готовый Telegram MCP напрямую

Готовый Telegram MCP может быть удобным, но часто проблема не в чтении, а в поверхности доступа. Если server exposes tools вроде отправки сообщений, редактирования, удаления, работы с группами, контактами или raw API, лучше не давать их агенту напрямую.

Более безопасная схема:

```text
broad Telegram library
  -> your narrow read-only adapter
  -> local index
  -> limited assistant commands
```

Если когда-нибудь нужна отправка, она должна идти через отдельный send gateway с kill switch, approval token, blacklist, rate limits и audit log.

## Заметки для России и похожих окружений

Перед публикацией или настройкой проверьте текущую доступность Telegram developer endpoints:

- `my.telegram.org` может открываться нестабильно;
- иногда нужен VPN или proxy;
- авторизация может идти через QR login или код в Telegram app;
- session file нельзя хранить в публичном репозитории, shared folder или скриншотах;
- не публикуйте phone number, API ID/hash, реальные chat IDs и названия рабочих чатов.

Это не юридическая консультация. Сетевой и правовой контекст может меняться, поэтому проверяйте актуальные правила сами.

## Minimal safe setup

Пример `.env` без реальных значений:

```env
TELEGRAM_API_ID=123456
TELEGRAM_API_HASH=replace_me
TELEGRAM_SESSION_PATH=/home/you/.local/share/telegram-ai-assistant/work.session
```

Пример `config.yaml`:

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

## Core commands

Имена модулей ниже условные. Замените их на названия своего проекта.

Initialize local DB:

```bash
PYTHONPATH=app/backend ./.venv/bin/python -m telegram_ai_assistant.cli init-db \
  --db ./data/app.sqlite
```

Sync last N days read-only:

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

Важно: `extract-task-candidates` должен создавать review queue, а не автоматически создавать реальные задачи.

## Safety checklist

- [ ] Session files are outside repo.
- [ ] `.env`, `*.session`, SQLite DB, raw exports, attachments and logs are gitignored.
- [ ] Default mode is read-only.
- [ ] No send/edit/delete code path is exposed to the assistant in MVP.
- [ ] Allowlist is explicit.
- [ ] Archive is excluded by default.
- [ ] Search results are capped.
- [ ] Generated Markdown updates generated blocks only.
- [ ] Every generated task or summary keeps source references.
- [ ] Public docs and screenshots do not reveal private chats, chat IDs, tokens, phone numbers or company secrets.

## Что можно добавить позже

- semantic summaries across chats, meetings, tasks and decisions;
- system-wide work digest;
- reply draft queue;
- desktop approval app;
- send gateway with kill switch, approval token, blacklist, rate limits and audit log;
- per-chat style memory.

## Публикационный чеклист

Перед публикацией:

- [ ] поискать реальные имена компаний, чатов и людей;
- [ ] поискать абсолютные пути с именем пользователя;
- [ ] поискать API keys, hashes, tokens, phone numbers;
- [ ] проверить, что SQLite DB, raw exports, attachments и logs не попали в repo;
- [ ] проверить, что текст не предлагает дать агенту unrestricted Telegram write tools;
- [ ] дать прочитать человеку, который не знает ваш внутренний контекст.
