# Crypto Market Monitor (n8n + LLM)

An n8n workflow that watches six spot pairs on WhiteBIT every 15 minutes, flags spread, depth, price, volume and data problems, and sends one Telegram alert per check. An operator marks each alert as a real issue or a false alarm, and the answer is saved.

A language model explains each alert in plain words and suggests what to check. Detection does not depend on it: every rule and every number in an alert comes from code, so if the model fails the alert still goes out.

Built as a portfolio project. It uses only the public market data API (no keys, no trading) and is not affiliated with WhiteBIT.

![Workflow in n8n](workflow.png)

![Alert in Telegram](telegram_alert.png)

## How it works

```mermaid
flowchart LR
    A[Every 15 min] --> B[Ticker, order book, 15m candles<br/>6 pairs, public API]
    B --> C[Metrics per pair]
    C --> D[Compare with the pair's<br/>own last 24h]
    D --> E[(Snapshot saved)]
    D -->|new alerts| F[Gemini explains<br/>each alert]
    F --> G[One Telegram message<br/>Real issue / False alarm]
    G --> H[(Decision saved)]
```

Three workflows:

| Workflow | Nodes | What it does |
|---|---|---|
| Crypto Market Monitor | 27 | The checks, alerts and the fault injection test |
| Market Monitor Daily Report | 10 | 09:00 Kyiv: per-pair table for the last 24h, alert count and how many were confirmed |
| Market Monitor Error Handler | 3 | Telegram message if any of the workflows above fails |

Pairs: BTC, ETH, SOL, XRP, TRX and WBT against USDT.

## What is checked

| Alert | Rule | Severity |
|---|---|---|
| `wide_spread` | Spread above 4x the pair's 24h median, and at least 8 bps. Before there is history: above 15 bps | high if over twice the limit |
| `thin_book` | Weaker side of the book within 10 bps of the best price below 25% of its 24h median, or below 1,000 USDT | medium / high |
| `price_move` | Move since the last 15m close is at least 5 typical 15m moves (standard deviation over ~2 days) and at least 1% | high |
| `volume_spike` | Last 15m volume at least 10x the median of the previous 24h | medium |
| `stale_data` | Order book timestamp older than 120 s | high |
| `market_frozen` | Ticker marks the pair as frozen | high |

Depth is measured from the best bid and best ask, not from mid, so a wide spread does not also show up as a thin book. The order book endpoint returns 100 levels, which for BTC and ETH covers only about 0.15 to 0.3% of price, so depth is measured within 10 bps.

The same alert for the same pair is not repeated within 60 minutes. All new alerts of one check go into a single message.

## Testing

Real anomalies are rare, so the main test injects known faults. The **Run Fault Injection Test** trigger takes live data, injects a different fault into each of the six pairs (wide spread, thin book, price jump, volume spike, stale book, frozen market) and checks that each one is caught and nothing else is flagged. The assignment of faults to pairs rotates between runs, so six runs cover every fault on every pair.

| | Runs | Faults caught | Extra alerts | Alerts with an explanation |
|---|---|---|---|---|
| Early runs, before two fixes | 2 | 10 / 12 | 0 | 10 / 10 |
| One model call per check | 12 | 72 / 72 | 0 | 42 / 72 |
| One model call per alert (current) | 6 | 36 / 36 | 0 | 35 / 36 |

Per-run details are in [`results/fault_injection_runs.csv`](results/fault_injection_runs.csv).

### Live data so far

16 hours (26 Nov 22:25 to 27 Nov 14:10 Kyiv), 64 scheduled checks, 384 snapshots. Two live alerts, both `thin_book` at 02:10: BTC/USDT bid depth fell to 74k USDT against a 430k median, TRX/USDT to 5.3k against 21k. BTC was back above 400k at the next check. Nobody answered at night, so both are `no_response`. See [`results/live_alerts.csv`](results/live_alerts.csv).

This is not enough to say anything about the false alarm rate.

## What went wrong and what changed

1. **Empty history.** The first test missed the thin book fault: the rule compares depth with the last 24 hours, and there were none yet. Fixed by waiting for history. The rule needs at least 8 earlier checks (2 hours) per pair.
2. **Bug in the test itself.** The volume fault multiplied the last candle by 25, and when that candle was very quiet the result stayed under the threshold. Now the injected volume is based on the 24h median.
3. **Explanations dropped out.** The first version sent all alerts of a check to the model in one call. In 5 of 12 test runs the answer did not parse (in the run we inspected: one attempt cut off by the output limit, one with a broken JSON key), and the whole message lost its explanations. The alerts themselves still went out. Now each alert gets its own short call, and one failure affects only that alert.
4. **Smaller fixes.** Telegram ate underscores in pair names, the model mentioned liquidations on spot pairs (now forbidden in the prompt), and the daily report rounded BTC spread to 0.

## Limitations

- **Thresholds are set by hand** and checked only against injected faults and one night of live data. Precision on real data is not known yet.
- **No time-of-day baseline.** Both live alerts came at night, when books are usually thinner. The baseline is the last 24 hours as a whole, so normal night-time thinning can trigger alerts.
- **A single bad check triggers an alert.** The BTC dip lasted one check. Requiring two checks in a row would cut such alerts but delay real ones by 15 minutes.
- **Injected faults are clean and large.** They prove the rules and the alert path work, not that subtle real problems would be caught.
- **Price move is measured from the last complete 15m candle**, which can be up to about 30 minutes old, against 15-minute volatility.
- **Explanation quality is not measured.** The model sometimes adds generic or slightly off comments, for example calling a volume spike reassuring. The numbers in the alert come from the rules, not from the model.
- **One public venue, six pairs.** No comparison with other exchanges.
- **Preview model** (`gemini-3-flash-preview`) can change or be retired.

## Next steps

- Separate day and night baselines, or compare with the same hour on previous days.
- Two checks in a row for `thin_book` and `wide_spread`.
- A cross-venue check, for example the same pair on another exchange, to tell a local problem from a market-wide move.
- A week of live data with operator answers, then tune thresholds from confirmed and false alarms.

## Run it yourself

1. In n8n, create two data tables:
   - `market_snapshots`: `run_id`, `checked_at` (date), `market`, `mid_price`, `spread_bps`, `bid_depth_usd`, `ask_depth_usd`, `imbalance`, `change_24h_pct`, `quote_volume_24h`, `return_15m_pct`, `return_z`, `volume_ratio`, `book_age_sec` (numbers), `anomalies` (text), `is_test` (boolean)
   - `market_alerts`: `run_id`, `created_at` (date), `market`, `alert_type`, `severity`, `details`, `explanation`, `status`, `decided_at` (date), `is_test` (boolean), `injected_type`
2. Import the three files from `workflows/`. The data table nodes look the tables up by name.
3. Create a Telegram bot with @BotFather, add it as a Telegram credential and select it in **Ask Operator**, **Send Report** and **Send Error Alert**. Press Start in your bot so it can message you.
4. Put your numeric Telegram chat ID in place of `YOUR_TELEGRAM_CHAT_ID` in **Load Config**, **Report Settings** and **Build Error Message**.
5. Add a Google Gemini credential to both **Gemini Chat Model** nodes. The files contain no keys.
6. Publish the error handler, then set it as the error workflow of the other two in their settings.
7. Publish the monitor and wait about 2 hours for history before running **Run Fault Injection Test**.

The one-tap buttons in Telegram need the n8n instance to be reachable over public HTTPS. All thresholds are in the `settings` object at the top of **Load Config**.

Built and tested on n8n Cloud with n8n's built-in AI credits. Importing these files into a clean instance and running with a personal Gemini key were not tested.

## Files

```
workflows/crypto_market_monitor.json   main workflow
workflows/daily_report.json            daily summary
workflows/error_handler.json           failure alerts
results/fault_injection_runs.csv       every test run
results/live_alerts.csv                live alerts so far
workflow.png, telegram_alert.png      screenshots
```
