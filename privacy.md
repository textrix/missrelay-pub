---
title: MissRelay Privacy Policy
permalink: /privacy/
---

# MissRelay Privacy Policy

Effective date: December 21, 2026 · [한국어](../ko/privacy/)

MissRelay ("the app") forwards notifications from your phone to destinations that **you** set up: your own Telegram bot chat and/or your own email account. This policy explains what the app reads, where it sends it, and what it keeps.

## Summary

- The developer runs **no servers** and receives **none** of your data. There is no account, no analytics, no advertising and no tracking.
- Notifications are sent only to the Telegram chat and/or email address you enter, and only for the kinds of notifications you turn on.
- Your Telegram bot token and email app password are encrypted on the device with a key kept in the Android Keystore.

## What the app reads

With your permission (Android "Notification access"), the app can read notifications shown on your phone. It acts only on:

- missed-call notifications from your default phone app,
- message notifications from your default SMS app,
- notifications from other apps that you choose in the app.

If you turn on battery alerts, the app also receives the battery level and charging state that Android announces to all apps.

Other notifications are ignored. The app does not read your contacts, call log, SMS database or files.

## What the app sends, and to whom

When a notification matches your rules, the app sends a short text to the destinations you configured:

- **Telegram:** to the Telegram Bot API (`api.telegram.org`) using your bot token, delivered to the chat ID you entered. Telegram's handling of this data is described in the [Telegram Privacy Policy](https://telegram.org/privacy).
- **Email:** to the SMTP server of the email provider you chose, signed in with your email address and app password, and addressed to the recipient you entered. Your email provider's privacy policy applies.

By default the text says only what kind of notification arrived (for example "Missed call" or "SMS"). The sender's name or number and the message content are included **only if you turn those options on**. Battery alerts, if turned on, contain only the battery level (for example "Battery low · 10%"). All connections use TLS encryption.

The developer does not receive, see or store any of this.

## What is stored on your phone

- Your settings, including the Telegram chat ID, email addresses and mail server.
- Your Telegram bot token and email app password, encrypted with an Android Keystore key that cannot be exported from the device.
- Bookkeeping to avoid duplicates and to wait before forwarding: notification identifiers, conversation identifiers (which may contain a chat or sender name), and times.
- The status of the last send (success or the error), shown in the app.
- Which apps recently posted message notifications (package names and times, kept up to 30 days), to list them first when you choose apps.

Messages waiting to be resent after a network error are kept in memory only and dropped after one hour. To recognise its own forwarded messages coming back as new notifications (and avoid loops), the app keeps the first line of each sent message in memory for 10 minutes.

This data is excluded from Android backups and device-to-device transfers. Uninstalling the app, or clearing its storage, deletes all of it. Messages already delivered to Telegram or email stay there until you delete them in those services.

## Purchases

MissRelay Pro is sold through Google Play. Google processes the payment; the app only receives from Google Play whether Pro was purchased. See the [Google Privacy Policy](https://policies.google.com/privacy).

## Children

The app is not directed to children under 13 and is not designed for them.

## Changes

If this policy changes, the new version will be published at this address with a new effective date.

## Contact

Questions about this policy can be asked publicly through [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose).
For requests about your personal information, or anything you don't want to post publicly, email t3xtrix@gmail.com.
