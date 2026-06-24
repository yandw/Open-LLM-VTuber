# Design: OpenClaw × Open-LLM-VTuber 集成

**Status:** Draft — awaiting user review
**Date:** 2026-06-24
**Author:** Sisyphus (brainstorming session output)
**Working directory:** `/Users/atomyan/workspace/Open-LLM-VTuber` (with `../openclaw` as local source reference)

---

## 1. Problem & Goal

The user wants an **avatar-equipped OpenClaw personal AI assistant**: combine OpenClaw's
agent runtime, tool ecosystem, and active maintenance team with Open-LLM-VTuber's
real-time voice pipeline and Live2D avatar rendering.

**Specific user statement (translated):**
> "I want to build a visualized OpenClaw agent. OpenClaw has strong agent capabilities
> and extensibility, and a professional team maintaining it. Open-LLM-VTuber has
> strong avatar management, a good UI, integrated voice, and personalized agent
> configuration. I want to combine them — use OpenClaw as the powerful backend,
> and Vtuber as the auxiliary frontend product form."

The end product is a desktop/voice companion where the "brain" is OpenClaw's Pi agent
runtime and the "face/ears/mouth" is Vtuber with its Live2D model and ASR/TTS stack.

---

## 2. Decisions Locked (from brainstorming)

| # | Decision | Choice |
|---|----------|--------|
| 1 | Integration topology | OpenClaw is the main process; Vtuber is the voice+avatar client |
| 2 | Voice pipeline ownership | Vtuber owns ASR + VAD + TTS + Live2D end to end |
| 3 | Deployment form | Two local processes; Vtuber FastAPI continues to serve the browser frontend |
| 4 | Live2D signal source | OpenClaw agent emits explicit `<emotion>...</emotion>` and `<motion>...</motion>` tags |
| 5 | Tool/MCP reuse | Full reuse of OpenClaw's tools/MCP/skills; Vtuber transparently forwards `tool_call_status` events to browser |

---

## 3. Non-Goals (v1)

- Multi-channel OpenClaw integration (Feishu, WhatsApp, Discord) is **out of scope** for v1. The voice+avatar channel is the only channel we wire up. Other channels remain available via OpenClaw's existing UI.
- Mobile/remote access (cross-machine) is **out of scope** for v1. Local-only (`localhost`).
- Replacing Vtuber's existing agents (`basic_memory_agent`, `mem0_agent`, `hume_ai`, `letta_agent`) is **out of scope**. `openclaw_agent` is added as a new selectable option.
- Modifying OpenClaw's core source code is **out of scope**. We integrate by writing a SKILL.md to `~/.openclaw/skills/` and connecting over OpenClaw's existing Gateway WebSocket protocol.
- Long-running voice jobs (multi-minute agent runs) are supported but **streaming + interruption is the optimization target**, not background job tracking.
- Group conversations and the `letta_agent` group features are **out of scope** for v1 (we use OpenClaw session model instead).

---

## 4. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│  Browser (Live2D frontend)                                  │
│   - Renders Live2D model / expression / motion              │
│   - Captures mic / plays TTS audio                          │
└────────────────┬────────────────────────────────────────────┘
                 │ WebSocket (audio + tts_audio + emotion)
                 ▼
┌─────────────────────────────────────────────────────────────┐
│  Vtuber FastAPI process (localhost:12393)                   │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │   ASR       │  │   TTS        │  │  Live2D Model    │   │
│  │ (Sherpa/    │  │ (Sherpa/     │  │  (Cubism)        │   │
│  │  FunASR/    │  │  Edge/Melo/  │  │                  │   │
│  │  Whisper)   │  │  GPT-SoVITS) │  │                  │   │
│  └─────────────┘  └──────────────┘  └──────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  conversation_handler (existing)                      │  │
│  │  ┌──────────────────────────────────────────────┐    │  │
│  │  │  OpenClawAgent (new) : AgentInterface        │    │  │
│  │  │   - OpenClawGatewayClient (WS)               │    │  │
│  │  │   - openclaw_tag_injector (text -> Actions)  │    │  │
│  │  │   - Reuses existing decorator pipeline       │    │  │
│  │  │   - handle_interrupt → abort_run RPC         │    │  │
│  │  └──────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌─────────────┐                                           │
│  │   VAD       │ (user speech detection)                   │
│  └─────────────┘                                           │
└────────────────┬────────────────────────────────────────────┘
                 │ WebSocket (Gateway WS protocol)
                 │ text + emotion/motion tag stream
                 ▼
┌─────────────────────────────────────────────────────────────┐
│  OpenClaw process (gateway + pi agent runtime)              │
│   - Local-first Gateway (sessions, channels, tools, events) │
│   - Pi agent runtime in RPC mode (tool streaming + block    │
│     streaming)                                              │
│   - SKILL.md at ~/.openclaw/skills/vtuber-voice-avatar/     │
│     instructs agent to emit <emotion>/<motion> tags        │
│   - tools / MCP / skills fully preserved (browser, canvas,  │
│     cron, sessions, discord/slack actions, ...)             │
└─────────────────────────────────────────────────────────────┘
```

### 4.1 Process boundary

- **OpenClaw process** is the long-running daemon. It owns: agent run loop, tool
  execution, memory/session state, multi-channel routing.
- **Vtuber FastAPI process** is the long-running web server. It owns: ASR, VAD,
  TTS, Live2D model, the existing `single_conversation` / `group_conversation`
  flow. Inside it, `OpenClawAgent` is just a new subclass of `AgentInterface`
  (sibling of `BasicMemoryAgent`).
- The **only** cross-process boundary is the OpenClaw Gateway WebSocket
  connection. Vtuber initiates and maintains one long-lived WS connection per
  browser WebSocket client (mapped 1:1 via `conf_uid` + `history_uid`). The
  SKILL.md persona file is written to `~/.openclaw/skills/` once at Vtuber
  startup and read by OpenClaw's Pi agent at session start (see §5.3); it is
  **not** sent over WS per turn.

### 4.2 Protocol boundary

- **Vtuber → OpenClaw** messages: user transcript text + optional image refs +
  metadata (`conf_uid`, `history_uid`, current `persona_prompt` snapshot).
  Vtuber does **not** send audio — OpenClaw's Pi agent works on text.
- **OpenClaw → Vtuber** messages: streaming `text_delta` chunks, `tool_call_status`
  events, internal `run_start` / `run_end` events, error events.
- Vtuber does **not** parse OpenClaw's internal session/tool JSON structures; it
  treats all events as opaque deltas. Only `text_delta` content is parsed for
  `<emotion>` / `<motion>` tags; everything else is forwarded as-is.

---

## 5. Core Components

### 5.1 New files in Vtuber repo

| Path | Responsibility |
|------|----------------|
| `src/open_llm_vtuber/agent/agents/openclaw_agent.py` | `OpenClawAgent(AgentInterface)`. Composes `OpenClawGatewayClient` + `openclaw_tag_injector` + existing pipeline decorators. |
| `src/open_llm_vtuber/agent/openclaw/__init__.py` | Sub-package marker. |
| `src/open_llm_vtuber/agent/openclaw/gateway_client.py` | Async WebSocket client: connect, auth, stream, reconnect, heartbeat, abort. |
| `src/open_llm_vtuber/agent/openclaw/types.py` | TypedDict event types: `TextDelta`, `ToolCallStatus`, `RunStart`, `RunEnd`, `ErrorEvent`, `AbortRPC`. |
| `src/open_llm_vtuber/agent/openclaw/prompt.py` | Builds the system prompt fragment that gets injected into OpenClaw's SKILL.md. Reads `live2d_model.emotion_map` + `motion_map` for valid keys. |
| `src/open_llm_vtuber/agent/openclaw/skill_writer.py` | Idempotently writes the SKILL.md to `~/.openclaw/skills/vtuber-voice-avatar/SKILL.md` on Vtuber startup (when `startup.write_skill_md: true`). |
| `src/open_llm_vtuber/agent/transformers_ext/openclaw_tag_injector.py` | Custom decorator that runs before `actions_extractor`. Parses `<emotion>X</emotion>` / `<motion>Y</motion>` XML tags from the text stream, builds an `Actions(expressions=[X], pictures=[Y])` and forwards the surrounding text downstream. |
| `tests/agent/openclaw/test_*.py` | Unit + integration tests (see §10). |

### 5.2 Modified files in Vtuber repo

| Path | Change |
|------|--------|
| `src/open_llm_vtuber/agent/agent_factory.py` | Add `openclaw_agent` branch in `create_agent()`. |
| `src/open_llm_vtuber/config_manager/agent.py` | Add `OpenClawAgentConfig` Pydantic model; add `openclaw_agent: Optional[OpenClawAgentConfig]` to `AgentSettings`; extend `AgentConfig.conversation_agent_choice` Literal to include `"openclaw_agent"`. |
| `src/open_llm_vtuber/agent/transformers.py` | `actions_extractor`: when a sentence has a tag with name `emotion` or `motion` in `SELF_CLOSING` or `END` state, populate `actions.expressions` or `actions.pictures` from the tag's content. Keep the existing `live2d_model.extract_emotion(text)` behavior as a fallback merge. |
| `config_templates/conf.default.yaml` | Add `openclaw_agent` block under `agent_settings` with English comments. |
| `config_templates/conf.ZH.default.yaml` | Same, with Chinese comments. |
| `pyproject.toml` + `requirements.txt` | Add `websockets>=12.0` dependency for async WebSocket client. |

### 5.3 New files in OpenClaw (managed via SKILL.md writer, not commits)

| Path | Responsibility |
|------|----------------|
| `~/.openclaw/skills/vtuber-voice-avatar/SKILL.md` | OpenClaw-side persona + tag emission convention. Lists valid `emotion_keys` and `motion_keys` dynamically read from Vtuber's `Live2DModel`. Instructs the Pi agent to wrap each response with `<emotion>...</emotion><motion>...</motion>` tags. |
| `~/.openclaw/agents/vtuber-voice-avatar.json` (optional, v1.1) | OpenClaw agent profile so the user can run `openclaw agent` and see "vtuber-voice-avatar" as a choice. Not required for Vtuber's WS connection to work. |

### 5.4 OpenClawAgent shape (key methods)

```python
class OpenClawAgent(AgentInterface):
    def __init__(
        self,
        live2d_model,                         # for emotion/motion key list
        tts_preprocessor_config,              # for tts_filter decorator
        faster_first_response: bool,          # for sentence_divider
        segment_method: str,                  # for sentence_divider
        openclaw_config: OpenClawAgentConfig, # the new Pydantic config
        system: str,                          # the persona prompt from character_config
    ): ...

    async def chat(self, input_data: BatchInput) -> AsyncIterator[BaseOutput]:
        # 1. build session_key from conf_uid/history_uid
        # 2. ensure gateway_client is connected (lazy connect or pre-warm at startup)
        # 3. call gateway_client.send_run(text, images, metadata)
        #    (system_prompt is sent as the run's system field; SKILL.md persona
        #     is read by OpenClaw from ~/.openclaw/skills/ — no per-turn push)
        # 5. async-iterate the gateway event stream:
        #     - text_delta -> openclaw_tag_injector -> existing pipeline decorators
        #     - tool_call_status -> yield as-is (forwarded by single_conversation)
        #     - run_end -> close stream

    def handle_interrupt(self, heard_response: str) -> None:
        # 1. set _interrupt_handled = True
        # 2. send gateway.abort_run(active_run_id) — best-effort, no await
        # 3. log + return

    def set_memory_from_history(self, conf_uid: str, history_uid: str) -> None:
        # OpenClaw owns memory. We just bind the session key.
        # Optionally: tell gateway "load_history(conf_uid, history_uid)"
        # so that conversation continues with prior context.
```

### 5.5 Configuration shape (YAML)

```yaml
character_config:
  agent_config:
    conversation_agent_choice: 'openclaw_agent'   # new option
    agent_settings:
      openclaw_agent:
        gateway_url: 'ws://localhost:18789/ws'
        auth_token: '${OPENCLAW_GATEWAY_TOKEN}'
        session_key_template: 'vtuber:{conf_uid}:{history_uid}'

        emotion_motion:
          enabled: true
          emotion_keys: ['neutral', 'happy', 'sad', 'angry', 'surprised', 'relaxed']
          motion_keys: ['idle', 'tap_head', 'flick_head', 'wave']
          tag_format: 'xml'   # xml | none

        stream:
          block_streaming: true
          first_token_timeout_s: 5
          idle_timeout_s: 30

        reconnect:
          max_attempts: 5
          initial_backoff_ms: 500
          max_backoff_ms: 30000

        interrupt:
          method: 'abort'    # 'abort' | 'user'

        tools:
          passthrough: true

        startup:
          write_skill_md: true
          require_gateway: false   # false => start in degraded mode if offline
```

`emotion_keys` and `motion_keys`: if the user leaves them as an empty list `[]`
in YAML, the `OpenClawAgent.__init__` reads `live2d_model.emotion_map.keys()`
and `live2d_model.motion_map.keys()` to auto-populate them. If the user sets
explicit values in YAML, those values override the auto-populated ones (so a
user can restrict the agent to a subset of the model's expressions).

---

## 6. Data Flow — One Round-Trip

```
Browser                Vtuber FastAPI                  OpenClaw Gateway / Pi
  │                        │                                  │
  │ 1. mic audio chunk     │                                  │
  │ ──────────────────────▶│                                  │
  │                        │ 2. VAD (Silero) end-of-speech   │
  │                        │ 3. ASR (Sherpa/Whisper)         │
  │                        │   transcript "你好"              │
  │                        │ 4. build BatchInput             │
  │                        │ 5. process_single_conversation   │
  │                        │ 6. context.agent_engine.chat()   │
  │                        │    = OpenClawAgent.chat()        │
  │                        │ 7. gateway_client.send_run(      │
  │                        │      session_key,                │
  │                        │      text="你好",                 │
  │                        │      system=persona_prompt)      │
  │                        │ ────────────────────────────────▶│
  │                        │                                  │ 8. Pi agent run
  │                        │                                  │    LLM streams
  │                        │ ◀── text_delta "<emotion>       │
  │                        │       happy</emotion>           ──│
  │                        │     <motion>tap_head</motion>    │
  │                        │     你好呀" ──────────────────────│
  │                        │ 9. openclaw_tag_injector         │
  │                        │    parses tags → Actions         │
  │                        │ 10. sentence_divider yields      │
  │                        │     SentenceWithTags("你好呀")   │
  │                        │ 11. display_processor + tts_filter
  │                        │ 12. → SentenceOutput             │
  │                        │     {display_text, tts_text,     │
  │                        │      actions}                    │
  │                        │ 13. process_agent_output:        │
  │                        │     - TTS (local engine)         │
  │                        │     - Live2D action              │
  │                        │ 14. websocket_send to browser    │
  │ ◀─────────────────────  │     {audio, emotion, motion,   │
  │   audio + tts_text +   │      display_text}              │
  │   emotion + motion     │                                  │
  │                        │ ◀── text_delta "今天想..." ──────│
  │                        │  ... (repeat 9-14)               │
  │                        │                                  │ 15. tool call
  │                        │ ◀── tool_call_status ────────────│
  │                        │ 16. single_conversation: 透传    │
  │ ◀─────────────────────  │     websocket_send 工具事件      │
  │   tool_call_status     │                                  │
  │                        │ ◀── run_end ─────────────────────│
  │                        │ 17. stream closed                │
  │                        │                                  │
  │ (VAD 中断)             │                                  │
  │ 18. user starts talking│                                  │
  │ ──────────────────────▶│ 19. VAD fires                    │
  │                        │ 20. handle_interrupt(heard)      │
  │                        │ 21. gateway.abort_run(run_id)    │
  │                        │ ────────────────────────────────▶│ 22. Pi cancels
```

### 6.1 OpenClaw LLM output format (specified in SKILL.md)

```xml
<emotion>happy</emotion><motion>tap_head</motion>你好呀，今天想聊点什么？
<emotion>neutral</emotion><motion>idle</motion>我可以帮你查资料、读邮件、控制浏览器，或者就陪你说说话。
```

Valid `emotion_keys` and `motion_keys` are dynamically injected into the SKILL.md
by reading `live2d_model.emotion_map.keys()` and `live2d_model.motion_map.keys()`
at Vtuber startup.

---

## 7. Error Handling

| Failure | Handling | User-visible behavior |
|---------|----------|----------------------|
| OpenClaw daemon not running at Vtuber startup | `require_gateway: false` → OpenClawAgent logs ERROR and falls back to a stub that yields an error message per turn. `true` → server startup fails with a clear log message. | User can switch to `basic_memory_agent` in `conf.yaml` to use Vtuber without OpenClaw. |
| OpenClaw dies mid-conversation | Heartbeat detects failure; reconnect loop with exponential backoff (500ms → 30s, max 5 attempts). In-flight stream yields `SentenceOutput(display_text=DisplayText(text="[OpenClaw disconnected, reconnecting...]"))` then closes. | Browser shows error; next turn triggers reconnect. |
| WS reconnect exhausted | Client enters `offline` state. Subsequent `chat()` calls yield error immediately. | Logs WARN; user must restart OpenClaw daemon. |
| LLM internal error | OpenClaw pushes `error` event; OpenClawAgent yields `SentenceOutput(text="[LLM error: ...]")` and closes the stream. | Error message in chat UI. |
| Tool call failure | OpenClaw pushes `tool_call_status {status: 'error'}`; Vtuber forwards as-is. | Browser shows "工具调用失败" pill; agent continues. |
| **VAD interrupt** | `handle_interrupt(heard)` → `gateway.abort_run(active_run_id)` (best-effort fire-and-forget). | OpenClaw cancels Pi run, saves partial output. Already-TTS'd audio keeps playing per Vtuber config. |
| Stream stall (>30s no delta) | Watchdog cancels the current stream; logs WARN. | User sees a brief hang. |
| Malformed emotion/motion tag | `openclaw_tag_injector` catches the error, logs, falls back to no-emotion/no-motion for that sentence. | Degraded but not failed. |
| Browser WebSocket disconnect | OpenClaw Pi run continues; on browser reconnect, `set_memory_from_history` rebinds the new `history_uid` to a new session key. | OpenClaw session is preserved. |
| ASR/VAD/TTS internal failure | Handled by Vtuber's existing `cleanup_failed_connection` pattern (mentioned in repo AGENTS.md). | Same as Vtuber's existing behavior. |

---

## 8. Integration Points in OpenClaw (where the contract lives)

The integration is **read-only** with respect to OpenClaw core. We do not modify
OpenClaw's TypeScript source. The only files we create on the OpenClaw side are:

1. **SKILL.md** at `~/.openclaw/skills/vtuber-voice-avatar/SKILL.md` — read by
   the Pi agent at session start. This is the *only* contract with OpenClaw.
2. *(Optional, v1.1)* **Agent profile** at `~/.openclaw/agents/vtuber-voice-avatar.json`.

The Gateway WebSocket protocol surface is whatever OpenClaw exposes; we do not
extend it. If the protocol lacks `abort_run`, we fall back to a "user role
interrupt" message that OpenClaw can interpret as a turn boundary.

### 8.1 Protocol discovery (deferred to implementation phase)

The exact Gateway WS endpoint, auth header, message envelope, and method names
will be confirmed by reading:
- `../openclaw/packages/gateway-protocol/*` — typed Gateway protocol definitions
- `../openclaw/src/gateway/protocol/*` — server-side protocol implementation
- `../openclaw/test/scripts/gateway-ws-client.test.ts` — example client
- `../openclaw/.agents/skills/parallels-discord-roundtrip/SKILL.md` — example of
  an existing SKILL.md style and tool integration pattern

If any required primitive is missing (e.g. no `abort_run` RPC), the v1 fallback
is documented in §7.

---

## 9. Configuration Reference

`openclaw_agent` configuration model (Pydantic) — see `config_manager/agent.py`:

```python
class OpenClawAgentConfig(I18nMixin, BaseModel):
    gateway_url: str = Field(..., alias="gateway_url")
    auth_token: str = Field("", alias="auth_token")  # supports ${ENV} expansion
    session_key_template: str = Field(
        "vtuber:{conf_uid}:{history_uid}", alias="session_key_template"
    )

    emotion_motion: EmotionMotionConfig = Field(
        default_factory=EmotionMotionConfig, alias="emotion_motion"
    )
    stream: StreamConfig = Field(default_factory=StreamConfig, alias="stream")
    reconnect: ReconnectConfig = Field(default_factory=ReconnectConfig, alias="reconnect")
    interrupt: InterruptConfig = Field(default_factory=InterruptConfig, alias="interrupt")
    tools: ToolsConfig = Field(default_factory=ToolsConfig, alias="tools")
    startup: StartupConfig = Field(default_factory=StartupConfig, alias="startup")
```

Each sub-config has i18n `DESCRIPTIONS` matching the pattern in the existing
`BasicMemoryAgentConfig`.

---

## 10. Testing Strategy

### 10.1 Unit tests (no real OpenClaw)

- `tests/agent/openclaw/test_openclaw_tag_injector.py`:
  - Normal `<emotion>happy</emotion><motion>tap_head</motion>你好` → Actions populated correctly
  - Compact `key:value` form `<emotion:happy/>` is NOT used (XML style only) — parser treats this as a regular tag name and ignores it, yielding no emotion
  - Standard self-closing `<emotion/>` (empty value) → no emotion, log DEBUG
  - Malformed `<emotion>happy` (unclosed) → fallback to no-emotion, log WARN
  - Multiple tags in one delta → all merged into one Actions
  - Tag at start vs middle vs end of sentence
- `tests/agent/openclaw/test_gateway_client.py`:
  - Use `pytest-websockets` to spin up a fake OpenClaw WS server
  - Connect with valid auth → success
  - Connect with invalid auth → `OpenClawAuthError`
  - Reconnect after server-side disconnect (within `max_attempts`) → success
  - Reconnect exhausted → `OpenClawOfflineError`
  - Heartbeat ping/pong → connection stays alive
  - Stream stall (no delta for 30s) → watchdog fires
- `tests/agent/openclaw/test_openclaw_agent.py`:
  - Mock `gateway_client`
  - `chat()` calls `gateway_client.send_run` with correct args (text, session_key, system_prompt, metadata)
  - `text_delta` events flow through the full pipeline → final stream contains `SentenceOutput` with correct `display_text`, `tts_text`, `actions`
  - `tool_call_status` events are yielded as dicts
  - `handle_interrupt` calls `gateway_client.abort_run`
  - `set_memory_from_history` does not crash and binds the session key

### 10.2 Integration tests (no real OpenClaw, but real Vtuber internals)

- `tests/integration/test_openclaw_e2e.py`:
  - Start a FastAPI WebSocket echo server that simulates OpenClaw
  - Start a real `ServiceContext` with `openclaw_agent`
  - Run `process_single_conversation` end-to-end
  - Assert: text + emotion + motion reach the `websocket_send` callback

### 10.3 E2E / manual (requires real OpenClaw)

- Run `openclaw daemon` (or `pnpm gateway`) locally
- Run `uv run run_server.py` with `conversation_agent_choice: 'openclaw_agent'`
- Browser → speak → verify Live2D animates
- Browser → speak mid-response → verify OpenClaw run aborts

### 10.4 v1 Acceptance Criteria

1. ✅ Vtuber FastAPI starts when OpenClaw is offline → server boots, logs warn, user can fall back to `basic_memory_agent`
2. ✅ Vtuber FastAPI starts when OpenClaw is online → `openclaw_agent` is selectable, browser conversation works
3. ✅ End-of-speech to first visible text + emotion + motion: ≤ 1.5s
4. ✅ VAD interrupt during response → OpenClaw run aborts, Live2D returns to neutral within 200ms
5. ✅ Tool call: OpenClaw invokes `browser.search` → browser receives `tool_call_status` event, displays status, response resumes after tool completes
6. ✅ OpenClaw killed mid-conversation → graceful error to user; OpenClaw restart → next turn auto-reconnects within 10s
7. ✅ SKILL.md write is idempotent across Vtuber restarts
8. ✅ `ruff check` and `ruff format` clean
9. ✅ `agent_factory` registers `openclaw_agent` without warnings
10. ✅ Both `config_templates/conf.default.yaml` and `conf.ZH.default.yaml` updated with bilingual comments

---

## 11. Open Questions (to resolve during implementation)

These do **not** block the spec; the design has fallback paths for each.

1. **Does OpenClaw Gateway WS support an `abort_run` primitive?** If not, fall
   back to injecting a synthetic user-role turn that the Pi agent interprets as
   "user interrupted" (similar to Vtuber's existing `interrupt_method='user'`).
2. **Does OpenClaw expose a `load_history(session_key, history)` RPC** to seed
   conversation from Vtuber's persisted `chat_history`? If not, OpenClaw
   session starts blank on browser reconnect; Vtuber keeps its chat_history
   mirror for UI display only.
3. **What is the exact Gateway WS endpoint and auth header?** Discover via
   `../openclaw/packages/gateway-protocol/*` and example clients.
4. **Does OpenClaw's `block_streaming` mode emit the same `text_delta` events
   we'd get from token streaming?** If yes, we use the simpler token stream.
   If no, we adapt the block envelope to our pipeline.
5. **Does OpenClaw's Pi agent actually read SKILL.md from
   `~/.openclaw/skills/<name>/SKILL.md` for a given session?** The
   `skill_writer` writes to that path, but we need to confirm OpenClaw's
   session-binding logic loads the SKILL.md (vs. requiring it to be referenced
   from an agent profile). If the SKILL.md isn't auto-loaded, the fallback is
   to inject its content into the `system` field of the `send_run` RPC
   per-turn (defeats the purpose but works). Implementation phase will read
   `../openclaw/src/agents/*` to confirm.

---

## 12. Implementation Order (preview for the writing-plans phase)

1. Add `OpenClawAgentConfig` Pydantic model + extend `AgentSettings` + extend
   `AgentConfig.conversation_agent_choice` Literal
2. Add `websockets>=12.0` dependency
3. Implement `OpenClawGatewayClient` (with reconnect, heartbeat, abort) + unit tests
4. Implement `OpenClawTypes` TypedDicts
5. Implement `openclaw_tag_injector` decorator + unit tests
6. Extend `actions_extractor` to read `emotion` / `motion` SELF_CLOSING/END tags
7. Implement `OpenClawAgent` + unit tests (mocked gateway client)
8. Implement `skill_writer` (idempotent SKILL.md write)
9. Wire `openclaw_agent` branch into `agent_factory`
10. Update both conf.yaml templates (bilingual)
11. Add integration test using fake WS server
12. End-to-end manual test against real OpenClaw daemon

---

## 13. Glossary

- **Agent run**: One user turn → one assistant response cycle in OpenClaw's Pi runtime
- **Block streaming**: OpenClaw's higher-level message-envelope stream (vs. raw text delta)
- **Gateway**: OpenClaw's local WebSocket control plane
- **Live2D emotion**: A named expression registered in the Live2D model's `emotion_map`
- **Live2D motion**: A named motion registered in the Live2D model's `motion_map`
- **Session key**: A stable identifier OpenClaw uses to group turns into a session
- **SKILL.md**: OpenClaw's per-agent persona / system prompt file convention

---

**End of design document. Awaiting user review.**
