# AI Phase 1

## Prerequisites

- Python 3.10+
- `pip` or `uv` package manager

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/4oar/ai-phase-1.git
   cd ai-phase-1
   ```

2. **Create a virtual environment**

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   Copy the example env file and fill in your values:

   ```bash
   cp .env.example .env
   ```

   Required variables:

   | Variable | Description |
   |----------|-------------|
   | `ANTHROPIC_API_KEY` | Your Anthropic API key |

## Usage

```bash
python main.py
```

## Development

Run tests:

```bash
pytest
```
