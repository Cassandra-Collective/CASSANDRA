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

1. Fresh-venv install of the core file. From the repository root (PowerShell shown; on Linux or macOS use `.venv-lab-check/bin/python`):

   ```
   python -m venv .venv-lab-check
   .venv-lab-check\Scripts\python -m pip install -r experiments/tiny_language_lab/requirements.txt
   .venv-lab-check\Scripts\python -c "import torch, numpy; print(torch.__version__, numpy.__version__)"
   ```

   Both commands should exit 0. Result on 2026-12-05: Windows 11 (10.0.26300), Python 3.12.10, torch 2.15.0+cpu, numpy 2.5.5, both exit 0. `torch` is unpinned, so a fresh install takes the latest PyPI release (CPU-only on Windows) rather than the `2.12.1+cu126` named in `INSTRUCTIONS.md`; the lab README's CUDA note covers a CUDA build.

2. Import coverage. List the top-level names imported in the 42 files:

   ```
   grep -rhoE "^\s*(import|from) [A-Za-z_]+" --include='*.py' experiments/tiny_language_lab/*.py docs/release/stage61-flagship | awk '{print $2}' | sort -u
   ```

   Drop standard-library modules, sibling modules of the lab, and stray words picked up from docstrings. At `e171e055` the remaining names are exactly `torch`, `numpy`, `matplotlib`, `safetensors`, `huggingface_hub`, `gradio`, `onnx` and `onnxruntime`, each of which is in `requirements.txt` or `requirements-extras.txt`. `onnxscript` is not imported directly; `torch.onnx.export` needs it on torch 2.12 and later, where the dynamo exporter is the default.

## Related Docs

- `INSTRUCTIONS.md`
- `experiments/tiny_language_lab/README.md`
- `docs/release/stage61-flagship/space/requirements.txt`
