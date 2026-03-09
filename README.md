
## Prerequisites

- Python 3.12+
- NVIDIA GPU with CUDA support
- [uv](https://docs.astral.sh/uv/) package manager

## Setup

Install uv
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Sync Dependencies 
```
uv sync
```

Use src.check_gpu to verify 
```
uv run python src/check_gpu.py
```

you should see something like 

```
PyTorch version: 2.10.0+cu128
CUDA available: True
GPU: NVIDIA GeForce RTX 5090
CUDA version: 12.8
```