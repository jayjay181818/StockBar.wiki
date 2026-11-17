# Getting Started

This page takes you from a fresh install to a working portfolio. It assumes you have finished [Installation](Installation), including the Python setup.

## Add your first holdings

Stockbar appears in the Dock and in the menu bar. Click the Dock icon, or choose **Open Stockbar** (⌘O), to show the main window.

1. In the sidebar, choose **Holdings**.
2. Choose **Add Holding**. Stockbar switches to edit mode and puts the cursor in the new row's **Symbol** field.
3. Type the symbol in Yahoo Finance format (see below).
4. Fill in **Units**, **Avg Cost** and **Currency**. The currency is the one your average cost is entered in.
5. Choose **Done** when you have finished. Changes save as you type.

A price appears in the row as soon as Stockbar has fetched it. If it does not, see [Troubleshooting](Troubleshooting#prices-are-not-updating).

If Stockbar has no holdings yet, the empty Holdings table also has an **Add Holding** button and points out that you can connect a portfolio in **Settings → Connections** instead ([Trading 212](Trading-212) or [Folync](Folync)).

## Symbol formats

Stockbar uses Yahoo Finance tickers. Confirm a symbol on [finance.yahoo.com](https://finance.yahoo.com) if you are unsure.

| Market | Format | Example |
|---|---|---|
| US | No suffix | `AAPL`, `MSFT` |
| London | `.L` | `VOD.L` |
| Toronto | `.TO` | `SHOP.TO` |

The Symbol field accepts only the characters **A–Z, 0–9, `.`, `^`, `=` and `-`**, and a symbol cannot start with `-`. Anything you type is converted to upper case. A symbol that breaks the rule is flagged on the row. Indices such as `^GSPC` and `^FTSE` are used internally as chart benchmarks and do not appear in your holdings.

**One row per symbol.** A symbol that is already in the portfolio is flagged, and only the first row is kept when saved. If you bought in several lots, combine them into one row with the units added together and a weighted average cost.

## Watchlist or holding

A **holding** has units and a cost, and counts towards your totals and analytics. A **watchlist** symbol has a price but no position.

To watch a stock you do not own, add it, then in edit mode click the eye button in its row's **Actions** column. The row is then marked **Watchlist**: its price is shown, but its value reads "—" and it is left out of portfolio totals and analytics. Click the eye again to track it as a holding.

The summary tile **Tracked Symbols** counts both and shows the split, for example "9 held · 2 watchlist".

## Currencies

Stockbar tracks each position in its own currency and converts to one currency for totals.

- **Preferred Currency** is set in **Settings → General**. The choices are USD, GBP, EUR, JPY, CAD and AUD. The default is USD.
- Exchange rates come from exchangerate-api.com (or from [Folync](Folync) if you switch that route on). From exchangerate-api.com they are fetched at launch and then about once an hour; from Folync, every minute. **Settings → General → Exchange Rates** shows the rates and when they were last obtained.
- If no live rate is available, a notice in Holdings says converted values are approximate, and conversions that would rely on a missing rate are shown as unavailable rather than guessed.
- The **portfolio item** in the menu bar can use a different currency from the main window: see [Menu Bar](Menu-Bar#the-portfolio-item).

### UK stocks and pence

London prices are often quoted in pence. **GBX** means pence sterling: 100 GBX = £1.

- Stockbar converts pence to pounds **once**, when the data arrives, and shows pounds.
- When you enter an average cost, pick the currency you are typing in. The **Currency** list in the holdings editor offers **GBX** as well as the six currencies above. Choose **GBX** if you type `250` meaning 250p, or **GBP** if you type `2.50`.
- A `.L` suffix alone does not mean a value still needs dividing by 100: a price already reported in pounds is left alone.

## Choose what shows in the menu bar

Each holding has a **Menu Bar** switch, in the Holdings table and in the editor. Switch it on and the stock gets its own menu bar item. The portfolio total has its own switch in **Settings → Menu Bar → Portfolio Menu Bar → Show portfolio total in the menu bar**, which is off until you turn it on. See [Menu Bar](Menu-Bar).

## Optional: connect a source

- **Trading 212:** read-only. Stockbar can show your linked broker positions without any manual entry. See [Trading 212](Trading-212).
- **Folync:** your own self-hosted instance as the portfolio source. See [Folync](Folync).
- **Market-data API keys:** optional fallback providers. See [Market Data and Python](Market-Data-and-Python).

Your manual holdings are never overwritten by either source: see [Portfolio and Holdings](Portfolio-and-Holdings#sources-that-coexist).

## Make a backup

Stockbar backs up your holdings once a day while it runs. To make one now, choose **Backups → Back Up Now**. See [Backups, Export and Import](Backups-Export-and-Import).
