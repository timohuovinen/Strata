# Qwen4 fork notes

`timohuovinen/Strata` — the settled Strata for the Qwen4-35B-A3B loop work on tk
(RTX 3060 12 GiB, Windows 11, Me-Daniel abliterated UD-IQ4_XS, opencode, thinking on).
Base: upstream `Niko1221/Strata` main `7db50583baa0cb355bcb156cd51651260c771546`
(Dec 10 2026; = v0.2.29 + two days of main). Every upstream PR below was still **open**
on Dec 12, 2026 — this fork is how tk gets them without waiting.

## Branch `main` — serve-side only (no engine rebuild)

13 commits, all Python under `terminal/` (plus tests and `tools/q4s_mock_engine.py`):

| Commit(s) | Source | What it does |
|---|---|---|
| `be936e3`…`526c71a` (4) | pkailas gist (strata-qwen4-reuse) | Qwen4 prefix-cache reuse when the client drops `reasoning_content` (opencode/DevMind agent clients): tool-call comparison instead of text, moving-scratchpad survival, a `qwen4 reuse:` log line |
| `b0ba88e`, `aba2c90` | PR #8215 (DamirLukina88) | `reasoning_loop_recovery: "recover"` works on Qwen4: lowers Qwen4's own `Reasoning effort is set to high/xhigh.` sentence to `low.` (only the sentence that opens the system message) |
| `dacbb49` | PR #9411 (Cyb3rb1ade) | **wrap fallback**: a loop `recover` cannot splice (no effort sentence — low/high requests — or picture requests) is closed the way the thinking budget closes it (wrap-up text + `</think>`) and the model answers, instead of thinking on to the cap |
| `071eb07` | PR #9424 (MarrasFederico) | Repetition stops no longer print the misleading "used all its tokens" hint |
| `fc2e20a` | PR #8268 (lixius) | Duplicate `<tool_call>` openers recovered in OutputParser |
| `78094a1`, `5b8c78e` | PR #8249 (Xopoko) | A closing quote or backtick right before `</think>` ends the thinking (#8084) |
| `9382103` | PR #8073 (gtrak) | Inline tool calls written inside the thinking are recovered (#8057) |
| `6f2f356` | PR #8679 (brocktice) | A held empty `<tool_call></tool_call>` next to a real call is dropped |

### Merge resolution to remember (#8215 × #9411)

#9411 was written against main *without* #8215; both rework the same loop-check branch.
Resolution applied here follows #9411's stated design — "#8215 decides when a splice is
possible, and this PR handles the case where it is not":

- `focused_recovery_prompt() != None` → splice restart (Qwen4 high/xhigh lowered to low).
- otherwise, at a clean point → **wrap** (`loop_wrap`/`wrap`, budget close path, one log line).
- #8215's "no effort sentence to lower: going on" log and `recovery_skip_said` are retired
  (superseded by the wrap log); its test `test_a_loop_with_nothing_to_lower_is_said_once`
  was adapted to the merged behaviour (string-form `"recover"` config now wraps and says so
  exactly once).

## Branch `qwen4-lora` — main + engine-side fixes (needs an engine build)

3 more commits:

| Commit | Source | What it does |
|---|---|---|
| `2a52740` | PR #8873 (Skyrion9) | `--native`: the trained context is the model file's `context_length`, not the compiled 262144 (kills the false 1M-context warning on Qwen4 quants) |
| `7d5c28c`, `629f636` | PR #9065 (stdray; persano/agrogov/AI Run Lab/yesone) | LoRA: `--lora` / `--lora-scaled` on attn q/k/v/o, mixer output, `output.weight` and the MTP head; per-request `"lora": false`; `tools/peft_lora_to_gguf.py` converter. This is what would load TheBigBlockPC/qwen4-anti-loop at runtime. Verified upstream on sm_120 (CUDA 13.5); tk's sm_86 needs the local engine build to confirm. |

## Tests (laptop, python 3.14.10, `terminal/.venv` from requirements.txt + -dev)

```
cd terminal && .venv/bin/python -m unittest -q \
  serve.test_reasoning_loop_recovery serve.test_thinking_hold \
  serve.test_qwen4_kind serve.test_qwen4_render serve.test_qwen4_reuse_log \
  serve.test_qwen4_resident serve.test_parser_bare_reasoning_call \
  serve.test_reasoning_rescue serve.test_parser_think_end_quotes \
  serve.test_tool_call_envelope serve.test_tool_markup_retry \
  serve.test_server.ThinkingBudget
# Ran 252 tests — OK
```

Engine side (`qwen4-lora`): not compiled on the laptop — build on tk (or CI) per
`requirements-build.txt` (cmake 4.4.3, ninja); #9065's parity tests (`lora_parity`,
`lora_head_parity`, `lora_lm_prefill_parity`) are the gate.

## tk install — a git checkout of this fork

Run Strata on tk from a clone of this fork; do not copy files into the installed Terminal.
`strata update` never patches an installed Control in place: it unpacks the new Control into a
folder of its own and switches `components/control/active.json` to it, so files copied into the
old one silently stop being used. A git checkout is never handed over to an installed Control
(`terminal/strata_cli/handover.py`), and its updater pulls from this fork.

1. **Clone and set up** (needs git on tk; setup makes the Python environment itself):

   ```bat
   git clone https://github.com/timohuovinen/Strata.git
   cd Strata
   START-HERE.bat --setup --family qwen4-35b-a3b --model UD-IQ4_XS ^
     --gguf-dir D:\path\to\Qwen4-35B-A3B-abliterated-IQ4_XS-00001-of-00002.gguf ^
     --custom-label abliterated --no-start
   ```

   - Engine: setup takes the ready-made engine from the signed feed (0.1.77 on tk) and compiles
     only with `--build`. This branch's `engine/` source (0.1.78, upstream main) is not used.
   - `--gguf-dir` uses the shards where they are (never copied or changed). `--custom-label`
     gives them their own run config (`strata-qwen4-35b-a3b-custom-…json` in the checkout) and
     leaves any official install alone. The prepared files (trunk view ~20 GB, expert pack,
     draft-layer runtime) go to `<data>\models\qwen4-35b-a3b\prepared\UD-IQ4_XS\` unless
     `--prepared-beside-files`. The data folder is remembered in `%APPDATA%\Strata\settings.json`
     (`data_dir`); `--data-dir` picks another.
   - Copy tk's current settings (`allowed_hosts`, port, any `sampling` block — see below) into
     the new run config. Back it up first: setup rewrites the fields it owns.
2. **Start from the checkout** (its `run-<tag>.bat` or `START-HERE.bat`), not with the `strata`
   on PATH or the desktop app: those run the installed Control. Keep the same port and opencode
   needs no change.
3. **Update** with `UPDATE.bat` (= `START-HERE.bat --update`: `git pull --ff-only` from this
   fork, then the engine and settings). Upstream fixes arrive only after "Sync with upstream"
   below. After every update run `rrzero -verify` (RR step): a re-prepared trunk view drops the
   edit.
4. **What this runs:** the fork's whole `terminal/` — upstream main at `7db5058` (156 commits past
   v0.2.29, unreleased) plus the fixes above — on engine 0.1.77. The 252 tests below pass on the
   laptop; nobody has run this tree against tk's engine, so the first start is that check.

Fallback without git: copy the 15 files of `git diff --stat 7db5058..main -- terminal/` over an
installed 0.2.29 `terminal/` (checked: 288 tests OK on that combination). Do not diff from
`v0.2.29` (that also brings the 156 upstream commits). The next `strata update` drops the copies.

### Model config

In the run config (next to `allowed_hosts`):

```json
"reasoning_loop_recovery": "recover",
"reasoning_budget_tokens": 16384
```

The budget was ignored on Qwen4 on the Dec 8 build (README note); re-test — startup log
prints `[strata] thinking budget: N tokens` when honoured. #8215's measurements used
12,288 on Qwen4 fine. Pick values with `agent-iq/evidence/budget.sh` (in `local-llm`, not
here). Check that no `sampling` block forces presence_penalty 1.5 into thinking: the card's
thinking set is pp 0.0, and a run-config block overrides it (cjdell, #8669).

### RR surgery (layer 39, heads 9 + 12) with `rrzero`

Tool: `local-llm/qwen4-loop-surgery` — `bin/rrzero.exe` (gitignored: copy it, or
`go build ./cmd/rrzero`). Build from local-llm `b73681e` or later; older builds read GGUF dims
in the wrong order and refuse this model ("head 9 out of range (0..7)").

Edit the **trunk view** — `trunk40-UD-IQ4_XS.gguf`, the file the engine loads with `--native`
(the engine's start command names it) — not the downloaded shards. Setup knows shard 1 only by
its size and first/last MiB, so an edited shard 1 is not prepared again and the engine keeps
reading the unedited trunk view. Checked on the laptop: the trunk view made from the abliterated
shard 1 carries `blk.39.attn_output.weight` as Q8_0, byte for byte; quantized dense tensors are
read from the trunk GGUF, not from the pack.

1. Stop the model (Windows will not write a file the engine has mapped).
2. Dry run: `rrzero.exe -in <full path>\trunk40-UD-IQ4_XS.gguf`. Expect Q8_0, blocks 72..80 and
   96..104, 1,114,112 bytes, covered sha256
   `cea99ddf8057154c40e32b299e22dc54c96741b2fb8206c19c8cdb8f89ce745a`. Any other hash is
   another file: stop.
3. Apply: `rrzero.exe -in <trunk> -apply -backup <dir>\blk39.bin` (writes `blk39.bin` and
   `blk39.bin.json`), then `rrzero.exe -verify -sidecar <dir>\blk39.bin.json`. Use full paths:
   the sidecar records the path as given.
4. Start; vibe check long sessions. Undo: stop, `rrzero.exe -restore -sidecar <dir>\blk39.bin.json`.

If setup prepares the trunk view again (an update that changes the split tool), the edit is gone:
`-verify` fails; apply again.

### LoRA branch (only if config + RR leave a complaint)

`git switch qwen4-lora`, then `START-HERE.bat --update --build` (compiles the engine from this
branch: VS 2022 Build Tools + CUDA toolkit, sm_86). #9065's parity tests (`lora_parity`,
`lora_head_parity`, `lora_lm_prefill_parity`) are the gate. Then `--lora qwen4-anti-loop.gguf`
(+ `--lora-scaled` 0.5 / 1.0 for a strength sweep). Unvalidated adapter — vibe check, don't trust.

Stacks with RR as is: the adapter (HF `TheBigBlockPC/qwen4-anti-loop`, revision `65c37f4`) holds
only `output.weight.lora_a` [2048, 1] and `output.weight.lora_b` [1, 248320] (F32, rank 1,
alpha 1.0) — the output head, no per-layer tensors — so it cannot write back into layer 39's
zeroed heads. Keep RR applied; no adapter edit needed.

## Sync with upstream

```
git fetch upstream
git merge upstream/main        # both branches are linear on top of main; redo any
                               # am --continue-style resolutions if the same PRs land
```

When #8215/#9411/#9424/#9065/#8073/#8249/#8268/#8679/#8873 merge upstream, the fork's
commits become duplicates — drop the branch or rebase onto the new main.

## Not here yet

- **RR head-mask flag** (urpid's ask in #9003: zero layer-39 heads 9+12 at load, no GGUF
  edit) — engine C++ work on top of `qwen4-lora`. Until then the GGUF-side surgery lives in
  `~/dev/local-llm/qwen4-loop-surgery` (`cmd/rrzero`).
- StratEdit (arXiv 2612.04220) — code unreleased; revisit on release.
