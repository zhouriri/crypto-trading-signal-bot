# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

A Python-based Telegram cryptocurrency trading signal bot that fetches market data from Binance/CoinMarketCap, runs technical analysis (RSI, MACD, EMA, OBV, etc.), and sends trading recommendations via Telegram.

Single-service Python application. No database, no Docker, no build step.

### Key entry points

- `bot.py` — legacy monolithic entry point (Telegram polling + analysis)
- `trading_bot.py` — newer OOP entry point using `bots/` module
- `main.py` — entry via `core` module (runs analyzer standalone)

### Dependencies not in requirements.txt

The code imports `python-binance` and `ta` (technical analysis) but they are **not listed in `requirements.txt`**. You must install them explicitly:

```
pip install -r requirements.txt python-binance ta psutil
```

### Binance API geo-restriction

The default `binance.com` API is **geo-restricted** from Cursor Cloud VMs. Use `api.binance.us` (pass `tld='us'` to `binance.client.Client()`) when testing market data fetching in this environment. The production code uses `Client()` which targets `.com`.

### Environment variables

Copy `.env.example` to `.env`. The bot requires `TELEGRAM_BOT_TOKEN` to run the Telegram polling loop. Binance public endpoints do not require API keys.

### Lint

No linter is configured in the project. Use `flake8` for basic PEP 8 checks:

```
flake8 --max-line-length=120 --exclude=.venv *.py core/ bots/
```

The codebase has ~1200 pre-existing style warnings (mostly whitespace).

### Tests

No test framework (pytest/unittest) is set up. Test scripts are standalone files at the repo root (`test_bot_format.py`, `test_bch.py`, `test_market_data.py`, `test_bot_strategies.py`, `test_cos.py`). They require live Binance API access and will fail due to the geo-restriction noted above.

### Running the bot

The bot requires a valid `TELEGRAM_BOT_TOKEN`. Without it, the bot will exit on startup. See `README.md` for full usage instructions.
