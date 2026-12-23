# Stockbar

<img src="https://raw.githubusercontent.com/wiki/jayjay181818/StockBar/images/Stockbar-Ribbon.png" alt="Stockbar’s blue and cyan ribbon S" width="128" height="128">

**Your portfolio, live in the macOS menu bar.**

Stockbar is a native macOS app that shows your portfolio total and individual stock prices in the menu bar, with a main window for holdings, charts, risk and allocation analysis, price alerts, backups and settings. It runs on macOS 15.4 or later. It is written in Swift 6 (SwiftUI and AppKit), stores its data locally in Core Data, fetches market data through a bundled Python helper, and updates itself with Sparkle.

![Stockbar's Overview screen: total value, today's change, the day's portfolio chart, a summary and the selected position](https://raw.githubusercontent.com/jayjay181818/StockBar/main/Docs/images/overview.png)

*Overview in Stockbar 3.9.1.*

**This wiki describes Stockbar 3.9.7.**

## Who it is for

- **People who hold shares and want to see them at a glance.** Enter your holdings by hand, or link a read-only [Trading 212](Trading-212) account, or use a self-hosted [Folync](Folync) instance, a private project not yet released to the public, as the source.
- **People with UK listings.** Pence (GBX) are handled once, at the point the price arrives. See [Getting Started](Getting-Started#uk-stocks-and-pence).
- **People who care where their data goes.** Nothing leaves your Mac except the ticker symbols sent to market-data providers and the update check. See [Privacy and Security](Privacy-and-Security).
- **Developers** who want to read, build or contribute. The developer pages start at [Architecture](Architecture).

## Where to start

| If you want to... | Read |
|---|---|
| Install Stockbar | [Installation](Installation) |
| Add your first holdings | [Getting Started](Getting-Started) |
| Understand the menu bar items and popovers | [Menu Bar](Menu-Bar) |
| Find your way around the main window | [Main Window](Main-Window) |
| Fix something that has stopped working | [Troubleshooting](Troubleshooting) and [FAQ](FAQ) |

## Map of the wiki

**Using Stockbar**

| Page | What it covers |
|---|---|
| [Installation](Installation) | Download, first launch, Open Anyway, Python setup, building from source |
| [Getting Started](Getting-Started) | First holdings, symbol formats, watchlist, currencies |
| [Menu Bar](Menu-Bar) | The portfolio item, stock items, popovers, visibility |
| [Main Window](Main-Window) | Every sidebar section, the View menu and keyboard shortcuts |
| [Portfolio and Holdings](Portfolio-and-Holdings) | The Holdings table, editing, sources that coexist |
| [Alerts](Alerts) | Price alerts and notifications |
| [Charts and Analytics](Charts-and-Analytics) | Charts, Risk and Allocation |
| [Trading 212](Trading-212) | Read-only broker sync |
| [Folync](Folync) | A self-hosted portfolio source (private, not yet public) |
| [Market Data and Python](Market-Data-and-Python) | Providers, API keys, Python setup, refresh behaviour |
| [Settings Reference](Settings-Reference) | Every setting, its default and what it does |
| [Updates and Channels](Updates-and-Channels) | Stable, Testing and Experimental |
| [Backups, Export and Import](Backups-Export-and-Import) | Daily backups, moving to another Mac |
| [Privacy and Security](Privacy-and-Security) | What is stored, what is sent, how it is protected |
| [Troubleshooting](Troubleshooting) | Symptoms and fixes |
| [FAQ](FAQ) | Short answers |
| [Release History](Release-History) | One paragraph per version |

**For developers**

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Components, data flow, source ownership |
| [Development](Development) | Commands, tests, isolation rules, the acceptance harness |
| [Branches and Releases](Branches-and-Releases) | `testing`, `main`, `experimental`, how builds are made |
| [Performance and Benchmarks](Performance-and-Benchmarks) | The benchmark scripts and the experimental log |

## What is new in 3.9.7

- Updated Python packages include security fixes. If Stockbar says its packages are outdated, choose **Set Up Automatically**. [Market Data and Python](Market-Data-and-Python#the-launch-time-check)
- Python setup retries interrupted downloads and reports failed ones correctly.
- 24-hour charts leave gaps longer than 90 minutes blank. [Menu Bar](Menu-Bar#the-stock-popover)
- [Folync](Folync#supplemental-market-data) stock charts can include Trading 212 position prices and overnight prices for US shares.
- The download is about a fifth smaller. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.7)

## What was new in 3.9.6

- [Folync](Folync) guides you through testing the connection, previewing a portfolio and saving it.
- [Exchange Rates](Settings-Reference#exchange-rates) shows when Stockbar checked for updates and explains failures.
- Settings descriptions wrap in narrow windows. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.6)

## What was new in 3.9.5

- Look for the blue and cyan **Ribbon** S in the Dock and Finder.
- **New** badges disappear on first visit or after 14 days. [Main Window](Main-Window#the-sidebar)
- [Folync](Folync) explains whether a token is missing, belongs to another server or could not be read from the Keychain.
- Automatic backup cleanup skips deletion if the retention date is invalid. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.5)

## What was new in 3.9.4

- **Reminders.** A card on the Alerts page sends a notification the last weekday before a holding goes ex-dividend or reports earnings, and on the day a dividend is paid, at 09:00. All three switches are off until you turn them on. [Alerts](Alerts#reminders)
- Price alerts and reminders are shown while the Stockbar window is in front, and a click opens Alerts or Calendar. [Alerts](Alerts#notifications)
- **Glass effects** in Settings → Appearance turns the see-through window off; in light mode the solid window is light grey. [Settings Reference](Settings-Reference#appearance)
- Fixes for backup restore, ticker editing, Trading 212 sync, London and foreign-currency prices, chart history, risk figures and price alerts. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.4)

## What was new in 3.9.3

- The portfolio popover's chart no longer draws over its **Last close** label; the label moves to a clear place beside the dotted line. [Menu Bar](Menu-Bar#the-portfolio-popover)
- Stockbar's own Python environment installs newer supporting packages when it is set up or rebuilt. [Market Data and Python](Market-Data-and-Python) · [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.3)

## What was new in 3.9.2

- **Menu bar schedule.** Choose when stock items are shown, for London shares, US shares and other listings, or for one holding: in market hours with a margin before the open and after the close, until US after-hours end on Friday, or on chosen days between two times. Every item is still shown at all times until you choose a schedule. [Menu Bar](Menu-Bar#schedule) · [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.2)

## What was new in 3.9.1

- **Today's change starts from the last official close.** For a local or Trading 212 portfolio, the day runs from the later of the New York and London closes, with each market's holidays and short days. Before New York opens, a US share shows about no change instead of the previous session's move. [Menu Bar](Menu-Bar#what-today-means)
- **Overnight prices for US shares**, in the menu bar and the stock popover, marked **Overnight**. [Menu Bar](Menu-Bar#overnight-prices) · [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.1)

## What was new in 3.9.0

- The [main window](Main-Window) has a floating sidebar, six Overview periods and four new pages. Activity and Trades use Folync records. Income and Calendar also work with local and Trading 212 holdings.
- The portfolio popover ranks holdings by their move over the selected day, week or month. The popover and Overview show upcoming dividends and earnings already saved on your Mac. [Menu Bar](Menu-Bar#the-portfolio-popover)
- Holdings adds portfolio weights and optional company logos. The numbered keyboard shortcuts now follow sidebar order. [Release notes](https://github.com/jayjay181818/StockBar/releases/tag/v3.9.0)

## What was new in 3.8.2

- **The Folync portfolio chart appears at once.** The portfolio popover and the Overview draw the history saved from Folync's last answer straight away, marked **Checking Folync**, and update when Folync replies. See [Menu Bar](Menu-Bar#the-portfolio-popover).
- **"Couldn't reach Folync".** When Folync doesn't answer, a period with nothing saved says so instead of asking for more stored history, and the log records why. See [Troubleshooting](Troubleshooting#the-portfolio-chart-says-couldnt-reach-folync).

## What was new in 3.8.1

- **Total P&L against net deposits.** With [Folync](Folync) as the portfolio source, total P&L in the portfolio popover and the Overview is measured by default against the money you paid in less what you took out. That is the figure Folync shows as "What if not investing". **Settings → General → Measure P&L Against** switches back to the cost of the shares you hold. See [Menu Bar](Menu-Bar#total-pl).
- **"Updated" shows when a price was fetched**, not when Stockbar received it from the helper's cache.
- **Price alerts** save their last checked prices once per refresh.

## What was new in 3.8.0

3.8.0 is a release about memory and processor use, plus a new update channel.

- **Less idle memory.** About 20% lower in the project's benchmark.
- **Faster history loading at launch.**
- **About half the processor time in each price refresh.**
- **Quit Python Helper When Idle** is now on by default. The idle helper quits after 90 seconds; with the switch off it is kept for 15 minutes.
- **Roll Digits When Figures Change**, a new switch.
- **An Experimental update channel.**
- **A fix** for popover chart lines doubling back across a gap in time.

The figures come from benchmarks on made-up data, not from real portfolios. See [Release History](Release-History) and [Performance and Benchmarks](Performance-and-Benchmarks).

## Links

- [Latest release](https://github.com/jayjay181818/StockBar/releases/latest) and [all releases](https://github.com/jayjay181818/StockBar/releases)
- [Issues](https://github.com/jayjay181818/StockBar/issues)
- [Source repository](https://github.com/jayjay181818/StockBar)
- [Documents in the repository](https://github.com/jayjay181818/StockBar/tree/main/Docs), which this wiki is written from. If you find the wiki, the documents and the app disagreeing, please [open an issue](https://github.com/jayjay181818/StockBar/issues).
- [Security policy](https://github.com/jayjay181818/StockBar/blob/main/SECURITY.md)
