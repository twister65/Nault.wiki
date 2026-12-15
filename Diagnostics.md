# Diagnostics

In **About Nault → Diagnostics and support**, select **Send an error report**. This opens a local preview. Review the event sequence, then copy it, download text or JSON, erase it, or open GitHub.

**Opening a prefilled issue sends the report to GitHub in the URL.** The URL may remain in browser history even if you never submit the issue. If the report is too long, the issue template opens without it. You decide whether to attach or paste the report.

## Read the events

Times are seconds relative to the application session. For example, a Bluetooth connection at +8 s and an interruption at +38 s show 30 seconds between events. They do not establish when signing began or why it ended.

| Event | Interpretation |
| --- | --- |
| `ledger-ble-reconnect-ok` | Bluetooth setup and the account read succeeded. |
| `ledger-ble-mtu-timeout` | The initial packet-size exchange timed out. Look for a retry and its outcome. |
| `ledger-signing-interrupted` | Signing stopped. Possible causes include user refusal or a connection problem. |
| `ledger-signing-succeeded` | A signature was returned. Check the network separately for confirmation. |
| `pow-probe-timeout` | A proof-of-work service probe timed out. This event alone says nothing about Bluetooth. |
| `push-removal-failed` | The app could not confirm removal of the subscription. See [PWA notifications](PWA-notifications). |

## What is retained

The report contains up to 2,000 events, relative times, selected HTTP statuses, software versions, platform and build revision. It omits free-form console output, URLs, addresses, balances, private keys and device identifiers. The sequence can still reveal wallet activity.

An explicit Desktop Bluetooth reset can carry events across a reload once via memory for up to 60 seconds. Erasing events does not remove previously saved files, clipboard copies or shared reports.

For a [public bug report](https://github.com/twister65/Nault/issues/new?template=bug_report.md), describe the platform, connection method, steps, expected result and observed result. Leave out wallet data, screenshots, raw console logs and network captures. For a suspected vulnerability, seek a private reporting channel before disclosing details.

[Full diagnostic specification](https://github.com/twister65/Nault/blob/v1.20.1/docs/diagnostic-report.md)
