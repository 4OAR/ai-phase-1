# AI Phase 1

## Overview

This repository contains the Phase 1 implementation of the AI project.

## Prerequisites

- Python 3.10+
- [pip](https://pip.pypa.io/en/stable/) or [uv](https://github.com/astral-sh/uv)
- Git

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/4oar/ai-phase-1.git
cd ai-phase-1
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy the example env file and fill in your values:

```bash
cp .env.example .env
```

Edit `.env` with your API keys and configuration.

## Usage

```bash
python main.py
```

## Development

### Running tests

```bash
pytest
```

### Code style

```bash
# Format
black .

# Lint
ruff check .
```

## Project Structure

```
ai-phase-1/
├── src/           # Source code
├── tests/         # Test suite
├── .env.example   # Environment variable template
├── requirements.txt
└── README.md
```

## Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Commit your changes: `git commit -m "Add your feature"`
3. Push to the branch: `git push origin feature/your-feature`
4. Open a pull request
