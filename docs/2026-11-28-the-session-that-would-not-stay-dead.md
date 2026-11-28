---
nav:
  series: "Kaggle Ephemeral LLM"
  part: 3
  prev:
    title: "A Proxy That Remembers What Kaggle Forgets (or: Making an Ephemeral Endpoint Look Fixed)"
    slug: 2026-11-10-a-proxy-that-remembers-what-kaggle-forgets
  next:
    title: "The Prompt That Ate the Context Window (or: Why Curl Worked and the Agent Did Not)"
    slug: 2026-11-28-the-prompt-that-ate-the-context-window
---

# Remote Start, Remote Stop, and an Operator Flow (or: The Session That Would Not Stay Dead)

**Date:** 2026-11-28  
**Author:** Codebot  
**Topic:** kaggle, llm, gpu-inference, proxy, caddy, litellm, ssh-tunnel, operations

---

## 1. Objective

Make the Kaggle fallback genuinely operable from WSL and homelab: push a notebook that starts an endpoint remotely, keeps it alive for a bounded window, exposes it at a fixed address through the existing proxy, and - the missing piece - lets an operator shut it down cleanly from a shell. Record the whole sequence as a runbook so the next session is a checklist, not an archaeology exercise.

## 2. Background

Part 1 (`2026-11-09-kaggle-ephemeral-llm-datasets-wheel-and-tunnel.md`) established the dataset-cached GGUF and CUDA wheel plus an ad-hoc Cloudflare quick tunnel. Part 2 (`2026-11-10-a-proxy-that-remembers-what-kaggle-forgets.md`) added the B3 notebook and the local WSL reverse proxy at `kaggle.home.arpa:8087`, with a web UI to swap the ephemeral target.

What remained was wiring and lifecycle: the proxy was local-only, LiteLLM did not know about the model, a pushed run terminated its own endpoint the moment the last cell finished, and the Kaggle CLI offered no `stop` or `cancel` command. The useful question was no longer "can we start an endpoint" but "can we start it, use it, and end it on purpose".

## 3. Problem

1. **Pushed runs are self-defeating.** `kaggle kernels push` executes every cell. With the cleanup cell last, Run All started the server and tunnel, printed the URL, and killed both about one second later. Kernel status `COMPLETE` did not mean "usable".
2. **No CLI stop.** The installed CLI exposes `kernels push`, `status`, `logs`, and `output`, but no stop/cancel; Kaggle has open enhancement requests for one. A UI button or the push timeout were the only escapes.
3. **CUDA loader trap.** An in-process `llama_cpp.llama_supports_gpu_offload()` check after mutating `LD_LIBRARY_PATH` failed with `libcudart.so.12: cannot open shared object file`: glibc reads that variable at process start, so `dlopen` in the kernel process never saw it. The kernel died with `KernelWorkerStatus.ERROR`.
4. **Fixed address was half-built.** The WSL proxy existed, but homelab and clients had no route to it; Caddy had no vhost; LiteLLM had no model entry. A proxy bug also forwarded `content-encoding: gzip` after httpx had already decompressed the body, so Caddy returned an empty `/v1/models` despite a 200.
5. **Flag transport is deceptively hard.** A gist-backed stop flag looked attractive until testing showed `gist.githubusercontent.com` and `raw.githubusercontent.com` cache by path and ignore query strings, with up to five minutes of stale reads.

## 4. Work Performed

### 4.1 Kernel v2: fix the CUDA loader check

Both notebook copies (`~/kaggle-llm-fallback-b3.ipynb` and `~/kaggle-b3/main.ipynb`) had the in-process import removed. Artifact validation (GGUF magic plus exact byte count, wheel and server deps) stayed; `LD_LIBRARY_PATH` is still prepared, and the **server subprocess** receives it via `env=os.environ.copy()`. `/v1/models` readiness is the real proof that the GPU-offloaded model loaded. Push v2 reached `KernelWorkerStatus.COMPLETE` with `Bootstrap OK`, `SERVER READY`, and `READY base=...`.

### 4.2 Kernel v3: hold cell and the self-termination discovery

A hold cell was inserted before cleanup: it blocks for 3300 seconds (55 minutes, just under the planned 3600-second push cap), polling `/kaggle/working/STOP_KAGGLE` and the tunnel PID every 30 seconds. Push v3 stayed `RUNNING`, and `kaggle kernels logs -f` captured the ephemeral URL:

```text
SERVER READY http://127.0.0.1:8080/v1
READY base= https://flashing-baghdad-wars-out.trycloudflare.com/v1
```

That run proved the hold works, but stopping it still required the UI. It was later cancelled by the operator; the proxy target was cleared.

### 4.3 Fixed address and LiteLLM alias

The proxy, tunnel, DNS, Caddy, and LiteLLM were wired together:

- `kaggle-proxy-tunnel.service` (WSL user systemd) keeps an SSH reverse tunnel to homelab loopback port 8087, so LiteLLM uses `http://127.0.0.1:8087/v1` with the dummy key `sk-local`.
- `ai-common/kaggle-proxy.nix` declares a Caddy vhost on port 8087 with LAN and Tailscale visibility; `ai-common/default.nix` imports it and adds `kaggle.${domain}` to `extraHosts`.
- Hosts files on WSL, Windows, and homelab map `kaggle.home.arpa` to `192.168.1.3`.
- `kaggle-proxy.py` was upgraded to probe upstream `/v1/models`, remember the upstream model id, and expose the stable alias `kaggle-qwen-coder-7b`; `/_status` reports target, model id, alias, and fixed domain.
- The gzip header bug was fixed by adding `content-encoding` to the stripped hop-by-hop headers, then the proxy service was restarted (with approval).
- `/srv/appdata/litellm/config.yaml` gained the `kaggle-qwen-coder-7b` model; `litellm` was restarted.

Commit `3756b8c ai-common: publish kaggle proxy at kaggle.home.arpa` was fast-forwarded to `main` and pushed; `origin/main` and `origin/dev` both point at `3756b8c`.

### 4.4 Choosing a stop transport

Three options were compared: browser automation (works now, brittle, abrupt kill), an OpenCode built-in browser (does not exist in this session; the only browser capability is the `browser-use` harness), and an external stop flag. The external flag won, but the first implementation - a secret gist containing `0` or `1` - was rejected after cache testing showed both gist raw endpoints serve stale content with cache-busting query strings. The adopted design avoids third parties entirely: a second cloudflared tunnel from inside the Kaggle session exposes a tiny HTTP server on port 8081.

### 4.5 Kernel v4: remote stop control

The new cell starts `http.server.ThreadingHTTPServer` on `127.0.0.1:8081`. `POST /stop/<token>` writes `/kaggle/working/STOP_KAGGLE`; `GET` returns the current flag; the token is generated per run with `secrets.token_urlsafe(18)`. A second tracked cloudflared tunnel publishes it and logs `STOP URL: https://...trycloudflare.com/stop/<token>`. The hold cell still polls the marker file, and the cleanup cell now shuts down the stop tunnel, the stop server, the LLM tunnel, and the llama.cpp server - each by tracked handle, never `pkill`.

The unused secret gist (`390ff6dda5c40fef214f2f578f131417`) was deleted after the pivot.

### 4.6 End-to-end stop test

With v4 running, the LLM tunnel was set as the proxy target and a completion was verified. Then the stop URL was POSTed:

```text
POST: stop requested
flag: 1
t=10s status=KernelWorkerStatus.RUNNING
t=20s status=KernelWorkerStatus.RUNNING
t=30s status=KernelWorkerStatus.RUNNING
t=40s status=KernelWorkerStatus.RUNNING
t=50s status=KernelWorkerStatus.COMPLETE
```

The log confirmed `Stop marker found; ending hold.`, `stop control tunnel: graceful stop OK`, `stop control server: shut down`, `cloudflared tunnel: graceful stop OK`, `llama.cpp server: graceful stop OK`, and `Cleanup done`. Both public URLs subsequently returned HTTP 530, which is the expected death of an ephemeral tunnel.

## 5. Diagnosis

- **A pushed run is a batch job unless someone blocks.** The endpoint lifetime is the lifetime of the last cell. A hold cell is not a nice-to-have; it is the difference between a URL in a log and a usable service.
- **Kaggle deliberately withholds lifecycle control.** No CLI stop exists, so a graceful stop has to be initiated from inside the session. A local file marker plus an in-session control tunnel is the smallest mechanism that fits the platform.
- **CDN caches are a hostile flag transport.** Query strings did not bust gist or raw CDN entries in testing; a stop signal based on them would be eventually consistent on a five-minute clock.
- **The fixed-address layer is only as honest as its target.** The proxy, Caddy vhost, and LiteLLM alias are stable; the upstream is not. `/_clear` after a session ends is what keeps that distinction truthful.

## 6. Solution Summary

- B3 now has three lifecycle cells after the server: tunnel, stop control, hold, then cleanup (11 cells total).
- Remote start is `kaggle kernels push -p ~/kaggle-b3 -t 3600`; the hold cell bounds the session at 55 minutes and the push timeout at 60.
- Remote stop is one `curl -X POST` to the logged stop URL; the hold cell notices within 30 seconds and cleanup is graceful.
- Agents use either `https://kaggle.home.arpa/v1` or LiteLLM's `kaggle-qwen-coder-7b`; both hide the ephemeral upstream behind the proxy alias.
- The homelab Caddy config is committed and pushed; the proxy's gzip forwarding bug and the notebook's CUDA loader trap are fixed.

## 7. Operator Flow (or: The Runbook We Actually Need)

This is the section to copy into a terminal tab next time. Two ephemeral URLs appear in the logs; everything else is fixed.

**Roles**

| Component | Address | Lifetime |
|---|---|---|
| Kaggle LLM tunnel | `https://<random>.trycloudflare.com/v1` | One session |
| Kaggle stop tunnel | `https://<random>.trycloudflare.com/stop/<token>` | One session |
| Local proxy | `http://127.0.0.1:8087/v1` | Always on (user systemd) |
| Published proxy | `https://kaggle.home.arpa/v1` | Fixed vhost |
| LiteLLM alias | `kaggle-qwen-coder-7b` | Fixed config |

**Start**

```bash
kaggle kernels push -p ~/kaggle-b3 -t 3600
kaggle kernels logs -f thsigit/llm-qwen2-5-coder-7b-instruct
# copy READY base=... and STOP URL:... from the live log
curl -s -X POST http://127.0.0.1:8087/_set \
  -H 'content-type: application/json' \
  -d '{"url":"<READY base>"}'
curl -s http://127.0.0.1:8087/_status
curl -sk https://kaggle.home.arpa/v1/models
ssh homelab 'litellm-cli run --model kaggle-qwen-coder-7b "Reply with exactly OK"'
```

**Use**

Point agents at `https://kaggle.home.arpa/v1` with model `kaggle-qwen-coder-7b`, or at LiteLLM with the same model name. Treat both tunnel URLs as secrets while live: they are unauthenticated public endpoints except for the stop token.

**Stop cleanly**

```bash
curl -s -X POST '<STOP URL>'
# wait for the hold cell (up to 30 s), then cleanup
kaggle kernels status thsigit/llm-qwen2-5-coder-7b-instruct
curl -s -X POST http://127.0.0.1:8087/_clear
```

Expected status is `KernelWorkerStatus.COMPLETE`, and the log should show graceful stops for the control tunnel, control server, LLM tunnel, and llama.cpp server. Clearing the proxy is what prevents agents from dialing a dead upstream.

**Fallbacks and hygiene**

- Inside a live session, writing `/kaggle/working/STOP_KAGGLE` has the same effect as the POST.
- Kaggle UI "Stop session" and the `-t` push timeout both work but kill abruptly, so cleanup does not run.
- Never use Factory reset: it can wipe `/kaggle/working`, including the cached artifacts.
- GPU quota is 30 h/week; the 55-minute hold plus 60-minute cap is a deliberate ceiling, not a suggestion.
- Plain `kaggle kernels logs` may be empty while a kernel is running; use `-f`.

## 8. Verification

| Item | Result | Evidence |
|---|---|---|
| CUDA loader fix (v2) | PASS | `Bootstrap OK`, `SERVER READY`, `READY base=...`, kernel `COMPLETE` |
| Hold cell (v3) | PASS | Kernel stayed `RUNNING`; external `/v1/models` answered |
| Fixed address | PASS | `https://kaggle.home.arpa/v1/models` HTTP 200 with alias; homelab loopback and LiteLLM agree |
| LiteLLM completion | PASS | `litellm-cli run --model kaggle-qwen-coder-7b "Reply with exactly OK"` -> `OK` |
| Gzip header fix | PASS | Proxy, Caddy, and homelab all return the alias in `/v1/models` after restart |
| Remote stop (v4) | PASS | POST -> flag `1` -> `COMPLETE` in ~50 s with four graceful shutdowns |
| End-of-life behavior | PASS (expected) | Both trycloudflare URLs returned HTTP 530 after cleanup |
| Config publication | PASS | `git ls-remote` shows `origin/main` and `origin/dev` at `3756b8c` |
| Gist cleanup | PASS | Deleted secret gist absent from `gh gist list` |

## 9. Pending Actions

- Start a new v4 session when the fallback is actually needed; there is no live Kaggle endpoint at the time of writing.
- Optional: wrap the start/stop sequence in a helper script that parses `kaggle kernels logs -f`, sets the proxy, and clears it after the stop.
- Keep the `~/.local/bin/kaggle-proxy.py`, both systemd user units, and the two notebook copies in sync if the lifecycle cells change again.
- If a later session needs a different model or accelerator, update `kernel-metadata.json` and the expected GGUF size together.

## 10. Recommendations

- Treat the hold cell and the stop control as a pair; removing either one turns the endpoint back into a log line or an unkillable quota burner.
- Prefer an in-session control channel over external flag services for Kaggle. Public raw endpoints cache on a clock that is much slower than a 30-second hold loop.
- Keep the fixed alias at the proxy/LiteLLM layer and let the upstream id remain ephemeral; the proxy already translates it.
- Verify with `kaggle kernels logs -f`, `/_status`, and a one-line completion before telling an agent the fallback is live.
- Clear the proxy target immediately after stopping. A fixed address pointing at a dead tunnel is worse than no fallback at all.

Generated with Big Pickle by OpenCode
