Got you. Here’s a clean way to (A) set a global PyPI mirror (TUNA) for all Pixi projects, and (B) create a **pyproject.toml**-based Pixi env that installs **torch** from the official PyTorch wheel index.

---

# A) Set TUNA as Pixi’s default PyPI mirror (global)

Create (or edit) `~/.config/pixi/config.toml`:

```toml
# ~/.config/pixi/config.toml
[pypi_options]
# Default PyPI mirror for *all* pixi projects
index-url = "https://pypi.tuna.tsinghua.edu.cn/simple"
# Keep the official PyPI as a fallback; you can add others if you like
extra-index-urls = ["https://pypi.org/simple"]
```

This becomes your default for every Pixi project unless a project overrides it.

---

# B) Project using **pyproject.toml** that installs torch from the PyTorch repo

1. Initialize a new Pixi project (pyproject format):

```bash
mkdir torch-demo && cd torch-demo
pixi init --format pyproject
```

2. Replace the generated `pyproject.toml` with this (adjust names/versions if you wish):

```toml
[project]
name = "torch-demo"
version = "0.1.0"
requires-python = ">=3.10,<3.13"   # torch supports 3.10–3.12 safely
description = "Pixi project: torch via PyTorch wheel index + TUNA fallback"

# ---- Pixi project settings
[tool.pixi.project]
channels = ["conda-forge"]
platforms = ["linux-64"]           # change to ["win-64"] on Windows, ["osx-64"/"osx-arm64"] on macOS

# ---- Conda-side deps (keep Python here)
[dependencies]
python = "3.12.*"

# ---- PyPI resolver options (project-level)
# This overrides (or augments) your global defaults *for this project*.
[tool.pixi.pypi-options]
# Use TUNA as primary index (fast in China)
index-url = "https://pypi.tuna.tsinghua.edu.cn/simple"
# Add the *official PyTorch wheel index* first so torch is found there,
# then leave the official PyPI as a fallback.
# Choose ONE of these PyTorch lines depending on what you want:
#   - CUDA 12.9 builds (if available for your OS/Py): "https://download.pytorch.org/whl/cu129"
#   - CUDA 12.4 builds:                              "https://download.pytorch.org/whl/cu124"
#   - CPU-only builds:                                "https://download.pytorch.org/whl/cpu"
extra-index-urls = [
  "https://download.pytorch.org/whl/cu129",  # pick one PyTorch index (cu129, cu124, or cpu)
  "https://pypi.org/simple"
]

# ---- PyPI packages resolved via the above indexes
[tool.pixi.pypi-dependencies]
# Let pip resolve the compatible torch/torchvision/torchaudio from the PyTorch index.
# You can pin versions if you want, e.g. "==2.4.1"
torch = "*"
torchvision = "*"
torchaudio = "*"

# (Optional) add your usual libs here too:
# einops = "*"
# omegaconf = "*"
# hydra-core = "*"
```

3. Solve & enter the environment:

```bash
pixi install
pixi shell
python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.version.cuda)"
```

### Notes & Tips

* **Priority matters**: putting the PyTorch wheel index **first** in `extra-index-urls` ensures `torch*` resolves from there. TUNA + official PyPI remain as fallbacks for everything else.
* **CUDA choice**:

  * If you have NVIDIA GPU drivers and want CUDA wheels bundled with torch, pick `cu129` (or `cu124`) accordingly.
  * If you want **CPU-only**, use the `cpu` wheel index and remove CUDA.
* **Windows/macOS**: set `platforms` to `["win-64"]` or `["osx-64"]`/`["osx-arm64"]`. On Apple Silicon, PyTorch provides native wheels; CUDA wheels are Linux/Windows NVIDIA only.
* **Pinning**: If you need reproducibility, pin versions under `[tool.pixi.pypi-dependencies]`, e.g.:

  ```toml
  torch = "==2.4.1"
  torchvision = "==0.19.1"
  torchaudio = "==2.4.1"
  ```
* **Add via CLI instead of editing**:

  ```bash
  pixi add python=3.12.*               # conda dep
  pixi add --pypi torch torchvision torchaudio
  ```

  Then edit the `pypi-options` block to include the PyTorch index.

If you want, tell me your OS + desired CUDA/CPU target and I’ll spit out a ready-to-paste `pyproject.toml` tailored to your machine.
