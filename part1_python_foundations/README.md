# Part 1 — Python Foundations

## Run offline
1. Install Python 3.10+ and dependencies: `pip install -r requirements.txt`.
2. Open `part1.ipynb` in Google Colab or a local Jupyter notebook.
3. Set the working directory to this folder, containing `data/` and the five CSVs.
4. Restart the runtime and run all notebook cells. The notebook contains explanations, tests and all audit outputs.

In Colab, upload the project ZIP to the Files panel and extract it to /content, then set the working directory with `%cd /content/cryptowatch/part1_python_foundations`. Open the notebook separately using File > Upload notebook. Pandas is preinstalled on most Colab runtimes; use `%pip install -r requirements.txt` if needed.

## Design decisions
- Fixed seed 42, UTC calendar 2025-01-01 through 2026-06-30. All data synthetic, from the program team's fixed-seed generator; see data/README.md. No live requests.
- Normalize tickers and dates, keep last file-order price duplicate, validate OHLC/volume, retain blank volume as unknown, correct >20× unit errors using ×/÷100 or 1,000 within 0.3–3× median, swap inverted high/low, drop exact previous-close repeats or zero volume. Missing days stay missing.
- Keep first post ID; drop missing/unparseable/out-of-range timestamps; normalize sources, languages and coin mentions; keep unknown engagement as None, expand K/M; near-duplicates matched within 15 minutes against any earlier occurrence with identical normalized text and coin set. Score cleaned English tags only.
- Bot-like: age <60 AND followers <150. Trusted day: ≥3 non-bot-like English posts for a coin. This is a heuristic, not verified human identity.
- Score words with preceding intensifier/dampener and negator within two prior tokens; labels at ±1 and bounded compound total/(abs(total)+3). Extend with 15 observed slang/emoji terms. All interpretations, hand trace, scope demonstrations and detailed audit are in the notebook.
- Ordering, blank handling and near-duplicate-chain convention are explicit so Part 2 can reproduce the counts.

## 11. Observed results and interpretation

- Prices: 4,341 raw rows → 4,300 valid rows. 30 duplicate rows, 7 unit corrections (0 unfixable), 8 inverted high/low pairs, and 11 stale rows were found. There are 480 days with all eight valid prices. Missing days are not imputed.
- Posts: 33,904 raw rows → 32,414 cleaned rows, after 501 repeated IDs, 12 invalid timestamps and 977 near duplicates were removed. 27,556 cleaned posts carry the English tag; 3,747 cleaned posts across languages meet the bot-like rule.
- Lexicon coverage rises from 53.95% to 70.12% (16.17 percentage points). This measures matching words, not accuracy. The extension can make simulated promotion look positive; bot filtering and the three-post minimum reduce, but do not eliminate, that risk.
- All 11 hand-written sentiment tests and all audit assertions passed. No conclusion about real cryptocurrency markets is supported.


## Audit counts

### Prices
- slash_dates: 66
- duplicates_dropped: 30
- symbols_normalized: 501
- blank_volume_retained_as_unknown: 34
- high_low_swapped: 8
- unit_errors_detected: 7
- unit_errors_fixed: 7
- repeated_close: 11
- zero_volume: 5
- stale_dropped: 11
- clean_rows: 4300
- invalid_key_dropped: 0
- invalid_numeric_dropped: 0
- unit_errors_dropped: 0

Parse failures: {'symbol': 0, 'date': 0, 'open': 0, 'high': 0, 'low': 0, 'close': 0, 'volume_usd': 0}

### Posts
- source_normalized: 3644
- language_normalized: 511
- invalid_mention_tokens: 0
- mentions_normalized: 13775
- blank_language: 373
- blank_engagement: 1007
- exact_duplicates_dropped: 501
- abbreviated_engagement: 321
- invalid_timestamp_dropped: 12
- near_duplicates_dropped: 977
- clean_posts: 32414
- general_market_posts: 1303
- english_posts: 27556
- non_english_or_unknown: 4858

Parse failures: {'timestamp_utc': 12, 'engagement': 0, 'followers': 0, 'account_age_days': 0}

### Missing-day summary
- BTC: {'valid': 538, 'missing': 8, 'longest_missing_run': 1}
- ETH: {'valid': 538, 'missing': 8, 'longest_missing_run': 1}
- SOL: {'valid': 535, 'missing': 11, 'longest_missing_run': 1}
- BNB: {'valid': 537, 'missing': 9, 'longest_missing_run': 1}
- XRP: {'valid': 542, 'missing': 4, 'longest_missing_run': 1}
- ADA: {'valid': 535, 'missing': 11, 'longest_missing_run': 5}
- DOGE: {'valid': 538, 'missing': 8, 'longest_missing_run': 5}
- LINK: {'valid': 537, 'missing': 9, 'longest_missing_run': 1}

### Lexicon labels
- Starter: {'neutral': 13418, 'positive': 7865, 'negative': 6273}
- Extended: {'negative': 8111, 'neutral': 8935, 'positive': 10510}
