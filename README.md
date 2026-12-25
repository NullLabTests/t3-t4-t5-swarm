# T3 → T4 → T5 Swarm

An experimental multi-agent research harness for testing whether a small swarm
can mutate and evolve its own Python modules and genome while keeping its engine
and identity substrate protected.

**Status:** early research prototype / archived run snapshot. This repository
does not claim AGI, consciousness, or verified open-ended emergence. The code,
configuration, and logs from the 2026-07/08 runs are kept public so the
behaviour can be inspected and reproduced.

## What it explores

- **Multi-agent roles:** explorer, analyzer, synthesizer, critic, and mutator
  agents operate as a graph with distinct prompts/modules.
- **Genome mutation and selection:** agent definitions and mutation operators
  live in `genome.json`; generations can spawn, prune, and rewrite modules.
- **Protected substrate:** `engine_base/` and `identity/` sit outside the
  mutation boundary so the loop has a known-good engine and continuity record
  to restore from.
- **Supervision:** `watchdog.py` monitors the engine, detects crashes, restores
  protected files, and restarts the loop with backoff.

## Repository layout

| Path | Purpose |
|------|---------|
| `auto-echo.py` | Main generation loop and engine |
| `genome.json` | Agent definitions and evolutionary state |
| `agent_modules/` | Agent implementations and mutation operators |
| `engine_base/` | Pristine engine/genome restore source |
| `identity/` | Protected continuity substrate (self-model, beliefs, history) |
| `watchdog.py` | Supervisor for crash recovery and substrate checks |
| `echo_conversation.jsonl` | Recorded utterance/run log |
| `docs/evolution-notes.md` | Historical engineering notes from the original runs |
| `specs-and-lessons.txt` | Setup notes and lessons from the experimental runs |

## Requirements

- Python 3.10+
- [opencode](https://opencode.ai) with a configured model provider
- [Piper TTS](https://github.com/rhasspy/piper) (`pip3 install piper-tts`)
- `sox`, PyAudio (`portaudio19-dev`), and Whisper for audio I/O

## Quick start

Voice `.onnx` models are not hosted in this repository because they are large.
Download the Piper voices listed in the historical notes into `voices/` and
link the matching `.json` configs (for example `voices/alan.onnx.json`) before
running.

```bash
git clone git@github.com:NullLabTests/t3-t4-t5-swarm.git
cd t3-t4-t5-swarm
python3 auto-echo.py
```

Stop with Ctrl+C; the loop checks for interruption after the current step.
See `docs/evolution-notes.md` for the original setup details, run incidents,
and design notes.

## Limitations

- This is an experimental harness, not a turnkey product; it expects a local
  model/TTS setup and can produce noisy or corrupted generated files.
- Module mutation is intentionally aggressive in the original runs; use the
  protected directories and watchdog if reproducing, and inspect diffs before
  running generated code.
- Earlier incremental auto-commits have been consolidated for readability. The
  original 924-commit history is preserved at tag
  `archive/pre-cleanup-2026-12-25`.

## Related work

- [jlens-workspace](https://github.com/NullLabTests/jlens-workspace) —
  inspectability/perturbation tooling for internal representations.
- [Neuralese](https://github.com/NullLabTests/Neuralese) — residual-vector
  quantization codebooks for externalizing latent reasoning and monitorability.
