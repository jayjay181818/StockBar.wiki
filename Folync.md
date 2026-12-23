# Folync

Folync is an optional, **self-hosted** portfolio source. If you run your own Folync instance, Stockbar can use it as the authoritative, read-only source for your holdings, valuation, cash, profit and loss, freshness and history. Folync is a private project that hasn't been released to the public yet. If you don't run it, ignore this page: Folync is off by default, and Stockbar works fully without it on manual holdings or a [Trading 212](Trading-212) account, with market data from Yahoo Finance (and optionally FMP or Twelve Data). Only the Activity and Trades pages need Folync.

Everything is in **Settings → Connections → Folync Portfolio Source**.

## What Folync changes, and what it does not

- **Folync's financial fields are read-only in Stockbar.** Holdings, valuation and profit and loss come from Folync.
- **Your local holdings are kept aside, not deleted.** While Folync is active they are shadowed, and they are restored when you switch back to the local portfolio. Trading 212 credentials, broker links, history and backups are untouched.
- **Stockbar still owns** watchlists, [alerts](Alerts), menu bar visibility and its interface preferences.
- The sidebar footer shows **Folync portfolio** while it is the source, and the [Holdings](Portfolio-and-Holdings) page says the holdings are read-only.
- [Trading 212](Trading-212) settings are inactive while Folync is the authoritative source.

## Set it up

Setup is deliberate: you test, preview and then activate.

1. Enter the **HTTPS URL** of your Folync server and a **Client token**. Use a dedicated client token.
2. Choose **Test Connection**. On success the **Portfolio** picker appears.
3. Choose a portfolio, or all portfolios, in the **Portfolio** picker.
4. Choose **Preview**. Stockbar loads the selected portfolio and shows its number of holdings, total value and freshness. **No local holdings are changed by a preview.**
5. Choose **Save & Activate**. The button is enabled only after the selected portfolio has been previewed.

**Connection tested** means you can preview a portfolio. **Portfolio active** means Stockbar is using the saved Folync portfolio. **Portfolio inactive** means Folync is enabled but its portfolio is unavailable. **Off** means Folync is disabled.

If you edit the server or token, test again. If you switch portfolios, preview the new selection. **Refresh Now** checks the saved connection and leaves your edits unsaved.

Rules for the address:

- It must be **HTTPS**. Plain HTTP is accepted only for `localhost` and `127.0.0.1` (for development).
- It must not contain a user name, password, query or fragment, because the address is saved and logged as typed.
- The token is stored in the Keychain, never in a file, and is only reused for the server it was saved for. The token field stays empty after saving and shows **Stored in Keychain**.

While Folync is enabled you also get **Refresh Now**, **Use Local Portfolio…** (or **Disable Folync…** if it is enabled but not active), and **Remove Token…**. Disabling keeps the saved address and token, so you can activate it again; removing the token stops Stockbar using Folync and deletes the token from the Keychain.

## How it refreshes

- Stockbar checks Folync **about every minute**. The settings page says it checks five seconds after each minute, with one follow-up if the broker sync on the Folync side is still pending, and shows **Last checked** and **Next check**.
- Checks are conditional (ETag), so an unchanged portfolio costs very little.
- If Folync is offline, Stockbar **keeps the last valid snapshot visible** and shows the problem rather than a zero. Stale, dirty, rebuilding and unavailable states are all reported.
- After repeated authorisation failures or rate limiting, Stockbar backs off instead of retrying every minute.
- **Net deposits** (3.8.1) are read from Folync's portfolio history at launch and then at most every five minutes, whatever the supplemental switches below say. Total P&L is measured against them by default; **Refresh Now** reads them after a successful portfolio refresh. See [Menu Bar](Menu-Bar#total-pl).
- **Portfolio charts** (3.8.2): the popover and the Overview draw the history saved from Folync's last answer at once, then normally check it with Folync. Since 3.9.0, returning to a range confirmed in the last minute can reuse that answer. If Folync doesn't answer, the saved chart stays up marked as a stale cache, and a range with nothing saved says **Couldn't reach Folync**. The log gets one line when a range starts failing, with the reason (such as `timeout` or `http-503`), and one when it answers again.
- Under **Settings → Refresh**, the intervals apply to watchlist symbols and stored chart history while Folync is active; Folync holdings themselves update every minute.

## Activity, Trades, Income and Calendar

Activity, Trades and Income read the corresponding Folync records when opened or refreshed. Their switches are under **Settings → Connections → Folync**. Calendar uses Folync dividend dates and sends holding symbols to Yahoo for earnings dates. **Next up** reads only the dates already saved. [Main Window](Main-Window#income-and-calendar)

## Supplemental market data

Folync can also supply market data. These switches are under **Supplemental market data**, shown while Folync is enabled. **Benchmark market data** and **Exchange rates** are checked with each minute's Folync check; the chart categories load when a chart needs them. Each category is independent:

| Category | Replaces |
|---|---|
| **Historical line charts** | Line history from the market-data providers |
| **Candlestick / OHLCV charts** | Candle data |
| **Benchmark market data** | Benchmark series such as the S&P 500 and FTSE 100 |
| **Exchange rates** | Direct exchange-rate requests |
| **Allow legacy local-provider fallback** | Lets one complete local series stand in when Folync cannot supply a series |

On a compatible server, historical line charts can include Trading 212 position prices for listings without Yahoo intraday prices, and overnight prices for eligible US shares. These prices do not create candlesticks.

Rules that keep your data honest:

- **New connections** switch on only the categories Folync reports as supported and ready. Fallback starts off.
- **Existing Folync setups** from before these switches migrated with every new category off, and never switch on just because the server becomes ready later.
- For each series Stockbar uses, in order: current Folync data; the last valid Folync cache, marked stale or partial; one *complete* series from the local providers, only if fallback is allowed; otherwise an explicit unavailable state.
- **Folync and local points are never spliced into one series.**
- An enabled, usable category suppresses the matching Python or direct request. Turning it off resumes the local pipeline.
- Stockbar-only watchlist symbols stay on the local providers. Folync-held assets, configured benchmarks and Folync-allowlisted symbols may use Folync, and show their own source, freshness and coverage.
- Folync responses are cached separately (the bearer token is never cached) and **never replace Core Data chart history**. Turning a category off makes the history Stockbar already had active again.

## Menu bar visibility

Under **Folync menu-bar visibility**, each Folync holding has a checkbox that decides whether it gets its own [menu bar item](Menu-Bar).

## Accessibility and the Keychain

If Stockbar cannot read the Keychain, check access and try **Refresh Now** before replacing the token. If the token belongs to another server, check the address first. A missing token means you need to enter a token for this server.

- With VoiceOver, Stockbar speaks the result of **Test Connection**, **Preview**, **Save & Activate**, **Disable** and **Refresh Now**, and announces a connection problem **once** when it starts, not every minute.
- After an update, macOS asks before a rebuilt app reads saved Keychain items. Until you answer, Folync shows **Waiting for Keychain access**. Choose **Always Allow**. See [Updates and Channels](Updates-and-Channels#keychain-prompt-after-an-update).

See also [Portfolio and Holdings](Portfolio-and-Holdings#sources-that-coexist), [Troubleshooting](Troubleshooting) and [Privacy and Security](Privacy-and-Security).
