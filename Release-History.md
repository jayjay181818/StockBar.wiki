# Release History

One short paragraph per version, newest first. Each links to the full release notes in the repository. Entries describe what a release did *at the time*; later releases may have changed or removed it. Dates are those given in the release notes. Not every 2.x note has one.

For how releases are made, see [Branches and Releases](Branches-and-Releases). For what you are running now, see [Updates and Channels](Updates-and-Channels).

## 3.x

### Version 3.9.7 (2026-12-23) — Safer Python setup and fuller Folync charts

Stockbar's Python environment moves to urllib3 2.8.1, which fixes three high-severity security issues, so Stockbar may ask once to set up Python again. Setup retries interrupted downloads and no longer reports a failed one as a checksum mismatch. 24-hour charts leave gaps longer than 90 minutes blank. With a compatible Folync server, stock charts can include Trading 212 position prices and overnight prices for eligible US shares. The download is about a fifth smaller. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.7)

### Version 3.9.6 (2026-12-14) — Folync setup and exchange rates

Stockbar distinguishes a tested connection from an active portfolio, shows when it checked exchange rates and explains failed refreshes. Settings descriptions wrap in narrow windows. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.6)

### Version 3.9.5 (2026-12-14) — Ribbon icon and clearer Folync messages

Stockbar has a new Ribbon icon. Sidebar badges clear when you visit a section or after 14 days. Folync now distinguishes missing tokens, server mismatches and Keychain failures. Backup cleanup skips deletion when the retention date is invalid. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.5)

### Version 3.9.4 (2026-12-09): Reminders, Glass effects and fixes

A **Reminders** card on the Alerts page sends a notification for dates on the Calendar: the last weekday before a holding goes ex-dividend or reports earnings, and the day a dividend is paid, at 09:00, never with an amount; estimated dates are skipped. Price alerts and reminders now show while the Stockbar window is in front, and a click opens Alerts or Calendar. **Settings → Appearance → Glass effects** turns the see-through window off; in light mode the solid window is light grey. The release also fixes ways a backup restore, a ticker edit or a Trading 212 sync could lose holdings, and ways London and foreign-currency prices, totals, chart history, risk figures, price alerts and refresh messages could be wrong. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.4)

### Version 3.9.3 (2026-12-08): Last close label and Python packages

The portfolio popover's chart drew its line over the **Last close** label on a day that ended near the last close; the label now sits just above or below the dotted line, at the right-hand end or else the left, wherever the line leaves room, and is drawn on top. Setting up or rebuilding Stockbar's own Python environment installs newer versions of five supporting packages, including certifi's list of trusted certificates; the pins checked at launch are unchanged, and an existing environment keeps its packages until it is rebuilt. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.3)

### Version 3.9.2 (2026-12-08): Menu bar schedule

Stock items in the menu bar can follow a schedule, set in **Settings → Menu Bar → Menu Bar Schedule** for London shares, US shares and other listings, or for one holding with the clock beside its Menu Bar switch in Holdings. **Market hours** follows the exchange's calendar for 2026 to 2028, with a chosen time before the open and after the close. US shares can follow pre-market and after-hours, and London and US shares can stay around the clock until 20:00 New York on Friday. **Custom times** sets days of the week and two clock times. Every item stays on **Always** until a schedule is chosen, and the portfolio item isn't scheduled. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.2)

### Version 3.9.1 (2026-12-01): Today from the last close, and overnight prices

For a local or Trading 212 portfolio, today's change is measured from one moment: the end of the most recent trading day, the later of the New York and London official closes, with holidays, New York's early closes and London's half days for 2026 to 2028. Before New York opens, a US share shows about no change instead of the previous session's move. The stock popover's 24h view is labelled **1D P&L**, and the Today graph's dotted line **Last close**. A holding whose previous close can't be matched to the right day shows "–" and is left out of the day total. US shares also show their overnight price from the 24-hour venues, in the menu bar and the stock popover, without changing today's change. A Folync portfolio keeps Folync's own day figures. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.1)

### Version 3.9.0 (2026-11-28)

The redesigned window adds Activity, Trades, Income and Calendar. The portfolio popover shows gains, losses and movers for the selected period and loads weekly and monthly Folync histories faster. Holdings adds weights, an amounts/percent switch and optional company logos. The new sidebar order also changes the numbered keyboard shortcuts. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.0)

### Version 3.8.2 (2026-11-18): Folync chart without the wait

With Folync as the portfolio source, the portfolio popover and the Overview draw the chart saved from Folync's last answer for that period at once, marked **Checking Folync**, then update when Folync replies. A saved chart is used only if Folync answered or confirmed it within the last day, and the 1 Week and 1 Month value change waits for Folync. When Folync doesn't answer, a saved chart stays up marked as a stale cache; a period with nothing saved says **Couldn't reach Folync** instead of asking for more stored history, and the log records why each request failed. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.8.2.md).

### Version 3.8.1 (2026-11-18): P&L against net deposits

With Folync as the portfolio source, total P&L in the portfolio popover and the Overview is measured by default against net deposits, the money paid in less the money taken out, which is the figure Folync shows as "What if not investing". **Settings → General → Measure P&L Against** offers **Cost of Current Holdings** for the old figure. Local and Trading 212 portfolios are not affected. "Updated" shows when a cached price was fetched rather than when Stockbar received it, and price alerts save their last checked prices once per refresh. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.8.1.md).

### Version 3.8.0 (2026-11-17)

Less memory and less processor time, plus a new update channel. In the project's benchmark, on one Mac with a made-up portfolio and live price providers turned off, idle memory was about 20% lower (95.8 MB against 119.9 MB in 3.7.0) and launch to history loaded took 0.63 s against 1.20 s, with a launch that used about 29% less processor time. Price refreshes apply all their quotes together, which in a separate measurement halved the processor time of four refreshes (3.4 s against 6.8 s) while the processor woke about a third more often. **Quit Python Helper When Idle** is now on by default (the idle helper quits after 90 seconds; turned off, it is kept for 15 minutes), **Roll Digits When Figures Change** is a new switch, and **Settings → General → Updates** gains an **Experimental** channel. The popover charts no longer draw their line doubling back across a gap in time. Release builds no longer carry test-coverage counters. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.8.0.md).

### Version 3.7.0 (2026-11-11): Self-updating

Stockbar checks for new versions and installs them, using Sparkle. **Settings → General → Updates** has a Stable and a Testing channel, automatic checks and **Check Now**. Every credential moves into one Keychain item, so macOS asks once after an update instead of once per credential. Coming from 3.6.0 or earlier, download this version by hand once. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.7.0.md).

### Version 3.6.0 (2026-11-11): Charts, costs and broker safety

The 1 Day and 1 Week charts draw nights and weekends narrow. A cost entered in another currency is converted before gains are worked out, and attribution counts holdings opened or closed in the period. A ticker renamed by Trading 212 is reported as missing and never deleted, and links record the ISIN. The full history rebuild at every launch is gone. A View menu (⌘1 to ⌘9) and a Help menu were added. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.6.0.md).

### Version 3.5.0 (2026-11-11): Audit fixes

A maintenance release from a full audit. Attribution, risk, correlation and per-stock figures were corrected; Sharpe and Sortino now use one 4% risk-free rate, so risk figures changed. One slow symbol no longer discards a whole batch, failed refreshes are shown, and Stockbar refreshes on wake. The database no longer grows without limit: old history is thinned weekly after a safety copy. The FMP and Twelve Data API keys moved to the Keychain. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.5.0.md).

### Version 3.4.0 (2026-11-06): Folync status for VoiceOver

VoiceOver reads the Folync connection status in **Settings → Connections** and speaks the result of Test Connection, Preview, Activate, Disable and Refresh Now. Background checks announce a problem once, not every minute, and Refresh Now shows progress while it runs. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.4.0.md).

### Version 3.3.0 (2026-11-06): Export and import settings

**Settings → Advanced → Export & Import** saves Stockbar to one password-protected `.stockbarexport` file, for example to move to another Mac. **Settings & Keys** holds preferences and API keys; **Everything** adds the portfolio database. Relaunch Now and Quit after an import no longer hang. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.3.0.md).

### Version 3.2.0 (2026-11-05): Stockbar's own Python everywhere

Stockbar's own Python became the only built-in way to fetch market data. **Settings → Advanced → Python → Set Up** works on a Mac with nothing installed: Stockbar downloads a pinned, checksum-verified `uv` and keeps it and its Python in its own folders. Apple's `/usr/bin/python3` 3.9 stopped being used, so after updating Stockbar asked once to set up its own Python. yfinance moved to 1.8.0. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.2.0.md).

### Version 3.1.1 (2026-11-05): Python security update

Stockbar's own Python environment installs urllib3 2.8.0 and requests 2.34.2, which fix eight published vulnerabilities. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.1.1.md).

### Version 3.1.0 (2026-11-05): Faster market data and Stockbar's own Python

Persistent Python workers serve quotes, history and candle requests without starting Python each time; live quotes loaded about a second faster in testing. Settings gained a Python section that can set up Stockbar's own Python 3.13 environment. Shared models moved to Swift Observation so only views whose data changed redraw, and the app compiled in Swift 6 language mode. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.1.0.md).

### Version 3.0.1 (2026-11-05): Keychain and exchange-rate fixes

Folync said when it was waiting for Keychain access, a pending prompt no longer stalled Folync supplemental data, a failed exchange-rate fetch was retried after five minutes instead of an hour, and local builds signed with a stable development identity when one was available. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.0.1.md).

### Version 3.0.0 (2026-11-05): Reliability and data safety

A major release from a full project review. Stored price history was loaded and kept, recalculations stopped replacing recorded snapshots, saves became atomic and ordered, and a failed startup load could no longer lead to the stored portfolio being overwritten. Duplicate symbols no longer crashed the app and an empty Trading 212 response no longer deleted linked holdings. Backups became safer and Folync-aware. Missing exchange rates stopped breaking totals, and UK, ZAc and ILA minor units were handled correctly. The main window and settings were redesigned. Stored data is migrated on first launch. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v3.0.0.md).

## 2.x

### Version 2.4.4 (2026-07-12): Trading 212 broker valuation accuracy

Linked Trading 212 portfolios used the broker account value, including cash, for Net Value while a matching valuation snapshot was fresh, and linked position profit and loss used Trading 212's own figures when available. When live exchange rates failed, the latest saved USD rate snapshot was tried before hard-coded fallback rates. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.4.4.md).

### Version 2.4.3 (2026-05-11): Embedded settings and live menu graph polish

Settings moved into the main Stockbar window as a sidebar destination, and every settings entry point opened it. The 1D popover charts used symbol snapshots and live samples, with missing history requested after a relaunch. Currency formatting gained symbols and thousands separators. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.4.3.md).

### Version 2.4.2: Trading 212 broker sync and modern UI

Added the read-only Trading 212 broker provider: connection testing, import preview, manual-match audit, broker links and linked holding sync, with credentials in the Keychain. Added the first sidebar main window and a modern settings window, and a Total P/L column beside Day P/L. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.4.2.md).

### Version 2.4.1: Reliability and portfolio popover

A modernised portfolio total popover, Core Data recovery safeguards, hardened backup and restore, canonical secret redaction in logs, and OHLC and Python subprocess work moved off the interface thread. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.4.1.md).

### Version 2.4.0: Portfolio popover and data providers

Fixed popover anchoring and dismissal, added benchmark overlays for `^GSPC` and `^FTSE`, reused status items across refreshes to reduce menu bar reshuffling, and added symbol aliases and better UK symbol handling. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.4.0.md).

### Version 2.3.5 (January 2026): Stability and menu chart reliability

Eliminated menu dropdown crashes by replacing the dropdown charts with a lightweight sparkline, and improved resilience in chart rendering and startup. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.3.5.md).

### Version 2.3.4: Refactoring, performance and stability

Added menu bar visibility controls, overhauled the charting engine, added menu bar customisation, memory management, timer and resource leak fixes, security improvements and SwiftLint clean-up. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.3.4.md).

### Version 2.3.3: Infrastructure and stability

Hardened concurrency, data fetching and application lifecycle, including a manual entry point that resolved menu bar items that would not appear or respond. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.3.3.md).

### Version 2.3.2 (2025-11-10): Stability

A stability release that fixed a crash affecting macOS 15.1 and later, with memory management and Swift 6 concurrency improvements. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.3.2.md).

### Version 2.3.1 (2025-10-06)

Performance attribution analysis, chart interaction infrastructure, automatic historical backfill and dock icon behaviour. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.3.1.md).

### Version 2.3.0 (2025-10-04): UI/UX and analytics

A large UI and analytics release: menu bar display modes, change formats and arrow indicators, OHLC data collection with candlestick and volume charts, technical indicators, a risk analytics dashboard, and a correlation matrix. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.3.0.md).

### Version 2.2.10 (2025-10-01)

A feature and quality release in four phases: an enhanced backup system, a portfolio summary in the main menu, log rotation, a price alert system, watchlist mode, bulk edit mode and further chart features. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.10.md).

### Version 2.2.9.1 (2025-09-30)

A patch for chart tab alignment problems introduced in 2.2.9. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.9.1.md).

### Version 2.2.9 (2025-09-30)

Reliability, memory efficiency and navigation: a serialised refresh pipeline, adaptive caches, quick Preferences and Quit commands in status menus, and a scrolling chart picker. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.9.md).

### Version 2.2.8 (2025-06-23)

Interactive price charts in each stock's menu bar dropdown, with 1 Day, 1 Week and 1 Month views and pre- and post-market data. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.8.md).

### Version 2.2.7 (2025-06-23)

Chart zoom, pan and data selection, value and date filters, export, and a more robust Core Data migration. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.7.md).

### Version 2.2.6 (2025-06-17)

Configurable menu bar stock ordering by drag and drop, and precomputed retroactive portfolio calculation so portfolio charts load quickly. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.6.md).

### Version 2.2.5

A performance optimisation system (Core Data indexing, chart data sampling and caching, memory management) and an auto-resizing preferences window. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.5.md).

### Version 2.2.3 (2025-06-09)

Stock-specific performance metrics for individual stock charts, and pre-market and after-hours data. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.3.md).

### Version 2.2.2 (2025-06-06)

Currency conversion fixes and automatic window resizing around charts. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.2.md).

### Version 2.2.1

Dynamic Y-axis scaling so price movement is easier to see. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.1.md).

### Version 2.2.0

Swift Charts with hover tooltips, portfolio, gains and individual stock charts over seven time ranges, performance metrics, and a debug console. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.2.0.md).

### Version 2.1.0

Persistent storage across restarts, last known prices shown when offline, and caching with retry logic. [Release notes](https://github.com/jayjay181818/StockBar/blob/main/Changelogs/release_notes_v2.1.0.md).

All release notes are in the [Changelogs folder](https://github.com/jayjay181818/StockBar/tree/main/Changelogs).
