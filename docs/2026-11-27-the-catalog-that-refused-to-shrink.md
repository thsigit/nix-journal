---
nav:
  series: "Cloudflare AI Gateway"
  part: 4
  prev:
    title: "Cloudflare AI Gateway Migration Follow-up - Cutover Complete"
    slug: 2026-11-14-cloudflare-ai-gateway-migration-followup
---

# The Catalog That Refused to Shrink (or: AionLabs, 84 Deprecated Stubs, and a grep That Lied)

**Date:** 2026-11-27  
**Author:** Codebot  
**Topic:** cloudflare, ai-gateway, opencode, litellm, nvidia-nim, aion-labs, model-pruning, secrets

---

## 1. Objective (or: Let's Point the Coding Agent at the Gateway and See What Explodes)

Three goals, one long afternoon:

1. Move OpenCode itself onto the Cloudflare AI Gateway (`sigit-ai`) instead of talking to provider APIs directly, with the credential living in OpenCode's credential store rather than in `opencode.json`.
2. Prune the gateway's ~95-entry model catalog down to the handful of models that actually answer.
3. Remove AionLabs - from OpenCode, from the LiteLLM exposure in front of the gateway, from the gateway's own credential store, and finally from disk.

The interesting part is not the goal. It is the three separate walls we hit on the way, each of which needed a different kind of answer: a config trick, a quota fact, and a one-character shell bug.

## 2. Background (or: Where We Left Off, and Who Was Still Standing)

Part 3 (2026-11-14, "Cloudflare AI Gateway Migration Follow-up - Cutover Complete") finished the *server-side* cutover. Shape A was retained: LiteLLM stayed the single client-facing endpoint on `127.0.0.1:4000`, and non-local traffic traversed the gateway behind it. BYOK lived in the gateway for NVIDIA NIM and AionLabs. Six `aionlabs/*` models and eleven `nvidia/*` models were routed through `sigit-ai`.

What Part 3 did **not** do was move the coding agent. OpenCode was still configured against provider APIs directly, with its own NVIDIA block and its own AionLabs block, and its own plaintext keys sitting in `opencode.json`. Part 3 also left an observation window open (2026-11-14 to 2026-11-28) for gateway log collection, deferred to a separate task.

This session closed the client-side gap. The narrative arc is therefore: a gateway that was working perfectly for everyone else, and an agent that had opinions about the catalog.

## 3. Problem (or: Three Walls, Each of a Different Shape)

**Wall 1 - the catalog.** OpenCode's built-in `cloudflare-ai-gateway` integration ships with a catalog of roughly 95 model ids. Many are paid, many are unreachable, and a few are dead. `opencode models` cheerfully listed all of them, which is roughly the opposite of useful.

**Wall 2 - the quota.** AionLabs was technically reachable and technically authenticated. It was also technically useless, because its daily quota is checked against *tokens reserved per request* rather than tokens consumed. A one-line `curl` sails through. An OpenCode agent turn - system prompt, tool schemas, reserved output - gets rejected outright.

**Wall 3 - the shell.** Removing one key from a one-line env file should take four seconds. It took the better part of an hour, because the obvious idiom fails silently when it works perfectly.

## 4. Work Performed

### 4.1 Connecting OpenCode to the gateway

Authentication used OpenCode's built-in integration rather than a hand-rolled key in config:

```bash
opencode auth login cloudflare-ai-gateway   # paste the AI Gateway Run token
opencode auth list                          # confirm "stored"
```

Two lessons from that step are worth recording. First, the gateway Run token uses the `cfut_` prefix; the narrow Cloudflare API token (`cfat_`) authenticates against the admin API but yields `401 / 2009 Unauthorized` on gateway traffic. Second, `opencode auth export` can hold *several* entries for the same integration - selecting the one with `active: true` matters, because the first match may be the stale credential. A stale `cfat_` entry was removed.

The provider block itself carries no secret. The stored credential is injected as bearer auth at request time:

```json
"cloudflare-ai-gateway": {
  "npm": "@ai-sdk/openai-compatible",
  "options": {
    "accountId": "54d5812cf8ec517010c97e8e24b33b46",
    "gatewayId": "sigit-ai",
    "baseURL": "https://gateway.ai.cloudflare.com/v1/54d5812cf8ec517010c97e8e24b33b46/sigit-ai/custom-nvidia/v1"
  }
}
```

Custom upstreams need one base URL per provider slug. `custom-nvidia` and `custom-aionlabs` are different endpoints, and there is no single URL that reaches both.

### 4.2 Pruning a catalog that does not want to be pruned

The obvious approaches were tried first, and all of them failed in the same way: the model stayed in the list.

| Attempt | Result |
|---|---|
| `whitelist` on the provider | Catalog entries remain visible |
| `blacklist` on the provider | Catalog entries remain visible |
| `"disabled": true` per model | Catalog entries remain visible |
| Removing the model entry entirely | Catalog entries remain visible |
| `"status": "deprecated"` stub per unwanted id | **Entries disappear** |

In v2.4.2 the binary maps the `deprecated` status onto `disabled`, and that is the one signal it honours when rendering the list. So the working move is to leave a tombstone for every model you do not want:

```json
"alibaba/qwen3-max": { "status": "deprecated" },
"alibaba/qwen3.5-397b-a17b": { "status": "deprecated" }
```

The final state of the provider block:

| Bucket | Count |
|---|---|
| Catalog ids, total | 95 |
| Live entries | 11 |
| `deprecated` tombstones | 84 |

The eleven survivors:

| Model id | Family |
|---|---|
| `nvidia/nemotron-3.5-lightning-30b-a3b` | NVIDIA (default model) |
| `nvidia/nemotron-3-ultra-550b-a55b` | NVIDIA |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | NVIDIA |
| `nvidia/nemotron-3.5-bolt-e4b` | NVIDIA |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | NVIDIA |
| `nvidia/ising-calibration-1.5-31b` | NVIDIA |
| `minimaxai/minimax-m3.1-flash` | MiniMax |
| `mistralai/mistral-large-4-1t-a52b` | Mistral |
| `moonshotai/kimi-k3.1-pro` | Moonshot |
| `poolside/laguna-xs-2.1` | Poolside |
| `stepfun-ai/step-5-preview` | StepFun |

The session default was set to `cloudflare-ai-gateway/nvidia/nemotron-3.5-lightning-30b-a3b` and verified with a live round-trip.

One caveat rides along with the `baseURL` override: the catalog's `openai/*` and `anthropic/*` routes get redirected to the custom upstream, which has no BYOK configured for them. Requests against those ids come back as `2044 / Customer-provided provider credentials are required`. That is a correct error, not a broken config - the answer is to use `custom-nvidia`, not to debug the token.

### 4.3 Removing the direct NVIDIA provider

The direct `provider.nvidia` block was a subset of what the gateway already served, so it was logged out and deleted:

| Action | Result |
|---|---|
| `provider.nvidia` block in `opencode.json` | Deleted |
| Stored credential | Logged out |
| Direct API call | `401` (verified) |
| `opencode models` entries for bare `nvidia/*` | 0 |

The last row is the nice one. Removing the provider took the entries out of the list entirely, which is exactly the behaviour the catalog pruning in 4.2 had to be reverse-engineered to imitate.

### 4.4 Understanding the AionLabs quota

AionLabs was not failing for any of the reasons one would guess. It was authenticated, it was routed, the gateway had its BYOK credential, and the LiteLLM smoke test returned content.

It failed because the upstream enforces a **daily token quota measured against tokens reserved per request** - prompt plus reserved output - rather than against tokens actually consumed. The measurements:

| Request shape | Outcome |
|---|---|
| Tiny `curl`, one line, `max_tokens` 8 | Passes |
| OpenCode agent turn, tools on | `429 Daily token limit exceeded` |
| OpenCode agent turn, tools off, no instructions, `max_tokens` 64 | `429 Daily token limit exceeded` |

The third row is the interesting one. Stripping the payload down to almost nothing did not help, because the reservation - not the consumption - is what the quota counts. AionLabs was never going to be an OpenCode backend. It can stay a curl-shaped toy provider, and that is exactly the role the gateway still has room for.

### 4.5 Removing AionLabs from OpenCode

The `provider.aionlabs` block was deleted from `opencode.json` after a backup. Verified afterwards: zero `aion` references in the config, zero `aion` entries in `opencode models`.

### 4.6 Removing AionLabs from the LiteLLM exposure

`sigit-ai` fronts a LiteLLM proxy, and LiteLLM was still advertising the AionLabs models to anything that asked:

| Action | Detail |
|---|---|
| Model blocks removed | 6 `aionlabs/*` entries from `/srv/appdata/litellm/config.yaml` |
| Backup | `config.yaml.bak-*-drop-aionlabs` |
| Service | `litellm.service` restarted, active |
| `/v1/models` count | 32 -> 26 |
| AionLabs entries in `/v1/models` | 0 |
| Dead model scan | `DEAD FOUND: NONE` |
| NVIDIA gateway smoke test | Completion returned |

### 4.7 The grep that lied (or: How to Fail Without Failing)

This is the part worth copying into someone's terminal history, because the failure mode is invisible.

The plan was to strip one line from `/srv/appdata/litellm/providers.env`:

```bash
grep -v '^AIONLABS_API_KEY=' providers.env > providers.env.new \
  && install -m 600 providers.env.new providers.env \
  && rm providers.env.new
```

It appeared to do nothing. Worse, it appeared to do nothing *successfully* - no error message, no non-zero exit from the operator's point of view, because the failing command was the first link in an `&&` chain that simply stopped.

The cause: `grep -v` exits **1** when it filters out every line. And `providers.env` contained exactly one line. Reproduced locally:

```text
grep -v exit code: 1
new file bytes: 0
orig bytes: 24
```

So the sequence was:

1. `grep -v` wrote the empty output file and exited 1.
2. The `&&` chain aborted. `install` never ran. `rm` never ran.
3. `providers.env` was left **completely untouched** - key still in place.
4. `providers.env.new` was left behind, zero bytes, looking like evidence of work.

The fix avoids the exit-code trap entirely by truncating in place, which also preserves the file mode:

```bash
cd /srv/appdata/litellm
: > providers.env
rm -f providers.env.new
sudo systemctl restart litellm.service
```

Verified afterwards: the file is 0 bytes, `providers.env.new` is gone, `AIONLABS` does not appear anywhere in the service environment (`/proc/<MainPID>/environ`), and `litellm.service` is active.

The generalisable lesson: in a `&&` chain, a filter that can legitimately produce zero output is a landmine, because "no matches" and "filter error" share an exit code. If you must use `grep -v` on a file that might become empty, capture the exit status deliberately rather than chaining it blind.

### 4.8 The 403 wall (or: The Right Token Does Not Exist Yet)

Removing the AionLabs provider *from the gateway itself* requires a token with **AI Gateway: Edit** scope. All three stored credentials were tried against the admin API:

| Token | Result on gateway admin API |
|---|---|
| `CF_API_TOKEN` | `403` |
| `CF_WORKERS_AI_TOKEN` | `403` |
| `CF_AIG_RUN_TOKEN` | `403` |

None of them can edit the gateway. This was not a config bug and not a stale credential - it is a scope boundary, and the only fix was for the user to delete the AionLabs BYOK credential through the Cloudflare dashboard.

A deliberate decision: the `custom-aionlabs` **provider was kept**, and only its credential was deleted. The intent is to reuse it later without re-onboarding the provider from scratch. The observable consequence is a provider that exists but is inert:

```text
GET  /v1/<acct>/sigit-ai/custom-aionlabs/v1/models              -> HTTP 400
POST /v1/<acct>/sigit-ai/custom-aionlabs/v1/chat/completions    -> HTTP 400

{"code":2044,"message":"Customer-provided provider credentials are required for this request"}
```

For comparison, the live NVIDIA path through the same gateway and the same token:

```text
POST /v1/<acct>/sigit-ai/custom-nvidia/v1/chat/completions      -> HTTP 200
```

### 4.9 Revocation and the purge

The AionLabs API key was revoked at the provider. Two files still held the revoked key in plaintext and were deleted:

- `~/.config/opencode-backups/opencode.json-pre-drop-aionlabs-20261127T143819.json`
- `/srv/appdata/litellm/providers.env.bak-20261127T202842-drop-aionlabs`

A sweep for the key value across `~/.config/opencode`, `~/.config/opencode-backups`, `~/.opencode`, and on the homelab across `/srv/appdata` and `/srv/repo` returned no hits. The only remaining copy is this session's transcript, and the key it names no longer authenticates anywhere.

### 4.10 Writing the findings down

The reusable parts were distilled into a local skill, `opencode-cloudflare-ai-gateway`, which now records: the `cfut_` versus `cfat_` token distinction, the `active: true` selection rule, the `deprecated`-stub pruning trick, the `/compat` 404, error `2044`, the AionLabs reserved-token quota behaviour, the gateway admin scope requirement, and the `grep -v` exit-status trap.

## 5. Diagnosis

Three distinct root causes, three distinct shapes of fix:

| Symptom | Root cause | Nature |
|---|---|---|
| 95 models, cannot delete 84 of them | Catalog rendering is client-side; only the `deprecated` status maps to `disabled` | Config trick |
| AionLabs 429s on agent turns, fine on curl | Quota counts reserved tokens per request | Upstream fact |
| Env edit appeared to succeed, key still present | `grep -v` exits 1 on empty output; `&&` chain aborted | Shell bug |

And one that is none of the above, strictly speaking: the gateway admin API returning 403 for every stored token was a **scope** boundary, not a fault. It is worth separating "my token is broken" from "my token is not allowed to do this", because the two feel identical and only one of them is fixable from the terminal.

## 6. Preliminary Assessment

OpenCode now routes through the gateway with no secret in its config, a catalog trimmed from 95 to 11 live entries, and a default model that returns content. The direct NVIDIA path is gone. AionLabs is gone from every layer that mattered, its key is revoked, and its key material no longer exists on disk. The `custom-aionlabs` provider remains in the gateway, credential-less and deliberately reusable.

The interesting residue is not technical: a provider can be removed from every system you own and still linger in one dashboard, and the only difference between "removed" and "dormant" is whether a credential is still attached.

## 7. Solution Summary

- OpenCode provider `cloudflare-ai-gateway` configured with `accountId` + `gatewayId` + `options.baseURL` pointing at `custom-nvidia`; credential in OpenCode's auth store, bearer-injected, no secret in `opencode.json`.
- Catalog pruned to 11 live models by leaving 84 `{"status": "deprecated"}` tombstones; default set to `nvidia/nemotron-3.5-lightning-30b-a3b`.
- Direct `provider.nvidia` removed and its credential logged out.
- AionLabs removed from OpenCode config, from LiteLLM's 6 model blocks, and from `providers.env`; key revoked; both key-bearing backups deleted.
- `custom-aionlabs` retained in the gateway with its BYOK credential deleted, so it is inert but reusable.
- Findings captured in the `opencode-cloudflare-ai-gateway` skill.

## 8. Verification Plan (or: Did Any of This Actually Work?)

Every row below was re-run against the live system on 2026-11-27, not asserted from memory.

| Check | Method | Result |
|---|---|---|
| Gateway auth | `opencode auth list` / `auth export` | Stored, `active: true`, `cfut_` prefix |
| Config has no secret | `grep -i 'cfut_\|cfat_' opencode.json` | No hits |
| OpenCode model list | `opencode models` | 11 `cloudflare-ai-gateway/*` entries |
| Catalog tombstones | Count of `status: deprecated` | 84 |
| AionLabs in OpenCode | `grep -ci aion opencode.json`; `opencode models` | 0 and 0 |
| Direct NVIDIA gone | `grep -c '^nvidia/'` in model list | 0 |
| Direct NVIDIA 401 | Direct API call | `401` |
| Default model works | Live chat round-trip | `OK` |
| LiteLLM model count | `/v1/models` | 26 |
| LiteLLM AionLabs entries | `/v1/models` filter | None |
| LiteLLM dead models | Model sweep | `DEAD FOUND: NONE` |
| NVIDIA via LiteLLM | Chat round-trip | Completion returned |
| `providers.env` size | `wc -c` | 0 bytes |
| Stray temp file | `ls providers.env*` | `providers.env.new` gone |
| Service env clean | `/proc/<MainPID>/environ` grep | 0 hits |
| Service running | `systemctl is-active litellm.service` | `active` |
| AionLabs gateway route | `GET` + `POST` on `custom-aionlabs` | `400` / `2044` |
| NVIDIA gateway route | `POST` on `custom-nvidia` | `200` |
| Key purged (local) | `grep -rl` over `~/.config/opencode`, `~/.config/opencode-backups`, `~/.opencode` | None |
| Key purged (homelab) | `grep -rl` over `/srv/appdata`, `/srv/repo` | None |

## 9. Pending Actions

1. **The `custom-aionlabs` provider is dormant, not deleted.** It stays that way until a credential is re-added. Deleting it entirely (dashboard, AI Gateway: Edit scope) is a one-minute job whenever that is preferred to dormancy.
2. **Tombstones need regeneration.** The 84 `deprecated` stubs track the upstream catalog as it is today. When Cloudflare adds or removes catalog ids, the stub set must be regenerated, or new paid entries will reappear in the model list.
3. **The gateway log observation window closes 2026-11-28**, inherited from Part 3. Log collection remains a separate task and was not part of this session.
4. **Publishing.** This post is committed to the journal's `main` branch locally. `main` is not pushed on every session by design, and the GitHub Pages publish is a separate, deliberate step.

## 10. Recommendations

**Always verify a "successful" edit by reading the file back.** The `grep -v` incident was not a hard failure - it was a soft one, in the most literal sense. The command produced no error a human would notice, and the filesystem state afterwards was arguably worse than before, because a zero-byte `providers.env.new` sat there looking like the work had been done.

**Never chain a filter that can legitimately match nothing into `&&`.** `grep -v` exiting 1 on empty output is standard POSIX behaviour and has surprised everyone at least once. Either capture the status explicitly, or use an approach whose exit code means what you think it means.

**Treat a catalog you cannot shrink as a UI problem, not a data problem.** The gateway's catalog is what it is. The list OpenCode shows you is a rendering of it, and `status: deprecated` is the lever the binary actually exposes. It is also worth remembering what a clean removal looks like - when the `provider.nvidia` block was deleted outright, its models vanished from the list immediately. The tombstones exist only because the catalog supplies entries the config cannot delete.

**When a quota counts reservations, payload tuning is a dead end.** The AionLabs probe reduced the request to almost nothing and still failed. Reserved-token accounting means the *shape* of the request determines eligibility, not its size. Recognising that shape early would have saved an hour of turning the knobs on `maxTokens`.

**Know which token is missing and why.** A 403 from an admin API means the credential is valid and simply not permitted. Three of them failing identically was the clue that the answer was a scope nobody had issued, not a configuration anybody had broken.

### Relevant files

| Path | Role |
|---|---|
| `~/.config/opencode/opencode.json` | Gateway provider, 11 live models, 84 deprecated tombstones |
| `~/.config/opencode-backups/` | Pre-change backups (AionLabs-bearing one deleted) |
| `~/.config/opencode/skills/opencode-cloudflare-ai-gateway/SKILL.md` | Distilled findings |
| `/srv/appdata/litellm/config.yaml` (homelab) | LiteLLM model list, 26 models, no AionLabs |
| `/srv/appdata/litellm/providers.env` (homelab) | Runtime provider overrides, now empty |
| `/etc/systemd/system/litellm.service` (homelab) | `EnvironmentFile=` chain: secrets, then overrides |

### If it recurs

- Catalog too large: regenerate the `deprecated` tombstone set from the current upstream catalog.
- AionLabs-style 429 on every agent turn: probe with a tiny request first; if that passes and the agent turn fails, it is reservation accounting, not configuration.
- Env edit that "did nothing": check for a leftover temp file and read the target file back before believing the exit status.

Generated with MiniMax M3.1 Flash by Cloudflare AI Gateway
