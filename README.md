# Free Wheel Strategy Google Sheet Tracker

A free Google Sheet for tracking the wheel. Log a cash-secured put or covered call in 5 cells, and every row draws a live chart of what that contract was worth, day by day.

![DITM Wheel Strategy Tracker with live option charts on every row](wheel-tracker-preview.png)

**[Get the sheet on deepinthe.money/wheel-tracker](https://deepinthe.money/wheel-tracker)** · **[Make a copy in Google Sheets](https://docs.google.com/spreadsheets/d/1W_P2RJ6Wwm1rRKTWx0wuukM3uwmJ8TDjgFByf_0eOfI/copy)**

## What it does

Most wheel spreadsheets track premium and cost basis. This one also shows what each put or call did over time while you held it.

**Log a trade in 5 cells:** `Ticker`, `P/C`, `Strike`, `Expiry`, `Open Credit` (premium per share). `Qty` counts as 1 and `Action` counts as Sell when left blank, so a normal cash-secured put or covered call needs no dropdowns. Open Date, Close Date, Close Debit, Fees, Outcome and Notes are optional.

**Blue columns are your inputs. Gray columns fill themselves in:**

- **Status**: Open, Closed or Expired, set automatically. Pick Assigned, Called Away or Rolled in Outcome when that happens.
- **Stock Price**: live price from `GOOGLEFINANCE`.
- **ITM / OTM** and **% OTM**: where the stock sits against your strike.
- **DTE** and **Days Held**.
- **Collateral**: strike x 100 x qty for short puts.
- **Net P/L**, **ROC** and **Annualized** return.
- **Replay**: a link that opens the position on deepinthe.money.
- **Live Chart (DITM)**: a chart of what that contract was worth, day by day, drawn right in the row with `=IMAGE()`.

A summary bar across the top totals premium collected, realized P/L, open collateral, average annualized return, win rate and open positions.

**Ticker Summary tab:** every ticker lists itself with premium collected, shares assigned, effective cost basis after premium, live price and total wheel P/L. Nothing to type.

Your broker shows what a trade is worth right now. A payoff chart looks forward, from now to expiration. deepinthe.money shows the other half: from when the option started trading up to now.

## Setup

1. Click [Make a copy](https://docs.google.com/spreadsheets/d/1W_P2RJ6Wwm1rRKTWx0wuukM3uwmJ8TDjgFByf_0eOfI/copy) (or File > Make a copy).
2. If the Live Chart column shows `#REF!`, click **Allow access** once on the yellow bar so your copy can load chart images.
3. Overwrite the 6 example rows (rows 7-12) with your own trades.

## Add a live option chart to any Google Sheet

One formula puts the chart in a cell.

**One contract, typed out** (1 short NVDA $130 put, Jan 15 2027):

```
=IMAGE("https://deepinthe.money/preview/strategy/NVDA_-1P130-270115.png", 1)
```

The file name reads ticker, quantity, P or C, strike, and expiry as YYMMDD: `NVDA_-1P130-270115` is 1 short NVDA put at the $130 strike, expiring Jan 15, 2027. The `-` before the quantity means short.

**Built from your row's cells** (row 2: A = Ticker, B = P/C, C = Strike, D = Expiry; assumes 1 short contract). Fill it down:

```
=IF(OR(A2="",B2="",C2="",D2=""),"",IMAGE("https://deepinthe.money/preview/strategy/"&UPPER(TRIM(A2))&"_-1"&UPPER(LEFT(B2,1))&IF(C2=INT(C2),TEXT(C2,"0"),TEXT(C2,"0.##"))&"-"&TEXT(D2,"yymmdd")&".png",1))
```

`UPPER(TRIM(...))` fixes lowercase tickers, and `TEXT(C2,"0.##")` drops trailing zeros on the strike (`47.50` becomes `47.5`). Swap the column letters to match your sheet.

- The first time, Google Sheets asks you to click **Allow access** once before `=IMAGE()` loads outside images.
- Charts use end-of-day marks, not your broker's fills.

## Rolled trades

The first example row is a SPY short put rolled down and sized up twice: 1x $650P -> 2x $630P -> 3x $600P. Its chart draws the whole sequence as one line, [rolls included](https://deepinthe.money/strategy-builder/SPY_-1P650-270319?steps=260225_260320~1P650-270319~-2P630-270319_260330~2P630-270319~-3P600-270617).

To chart your own roll, open the row's replay link, build the roll on deepinthe.money, and paste its `steps=...` into that row's Replay and Live Chart formulas. For P/L, enter the total credit across all legs as Open Credit and the final buyback as Close Debit.

## Adjusted cost basis

If a short put gets assigned, the strike is only the starting point:

```
Adjusted cost basis per share = Assignment Price - (Total Net Option Premium Collected on That Ticker / Shares Assigned)
```

That counts every cash-secured put sold before assignment, credits or debits from rolls, and every covered call sold after. The Ticker Summary tab does this math for you once you mark the put as Assigned in Outcome.

## Good to know

- Stock prices come from `GOOGLEFINANCE` and can be delayed.
- Charts can take up to 6 hours to refresh.
- A wrong ticker, strike or expiry shows a generic deepinthe.money card instead of a chart.
- Half-dollar strikes work as long as that contract is listed.

## License

MIT. See [LICENSE](LICENSE).

This is a tracking and education tool, not financial advice. Options involve risk and can lose money.
