# Handoff: check whether the Binance USDC balance changed

**Status:** plan only. Nothing has run yet.
**Run on:** your own machine, where the Binance API keys live in `.env`.
**Why not in the cloud session:** the cloud session has no Binance key, and its network can't reach `api.binance.com`.

## Goal

Read the account's USDC balance from Binance, compare it with the last reading, and report whether it changed (and by how much). The check is read-only and places no orders.

## Context

- bot-trader is paper-only today. Wallets live in `data/ledger.json` and prices come from yfinance. No code talks to Binance.
- `src/config.py` already calls `load_dotenv()`, so `.env` at the repo root is the natural place for the keys. `.env` is gitignored.
- The variable names in `.env` haven't been confirmed. Step 1 checks them.

## Steps

### 1. Confirm the keys (without printing them)

```bash
grep -oE '^[A-Z_]*BINANCE[A-Z_]*' .env
```

You need an API key and a secret. The script below expects `BINANCE_API_KEY` and `BINANCE_API_SECRET`. Rename the variables in the script if your `.env` uses other names.

In Binance → API Management, make sure the key has **Enable Reading only**, with trading and withdrawals off. If it allows more, make a new read-only key for this.

### 2. Create `scratch/check_binance_usdc.py`

```python
"""Read-only: print Binance USDC balance (Spot + Funding) and diff vs last run."""
import hashlib, hmac, json, os, sys, time, urllib.parse, urllib.request
from pathlib import Path
from dotenv import load_dotenv

load_dotenv()
KEY = os.environ.get("BINANCE_API_KEY")
SECRET = os.environ.get("BINANCE_API_SECRET")
if not KEY or not SECRET:
    sys.exit("Missing BINANCE_API_KEY / BINANCE_API_SECRET in .env")

BASE = "https://api.binance.com"
STATE = Path("data/binance_usdc_last.json")  # gitignored, see step 3
ASSET = "USDC"


def signed(method, path, **params):
    params["timestamp"] = int(time.time() * 1000)
    params["recvWindow"] = 10000
    q = urllib.parse.urlencode(params)
    sig = hmac.new(SECRET.encode(), q.encode(), hashlib.sha256).hexdigest()
    req = urllib.request.Request(f"{BASE}{path}?{q}&signature={sig}", method=method,
                                 headers={"X-MBX-APIKEY": KEY})
    with urllib.request.urlopen(req, timeout=15) as r:
        return json.load(r)


def spot_usdc():
    acct = signed("GET", "/api/v3/account", omitZeroBalances="true")
    for b in acct["balances"]:
        if b["asset"] == ASSET:
            return float(b["free"]), float(b["locked"])
    return 0.0, 0.0


def funding_usdc():
    rows = signed("POST", "/sapi/v1/asset/get-funding-asset", asset=ASSET)
    return sum(float(r["free"]) + float(r.get("locked", 0)) + float(r.get("freeze", 0))
               for r in rows)


free, locked = spot_usdc()
funding = funding_usdc()
total = free + locked + funding
now = time.strftime("%Y-%m-%d %H:%M:%S")

print(f"{now}  {ASSET}  spot free={free:.4f}  spot locked={locked:.4f}  "
      f"funding={funding:.4f}  TOTAL={total:.4f}")

if STATE.exists():
    prev = json.loads(STATE.read_text())
    delta = total - prev["total"]
    if abs(delta) < 1e-8:
        print(f"No change since {prev['at']}.")
    else:
        print(f"CHANGED since {prev['at']}: {prev['total']:.4f} -> {total:.4f} "
              f"({delta:+.4f})")
else:
    print("First run: baseline saved.")

STATE.write_text(json.dumps({"at": now, "total": total, "spot_free": free,
                             "spot_locked": locked, "funding": funding}, indent=2))
```

It uses only the standard library plus `python-dotenv`, which is already in `requirements.txt`.

### 3. Keep the state file out of git

Add to `.gitignore`:

```
data/binance_usdc_last.json
```

### 4. Run it

```bash
.venv/bin/python scratch/check_binance_usdc.py        # macOS/Linux
.\.venv\Scripts\python.exe scratch\check_binance_usdc.py  # Windows
```

The first run only saves a baseline. Every later run prints `No change` or `CHANGED ... (+/-delta)`.

### 5. If it changed: find out why

The balance doesn't explain itself. To see what moved it, check Binance → Wallet → Transaction History (deposits, withdrawals, convert, trades), or pull history over the API:

- Deposits: `GET /sapi/v1/capital/deposit/hisrec?coin=USDC`
- Withdrawals: `GET /sapi/v1/capital/withdraw/history?coin=USDC`
- Trades on a pair: `GET /api/v3/myTrades?symbol=BTCUSDC`

These are optional follow-ups and aren't in the script yet.

## Troubleshooting

| Error | Likely cause |
|---|---|
| `-2015 Invalid API-key, IP, or permissions` | The key is IP-restricted and your current IP isn't on the list, or reading isn't enabled. |
| `-1021 Timestamp outside recvWindow` | The system clock is off. Sync it (Windows: `w32tm /resync`). |
| `-1022 Signature not valid` | The secret is wrong or has stray whitespace or quotes in `.env`. |
| HTTP 451 / region block | Binance.com isn't served in your region. Use `https://api.binance.us`, which has different endpoints (the Funding call doesn't exist there). |

## Safety

- The script never prints or saves the key or secret.
- Don't commit `.env` or the state file.
- Don't paste keys into chat. If a key has ever been shared or committed, revoke it in Binance and make a new one.

## Possible follow-ups (not started)

- Wire this into the daily GitHub Actions run, with the key stored as a repo secret, so a change alerts automatically.
- Reconcile the real USDC balance against a paper wallet in `data/ledger.json` if live trading is ever added.
