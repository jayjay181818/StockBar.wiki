# Troubleshooting

Find your symptom, then follow the fix. When in doubt, open **Diagnostics** (sidebar, or **Help → Diagnostics**) to see the log. Credentials are redacted in it.

| Symptom | Jump to |
|---|---|
| No prices at all, or "Not set up" | [Prices are not updating](#prices-are-not-updating) |
| One stock stopped updating | [A symbol has stopped updating](#a-symbol-has-stopped-updating) |
| macOS will not open Stockbar | [macOS will not open Stockbar](#macos-will-not-open-stockbar) |
| Python alert at launch | [Python alert at launch](#python-alert-at-launch) |
| Item missing from the menu bar | [A menu bar item is missing](#a-menu-bar-item-is-missing) |
| Updates | [An update will not install](#an-update-will-not-install) |
| Keychain | [Folync says "Waiting for Keychain access"](#folync-says-waiting-for-keychain-access) |
| Portfolio chart says "Couldn't reach Folync" | [The portfolio chart says "Couldn't reach Folync"](#the-portfolio-chart-says-couldnt-reach-folync) |
| "—" or empty Risk or correlation | [A value shows "—"](#a-value-shows-) |

## Prices are not updating

1. **Check your connection.** New prices, exchange rates and broker or Folync data need one.
2. **Check Python.** Open **Settings → Advanced → Python**. "Not set up" means Stockbar's own Python needs **Set Up**. Until it is set up, prices from the Python providers are unavailable. See [Market Data and Python](Market-Data-and-Python#stockbars-python-environment).
3. **Check the symbol** on [finance.yahoo.com](https://finance.yahoo.com). UK listings need `.L`.
4. **Open the symbol's popover.** If updates are paused, choose **Retry Now**.
5. **Try Refresh Now** (**Settings → Refresh**, or ⌘R).
6. **Some quotes missing** usually means provider fallback, yfinance or a network problem. FMP `403` messages usually mean a key or plan limit.

## A symbol has stopped updating

A symbol that fails is retried after 1, 2, 5 and then 10 minutes. After five consecutive failures it is paused for an hour, so providers are not hammered and rate limits are not triggered. Its popover then shows **Updates paused** with **Retry Now**. Also check that the symbol is valid, that you are online and that the Python packages are installed.

## A value shows "—"

The price or history is not available yet, the symbol is invalid, or the provider is temporarily unavailable. Stockbar shows "—" instead of a price or zero.

- **Risk or correlation says there is not enough data.** They are computed from stored history. Correlation needs at least 20 common trading days for two or more holdings; Risk needs at least 20 trading days of history in the chosen time range. Leave Stockbar running and history accumulates.
- **Exchange rates look stale.** Rates from exchangerate-api.com are fetched at launch and then about once an hour (from Folync, every minute, if its **Exchange rates** switch is on). **Settings → General → Exchange Rates** shows when they were last obtained. If an update fails, Stockbar keeps using the last rates it obtained. Only if it has never obtained any, for example on a new Mac that has not been online, does it use rough built-in rates, and Holdings then says "Live exchange rates unavailable — converted values are approximate."

## macOS will not open Stockbar

Stockbar is not notarised by Apple, so macOS blocks the first launch of a downloaded copy. Move Stockbar to Applications, try to open it, then open **System Settings → Privacy & Security**, scroll down to **Security** and choose **Open Anyway**. You do this once per Mac. See [Installation](Installation#open-anyway-in-privacy--security).

## Python alert at launch

- **Set Up Stockbar's Python** appears when its own environment does not exist yet, for example on a new Mac or after updating from a version that used `/usr/bin/python3`.
- **Python Dependencies Required** appears when the interpreter is missing a pinned package or has a different version, for example after an update raises a pin.

Choose **Set Up Automatically**. It needs an internet connection and usually takes under a minute. If you pointed Stockbar at your own interpreter, the alert also offers **Copy Command**; see [Market Data and Python](Market-Data-and-Python#using-your-own-interpreter) if pip refuses to install.

## A menu bar item is missing

- A full menu bar, the notch or a menu bar manager can hide an item. Open the manager's hidden section, or quit a few other menu bar apps.
- **The portfolio total** needs **Settings → Menu Bar → Portfolio Menu Bar → Show portfolio total in the menu bar**, which is off until you turn it on.
- **Stock items** need **Show stocks in the menu bar**, must not be limited by **Only with an external display** when no external display is connected, and the holding's own **Menu Bar** switch must be on. Its [menu bar schedule](Menu-Bar#schedule) must also allow it at that time: **Settings → Menu Bar → Menu Bar Schedule** says whether each market's items are shown now, and a filled clock beside a holding's switch in Holdings means it has its own schedule.

## An update will not install

- Move Stockbar to **Applications** and reopen it. An app opened straight from Downloads runs from a read-only copy that cannot update itself.
- If **Settings → General → Updates** shows only the version, you are running a development build made from source. Updates are off in those.
- Stockbar never moves to an older build, so a channel change may not offer anything yet. See [Updates and Channels](Updates-and-Channels#changing-channel).

## Folync says "Waiting for Keychain access"

macOS asks before a rebuilt or re-signed app reads its saved Keychain items. Until you answer, Stockbar cannot read the Folync token or API keys: Folync shows **Waiting for Keychain access**, the token field shows **Checking Keychain…**, exchange rates do not refresh and Allocation stays empty.

Choose **Always Allow** in the Keychain prompt. Everything recovers within a minute. This happens once after every update, because each released build has a new signature. See [Updates and Channels](Updates-and-Channels#keychain-prompt-after-an-update).

## The portfolio chart says "Couldn't reach Folync"

*3.8.2 and later.* Folync didn't answer the chart's request, and no chart for that range has been saved on this Mac yet. A range that has been saved keeps its chart, marked **Folync · stale cache**, and the Overview's period change says **No current history from Folync**.

1. **Check the machine Folync runs on.** If it is out of memory or not responding, restart Folync or the machine.
2. **Open the range again.** Once Folync answers, the range is saved and from then on shows at once.
3. **Read the log** in **Diagnostics**. It has one line when a range starts failing, with the reason: `timeout`, `offline` or `unreachable` mean no answer arrived; `http-502`, `http-503` or `http-504` mean the server in front of Folync couldn't reach it. Any other error, or data Stockbar can't use, is reported as "Folync portfolio history is unavailable for this period" instead.

## Trading 212

- If **Test Connection** fails, check the environment (Demo or Live), the API Key and Secret, and that the key has **Account data** permission.
- **Metadata** permission is recommended for reliable mapping.
- **Orders - Execute** is not needed and should not be enabled.
- If a linked holding disappears from Trading 212, Stockbar reports it as missing. Deleting the local holding is controlled by **Delete linked manual holdings missing from Trading 212**.
- A healthy sync leaves a log line such as `Trading 212 linked sync (auto): Synced 11 linked holdings. Deleted 0. Missing 0. Broker-only 0.`

See [Trading 212](Trading-212).

## Alerts do not appear

Notifications may be turned off for Stockbar. The Alerts screen then shows **Notifications are turned off for Stockbar**; choose **Open Notification Settings**. Alerts also fire at most once every 15 minutes each, and only when a price crosses the level. See [Alerts](Alerts).

## Holdings cannot be edited

- Holdings from a linked Trading 212 account or from Folync are read-only. Their menu bar visibility and alerts can still be changed.
- If Stockbar could not load your saved holdings at start-up, it pauses editing so that nothing overwrites them. Restart Stockbar, or restore from a backup (**Backups → Restore from Backup…**).
- A duplicate symbol keeps only the first row. Combine the units into one row.

## Colours are not showing

Turn on **Color Coding** in **Settings → General**. Unchanged values are intentionally shown in the normal text colour.

## Logs

**Diagnostics** shows the log with credentials redacted. **Export…** saves a copy of the log and the two older ones kept beside it. **Clear Logs** asks for confirmation and offers to export a copy first. The file is `~/Library/Logs/com.stockbar/stockbar.log`; **Help → Show Logs in Finder** reveals it.

## Still stuck?

Open a [GitHub issue](https://github.com/jayjay181818/StockBar/issues) with the Stockbar and macOS versions, what you did, what you expected and what happened. Attach redacted logs if they help, and check them before sharing. For a security problem, see [Privacy and Security](Privacy-and-Security#reporting-a-security-problem).
