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

Select **Today**, **1 week** or **1 month** to see the total change and a chart for that period. Hover over the chart to read a point. For partial Folync history the headline gives the dates actually covered.

- Movers are ranked by each holding’s change over the selected period. A dash indicates insufficient history. The list fits as many holdings as the screen allows, then scrolls.
- A Folync chart can draw saved data while checking the server. When you return to a period confirmed within the last minute, it can reuse that answer. A manual refresh still checks Folync. If the server is unreachable, the chart labels saved figures as stale or explains that nothing is saved for the period.
- **Next up** shows up to three upcoming earnings or dividend dates from saved data.
- The summary shows total return and its basis. The footer shows the last update and offers refresh, open Stockbar, Settings and Quit.

#### Total P&L

*New in 3.8.1.* With [Folync](Folync) as the portfolio source, total P&L is measured by default against **net deposits**: the money you paid in less what you took out, as Folync reports it. It is the figure Folync's web dashboard shows as "What if not investing". The portfolio value it is measured from includes cash, so sales, dividends, interest and fees all count.

- To measure against the cost of the shares you hold, as before 3.8.1, choose **Cost of Current Holdings** in **Settings → General → Measure P&L Against**.
- A local or Trading 212 portfolio is measured against cost basis. So is a Folync portfolio when Folync cannot give net deposits, for example when its history cannot be read for fifteen minutes. The popover then says **Cost Basis**.
- Net deposits are read at launch and then at most every five minutes. A new deposit can count as gain for up to about ten minutes; **Refresh Now** in Stockbar's Folync settings reads it at once.
- No percentage is shown when net deposits are zero or negative.
- The menu bar item, which shows the day's change, and the per-stock popovers are not affected.

The **Today** chart values your current holdings across the last 24 hours using the stored price history and live samples. It skips timestamps with low coverage and requests missing history in the background when coverage is thin. Gaps longer than 90 minutes stay blank. When the day's change is known, a dotted line marks the portfolio at the close it is measured from, labelled **Last close**.

### What "today" means

*Since 3.9.1.* For a local or Trading 212 portfolio, today's change is measured from one moment: the end of the most recent trading day. That is the later of the New York and London official closes that day: 16:00 in New York (13:00 on its early-close days) and 16:30 in London (12:30 on Christmas Eve and New Year's Eve). On a day only one of them trades, because the other has a holiday, it is that one's close. Each holding is compared with its own market's official close at or before that moment.

- At 09:13 on a Monday in the UK, a US share shows almost no change: New York hasn't opened since Friday's close. A London share shows its move since Friday's close, all day, including after London shuts at 16:30.
- Once New York closes on Monday, both are measured from Monday's closes.
- Holdings on other exchanges, and dates beyond the calendars Stockbar carries (2026 to 2028), use the provider's previous close.
- If Stockbar can't tell that a quote's previous close is the one it needs, for example because the quote is days old, that holding's change shows "–" and is left out of the day total.
- A [Folync](Folync) portfolio shows Folync's own day figures.

This applies everywhere the day's change appears: the menu bar, both popovers, Holdings, the Overview, Allocation and percentage [alerts](Alerts).

## Stock items

Each visible holding can have its own item. Turn a holding's item on or off with its **Menu Bar** switch in [Holdings](Portfolio-and-Holdings), or hide all of them at once (see [Visibility](#visibility)). Items can also follow a [schedule](#schedule), for example to leave the menu bar after their market closes.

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

- A **price chart** with ranges **24h**, **1 Week** and **1 Month**. Hover over a recorded price to read its value and time. On **24h**, gaps longer than 90 minutes stay blank. With fewer than two prices, the popover explains why it cannot draw a line.
- An optional **benchmark line**: the S&P 500 behind US listings, or the FTSE 100 behind London listings. Switch it off in **Settings → Menu Bar → Stock Popover → Compare with a benchmark** (default on).
- **Market Value**, **Total P&L** and **Units**. For a local or Trading 212 holding, the 24h view's P&L is **1D P&L**, measured from the last close (see [What "today" means](#what-today-means)) rather than from the start of the chart. For a local holding, the pencil beside **Units** opens **Edit Units** (the current locale's decimal separator is accepted). A lock means the quantity comes from a linked source ([Trading 212](Trading-212) or [Folync](Folync)) and cannot be edited here.
- If updates for the symbol have been paused after repeated failures, the popover says so and offers **Retry Now**. See [Market Data and Python](Market-Data-and-Python#when-a-symbol-keeps-failing).
- The same footer as the portfolio popover.

Popovers follow the **Theme** in **Settings → Appearance**.

### Overnight prices

*New in 3.9.1.* A US share can trade overnight on the 24-hour venues, from 21:00 to about 04:00 New York time (usually 02:00 to 09:00 UK time) before each US trading day, starting with the session for Monday 7 December 2026.

- **In the popover**, a line shows the overnight price and its change from the official close of the session before, and below it the source (Yahoo, or Folync), when the price was seen and the trading day it belongs to. Until a price has been seen it says **Overnight quote unavailable** or **Overnight coverage unknown**.
- **In the menu bar**, the item shows the overnight price and change followed by **Overnight**. An item whose template includes `{dayPL}` keeps its figures and adds ☾. Hover over the item for the details.
- A move of more than 25% either way is shown without a change, since an unannounced share split can't be told apart from a real move.
- The overnight price doesn't change today's change, Folync's figures or the charts.

## Visibility

**Settings → Menu Bar → Menu Bar Visibility** has two switches:

| Setting | What it does | Default |
|---|---|---|
| **Show stocks in the menu bar** | Turn off to hide every stock item. The portfolio item is separate. | On |
| **Only with an external display** | Show stock items only while an external display is connected. Disabled when stocks are hidden. | Off |

The setting explains its own state: for example "No external display — stock items are hidden until one is connected."

## Schedule

*New in 3.9.2.* **Settings → Menu Bar → Menu Bar Schedule** sets when stock items are shown. It has one row each for **London shares**, **US shares** and **Other listings**. Each row shows the schedule and whether its items are shown now, with when that changes, for example "Shown now; hides Sat 01:00". Click **Edit…** to change it.

| Schedule | Shows the item |
|---|---|
| **Always** (the default) | At all times |
| **Market hours** | While the exchange trades, from a chosen time before the open until a chosen time after the close. London and US shares only. |
| **Custom times** | On chosen days of the week, between two clock times |

- **Market hours follow the exchange's calendar.** London trades 08:00–16:30 and New York 09:30–16:00, local time. Weekends, holidays and half days come from the calendars Stockbar carries for 2026 to 2028; outside those years an item is shown at all times. **Appear before the open** and **Stay after the close** can each be **None**, 15 or 30 minutes, or 1, 2, 4 or 6 hours (by default none before and 1 hour after).
- **Session.** Market hours follow **Regular hours** unless you choose another:
  - US shares can follow **Pre-market and after-hours**, 04:00–20:00 New York.
  - London and US shares can follow **Around the clock**. It runs from 20:00 New York on the evening before each New York trading day until 20:00 on it, so from Sunday evening until Friday 20:00 New York, when US after-hours end. In the UK that is 01:00 on Saturday for most of the year, or midnight in the weeks when only one of the UK and US has changed its clocks.
  - A London share on Around the clock follows New York's calendar, so it stays until the US week ends.
- **Custom times.** Tick the **Days** and set **From** and **Until**. The times are in the time zone the Mac was in when you first chose Custom times, which is named under them. An end at or before the start runs past midnight. For example, 07:30 until 01:00 on weekdays keeps Friday's item until 01:00 on Saturday.
- **A holding's own schedule.** Click the clock beside its **Menu Bar** switch in [Holdings](Portfolio-and-Holdings). The clock is filled when the holding has its own schedule. To follow the market again, choose **Same as London shares** (or its own market) under **Show**.
- **Which market a holding follows.** A London listing follows London shares, a plain US ticker follows US shares, and anything else follows Other listings. So does a holding whose exchange time zone is known but isn't London's or New York's.
- The portfolio item isn't scheduled. A hidden stock's prices and alerts keep updating. [Visibility](#visibility) still applies on top of the schedule.
- Data Health's **Menu Bar** tile counts the items shown now.
- Stockbar works out when the next item appears or disappears and wakes once at that time. It also checks after the Mac wakes and when its clock or time zone changes.

## When an item is missing

A full menu bar, the notch or a menu bar manager can push an item out of sight. Check the manager's hidden section, or quit a few other menu bar apps. Then check **Show portfolio total in the menu bar**, **Show stocks in the menu bar**, **Only with an external display**, the [schedule](#schedule) and the holding's own **Menu Bar** switch. More in [Troubleshooting](Troubleshooting#a-menu-bar-item-is-missing).
