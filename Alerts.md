# Alerts

Alerts tell you when a price reaches a level you care about. They are delivered as macOS notifications.

Open **Alerts** in the sidebar (⌘4). Alerts work for every holding and watchlist symbol, including those priced by [Folync](Folync) or [Trading 212](Trading-212).

## Add an alert

1. Choose **Add Alert**. The button is disabled until you have at least one holding to alert on ("Add a holding first").
2. In **New Price Alert**, pick the **Symbol**. The sheet shows the symbol's **Current price** for reference.
3. Pick a **Condition**:

   | Condition | Fires when |
   |---|---|
   | **Price rises above** | The price crosses up through the threshold. |
   | **Price falls below** | The price crosses down through the threshold. |
   | **Price moves from previous close by** | The price has moved by the percentage you enter from the last close, the same close [today's change](Menu-Bar#what-today-means) is measured from. While that close isn't known, the alert waits. |

4. Enter the **Threshold**: a price for the first two conditions, or a percentage between 0 and 100 for the third. The locale's decimal separator is accepted. The threshold must be greater than zero.
5. Choose **Add**.

Two checks protect you from alerts that would never fire:

- **Identical alerts are refused.** Stockbar says "An identical alert already exists" for the same symbol, condition and threshold.
- **A level the price is already past.** Above and below alerts fire when the price *crosses* the level. If the price is already past it, the sheet warns that the alert fires only after the price comes back and crosses again. Press **Add** (or **Save**) a second time to keep the alert anyway.

## Manage alerts

Each alert is a row showing its symbol, condition and threshold, and when it last triggered. Per row, or from the right-click menu:

- **Pause alert / Resume alert.** A paused alert is marked **Paused**.
- **Edit alert** (the symbol is fixed; you can change the condition and threshold).
- **Delete alert.** This asks for confirmation and cannot be undone.

## How alerts behave

- **At most one notification every 15 minutes per alert.** Each alert has a 15-minute cooldown after it triggers.
- Stockbar checks alerts as new prices arrive, so how often they are checked follows your [refresh interval](Settings-Reference#refresh).
- Stockbar remembers the last price it checked for each alerted symbol, across launches. A level crossed while Stockbar was closed fires once, and one that already fired does not fire again at every start. Since 3.8.1 it saves that record once per refresh, and only when a price changed.
- The row shows **Triggered** and a relative time, or **Condition met** if notifications are turned off.

## Notifications

Allow notifications for Stockbar when macOS asks. If you have refused them, the Alerts screen shows **Notifications are turned off for Stockbar**: alerts are still checked, but macOS will not show them. **Open Notification Settings** takes you to the right pane in System Settings.

See also [Troubleshooting](Troubleshooting).
