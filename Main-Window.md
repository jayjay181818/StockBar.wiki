# Main Window

The main window holds everything except the menu bar items. Open it from the Dock icon, from **Open Stockbar** (⌘O), or from the **Open Stockbar** button in either popover. It remembers its size, position and last screen. Motion follows **System Settings → Accessibility → Display → Reduce Motion**. The window is see-through; **Settings → Appearance → Glass effects** (since 3.9.4) or macOS's Reduce Transparency makes it solid.

## The sidebar

Opening a section clears its **New** badge, including when you use a keyboard shortcut. Stockbar remembers visits across restarts. Unvisited badges disappear 14 days after they first appear.

Use the arrow keys to move through the floating sidebar. Hide or show it with **View → Hide Sidebar** (⌃⌘S).

| Group | Screens |
|---|---|
| **Portfolio** | Overview, Holdings, Activity, Alerts |
| **Analysis** | Charts, Income, Calendar, Trades, Risk, Allocation |
| **System** | Data Health, Backups, Diagnostics, Settings |

**The sidebar footer** is visible from every screen. It shows where your portfolio comes from (**Local portfolio**, **Trading 212** or **Folync portfolio**), when prices last updated, and a refresh button (⌘R). The button asks for an immediate update and spins while it runs. Prices fetched very recently may be reused.

## Overview

A summary of the whole portfolio.

- **Total value** in your preferred currency, with today's change and the change over the selected period.
- A **portfolio value chart** with a range switch of **1D**, **1W**, **1M**, **3M**, **1Y** and **All**. Hover over the chart to read a recorded price. On **1D**, gaps longer than 90 minutes stay blank.
- A **Summary** with **Portfolio value**, **Unrealised P&L**, **Cost basis**, **Positions** and, when the source reports it, **Cash**. When total P&L is measured against net deposits (3.8.1, [Folync](Folync) only), it also shows **Total P&L** and **Net deposits**. See [Menu Bar](Menu-Bar#total-pl).
- **Selected Position**: choose a holding to see its **Market value**, **Units**, **Price**, **Average cost**, **Today** and **Total P&L**. Total P&L is the unrealised gain or loss against average cost; sales and dividends are not included.
- **Open Holdings** and **View data health** shortcuts.

With Folync, Overview can show net deposits, unrealised gains, realised gains and income, interest and fees. **Next up** shows up to three dividend or earnings dates in the next 14 days from saved calendar data.

## Holdings

The positions table, with search, summary tiles and an **Edit** mode. See [Portfolio and Holdings](Portfolio-and-Holdings).

## Alerts

Price alerts, the **Reminders** card and their notifications. See [Alerts](Alerts).

## Activity and Trades

With a Folync portfolio, **Activity** lists transactions by month. Use the Trades, Dividends, Interest and Cash switches together to choose which kinds appear. **Trades** shows open and closed positions and their results. Both pages are read-only.

## Income and Calendar

**Income** shows dividend history and outlook. Folync supplies its own figures. For local and Trading 212 portfolios, Stockbar estimates income using Yahoo dividends and the units held today.

**Calendar** shows upcoming and past dividends and earnings. Open **Past → Earnings** for reported and expected earnings per share where available. Opening or refreshing Calendar sends held ticker symbols to Yahoo for earnings dates across all portfolio sources. [Privacy details](Privacy-and-Security#what-is-sent-over-the-network)

## Charts

Portfolio value, portfolio gains or one stock over preset or custom ranges, as a line or candlestick chart, with indicators, comparison, metrics and export. See [Charts and Analytics](Charts-and-Analytics#charts).

## Risk

Value at risk, Sharpe and Sortino ratios, volatility and drawdowns from stored portfolio history. See [Charts and Analytics](Charts-and-Analytics#risk).

## Allocation

Sector allocation, a diversification score, a correlation matrix and performance attribution. See [Charts and Analytics](Charts-and-Analytics#allocation).

## Backups

The status and controls for the daily backup: **Last Backup**, **Saved Backups**, **Kept For**, and **Back Up Now**, **Restore from Backup…**, **View Backups** and **Keep Backups For**. See [Backups, Export and Import](Backups-Export-and-Import).

## Data Health

Where Stockbar's numbers come from and how fresh they are. Its tiles are **Prices**, **Exchange Rates**, **Portfolio Source**, **Tracked Symbols** (with the number that are watchlist only), **Menu Bar** (how many stock items are shown now, and whether others are hidden by their [schedule](Menu-Bar#schedule)) and **Preferred Currency**.

## Diagnostics

Recent Stockbar logs. Credentials and API keys are redacted.

- **Auto Refresh** switch and a **Max Lines** stepper (100 to 2,000, in steps of 100).
- **Refresh**, **Export…** (saves a copy of the current log and the two older ones kept beside it) and **Clear Logs**. Clearing asks first and offers **Export Logs, Then Clear…** or **Clear Without Exporting**.
- The path of the log file, and a notice when the issue monitor has found problems in the last ten minutes.

The log file is `~/Library/Logs/com.stockbar/stockbar.log`, with `stockbar.1.log` and `stockbar.2.log` beside it as it rotates.

## Settings

Six tabs: **General**, **Menu Bar**, **Appearance**, **Connections**, **Refresh** and **Advanced**. Settings stay inside the main window: **Settings…** in the Stockbar menu (⌘,), the sidebar item and the Settings button in the popovers all open this section. Every setting is listed on [Settings Reference](Settings-Reference).

## Menus and keyboard shortcuts

### View menu

The numbered shortcuts follow sidebar order. Allocation, Data Health, Backups and Diagnostics are available from the sidebar and View menu.

| Shortcut | Screen |
|---|---|
| ⌘1 | Overview |
| ⌘2 | Holdings |
| ⌘3 | Activity |
| ⌘4 | Alerts |
| ⌘5 | Charts |
| ⌘6 | Income |
| ⌘7 | Calendar |
| ⌘8 | Trades |
| ⌘9 | Risk |

### Other shortcuts

| Shortcut | Action |
|---|---|
| ⌘O | **Open Stockbar** |
| ⌘, | **Settings…** |
| ⌘R | Refresh prices (the sidebar's refresh button) |
| ⌘W / ⌘M | Close / minimise the window |
| ⌘H / ⌥⌘H | Hide Stockbar / hide others |
| ⌘Q | Quit Stockbar |
| ⌘Z / ⇧⌘Z | Undo / redo in text fields |
| ⌘X, ⌘C, ⌘V, ⌘A | Cut, copy, paste, select all |

**Stockbar → Check for Updates…** checks for a new version (see [Updates and Channels](Updates-and-Channels)).

### Help menu

The **Help** menu opens **Data Health** and **Diagnostics**, and has **Show Logs in Finder**.
