# Portfolio and Holdings

**Holdings** is where your positions live. This page covers the table, editing, how profit and loss are worked out, and how the three portfolio sources coexist.

## The Holdings screen

At the top are three summary tiles:

| Tile | Shows |
|---|---|
| **Net Value** | The value of the portfolio. |
| **Total gains** | The total gain or loss. |
| **Tracked Symbols** | How many symbols Stockbar tracks, split into held and watchlist, for example "9 held · 2 watchlist". |

Summary figures carry currency symbols and thousands separators. When USD is not your display currency, the USD equivalent is added in brackets, for example `£10,000.00 ($12,700.00)`.

Below the tiles, a search box filters the table by ticker, display name or company name. Search changes only what the table shows, never the portfolio totals. While you search, a count such as "3 of 11" appears beside it.

### The read-only table

| Column | Meaning |
|---|---|
| **Instrument** | Ticker, with a **Watchlist** tag where it applies, and the company name beneath. |
| **Price** | The latest display price. |
| **Value** | Price multiplied by units. A watchlist symbol shows "—". |
| **Today** | Profit or loss since the holding's last official close (Folync's own figure for a Folync holding). |
| **Total gain** | Gain or loss on the holding, in the selected display format. |
| **Weight** | The holding’s share of portfolio value. Folync supplies the weight for its holdings. |
| **Menu Bar** | A switch that gives the symbol its own [menu bar item](Menu-Bar#stock-items), and a clock that sets the item's own [schedule](Menu-Bar#schedule) (filled when it has one). |

Click a column header to sort. Choose **Amounts** or **Percent** above the table to change both gain columns. To put a logo beside the instrument, turn on **Settings → Appearance → Show company logos**. Amounts are signed and formatted, for example `+$12,345.67`. Until you sort, the table and the menu bar follow your saved order.

If live exchange rates are unavailable, a notice says that converted values are approximate.

### Editing

Choose **Edit** to change local holdings, and **Done** when you have finished. Changes save as you type. **Add Holding** adds a row and puts the cursor in its symbol field.

In edit mode the table changes to show the fields you can edit:

| Column | What you can do |
|---|---|
| **Menu Bar** | Turn the symbol's menu bar item on or off; the clock beside it sets the item's own schedule. |
| **Symbol** | Type a Yahoo Finance symbol. See [Getting Started](Getting-Started#symbol-formats). |
| **Units** | Units held. Fractional units are kept as entered. Text that cannot be read counts as 0 units and is flagged. |
| **Avg Cost** | Average cost per unit. Text that cannot be read leaves cost and profit and loss blank and is flagged. |
| **Currency** | The currency your cost is entered in. **GBX**, USD, GBP, EUR, JPY, CAD and AUD. |
| **Current** | The latest price (read-only). |
| **Value** | The position value (read-only). |
| **Actions** | The eye button (watchlist only), move up, move down, and remove. |

Profit and loss columns are shown outside edit mode, so that the editing fields fit the window.

**Removing a holding asks for confirmation** if the row has a symbol ("The holding and its menu bar item will be removed from your portfolio."). A blank row is removed straight away. A symbol that already exists is flagged, and only one row per symbol is kept when saved.

**Units from a popover.** For a local holding you can also change the units from the stock's [menu bar popover](Menu-Bar#the-stock-popover).

**If your saved holdings could not be loaded** at start-up, editing is paused so that nothing overwrites them. Restart Stockbar or restore a backup. See [Troubleshooting](Troubleshooting).

## How the figures are worked out

- **Value** is the current price multiplied by the units.
- **Today** compares the current price with the holding's last official close: since 3.9.1, the close at or before the end of the most recent trading day, the later of the New York and London closes. See [What "today" means](Menu-Bar#what-today-means).
- **Total P&L** compares the current price with the average cost, normalised for pence and converted when your cost was entered in a different currency from the quote.
- Linked [Trading 212](Trading-212) positions take their quantity, price, average cost and profit and loss from the broker. Stockbar's own last-close calculation is kept for the **Today** figure.
- [Folync](Folync) holdings take their financial fields from Folync.
- Missing values are shown as "—", not as a price or as zero.

## Sources that coexist

Stockbar has three portfolio sources. They are layered, not alternatives, and none overwrites another.

1. **Local holdings** are the base layer, always kept. They are the rows you add by hand, plus watchlist symbols.
2. **Trading 212** links to your local holdings. A linked row takes its financial fields from the broker and skips the market-data providers. See [Trading 212](Trading-212).
3. **Folync**, when active, becomes the authoritative read-only portfolio. Your local holdings are kept aside and restored when you switch back. See [Folync](Folync).

Holdings provided by a linked Trading 212 account or by Folync are **read-only** in Stockbar. Their menu bar visibility and [alerts](Alerts) remain editable, and so do watchlists and Stockbar's own preferences.

The sidebar footer always shows which source the figures come from.
