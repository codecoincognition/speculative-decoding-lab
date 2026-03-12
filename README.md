# Speculative Decoding Lab

Experiments and implementations exploring speculative decoding techniques for faster LLM inference.

## Overview

Speculative decoding accelerates large language model inference by using a smaller "draft" model to propose tokens, which a larger "target" model then verifies in parallel. This repo contains implementations, benchmarks, and research notes.

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Structure

```
speculative-decoding-lab/
├── src/                # Core implementations
├── notebooks/          # Jupyter notebooks for experiments
├── benchmarks/         # Performance benchmarking scripts
├── configs/            # Model and experiment configs
└── docs/               # Research notes and references
```

## License

MIT
