# Data-quality assessment

## Summary
Based on the PDF and CSV file given, I created a Python codebase that assesses data from the point-of-view of an engineer onboarding data from a new vendor/source.

As part of this assessment, I produced:
- a JSON file with missing-date list per symbol
- a flagged-rows CSV file
- a cleaned-data CSV file
- individual plots for visualizing the OHLCV and OI values per contract (useful in showing the spikes in values)
- candlestick plots (didn't give much insight due to the spike in price/volume/open interest)
- Vol_OI plot (shows the daily volume and OI trend together for analysis, which gives insight into any inconsistencis)

Below I am summarizing what are the key heuristics used to detect problems, remediation guidance (when to fill vs leave gaps).

I have also included the full Python notebook (with comments and notes).You can create an environment using the `requirements.txt` file in this folder and re-run the notebook.


## General flow
The script contains modular functions — here’s what each check detects and how:

#### Parse & standardize

Detects date-like column names (Date, Timestamp, ts, etc.). Parses many formats and epoch timestamps.

Normalizes numeric columns (Open, High, Low, Close, Volume, Open Interest) using `pd.to_numeric(errors='coerce')`.

#### Missing / parse failures

missing_Date_parsed: Date not parseable → flagged (must be manual/provider review / resolved).

#### Negative values

Any negative in prices, volume, or open interest flagged (these values in the data shouldn’t be negative).

#### Non-integer Volume & Open Interest

Volume and OI are expected to be integer counts. Flags rows where the numeric value is not integer (within a tiny tolerance, i.e. small floating points).

#### OHLC relationship violations

Flags where Low > High, or Low > Open, Low > Close, or High < Open, High < Close.

#### Duplicates

Duplicated rows on key columns (Date_parsed, Symbol) are flagged.

#### Zero Volume and Different OHLC values

Records where there was no trade, yet the OHLC was not same are flagged




## Remediation heuristics suggested (saved in flagged_rows.csv)
1. missing_Date_parsed -> require Date be parseable; drop or flag rows.
2. negative_* prices/volume/OI -> flag and investigate; replace if due to sign error 
3. nonint_Volume/Open Interest -> round if close to integer but flag for provider review 
4. ohlc_relation_violation -> flag rows where Low>High or Low>Open etc. 
5. duplicate_row -> drop exact duplicates on Date+Symbol+OHLC.
6. Null records/values -> flag to provider
7. Zero Volume, but different OHLC -> flag to provider as OHLC cannot be different when no trade takes place

## General checks which should be included provided we have metadata
1. Enforce precision expectations (e.g., tick size) and currency / multiplier metadata so price scales are validated
2. Flag & Investigate any price/volume/OI spike based on a general observation (through plots), which are unexpected and seem spurious
3. Contract based checks for date range, expiry, and any rollover related checks

## Filling vs gap policy guidelines 
1. For weekends/holidays expect 1-2 day gaps; use business-day awareness when deciding to impute. Otherwise, it could be a missing data case which should be raised to the provider.
2. If single-business-day gap and surrounding prices consistent, forward-fill/backward-fill prices conservatively (e.g., fill Open/High/Low/Close from previous Close) and mark as imputed.
3. For multi-day gaps or missing volume/OI, prefer leaving gaps and flagging the provider; we should NOT impute volume/OI automatically. It may or may not be market holiday/trading suspension.