# FAQ

Short answers, with links to the page that has the detail.

## General

**What is Stockbar?** A macOS portfolio tracker that lives in the menu bar and the Dock. It shows live prices and gains in the menu bar, and a main window with holdings, charts, risk and allocation analysis, alerts and settings. See [Home](Home).

**What do I need?** macOS 15.4 or later and an internet connection for new prices. Stockbar sets up its own Python, so nothing needs installing first. If you point it at another interpreter, that must be Python 3.10 or later: Apple's `/usr/bin/python3` 3.9 is not supported. See [Installation](Installation).

**Does it work offline?** You can still browse holdings, stored history and charts. New prices, exchange rates and broker or Folync data need a connection.

**Where is my data stored?** Locally. See the table in [Privacy and Security](Privacy-and-Security#what-is-stored-and-where).

**Does it collect my data?** No. There is no account, telemetry or analytics. Holdings stay on your Mac.

**Can Stockbar start at login?** Yes: **System Settings → General → Login Items**, then add Stockbar.

**Does Stockbar trade for me?** No. It never places trades. Trading 212 access is read-only. See [Trading 212](Trading-212).

## Income and Calendar

**Where do dividends come from?** With Folync, Income shows the records Folync supplies. For a local or Trading 212 portfolio, Income estimates dividends from Yahoo’s payment history and the units held today.

**Why are some earnings figures missing a currency?** Yahoo supplies expected and reported earnings per share without naming the reporting currency. Choose a label for the holding in **Settings → Advanced → Earnings Figures** if you know its reporting currency.

## Installing and updating

**macOS says it cannot verify Stockbar. How do I open it?** Move Stockbar to Applications, try to open it, then choose **Open Anyway** in **System Settings → Privacy & Security**. Once per Mac; updates do not ask again. See [Installation](Installation#open-anyway-in-privacy--security).

**Why is it not notarised?** Stockbar is built by GitHub without an Apple developer account. That is also why macOS asks for Keychain access after every update.

**Why do I see a "Set Up Stockbar's Python" or "Python Dependencies Required" alert?** Stockbar fetches market data through a bundled Python script. The first alert appears when its own environment does not exist yet, the second when a package is missing or has a different version. Choose **Set Up Automatically**. See [Market Data and Python](Market-Data-and-Python#the-launch-time-check).

**How do I update?** It updates itself: Stockbar checks about once a day and offers a new version with its release notes. **Settings → General → Updates** has **Check Now**, the automatic check and the channel. See [Updates and Channels](Updates-and-Channels).

**Which channel should I choose?** **Stable** unless you want changes early. **Testing** gets every change before it is released and may be rough. **Experimental** is for major changes still being tried and can go quiet for long periods.

**Why does macOS ask for Keychain access after an update?** Each build has a new signature and macOS only remembers a Keychain answer for Apple-signed apps. Choose **Always Allow**. See [Updates and Channels](Updates-and-Channels#keychain-prompt-after-an-update).

## Holdings

**How do I add or edit a stock?** **Holdings → Add Holding** (or **Edit** to change existing rows). Enter the symbol, units, average cost and the currency of that cost. You can also edit units from a stock's menu bar popover. See [Getting Started](Getting-Started).

**Which symbols are supported?** Yahoo Finance tickers: US stocks without a suffix (`AAPL`), London with `.L` (`VOD.L`), Toronto with `.TO`, and so on.

**Can I track a stock I do not own?** Yes. In edit mode, click the eye button on its row to make it **watchlist only**. Its price is shown but it is left out of totals and analytics.

**Why can't I add the same symbol twice?** Stockbar stores one row per symbol. A duplicate is flagged; combine the units into one row with a weighted average cost.

**Why can't I edit some holdings?** Holdings from a linked Trading 212 account or from Folync are authoritative and read-only. You can still change their menu bar visibility and alerts.

**How do I reorder holdings?** Use the arrows on each row in edit mode. The table and the menu bar follow that order until you sort by a column.

## Data and refreshing

**How often do prices update?** At your **Main Refresh Interval** (**Settings → Refresh**, default 5 minutes). ⌘R or the sidebar refresh button requests an immediate update; prices fetched very recently may be reused.

**Why has a stock stopped updating?** After five consecutive failures a symbol is paused for an hour. Open its popover and choose **Retry Now**. See [Troubleshooting](Troubleshooting#a-symbol-has-stopped-updating).

**Why does a US share show no change in the morning?** For a local or Trading 212 portfolio, today's change runs from the end of the most recent trading day, the later of the New York and London closes. Before New York opens, a US share's price is still its last close, so its change is about zero, while a London share shows its move since its own last close. See [What "today" means](Menu-Bar#what-today-means).

**What does "—" mean?** The value is not available yet: no price, not enough history, or no current exchange rate for a conversion.

**Why is Risk or correlation empty?** They are computed from stored history. Correlation needs at least 20 common trading days. Leave Stockbar running.

**Why does Stockbar start a Python process?** It fetches prices. With **Quit Python Helper When Idle** (on by default since 3.8.0) the helper quits about 90 seconds after its last request. See [Market Data and Python](Market-Data-and-Python#the-python-helper).

## Currencies and UK stocks

**What does GBX mean?** Pence sterling: 100 GBX = £1. Stockbar converts pence to pounds once, when data arrives. When entering a cost, choose **GBX** if you type pence (`250`) or **GBP** if you type pounds (`2.50`). See [Getting Started](Getting-Started#uk-stocks-and-pence).

**Which currencies can I display in?** USD, GBP, EUR, JPY, CAD and AUD (**Settings → General → Preferred Currency**). Holdings keep their own currencies.

**How do exchange rates update?** Automatically. From exchangerate-api.com, Stockbar fetches rates at launch and then about once an hour, retries a failed fetch after five minutes, and never fetches automatically more often than every five minutes. With Folync's **Exchange rates** switch on, rates come from [Folync](Folync) instead and are checked every minute. A failed update does not reset the last-updated time.

## Menu bar

**My stock items disappeared.** Check **Settings → Menu Bar → Menu Bar Visibility** and **Menu Bar Schedule**, and each holding's own **Menu Bar** switch and schedule. macOS may also hide items when the menu bar is full. See [Menu Bar](Menu-Bar).

**The portfolio total is not in the menu bar.** It is off until you switch on **Show portfolio total in the menu bar**, and a full menu bar, the notch or a menu bar manager can hide it.

**Can I customise the text?** Yes: **Settings → Menu Bar → Display Mode → Custom Template**, with tokens listed in [Menu Bar](Menu-Bar#custom-templates).

**Can stock items leave the menu bar when their market is shut?** Yes, since 3.9.2: **Settings → Menu Bar → Menu Bar Schedule** shows London shares, US shares and other listings in market hours or at chosen times, and any holding can have its own schedule. See [Menu Bar](Menu-Bar#schedule).

**Colours are not showing.** Turn on **Color Coding** in **Settings → General**.

## Backups

**How do backups work?** One automatic backup per day while Stockbar runs, kept for 30 days by default. See [Backups, Export and Import](Backups-Export-and-Import).

**How do I move Stockbar to another Mac?** **Settings → Advanced → Export & Import**. **Everything** brings your portfolio and history as well as settings and keys. Encrypted with a password you choose; keep both safe. On the new Mac choose **Import…**.

**Where are the logs?** **Diagnostics** in the main window; the file is `~/Library/Logs/com.stockbar/stockbar.log`. Credentials and API keys are redacted.

**How do I uninstall?** See [Installation](Installation#uninstall).

## Network and privacy

**What network connections does it make?** Stockbar requests market data, exchange rates and updates from GitHub, and contacts Trading 212 or Folync if you connect them. Opening Calendar sends holding symbols to Yahoo for earnings dates. Enabling company logos sends visible symbols to Financial Modeling Prep. See [Privacy and Security](Privacy-and-Security#what-is-sent-over-the-network).
