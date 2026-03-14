# NanoClaw

Personal Claude assistant. See [README.md](README.md) for philosophy and setup. See [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) for architecture decisions.

## Quick Context

Single Node.js process with skill-based channel system. Channels (WhatsApp, Telegram, Slack, Discord, Gmail) are skills that self-register at startup. Messages route to Claude Agent SDK running in Docker containers. Each group has isolated filesystem and memory.

**Core principle:** Small enough to understand completely. Security via OS-level container isolation. Built for one user — customization means code changes.

## Architecture

```
Channel (WhatsApp/Telegram/etc)
  → onMessage() → SQLite
    → main loop polls DB
      → GroupQueue (concurrency limited)
        → container-runner spawns Docker
          → agent-runner reads stdin (ContainerInput JSON)
            → Claude Agent SDK processes prompt
              → stdout (markers) + IPC files
                → ipc.ts watches, processes commands
                  → router.ts formats + sends reply
```

## Key Files

| File | Purpose |
|------|---------|
| `src/index.ts` | Main orchestrator: startup, message loop, agent invocation, graceful shutdown |
| `src/db.ts` | SQLite: messages, chats, groups, sessions, tasks, task_run_logs |
| `src/container-runner.ts` | Spawns Docker containers, builds volume mounts, writes snapshots |
| `src/container-runtime.ts` | Docker binary detection, host resolution, mount arg builders |
| `src/ipc.ts` | IPC file watcher: processes task/message files written by agents |
| `src/group-queue.ts` | Message queue with concurrency limits, buffering, exponential backoff retry |
| `src/task-scheduler.ts` | Cron/interval task execution, next-run computation |
| `src/credential-proxy.ts` | HTTP proxy that injects API credentials (never passed to containers) |
| `src/router.ts` | Message formatting (XML for agent) and outbound channel routing |
| `src/config.ts` | Trigger pattern, paths, timeouts, concurrency limits |
| `src/types.ts` | Core TypeScript interfaces: Channel, NewMessage, RegisteredGroup, ContainerInput/Output |
| `src/mount-security.ts` | Container mount allowlist validation, path traversal prevention |
| `src/sender-allowlist.ts` | Per-chat sender filtering (allow/deny, trigger-only or drop mode) |
| `src/group-folder.ts` | Group folder path validation (alphanumeric, no reserved names) |
| `src/channels/registry.ts` | Channel self-registration factory pattern |
| `src/env.ts` | .env file parser without polluting process.env |
| `src/logger.ts` | Pino structured logging with uncaught exception handling |
| `src/timezone.ts` | UTC to local time conversion via Intl API |
| `groups/{name}/CLAUDE.md` | Per-group memory (isolated per container, not exposed cross-group) |
| `container/agent-runner/src/index.ts` | Agent SDK wrapper: stdin→Claude→stdout, IPC polling |
| `container/agent-runner/src/ipc-mcp-stdio.ts` | MCP server exposing send_message, create_task, register_group tools |
| `container/skills/agent-browser.md` | Browser automation tool (available to all agents via Bash) |

## Database Schema (SQLite)

| Table | Key Columns |
|-------|-------------|
| `messages` | id, chat_jid, sender, content, timestamp, is_from_me |
| `chats` | jid, name, last_message_time, channel, is_group |
| `registered_groups` | folder, trigger, isMain, channel |
| `sessions` | group_folder, session_id (Claude Agent SDK session continuity) |
| `scheduled_tasks` | id, group_folder, prompt, schedule_type, cron_expression/interval_ms, next_run, status |
| `task_run_logs` | task_id, started_at, duration_ms, status, result, error |
| `router_state` | key, value (last_timestamp for message cursor) |

## Message Flow

1. Channel `onMessage()` → stored in SQLite
2. Main loop polls (`POLL_INTERVAL=2s`) for new messages
3. Trigger check (unless main group) — requires `@AssistantName` mention
4. Sender allowlist check — drop mode or trigger-only filtering
5. `GroupQueue.enqueue()` — respects `MAX_CONCURRENT_CONTAINERS`
6. `container-runner.runContainerAgent()` — spawns Docker with isolated mounts
7. Agent receives `ContainerInput` JSON via stdin (messages in XML format)
8. Agent writes output between `---NANOCLAW_OUTPUT_START---` / `---NANOCLAW_OUTPUT_END---` markers
9. Router strips `<internal>` tags, sends reply via channel
10. IPC watcher processes any task/message files written during run

## Container Architecture

**Docker image:** Node.js 22-slim + Chromium + `claude-code` CLI

**Mounts per container:**
- `/workspace/group` — group folder (read-write)
- `/workspace/global` — shared global folder
- `/workspace/extra` — whitelisted additional mounts
- `/workspace/ipc/` — IPC communication directory
- `/workspace/project` — project source (main group only, read-only)

**ContainerInput JSON (stdin):**
```typescript
{
  messages: FormattedMessage[],  // XML-formatted conversation
  systemPrompt: string,
  groupFolder: string,
  sessionId?: string,            // for session continuity
  isScheduledTask?: boolean,
  extraMounts?: MountSpec[]
}
```

**Agent IPC tools** (via MCP server in container):
- `send_message` — send message to a group/chat
- `create_task` — schedule a new task
- `register_group` — register a new group with trigger

## Security Model

**Container isolation:** Runs as non-root `node` user. Filesystem limited to group folder + allowlisted mounts.

**Credential isolation:** Secrets never passed to containers. `credential-proxy.ts` runs on docker bridge, intercepts HTTPS requests, injects real API keys. Container's `.env` is mounted as `/dev/null`.

**Mount allowlist:** `~/.config/nanoclaw/mount-allowlist.json` (outside project = tamper-proof). Blocks `.ssh`, `.gnupg`, `.docker`, `.env`, credentials, etc.

**Sender allowlist:** `~/.config/nanoclaw/sender-allowlist.json`. Per-chat rules: allow/deny senders, trigger-only or drop-mode.

**Path traversal:** `group-folder.ts` validates folder names — alphanumeric only, no reserved names (`..`, `.`, `global`, `main`).

## Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ASSISTANT_NAME` | `Andy` | Trigger word prefix |
| `CONTAINER_TIMEOUT` | `30` min | Agent execution timeout |
| `MAX_CONCURRENT_CONTAINERS` | `5` | Global concurrency limit |
| `MAX_CONTAINERS_PER_GROUP` | `1` | Per-group concurrency |
| `IDLE_TIMEOUT` | `30` min | Container idle timeout |
| `CREDENTIAL_PROXY_PORT` | `3001` | Credential injection proxy port |
| `POLL_INTERVAL` | `2000` ms | Message polling interval |
| `SCHEDULER_POLL_INTERVAL` | `60000` ms | Task scheduler poll interval |
| `TZ` | system | Timezone for cron/scheduled tasks |

## Skills

| Skill | When to Use |
|-------|-------------|
| `/setup` | First-time installation, authentication, service configuration |
| `/customize` | Adding channels, integrations, changing behavior |
| `/debug` | Container issues, logs, troubleshooting |
| `/update-nanoclaw` | Bring upstream NanoClaw updates into a customized install |
| `/qodo-pr-resolver` | Fetch and fix Qodo PR review issues interactively or in batch |
| `/get-qodo-rules` | Load org- and repo-level coding rules from Qodo before code tasks |

## Development

Run commands directly—don't tell the user to run them.

```bash
npm run dev          # Run with hot reload (tsx)
npm run build        # Compile TypeScript → dist/
npm test             # Run Vitest unit tests
./container/build.sh # Rebuild agent container Docker image
```

**TypeScript conventions:**
- Target: ES2022, Module: NodeNext, strict mode
- Output: `dist/` from `src/`
- Every major component has a corresponding `*.test.ts` using Vitest
- Prefer dependency injection for testability (pass db, logger as args)

**Channel development:** Channels are external git forks merged into the repo. They self-register by importing into `src/channels/index.ts`. Each implements the `Channel` interface from `src/types.ts`.

Service management:
```bash
# macOS (launchd)
launchctl load ~/Library/LaunchAgents/com.nanoclaw.plist
launchctl unload ~/Library/LaunchAgents/com.nanoclaw.plist
launchctl kickstart -k gui/$(id -u)/com.nanoclaw  # restart

# Linux (systemd)
systemctl --user start nanoclaw
systemctl --user stop nanoclaw
systemctl --user restart nanoclaw
```

## Troubleshooting

**WhatsApp not connecting after upgrade:** WhatsApp is now a separate channel fork, not bundled in core. Run `/add-whatsapp` (or `git remote add whatsapp https://github.com/qwibitai/nanoclaw-whatsapp.git && git fetch whatsapp main && (git merge whatsapp/main || { git checkout --theirs package-lock.json && git add package-lock.json && git merge --continue; }) && npm run build`) to install it. Existing auth credentials and groups are preserved.

**Container build cache:** The container buildkit caches the build context aggressively. `--no-cache` alone does NOT invalidate COPY steps — the builder's volume retains stale files. To force a truly clean rebuild, prune the builder then re-run `./container/build.sh`.

**Session continuity:** Claude Agent SDK session IDs are stored per group folder in the `sessions` table. If conversation context seems lost, check `sessions` table and optionally clear the row to start a fresh session.

**IPC not processing:** The IPC watcher polls `/data/ipc/{groupFolder}/messages/` and `/data/ipc/{groupFolder}/tasks/`. If agent commands are silently dropped, check that the IPC directory exists and the watcher (`ipc.ts`) is running. Check logs with `systemctl --user status nanoclaw` or `npm run dev`.
