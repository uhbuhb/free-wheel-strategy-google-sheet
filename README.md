# Free Wheel Strategy Google Sheet

A free Google Sheet for tracking the wheel. Log a cash-secured put or covered call in 5 cells, and every row draws a live chart of what that contract was worth, day by day, right in the cell with `=IMAGE()`.

![DITM Wheel Strategy Tracker with a live option chart on every row](wheel-tracker-preview.png)

**[Get the sheet at deepinthe.money/wheel-tracker](https://deepinthe.money/wheel-tracker)** · **[Make a copy in Google Sheets](https://docs.google.com/spreadsheets/d/1W_P2RJ6Wwm1rRKTWx0wuukM3uwmJ8TDjgFByf_0eOfI/copy)** · **[Watch the 60-second walkthrough](https://youtu.be/ZL5o9xF1aS4)**

## What it does

Most wheel spreadsheets track premium and cost basis. This one also shows what each put or call did over time while you held it.

Your broker shows what a trade is worth right now. A payoff chart looks forward, from now to expiration. [deepinthe.money](https://deepinthe.money) shows the other half: from when the option started trading up to now. The Live Chart column puts that chart on every row of your sheet.

This is what one `=IMAGE()` formula draws, the SPY $600 put that expired Dec 18, 2026:

![Chart of the SPY Dec 18, 2026 $600 short put, day by day](https://deepinthe.money/preview/strategy/SPY_-1P600-261218.png)

**Log a trade in 5 cells:** `Ticker`, `P/C`, `Strike`, `Expiry`, `Open Credit` (premium per share). `Qty` counts as 1 and `Action` counts as Sell when left blank, so a normal cash-secured put or covered call needs no dropdowns. Open Date, Close Date, Close Debit, Fees, Outcome and Notes are optional.

**Blue columns are your inputs. Gray columns fill themselves in:**

- **Status**: Open, Closed or Expired, set automatically. Pick Assigned, Called Away or Rolled in Outcome when that happens.
- **Stock Price**: live price from `GOOGLEFINANCE`.
- **ITM / OTM** and **% OTM**: where the stock sits against your strike.
- **DTE** and **Days Held**.
- **Collateral**: strike x 100 x qty for short puts.
- **Net P/L**, **ROC** and **Annualized** return.
- **Replay**: a link that opens the position on deepinthe.money, where you can step through any day.
- **Live Chart (DITM)**: the chart of what that contract was worth, day by day.

A summary bar across the top totals premium collected, realized P/L, open collateral, average annualized return, win rate and open positions.

**Ticker Summary tab:** every ticker lists itself with premium collected, shares assigned, effective cost basis after premium, live price and total wheel P/L. Nothing to type.

## Setup

1. Click [Make a copy](https://docs.google.com/spreadsheets/d/1W_P2RJ6Wwm1rRKTWx0wuukM3uwmJ8TDjgFByf_0eOfI/copy) (or File > Make a copy).
2. If the Live Chart column shows `#REF!`, click **Allow access** once on the yellow bar so your copy can load chart images.
3. Overwrite the 6 example rows (rows 7-12) with your own trades.

## `=IMAGE()` formula cheat sheet

One formula puts an option chart in any cell of any Google Sheet.

### One short put

The SPY $600 put, expired Dec 18, 2026:

```
=IMAGE("https://deepinthe.money/preview/strategy/SPY_-1P600-261218.png", 1)
```

### One covered call

100 MSFT shares plus 1 short $400 call, expired Apr 17, 2026:

```
=IMAGE("https://deepinthe.money/preview/strategy/MSFT_100S_-1C400-260417.png", 1)
```

### Reading the file name

`SPY_-1P600-261218` is ticker, quantity, P or C, strike, and expiry as YYMMDD: 1 short SPY put at the $600 strike, expiring Dec 18, 2026.

- The `-` before the quantity means short. Drop it for a long option.
- `100S` before the short call makes it a covered call.
- A half-dollar strike is written as is (`47.5`), as long as that contract is listed.

### Built from your row's cells

Row 2 has A = Ticker, B = P/C, C = Strike, D = Expiry, and you sold 1 contract. Fill it down:

```
=IF(OR(A2="",B2="",C2="",D2=""),"",IMAGE("https://deepinthe.money/preview/strategy/"&UPPER(TRIM(A2))&"_-1"&UPPER(LEFT(B2,1))&IF(C2=INT(C2),TEXT(C2,"0"),TEXT(C2,"0.##"))&"-"&TEXT(D2,"yymmdd")&".png",1))
```

`UPPER(TRIM(...))` fixes lowercase tickers, and `TEXT(C2,"0.##")` drops trailing zeros on the strike (`47.50` becomes `47.5`). Swap the column letters to match your sheet. This is how the Live Chart column in the template works.

### Rolled trades

Rolled positions are supported too. A rolled trade adds a `?steps=` part to the image URL, and the chart draws the whole sequence on one chart.

An MSFT covered call, rolled up and out twice and called away on May 29, 2026:

```
=IMAGE("https://deepinthe.money/preview/strategy/MSFT_100S_-1C400-260417.png?steps=260330_260414~1C400-260417~-1C410-260501_260429~1C410-260501~-1C440-260529_260529~AC440-260529", 1)
```

![Chart of the MSFT covered call rolled up and out twice, Mar 30 to May 29, 2026](https://deepinthe.money/preview/strategy/MSFT_100S_-1C400-260417.png?steps=260330_260414~1C400-260417~-1C410-260501_260429~1C410-260501~-1C440-260529_260529~AC440-260529)

[Open this replay on deepinthe.money](https://deepinthe.money/strategy-builder/MSFT_100S_-1C400-260417?steps=260330_260414~1C400-260417~-1C410-260501_260429~1C410-260501~-1C440-260529_260529~AC440-260529)

How `steps=` reads: the opening date comes first (`260330`), then each later order as `_YYMMDD~` followed by the legs closed and opened that day, separated by `~`. Here the $400 call was bought back and the $410 call sold on Apr 14, rolled again to the $440 call on Apr 29, and the shares were called away (`AC440-260529`) on May 29.

You don't have to write `steps=` by hand. Build the roll on [deepinthe.money](https://deepinthe.money/strategy-builder) by clicking later days on the chart, then copy the `steps=...` part from the address bar into the image URL.

In the template, the first example row is a SPY short put rolled down and sized up twice: 1x $650P -> 2x $630P -> 3x $600P, charted the same way. That position is still open, so its chart and P/L change until it expires (Mar 19, 2027). To chart your own roll in the sheet, paste its `steps=...` into that row's Replay and Live Chart formulas. For P/L, enter the total credit across all legs as Open Credit and the final buyback as Close Debit.

## Adjusted cost basis

If a short put gets assigned, the strike is only the starting point:

```
Adjusted cost basis per share = Assignment Price - (Total Net Option Premium Collected on That Ticker / Shares Assigned)
```

That counts every cash-secured put sold before assignment, credits or debits from rolls, and every covered call sold after. The Ticker Summary tab does this math for you once you mark the put as Assigned in Outcome.

## Good to know

- The first time, Google Sheets asks you to click **Allow access** once before `=IMAGE()` loads outside images.
- Charts can take up to 6 hours to refresh.
- A wrong ticker, strike or expiry shows a generic deepinthe.money card instead of a chart.
- Stock prices from `GOOGLEFINANCE` can be delayed.

## More

- [How to get option price history in Google Sheets with `=IMAGE()`](https://deepinthe.money/learn/option-price-in-google-sheets)
- [How to track rolled puts and adjusted cost basis on the wheel](https://deepinthe.money/learn/track-rolled-puts-wheel-cost-basis)
- [Wheel strategy example: an MSFT wheel with every roll](https://deepinthe.money/learn/wheel-strategy-example-msft)

## License

MIT. See [LICENSE](LICENSE).

This is a tracking and education tool, not financial advice. Options involve risk and can lose money.
