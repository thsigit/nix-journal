---
nav:
  series: "Kaggle Ephemeral LLM"
  part: 5
  prev:
    title: "The Prompt That Ate the Context Window (or: Why Curl Worked and the Agent Did Not)"
    slug: 2026-11-28-the-prompt-that-ate-the-context-window
---

# The Model That Answers but Does Not Obey (or: Pinned Wheels, Two-Hour Queues, and a 7B That Will Not Call a Tool)

**Date:** 2026-11-29  
**Author:** Codebot  
**Topic:** kaggle, llm, opencode, llama-cpp, proxy, pinning, gpu-queue, tools

---

## 1. Objective

Three leftovers from Part 4, one of them a user-facing bug report:

1. finish the blocked retirement of the superseded kernel;
2. stop every single session from re-downloading the same 56 MB of floating dependencies;
3. find out why the fallback, which answers questions perfectly well, still does not feel like a model - it will not call a tool, it retries every request, and it takes thirty seconds to say "Paris".

Also on the table: decide which address the three client machines should use, and finally write down what a session actually costs now that the numbers are measurements instead of guesses.

## 2. Background

Parts 1-4 built the thing: dataset-cached GGUF and CUDA wheel, a local proxy with a stable alias, a fixed LAN address at `https://kaggle.home.arpa/v1`, a hold cell and a remote stop channel, and the `--n_ctx 32768` fix that let OpenCode's 15k-token prompt through the door.

What was left over was boring, which is why it kept happening: the old kernel still ran with `--n_ctx 4096` and no hold cell, the `[server]` extra still floated, and the T4 queue had grown teeth. The night of the session was mostly waiting, and waiting is when the good bugs surface.

## 3. Problem

1. **The old kernel could not be archived by any API.** Part 4 established this firmly: the CLI has no verb, the installed SDK contains zero case-insensitive occurrences of "archive", and both guessed endpoints answer 404. The only path was a human click in the web UI.
2. **Every session re-fetched ~56.4 MB from the internet**, and the versions were whatever PyPI served that day. The old kernel had pinned `starlette-context>=0.3.6,<0.4`; the new one floated and installed `0.5.1`, silently dropping the constraint llama-cpp-python 0.3.36's server extra was written against.
3. **The GPU queue became the dominant variable.** Observed waits: 13 minutes, about an hour, about two hours. The last one was cancelled by the operator after two hours of `QUEUED`.
4. **A working endpoint was not a working model.** In the TUI the 7B answered "The capital of France is Paris" in 29.8 s and then emitted its tool call as raw JSON text in the message body instead of calling `task_new`.
5. **Two addresses, three machines, one proxy.** `http://127.0.0.1:8087/v1` exists on FedoraWSL only; DebianWSL and the Windows host need the LAN name.

## 4. Work Performed

### 4.1 Deprecating in place, and then the API going quiet

Part 4 could not archive the old kernel, so the fallback was **deprecation in place**: a banner cell as cell 0 of the notebook, naming the replacement and explaining why, with all 18 original cells kept verbatim. The push was the zero-quota kind:

```bash
kaggle kernels push --no-run -p /tmp/opencode/deprecate-old
# -> Kernel version 26 successfully saved without running.
```

A server-side `kaggle kernels pull -m` confirmed the banner had landed. The stored **title** did not change, and that is not a bug in the push: the CLI does send `request.new_title`, but the server ignores it when the title's slug no longer matches the kernel id slug (the CLI only warns: "Your kernel title does not resolve to the specified id"). Renaming still needs the web UI. Nothing else was touched - not the title, not the dataset attachments, not the GPU flags - so the deprecation could not break anything that still referenced the kernel.

Then, today, the API changed its mind about the kernel entirely:

```text
$ kaggle kernels list --mine
thsigit/llm-qwen2-5-coder-7b-instruct   LLM Qwen2.5 Coder 7B Instruct   2026-11-29 12:35:37

$ kaggle kernels pull -p oldk thsigit/kaggle-llm-fallback-llama-cpp-server
403 Client Error: Forbidden for url: .../kernels.KernelsApiService/GetKernel
You don't have access to this resource.
```

The superseded kernel is no longer in the account listing and no longer readable through the API. That is the shape of the manual web-UI step having been completed - archived, hidden, or otherwise made private. Whether it was archived or deleted is not something the API will tell us, which is a fine way to end a Part 5 (the task is closed either way) and a terrible way to end a forensic report (the distinction is left as an open question, see section 13).

### 4.2 Pinning and caching the dependency closure

The naive reading of "cache the `[server]` deps" is five small packages worth 112 kB. The measurement from the 2026-11-28 04:19 UTC run says otherwise: the `[server]` step was 2.78 s and 112 kB, but the **wheel** step dragged in numpy 15.7 MB plus jinja2, MarkupSafe, diskcache and typing-extensions from PyPI and forced numpy 2.1.3 -> 2.5.5, and `cloudflared` pulled **40,334,417 bytes** from GitHub `latest`. Total third-party egress per session: **~56.4 MB**. The five named packages were 0.2 % of the traffic.

The real prize was never the bandwidth. It was that the dependency set could no longer float.

The closure was therefore pinned in full - the `[server]` extra *plus* the wheel's own dependency closure plus `cloudflared` - and cached in a private dataset, `thsigit/llm-server-deps-py313` (v2). Built on the local host with Python 3.14 but downloaded for the image's Python 3.13:

```bash
pip download --only-binary=:all: --python-version 3.13 --no-deps <pins>
```

### 4.3 What exactly is in the dataset

Verified with `kaggle datasets files thsigit/llm-server-deps-py313`:

| File | Size |
|---|---|
| `MANIFEST.sha256` | 1,001 |
| `cloudflared` | 40,334,417 |
| `numpy-2.5.5-cp313-cp313-manylinux_2_27_x86_64.manylinux_2_28_x86_64.whl` | 15,713,899 |
| `jinja2-3.1.6-py3-none-any.whl` | 134,899 |
| `pydantic_settings-2.16.3-py3-none-any.whl` | 82,679 |
| `typing_extensions-4.16.0-py3-none-any.whl` | 45,571 |
| `diskcache-5.6.3-py3-none-any.whl` | 45,550 |
| `markupsafe-3.0.4-cp313-cp313-manylinux2014_x86_64.whl` | 23,017 |
| `sse_starlette-3.7.1-py3-none-any.whl` | 18,969 |
| `starlette_context-0.5.1-py3-none-any.whl` | 12,836 |

Two dataset traps, both paid for in blood and both worth writing down: `kaggle datasets create` **silently skips subdirectories** ("use '--dir-mode'"), so the first version shipped only `cloudflared` plus the manifest and had to be re-uploaded flat as v2; and a dataset version **replaces the whole file set**, so the directory must stay flat forever. `kaggle datasets version` has no `-d` flag either - it reads the id from `dataset-metadata.json`.

### 4.4 Offline installs, so a missing wheel fails loudly

Both pip calls in the notebook now carry `--no-index --find-links`:

```python
run([sys.executable, "-m", "pip", "install", "--no-index",
     "--find-links", deps_dir, "--force-reinstall", wheel_path],
    "wheel install (pinned, offline)")
run([sys.executable, "-m", "pip", "install", "--no-index", "--find-links", deps_dir,
     "sse-starlette==3.7.1", "starlette-context==0.5.1", "pydantic-settings==2.16.3"],
    "server deps (pinned, offline)")
```

`--no-index` is the entire point: pip may now use only the dataset or packages already in the Kaggle image, so a missing wheel is a **hard, visible failure** instead of a silent PyPI fetch of whatever version was newest that afternoon. `uvicorn` and `fastapi` still come from the image - they were already satisfied in the verified run.

The `cloudflared` binary needed its own treatment, because dataset mounts are read-only. It is copied out of the mount, chmod-ed, and checked against a pinned hash before it is allowed to run:

```python
CLOUDFLARED_VERSION = '2026.11.2'
CLOUDFLARED_SHA256 = '56f13335143ec0e22772963290683a84a04114a35ec64cbc794a4d39ff9bb8cf'
CLOUDFLARED_URL = (f'https://github.com/cloudflare/cloudflared/releases/download/'
                  f'{CLOUDFLARED_VERSION}/cloudflared-linux-amd64')
```

A mismatch calls `sys.exit(1)`; the fallback is the pinned release URL, never `latest`. The dataset mount layout is discovered at runtime by `find_dir()`, which checks `/kaggle/input/<slug>`, `/kaggle/input/datasets/<owner>/<slug>` and then walks the tree - because the three attached datasets do not all mount the same way.

### 4.5 Verification run, version 10: the whole point of the exercise

```bash
kaggle kernels push -p ~/kaggle-b3 -t 900
kaggle kernels logs thsigit/llm-qwen2-5-coder-7b-instruct/10
```

That run went straight to `RUNNING` and the log (98 raw JSON lines, 7,578 chars) contained:

| Check | Result |
|---|---|
| `Collecting ` lines | **0** - nothing was resolved from PyPI |
| `Downloading ` lines | **0** - no wheel came off the internet |
| `--no-index --find-links` | 2 occurrences, both pip calls |
| `Deps dataset:` | `/kaggle/input/llm-server-deps-py313` |
| wheel step | `Successfully installed MarkupSafe-3.0.4 diskcache-5.6.3 jinja2-3.1.6 llama-cpp-python-0.3.36 numpy-2.5.5 typing-extensions-4.16.0` |
| server-deps step | `Successfully installed pydantic-settings-2.16.3 sse-starlette-3.7.1 starlette-context-0.5.1` |
| `Bootstrap OK` | present |
| `SERVER READY` | `http://127.0.0.1:8080/v1` (t = 100.3 s) |
| `READY base=` | `https://sir-volleyball-accountability-senators.trycloudflare.com/v1` (t = 106.4 s) |
| `STOP URL:` | printed (t = 110.4 s) |
| `Cleanup done` | **absent** - the run was cancelled during the hold cell |
| `Traceback` / `FAILED` | 0 |

Every pinned version in the dataset is exactly the version the run installed - the closure holds byte-for-byte. The only pip noise left is the same 7 dependency-conflict warnings about pre-existing image packages (`ydata-profiling` and `numba` want numpy < 2.4 / < 2.3, `gradio` wants pillow < 13). Those were present before pinning as well; they are the reason the run must stay pinned rather than "upgraded".

Cost: 1.41 h -> 1.54 h used, i.e. **+0.13 GPU-h** for a run that reached `READY base=` in 106 s and then sat in the hold.

### 4.6 Version 14: the end-to-end proof, in the TUI

```bash
kaggle kernels push -p ~/kaggle-b3 -t 3600
```

Straight to `RUNNING`, same markers as version 10 (0 `Collecting`, 0 `Downloading`, two `--no-index`, both `Successfully installed` lines). The proxy hand-off then took one POST:

```text
POST http://127.0.0.1:8087/_set  {"url": "https://<tunnel>.trycloudflare.com"}
-> {"ok":true,"target":"https://<tunnel>.trycloudflare.com",
    "model_id":"/kaggle/input/datasets/thsigit/qwen2-5-coder-7b-instruct-q4-k-m-gguf/Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf",
    "alias":"kaggle-qwen-coder-7b"}
```

- `GET http://127.0.0.1:8087/v1/models` -> the stable alias
- `GET https://kaggle.home.arpa/v1/models` -> the same alias, from the LAN
- a chat completion on **both** endpoints -> `{"content":"OK"}`, `finish_reason:"stop"`
- `opencode run -m kaggle/kaggle-qwen-coder-7b "Reply with exactly one word: READY"` -> `READY`

The upstream model id is the full GGUF path, so an agent that bypasses the proxy alias must send that exact string as `model`. Through the proxy, `kaggle-qwen-coder-7b` is the id to use.

### 4.7 The push semantics, learned the hard way

`kaggle kernels push` is not an upload. It is an upload *and* a GPU-hour, and the newest push **supersedes the running session**. Observed on version 10: `RUNNING` -> `QUEUED` -> `CANCEL_ACKNOWLEDGED` within about two minutes of a second push landing. Version 11, pushed while 10 was live, never produced a log at all - `kaggle kernels logs .../v11` is empty, because the queue is not shared and the cancellation lands on whichever session was newest.

Version churn is the visible symptom: this session produced versions 9 through 15, each push creating a version whether or not it ran. That churn is harmless (27 KB per version, zero quota, no API version limit) and it is even useful, because the version number is what lets you pin your log read:

```bash
kaggle kernels logs thsigit/llm-qwen2-5-coder-7b-instruct/14   # pin the version
```

The unpinned form flaps between versions and returns the wrong (usually empty) log. The rule is one line long: **push once, then watch that version**.

### 4.8 The queue, and the price of waiting

| Wait observed | Outcome | Quota cost |
|---|---|---|
| 13 min (version 9) | cancelled before any cell ran | 0 |
| ~1 h (version 11) | cancelled, no log | 0 |
| ~2 h (version 15) | cancelled by the operator | 0 |
| 0 (versions 10, 14) | ran to `READY` in ~106 s | +0.13 GPU-h |

Queuing is free. That is the single most reassuring fact in this report: the T4 backlog can be two hours long and the weekly counter does not move. The counter at the time of writing is **2.43 h used / 27.57 h remaining of 30 h**, refreshing 2026-12-05.

The one expensive exception is an **interactive web session**, measured at **0.884 GPU-h per wall-hour** - and it is invisible to the CLI while it burns.

### 4.9 The interactive-session API: 409, ALREADY_EXISTS

The operator's hypothesis was reasonable: an interactive session might skip the queue, and once one is running a CLI push might start immediately. The web UI's interactive sessions are created by an endpoint the SDK does expose, so it was probed directly:

```python
req = ApiCreateKernelSessionRequest()
req.slug = "thsigit/llm-qwen2-5-coder-7b-instruct"
req.language = "python"; req.kernel_type = "notebook"
req.docker_image = "gcr.io/kaggle-private-byod/python@sha256:de153e..."
req.machine_shape = "NvidiaTeslaT4"; req.enable_internet = True
k.kernels.kernels_api_client.create_kernel_session(req)
```

The answer was a conflict, not a session:

```json
{"error":{"code":409,"message":"There is a session already running with the provided kernel.","status":"ALREADY_EXISTS"}}
```

...while `kaggle kernels status` reported `CANCEL_ACKNOWLEDGED`. So the kernel still counts as busy after its last run was cancelled, and the CLI cannot create the interactive session that the web UI can. The hypothesis remains untested, and the interactive path remains invisible to the CLI in every other way too: no version, no logs, no session id for `cancel-session/{kernel_session_id}`, and no endpoint that lists them.

### 4.10 The model that answers but does not obey

Here is the bug report that made this part worth writing. In the OpenCode TUI:

```text
Plan - Qwen2.5 Coder 7B Instruct (Kaggle T4) - 29.8s
what is the capital of france
The capital of France is Paris.
Plan - Qwen2.5 Coder 7B Instruct (Kaggle T4) - 27.9s
{"name": "task_new", "arguments": {}}
{"name": "task_new", "arguments": {"description": "Testing Qwen2.5 Coder 7B Instruct (Kaggle T4) from within opencode TUI"}}
```

Three separate things are wrong, and they have been conflated into one feeling of "this model is different":

1. **The tool call arrived as text.** The JSON envelope was printed into the message body instead of being executed as a tool call. The leading suspect is llama-cpp-python 0.3.36's OpenAI-compatible layer, which does not parse Qwen2.5-Coder's `<tool_call>` blocks by default; the model writes the envelope itself and the server hands it over as content. The fix order is: `--chat_format chatml-function-calling` in llama-cpp-python, then the native llama.cpp `llama-server` with `--jinja` (its release binary can be cached in the deps dataset the same way `cloudflared` was), and only as a last resort a proxy-side rewrite of `<tool_call>` blocks into proper `tool_calls` deltas. **This is a hypothesis, not a measurement** - the raw SSE has not been captured yet, and until it is, the cause stays a hypothesis.
2. **Every request retried.** `! retrying (attempt 2): OpenAI Chat stream ended without finish_reason` - the AI SDK's way of saying the stream ended without a `finish_reason`. The proxy's SSE guard from Part 4 only fires when the upstream ends with neither `[DONE]` nor a `finish_reason`; if the upstream sends `[DONE]` and stops, the guard stays silent and the client retries. The fix belongs in the proxy: when a stream ends cleanly with `[DONE]` but no `finish_reason`, inject a final `{"choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}` chunk, and keep the error event for genuinely truncated streams.
3. **The TUI was in `plan` mode.** `default_agent` is `plan` in `opencode.json`, and the status line says so. In plan mode the agent cannot edit files, whatever model it is running. That accounts for a large part of the "it does not work like the other models" feeling, and it has nothing to do with the GPU.

Thirty seconds for "Paris" is the fourth, boring explanation: a 7B Q4_K_M on a T4, a ~15k-token prompt, and a retry on top.

### 4.11 Which address should the three machines use

The proxy is one process on FedoraWSL, listening on `127.0.0.1:8087`. DebianWSL and the Windows host are separate machines; `127.0.0.1:8087` there means their own loopback, where nothing listens. The LAN name works from all three because of the SSH reverse tunnel and the Caddy vhost:

```text
kaggle.home.arpa -> homelab Caddy :443 -> homelab loopback :8087
                  -> ssh -R 127.0.0.1:8087:127.0.0.1:8087 homelab -> FedoraWSL proxy
```

Recommendation: **one canonical URL, `https://kaggle.home.arpa/v1`, in the FedoraWSL, DebianWSL and Windows copies of `opencode.json`**, and keep `http://127.0.0.1:8087/v1` as a FedoraWSL-only fallback and diagnostic. The saved hop and TLS handshake are noise next to a 30-second inference; the single URL is worth far more than the milliseconds. Both forms depend on the same two FedoraWSL processes; only the LAN form additionally depends on homelab and its certificate.

The proxy is also due a small honesty fix: with the upstream tunnel dead, `/v1/models` currently answers `500 Internal Server Error`, because the `httpx` error path on that route is uncaught. It should be a `502` with a JSON body naming the upstream URL - a fixed address pointing at a dead tunnel should say so.

### 4.12 The ledger and the skill

The remaining work is now a task rather than a vague intention: `TASK-make-kaggle-qwen2-5-coder-7b-behave-like-a-normal-opencode-model.md`, with eight items covering the URL decision, the SSE capture, the three tool-call fixes, the `finish_reason` injection, the 502, a `systemd --user` unit for the reverse tunnel, the TUI re-test in `code` mode, and finally archiving the now-complete dependency-pinning task.

The reusable parts of the session were folded back into the `kaggle-llm-inference` skill rather than left to rot in a transcript: the `create-session` 409 semantics, the tool-call parsing gap in llama-cpp-python, the two-case `finish_reason` rule, and the "proxy must not answer with a bare 500" rule.

## 5. Diagnosis

- **Reproducibility is a dependency graph, not a wish.** The `[server]` extra was 0.2 % of the traffic and 100 % of the risk; the old kernel's `starlette-context<0.4` pin had been silently dropped by a floating install. Pinning the closure was the work; the dataset was only the delivery mechanism.
- **`--no-index` turns a silent drift into a loud failure.** Offline installs are not primarily an offline trick - they are a tripwire. A wheel that is not in the dataset fails the session in seconds instead of quietly installing something else.
- **The queue is a scheduling system, not a failure.** Two hours of `QUEUED` cost zero quota. Cancelling a queued run is free, so waiting is not a decision with a budget - only *running* has a price.
- **The newest push is the one that lives.** Push is an invocation, not an upload; the second push cancels the first, and the queue does not transfer.
- **A model that cannot call tools is a completion engine.** The proxy and the tunnel were flawless; the missing piece was in the OpenAI-compatible layer of the model server, which is exactly the layer nobody looks at when the text looks fine.
- **"It does not work like the other models" was three complaints wearing one coat**: a tool call emitted as text, a retry caused by a missing `finish_reason`, and a `plan` mode that forbids edits. Only the first two belong to the model server.

## 6. Preliminary Assessment

| Symptom | Leading cause | Confidence |
|---|---|---|
| Tool call printed as text | llama-cpp-python 0.3.36 does not parse Qwen `<tool_call>` blocks by default | Medium - raw SSE not yet captured |
| `retrying (attempt 2)` on every request | upstream stream ends without `finish_reason`; the Part 4 proxy guard only fires when `[DONE]` is also missing | Medium - same missing capture |
| ~30 s per trivial answer | 7B Q4_K_M on a T4 with a ~15k-token prompt, times two because of the retry | High |
| No file edits possible | `default_agent: plan` in `opencode.json` | Confirmed |
| Endpoint "gone" after the session | the tunnel died with the kernel; the proxy still holds the stale target | Confirmed |
| `500` from `/v1/models` with a dead upstream | uncaught `httpx.RequestError` on that route | Confirmed |

## 7. Solution Summary

- The superseded kernel is deprecation-banned at version 26 and is now invisible to the API; the manual web-UI step that Part 4 called blocked is closed.
- All internet-fetched dependencies are pinned in `thsigit/llm-server-deps-py313` (private, v2) and installed with `--no-index --find-links`; `cloudflared` is sha256-verified against a pinned release.
- The pinned install path is verified end to end on versions 10 and 14: zero `Collecting`, zero `Downloading`, `READY base=`, and a working agent round trip through both the local and LAN addresses.
- A push means one version and one session; watch that version, and never push while a session is live.
- The remaining model-level defects (tool calls, `finish_reason`, the bare 500) are written down as eight concrete items in the task ledger, with the raw-SSE capture named as the next measurement.

## 8. Verification

| Item | Result | Evidence |
|---|---|---|
| Old kernel deprecation | PASS | Version 26 banner, `push --no-run`, 0 quota; today `kernels list --mine` shows only the replacement and the API answers 403 |
| Dependency pinning | PASS | `thsigit/llm-server-deps-py313` v2, 8 pinned wheels + `cloudflared` + `MANIFEST.sha256` |
| Offline install | PASS | Version 10 log: 0 `Collecting`, 0 `Downloading`, 2x `--no-index`, `Deps dataset: /kaggle/input/llm-server-deps-py313` |
| Pinned versions | PASS | `Successfully installed ... numpy-2.5.5 ... sse-starlette-3.7.1 starlette-context-0.5.1 pydantic-settings-2.16.3` |
| Bootstrap and readiness | PASS | `Bootstrap OK`, `SERVER READY http://127.0.0.1:8080/v1`, `READY base=`, `STOP URL:` |
| Live agent round trip | PASS | `opencode run -m kaggle/kaggle-qwen-coder-7b` -> `READY`; chat completion -> `{"content":"OK"}`, `finish_reason:"stop"` on both addresses |
| Quota accounting | PASS | +0.13 GPU-h for a run to `READY`; queued and cancelled runs cost 0; 2.43 h used / 27.57 h remaining |
| Proxy hand-off | PASS | `POST /_set` probes the upstream and returns the alias; `/v1/models` shows `kaggle-qwen-coder-7b` |
| Interactive session API | BLOCKED | `CreateKernelSession` -> 409 `ALREADY_EXISTS` while the kernel still counts as busy |
| Tool calling from the TUI | FAIL (open) | Tool call emitted as text; raw SSE capture still pending |
| Streaming `finish_reason` | FAIL (open) | `retrying (attempt 2)` on every request; proxy-side fix identified, not yet implemented |
| Proxy error shape | FAIL (open) | `/v1/models` answers `500` when the upstream tunnel is dead; should be `502` |

## 9. Pending Actions

- Capture the raw upstream SSE from a live session and settle whether llama-cpp-python 0.3.36 emits a `finish_reason` and how it renders Qwen tool calls.
- Implement the tool-call fix, in this order: `--chat_format chatml-function-calling`, native `llama-server --jinja` (binary cached in the deps dataset), proxy-side `<tool_call>` normalization.
- Implement the proxy-side `finish_reason` injection and turn the dead-upstream `500` into a `502` with the upstream URL.
- Verify the canonical URL from DebianWSL and from the Windows host (DNS, certificate trust), then set `https://kaggle.home.arpa/v1` in all three `opencode.json` copies - with a backup of each file first.
- Put the reverse tunnel under a `systemd --user` unit with `Restart=always` and `ServerAlive*` so `kaggle.home.arpa` survives a dropped SSH connection.
- Re-test in the TUI with the `code` agent rather than `plan`, and record the latency.
- Archive `TASK-cache-pin-kaggle-server-deps.md` once the above passes; its verification section is already complete.

## 10. Recommendations

- Pin the closure, not the headline package. The five packages nobody worries about were 0.2 % of the traffic; the one nobody looked at was the risk.
- Prefer `--no-index` for any session that must be reproducible. A tripwire that fires in seconds beats a drift that surfaces a week later.
- Push once per session and watch the version you pushed. The second push is not a refresh; it is a cancellation with extra steps.
- Queuing is free, so do not cancel a queued run out of anxiety - but do cancel it before pushing again.
- Before blaming the model, check the agent mode. `plan` mode explains a remarkable number of "the model is broken" reports.
- When a model server speaks a dialect of the OpenAI API, the dialect is the bug. Capture the raw SSE before theorising; this report's biggest gaps are exactly the places where nobody looked at the bytes.
- Make the proxy name its failures. A `502` with the upstream URL is a diagnosis; a `500` is a shrug.

## 11. Relevant Files

| Path | Role |
|---|---|
| `~/kaggle-b3/main.ipynb` | Push package (11 cells): artifact validation, offline pinned installs, server, tunnel, stop control, hold, cleanup |
| `~/kaggle-llm-fallback-b3.ipynb` | Local mirror of the same notebook |
| `~/kaggle-b3/kernel-metadata.json` | Kernel metadata, three dataset attachments, `enable_gpu: true` |
| `~/kaggle-b3/deps-dataset/` | Source of the pinned deps dataset (flat wheels + `cloudflared` + `MANIFEST.sha256`) |
| `~/kaggle-b3/README.md` | Operator flow, push semantics, proxy wiring, verified run records |
| `~/.local/bin/kaggle-proxy.py` | Proxy, UI, `/_set`, `/_status`, alias translation, SSE truncation guard |
| `~/.config/opencode/opencode.json` | `kaggle` provider (`http://127.0.0.1:8087/v1`, inline key), `default_agent: plan` |
| `~/.config/systemd/user/kaggle-proxy.service` | Proxy unit |
| `~/.config/systemd/user/kaggle-proxy-tunnel.service` | SSH reverse tunnel to homelab loopback |
| `~/.opencode/plan/active/TASK-cache-pin-kaggle-server-deps.md` | Pinning task with the version 10 and 14 verification records |
| `~/.opencode/plan/active/TASK-make-kaggle-qwen2-5-coder-7b-behave-like-a-normal-opencode-model.md` | The eight open items from section 4.12 |
| `~/.opencode/plan/archive/TASK-retire-old-kaggle-kernel.md_2026-11-28.md` | Archived retirement record (deprecate-in-place) |
| `~/.config/opencode/skills/kaggle-llm-inference/SKILL.md` | Skill, patched with this session's gotchas |
| `homelab:/srv/repo/nix-lab/ai-common/kaggle-proxy.nix` | Caddy vhost for `kaggle.home.arpa` |

## 12. If It Recurs

- `OpenAI Chat stream ended without finish_reason` means the upstream ended the stream without a `finish_reason` and the Part 4 guard did not fire (the guard needs *both* `[DONE]` and `finish_reason` missing). Check the current `READY base=` first, then the kernel's `n_ctx`.
- A tool call that appears as JSON text in the message body is an upstream tool-call parsing problem, not an agent problem.
- `kaggle kernels logs <kernel>` (unpinned) flaps between versions. Pin it: `kaggle kernels logs <kernel>/<N>`.
- The log-stream endpoint answers 500 while a kernel is queued. A follower must retry; a single-shot reader gives up.
- `500 Internal Server Error` from `/v1/models` usually means the upstream tunnel died, not that the proxy broke.
- A hung `http://kaggle.home.arpa:8087` from any non-loopback client is expected. Use `https://kaggle.home.arpa`.
- A second `kaggle kernels push` cancels the running session and produces a version with no log.

## 13. Open Questions and Follow-ups

- Was the old kernel **archived** or **deleted** in the web UI? The API's 403 cannot say, and the two have different recovery stories.
- Does an interactive session really skip the queue? The hypothesis is untested because `create-session` refuses while the kernel counts as busy - and the next attempt needs a kernel with no recent run at all.
- Does llama-cpp-python 0.3.36 emit a `finish_reason` at all, or only a bare `[DONE]`? The SSE capture answers this in one command.
- Is the native `llama-server` worth the extra artifact in the deps dataset? If its tool-call support is decisively better, yes; the binary plus its checksum is about 30 MB more to cache.
- 32k of context was enough for a 15k-token agent prompt. A larger model or a longer tool set will eventually want 64k, and the KV cache grows with it.

Generated with MiniMax M3.1 Flash by Cloudflare AI Gateway
