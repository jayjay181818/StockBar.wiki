# Menu Bar

The menu bar is Stockbar's front door. It can show one item for the whole portfolio and one item for each stock you choose. Each item opens a popover with a chart.

Stockbar also lives in the Dock. If you hide every menu bar item, click the Dock icon, or choose **Open Stockbar** (⌘O), to reach the main window.

## The portfolio item

The portfolio item shows your total value and today's change, for example `$10,234.56 +$123.45 (+1.21%)`. It is **off until you turn it on**.

Turn it on and format it in **Settings → Menu Bar → Portfolio Menu Bar**:

| Setting | Choices | Default |
|---|---|---|
| **Show portfolio total in the menu bar** | On / off | Off |
| **Currency** | USD, GBP, EUR, JPY, CAD, AUD | Your Preferred Currency when first set up (USD unless you changed it) |
| **Day Gain** | **Amount and Percentage**, **Amount**, **Percentage** | **Amount and Percentage** |
| **Decimal Places** | 0 to 4 | 2 |

A **Preview** row shows the item exactly as it will appear in the menu bar. A change that rounds to zero is shown without a sign.

### The portfolio popover

Click the item for a popover with:

- A chart with three ranges: **Today**, **1 Week** and **1 Month**. Hover over the chart to read the value at any point.
- *New in 3.8.2.* With [Folync](Folync), the chart first shows the history saved from Folync's last answer for that range, marked **Checking Folync**, and updates when Folync replies. Each range is saved the first time it loads, and a saved chart is used only if Folync answered or confirmed it in the last day. On **1 Week** and **1 Month** the value change shows "-" until Folync replies; **Today's P&L** uses Folync's daily figure as before.
- If Folync doesn't answer, a saved chart stays up marked **Folync · stale cache**; a range with nothing saved says **Couldn't reach Folync**. See [Troubleshooting](Troubleshooting#the-portfolio-chart-says-couldnt-reach-folync).
- The market value, the total and period profit and loss, and what the total is measured against: **Net Deposits** or **Cost Basis**, with its amount (see [Total P&L](#total-pl) below). The period line reads **Today's P&L** on the day range and "<range> Value Change" on the others. The position count and currency are shown under **Portfolio**.
- When the portfolio source is [Folync](Folync), a **Folync day reference** note.
- A footer with the time of the last update (click it to refresh now) and three buttons: open the Stockbar window, open Settings, and quit.

#### Total P&L

*New in 3.8.1.* With [Folync](Folync) as the portfolio source, total P&L is measured by default against **net deposits**: the money you paid in less what you took out, as Folync reports it. It is the figure Folync's web dashboard shows as "What if not investing". The portfolio value it is measured from includes cash, so sales, dividends, interest and fees all count.

- To measure against the cost of the shares you hold, as before 3.8.1, choose **Cost of Current Holdings** in **Settings → General → Measure P&L Against**.
- A local or Trading 212 portfolio is measured against cost basis. So is a Folync portfolio when Folync cannot give net deposits, for example when its history cannot be read for fifteen minutes. The popover then says **Cost Basis**.
- Net deposits are read at launch and then at most every five minutes. A new deposit can count as gain for up to about ten minutes; **Refresh Now** in Stockbar's Folync settings reads it at once.
- No percentage is shown when net deposits are zero or negative.
- The menu bar item, which shows the day's change, and the per-stock popovers are not affected.

The **Today** chart values your current holdings across the last 24 hours using the stored price history and live samples. It skips timestamps with low coverage and requests missing history in the background when coverage is thin.

## Stock items

Each visible holding can have its own item. Turn a holding's item on or off with its **Menu Bar** switch in [Holdings](Portfolio-and-Holdings), or hide all of them at once (see [Visibility](#visibility)).

Format them in **Settings → Menu Bar → Stock Items**. A **Preview** row shows the result.

| Setting | What it does | Default |
|---|---|---|
| **Display Mode** | Chooses the layout (below) | **Current price + % change** |
| **Change Format** | Only for the two modes that use a "selected change" | **Percentage (%)** |
| **Custom Template** | Only for **Custom Template** mode | Empty (falls back to `{symbol} {changePct}`) |
| **Arrow Indicators** | **No Arrows**, **Simple (▲ ▼)**, **Bold (⬆ ⬇)**, **Emoji (🔺 🔻)** | **No Arrows** |
| **Show arrow before symbol** | Appears when arrows are on | Off |
| **Decimal Places** | 0 to 4 | 2 |
| **Show currency symbols** | Currency symbols in the text | On |

### Display modes

| Mode | Example |
|---|---|
| **Current price + % change** | `AAPL $175.23 +2.45%` |
| **Current price + per-share change** | `AAPL $175.23 +$4.29` |
| **Symbol + selected change** | `AAPL +2.45%` |
| **Price + selected change (Advanced)** | `AAPL $175.23 +2.45%` |
| **Minimal (Symbol + ↑/↓)** | `AAPL ▲` |
| **Custom Template** | `{symbol}: {changePct}` |

**Change Format** applies to **Symbol + selected change** and **Price + selected change (Advanced)**. Its choices are **Percentage (%)**, **Dollar ($)**, **Both ($ and %)**, **Position P&L + $ per share** and **Position P&L + % gain**.

### Custom templates

In **Custom Template** mode, write your own text with these tokens:

| Token | Meaning |
|---|---|
| `{symbol}` | Ticker |
| `{price}` | Current price |
| `{change}` | Price change today |
| `{changePct}` | Percentage change today |
| `{dayPL}` | Today's profit or loss for your position |
| `{currency}` | Currency symbol |
| `{arrow}` | Up or down arrow, in the style you chose |

Example: `{symbol} {price} {arrow}{changePct}`. Stockbar checks the template as you type and says **Template is valid**, or says what is wrong. A template needs at least one valid token, and an unknown `{token}` is flagged.

### Colours

When **Color Coding** is on (**Settings → General**, default on), gains are green and losses red. Unchanged or unknown values stay in the normal text colour. According to the 3.5.0 release notes, a menu bar title dims and shows its age when its price is stale, and the menu bar change is labelled **24h**.

**Market Indicators** (**Settings → General**, default off) adds pre-market, after-hours and closed-market indicators.

## The stock popover

Click a stock item for its popover:

- A **price chart** with ranges **24h**, **1 Week** and **1 Month**. Hover to read the price at any point. A symbol with no stored history shows **No history yet** rather than a flat line.
- An optional **benchmark line**: the S&P 500 behind US listings, or the FTSE 100 behind London listings. Switch it off in **Settings → Menu Bar → Stock Popover → Compare with a benchmark** (default on).
- **Market Value**, **Total P&L** and **Units**. For a local holding, the pencil beside **Units** opens **Edit Units** (the current locale's decimal separator is accepted). A lock means the quantity comes from a linked source ([Trading 212](Trading-212) or [Folync](Folync)) and cannot be edited here.
- If updates for the symbol have been paused after repeated failures, the popover says so and offers **Retry Now**. See [Market Data and Python](Market-Data-and-Python#when-a-symbol-keeps-failing).
- The same footer as the portfolio popover.

Popovers follow the **Theme** in **Settings → Appearance**.

## Visibility

**Settings → Menu Bar → Menu Bar Visibility** has two switches:

| Setting | What it does | Default |
|---|---|---|
| **Show stocks in the menu bar** | Turn off to hide every stock item. The portfolio item is separate. | On |
| **Only with an external display** | Show stock items only while an external display is connected. Disabled when stocks are hidden. | Off |

The setting explains its own state: for example "No external display — stock items are hidden until one is connected."

## When an item is missing

A full menu bar, the notch or a menu bar manager can push an item out of sight. Check the manager's hidden section, or quit a few other menu bar apps. Then check **Show portfolio total in the menu bar**, **Show stocks in the menu bar**, **Only with an external display** and the holding's own **Menu Bar** switch. More in [Troubleshooting](Troubleshooting#a-menu-bar-item-is-missing).
