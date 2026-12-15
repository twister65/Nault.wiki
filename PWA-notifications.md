# PWA notifications

Open **Notification settings** in the web app. Each browser installation has its own choices. Granting browser permission alone does not subscribe you to every category.

| Option | What the alert means |
| --- | --- |
| Incoming | A confirmed send made XNO receivable. Open Nault to receive it. The notification cannot sign a receive block. |
| Outgoing | A send from a monitored account was confirmed, including one made on another device. |
| Update | The service announced a deployed PWA update. Open the app to activate it. A wallet is optional for update-only alerts. |

**Show amounts** is off by default. Enabling it may expose transaction amounts on the lock screen. For transaction alerts the server associates the monitored public addresses with a browser push subscription. Update-only alerts use an empty account list.

## If alerts stop

1. Check the exact site and browser profile where you subscribed. A preview site has its own installation and permissions.
2. Confirm the desired category is enabled. Check app, browser and operating-system notification permissions. On iPhone or iPad, open the installed app from the Home Screen.
3. If the feature is unavailable, the deployment may lack an enabled push service. Check [diagnostics](Diagnostics) for configuration or registration errors.
4. To stop monitoring, turn off the relevant alerts and wait for confirmation. If server-side removal fails, keep the installation and retry when connectivity returns. Clearing local data alone cannot confirm server-side revocation.

## For deployment maintainers

Check the service worker and the same-origin `/api/push/config` response on each deployed domain. Verify the backend allows that origin, then test enrollment, delivery with the PWA closed and removal. Matching Git commits alone cannot validate a subscription.

[Frontend and backend contract](https://github.com/twister65/Nault/blob/v1.20.1/docs/pwa-receivable-web-push-backend.md) · [Web Push backend project](https://github.com/twister65/nault-web-push-backend)
