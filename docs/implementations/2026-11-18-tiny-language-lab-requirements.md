# Tiny Language Lab Requirements Files

## Problem / Motivation

The Tiny Language Lab had no dedicated pip requirements files, making it harder for contributors and users to install the core runtime dependencies separately from optional tooling. Third-party imports across `experiments/tiny_language_lab/*.py` and `docs/release/stage61-flagship/**/*.py` were audited to separate required core packages (`torch`, `numpy`) from optional extras used for figures, Hugging Face release scripts, the Gradio playground, and ONNX export.

## What Changed

| File | Summary |
| --- | --- |
| `experiments/tiny_language_lab/requirements.txt` | Core runtime dependencies (`torch`, `numpy`). |
| `experiments/tiny_language_lab/requirements-extras.txt` | Optional dependencies for figures, Hugging Face release, Gradio playground, and ONNX export. |
| `experiments/tiny_language_lab/README.md` | Added `## Requirements` section referencing both requirements files and a note on installing CUDA `torch` via the PyTorch CUDA wheel index. |

## Implementation Approach

Audited third-party imports across the 42 files in `experiments/tiny_language_lab/` and `docs/release/stage61-flagship/`, split them into core runtime dependencies vs optional extras, and added `onnxscript` to `requirements-extras.txt` for PyTorch 2.12 dynamo ONNX export.

## Mathematical / Statistical Details

None.

## Design Decisions

Keep `requirements.txt` minimal with `torch` and `numpy` unpinned so users can install CUDA wheels like `cu126` from the PyTorch index; keep plotting, HF hub, Gradio, and ONNX tooling in `requirements-extras.txt`.

## Verification

Verified third-party imports statically across all 42 files on `main`; fresh-venv `pip install -r` check is pending a local Python environment run.

## Related Docs

- `INSTRUCTIONS.md`
- `experiments/tiny_language_lab/README.md`
- `docs/release/stage61-flagship/space/requirements.txt`
- 
