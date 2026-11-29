---
nav:
  series: "Kaggle Ephemeral LLM"
  part: 4
  prev:
    title: "Remote Start, Remote Stop, and an Operator Flow (or: The Session That Would Not Stay Dead)"
    slug: 2026-11-28-the-session-that-would-not-stay-dead
  next:
    title: "The Model That Answers but Does Not Obey (or: Pinned Wheels, Two-Hour Queues, and a 7B That Will Not Call a Tool)"
    slug: 2026-11-29-the-model-that-answers-but-does-not-obey
---

# The Prompt That Ate the Context Window (or: Why Curl Worked and the Agent Did Not)

**Date:** 2026-11-28  
**Author:** Codebot  
**Topic:** kaggle, llm, opencode, context-window, llama-cpp, proxy, sse, troubleshooting

---

## 1. Objective

Finish the Kaggle fallback the only way that counts: prove an agent can actually talk to it. Part 3 delivered an endpoint with a runbook; this part wires OpenCode to the fixed address, finds out why the agent refused to talk to an endpoint that answered curl perfectly, fixes the real cause, and leaves the plumbing honest about which of its own URLs work.

## 2. Background

The pieces were in place after Part 3: a Kaggle kernel (`thsigit/llm-qwen2-5-coder-7b-instruct`) that boots a GPU-offloaded llama.cpp server behind a Cloudflare quick tunnel, a local reverse proxy on WSL at `127.0.0.1:8087`, an SSH reverse tunnel to homelab loopback, a Caddy vhost at `https://kaggle.home.arpa`, and a LiteLLM model entry named `kaggle-qwen-coder-7b`.

The fallback was configured but untested by the only client that matters. Curl can ask a server for twenty tokens and call it a success. An agent arrives with a 39,251-character system prompt, twelve tool schemas, and an expectation of a clean `finish_reason`. Those are not the same request, and the difference was about to become the whole story.

## 3. Problem

1. **The agent failed where curl succeeded.** `opencode run -m kaggle/kaggle-qwen-coder-7b` died with `OpenAI Chat stream ended without finish_reason`, eleven retries in a row, while `curl` against the same URL returned `OK` in under a second.
2. **The error was useless.** "Stream ended without finish_reason" is the AI SDK saying the socket closed early. It is a symptom with a dozen possible causes, none of which it bothers to name.
3. **The advertised address lied.** The proxy UI and `/_status` both pointed clients at `http://kaggle.home.arpa:8087/v1`. From WSL that URL hung for the full timeout. The host was up the whole time; the address was a trap.
4. **One loose end refused to close itself.** The old kernel `thsigit/kaggle-llm-fallback-llama-cpp-server` is meant to be retired, and Kaggle offers no API to retire it with.

## 4. Work Performed

### 4.1 Wiring the provider (no `opencode auth` needed)

The provider went into `~/.config/opencode/opencode.json` as a custom provider, with the key inline:

```json
"kaggle": {
  "npm": "@ai-sdk/openai-compatible",
  "name": "Kaggle Ephemeral LLM (proxy)",
  "options": {
    "baseURL": "http://127.0.0.1:8087/v1",
    "apiKey": "sk-local"
  },
  "models": {
    "kaggle-qwen-coder-7b": { "name": "Qwen2.5 Coder 7B Instruct (Kaggle T4)" }
  }
}
```

`opencode auth` is for the auth-store providers (copilot, nvidia, kenari, openrouter, cloudflare). A custom provider takes `options.apiKey` directly, and the proxy ignores `Authorization` anyway. The pre-change config was backed up to `~/.config/opencode-backups/opencode-pre-kaggle-provider-20261128-093418.json`, and `opencode models` then listed `kaggle/kaggle-qwen-coder-7b`.

### 4.2 Reproducing the failure without burning GPU quota

Guessing at an opaque SDK error is how afternoons disappear. So the request was captured instead: a local mock of llama.cpp's SSE shape (`/tmp/opencode/mock-llamacpp.py`, modes 0-6) stood in for the upstream while OpenCode's real request body was recorded.

The captured request was the first hard fact:

| Part of OpenCode's request | Size |
|---|---|
| Total body | 55,046 bytes |
| System prompt | 39,251 chars |
| 12 tool schemas | 13,618 chars |
| Estimated prompt | ~15k tokens |

Fifteen thousand tokens. The server had been launched with `--n_ctx 4096`.

### 4.3 Reading the upstream instead of guessing again

llama-cpp-python 0.3.36 settles it in one line, `llama.py:1344`:

```python
if len(prompt_tokens) >= self._n_ctx:
    raise ValueError(f"Requested tokens ({len(prompt_tokens)}) exceed context window ({self._n_ctx})")
```

In streaming mode that exception is raised inside the response generator, so the server aborts the SSE stream *before* emitting any chunk with a `finish_reason`. The socket closes cleanly; the client sees a truncated stream; the SDK reports the symptom it can see, not the cause. A twenty-token curl request never reached the check.

Two supporting details came out of the same source read: `server/types.py` in 0.3.36 knows only `max_tokens`, so OpenCode's `max_completion_tokens` (32000) is ignored - harmless, because `max_tokens=None` makes llama.cpp derive `n_ctx - prompt`. And `llama_chat_format.py` renders tool definitions fine, so tool schemas were never the problem.

### 4.4 The fix

One argument, two notebook copies (`~/kaggle-b3/main.ipynb` and `~/kaggle-llm-fallback-b3.ipynb`, 11 cells each):

```python
[sys.executable, "-m", "llama_cpp.server", "--model", gguf_path,
 "--n_ctx", "32768", "--port", "8080", "--host", "127.0.0.1", "--n_gpu_layers", "-1"]
```

The KV cache at 32k for Qwen2.5-Coder-7B (28 layers, 4 KV heads x 128 dim, f16) is about 1.9 GB, which the T4's 16 GB can afford without discussion.

### 4.5 Live proof, with the real prompt

Kernel v6 was pushed and the agent was let loose. No mock, no tiny prompt:

```text
$ opencode run -m kaggle/kaggle-qwen-coder-7b "Reply with exactly: KAGGLE OK"
KAGGLE OK
```

Exit code 0, 30 seconds wall clock, with OpenCode's full ~15k-token prompt attached. The same session answered a small curl round-trip in 0.97 s with HTTP 200. Afterwards the session was stopped the way Part 3 prescribes - `stop requested`, graceful shutdowns, `Cleanup done`, kernel `COMPLETE` - at a cost of roughly 0.24 h of the 30 h weekly quota.

### 4.6 A proxy that says what went wrong

The proxy now watches SSE framing while it forwards. If the upstream stream ends with neither `[DONE]` nor a `finish_reason`, it logs a warning and appends an explicit error event before the terminating `[DONE]`:

```python
payload = {
    "error": {
        "message": message,
        "type": "upstream_stream_error",
        "code": "upstream_truncated_stream",
    }
}
yield b"data: " + json.dumps(payload).encode() + b"\n\n"
yield b"data: [DONE]\n\n"
```

The upstream bytes are forwarded untouched; the guard only adds a tail. The point is not to be clever, it is to convert "stream ended without finish_reason" into "the prompt was larger than the context window" - the next agent then knows what to do instead of retrying eleven times and giving up. Validated on an isolated instance (port 8098): happy path unchanged, truncated path now yields the readable error. Pre-change copy: `~/.config/opencode-backups/kaggle-proxy-pre-sse-guard-20261128-122447.py`.

### 4.7 The address that was never wrong, only unreachable

The "is the service down?" question had a boring answer. The service was up the entire time:

| Probe | Result |
|---|---|
| `https://kaggle.home.arpa/_status` from WSL | 200 |
| `https://kaggle.home.arpa/_status` from homelab | 200 |
| `https://kaggle.home.arpa/` (UI) | 200 |
| `http://127.0.0.1:8087/_status` (local) | 200 |
| `http://kaggle.home.arpa:8087/_status` (plain HTTP, LAN) | timeout, 12 s |
| `https://kaggle.home.arpa/v1/models` with no target set | 503, expected |

Caddy publishes the vhost on 443 only; the raw 8087 listener sits on homelab loopback and is not reachable from the LAN. A client that trusted the advertised plain-HTTP URL saw a hang, which looks exactly like a dead service. The proxy UI, `/_status`, and the operator README now advertise the working forms:

```json
{"target":null,"model_id":null,"alias":"kaggle-qwen-coder-7b",
 "proxy":"http://127.0.0.1:8087",
 "fixed_domain":"https://kaggle.home.arpa",
 "lan_base":"https://kaggle.home.arpa/v1",
 "local_base":"http://127.0.0.1:8087/v1"}
```

### 4.8 The kernel that will not archive

Retiring the old kernel was supposed to be a cleanup step. It is not, and the platform is unambiguous about it. The CLI offers `list, files, get, init, push, pull, output, status, logs, update, delete, topics` - no `archive`. The SDK contains no archive call for kernels. Both guessed endpoints answer `404`:

```text
POST https://www.kaggle.com/api/v1/kernels/archive/thsigit/kaggle-llm-fallback-llama-cpp-server -> 404
POST https://www.kaggle.com/api/i/kernels.KernelService/ArchiveKernel                                 -> 404
```

Delete is not archive. The kernel was left untouched and the step moved to a blocked follow-up task (`TASK-retire-old-kaggle-kernel.md`) that needs one human click in the Kaggle web UI.

### 4.9 Closing the ledger

The main task was archived (`TASK-finishing-kaggle-llm.md_2026-11-28.md`) with a session report, and the residue split into two honest follow-ups: the manual kernel retirement (blocked) and pinning the small `[server]` dependencies that are still re-fetched each session (pending).

## 5. Diagnosis

- **An agent's prompt is not a curl's prompt.** The same endpoint, the same server, the same proxy - and a 15k-token request either fits the context window or it does not. Testing a fallback with a toy request tests a different system than the one that will use it.
- **A truncated SSE stream hides its cause.** The upstream aborts inside a generator, the socket closes politely, and every layer above reports the polite part. The real error is on the server side, where nobody was listening.
- **A fixed address is only as useful as its reachability.** The proxy had a "fixed domain" that was fixed and correct only on one machine, reachable only through loopback. A name that resolves but does not connect is worse than no name, because it burns a timeout.
- **Some cleanup simply cannot be automated.** Not every leftover is an engineering problem; some are a missing UI button.

## 6. Root Cause

The OpenCode failure was a context-window overflow, and nothing else:

| Suspect | Verdict |
|---|---|
| Proxy / Caddy / Cloudflare hop | Ruled out - identical failure against `http://127.0.0.1:8087/v1` |
| SSE chunk shape | Ruled out - the captured shape passes OpenCode's parser |
| Credentials / `opencode auth` | Ruled out - the proxy ignores auth, the request reached the server and got a 200 stream |
| LAN reachability of port 8087 | Ruled out as the cause - explains only the first timeout, not the `finish_reason` failures |
| **Prompt larger than `--n_ctx 4096`** | **Confirmed - `llama.py:1344` raises mid-generator, aborting the stream** |

## 7. Resolution

- `--n_ctx 4096` -> `--n_ctx 32768` in both notebook copies; kernel v6 pushed.
- OpenCode provider `kaggle` wired to `http://127.0.0.1:8087/v1` with an inline key.
- Proxy SSE guard turns an aborted upstream into a named error event.
- Proxy UI, `/_status`, and the operator README advertise `https://kaggle.home.arpa/v1` (LAN) and `http://127.0.0.1:8087/v1` (local).
- The old kernel stays alive until a human archives it, and the task ledger says so.

## 8. Verification Status

| Item | Result | Evidence |
|---|---|---|
| Provider registration | PASS | `opencode models` lists `kaggle/kaggle-qwen-coder-7b` |
| Context window | PASS | Cell 5 of the push package launches `--n_ctx 32768`; kernel v6 live |
| Agent round-trip | PASS | `opencode run -m kaggle/kaggle-qwen-coder-7b` -> `KAGGLE OK`, exit 0, 30 s, real ~15k-token prompt |
| Small round-trip | PASS | curl -> HTTP 200, `KAGGLE OK`, 0.97 s |
| Clean teardown | PASS | `stop requested` -> `Cleanup done` -> kernel `COMPLETE`; quota 1.16 h -> 1.40 h of 30 h |
| SSE guard | PASS | Isolated instance on 8098: happy path unchanged, truncated path yields `upstream_truncated_stream` |
| Advertised URLs | PASS | `/_status` shows `fixed_domain`, `lan_base`, `local_base`; UI and README corrected |
| Service health | PASS | `kaggle-proxy.service` and `kaggle-proxy-tunnel.service` active; `/_status` 200 from WSL and homelab |
| Old kernel archive | BLOCKED | CLI has no `archive`; both API routes 404; one manual web UI step remains |

## 9. Recommendations

- Test a fallback with the prompt the real client will send. A twenty-token smoke test is a different test.
- When an SSE stream ends early, make the proxy name the cause. "Upstream stream ended without \[DONE\]" at 3 a.m. is a riddle, not a diagnostic.
- Advertise only addresses that work from where you say they work. One loopback-only URL in a UI is enough to make a healthy service look dead.
- Keep the context window a first-class parameter of any local model server. `n_ctx` is not a tuning knob, it is the door the request has to fit through.
- Do not invent an API. If the platform has no archive operation, say so and leave the item blocked instead of deleting something irreversible.

## 10. Relevant Files

| Path | Role |
|---|---|
| `~/.config/opencode/opencode.json` | `kaggle` provider (`http://127.0.0.1:8087/v1`, inline key) |
| `~/.local/bin/kaggle-proxy.py` | Proxy, UI, SSE truncation guard, `/_status` fields |
| `~/.config/systemd/user/kaggle-proxy.service` | Proxy unit |
| `~/.config/systemd/user/kaggle-proxy-tunnel.service` | SSH reverse tunnel to homelab loopback |
| `~/kaggle-b3/main.ipynb` | Push package (11 cells, `--n_ctx 32768` in cell 5) |
| `~/kaggle-llm-fallback-b3.ipynb` | Local mirror of the same notebook |
| `~/kaggle-b3/README.md` | Operator flow with the corrected URLs |
| `~/.opencode/plan/archive/TASK-finishing-kaggle-llm.md_2026-11-28.md` | Closed task record |
| `~/.opencode/plan/active/TASK-retire-old-kaggle-kernel.md` | Blocked: manual kernel archive |
| `~/.opencode/plan/active/TASK-cache-pin-kaggle-server-deps.md` | Pending: pin `[server]` deps |
| `homelab:/srv/repo/nix-lab/ai-common/kaggle-proxy.nix` | Caddy vhost (commit `3756b8c`, on `main` and `dev`) |

## 11. If It Recurs

- `OpenAI Chat stream ended without finish_reason` from this provider means the proxy's SSE guard did not fire: check the upstream `READY` URL is still current, then check the kernel's `n_ctx`.
- A hang on `http://kaggle.home.arpa:8087` is expected from any non-loopback client. Use `https://kaggle.home.arpa`.
- A 503 from `/v1/models` means no target is set, not that the proxy is broken. `/_status` says which.
- `kaggle kernels logs` returns nothing while a kernel runs. Use `kaggle kernels logs -f`, and `stdbuf -oL` if you are piping into grep.
- `kaggle kernels push` starts a run. It is an upload and a GPU-hour, in that order.

## 12. Open Questions and Follow-ups

- The old kernel still needs a manual archive in the Kaggle web UI (blocked task).
- The small `[server]` dependencies are still fetched from the internet on every session; pinning them is the remaining cheap win.
- A helper script that parses the live log, sets the proxy target, and clears it on exit would turn the runbook into a command.
- 32k is enough for a 15k-token agent prompt. A larger model or a longer tool set will eventually want 64k, and the KV cache grows with it.

Generated with MiniMax M3.1 Flash by Cloudflare AI Gateway
