---
title: "MissRelay User Guide"
lang: en
permalink: /manual/
---

# MissRelay User Guide

> 2026-12-20 · For app version 1.0. Features marked **Pro** in the tables unlock when you buy Pro.

## 1. What MissRelay does

When you leave your phone at home, or your work phone is in your bag, MissRelay tells you about **only what you missed**, somewhere else.

- It forwards missed calls, text messages and notifications from messengers such as WhatsApp, Signal or LINE to **Telegram** or **email**.
- You can have it forward only notifications you **haven't checked for 1 minute (or any time you choose)**, so you aren't flooded with messages that arrived while you were looking at the phone.
- There is no server in between. The phone sends directly to your own Telegram bot and your own mail account. No ads.

What it can't do:

- It can't know about anything that **doesn't show a notification** on the phone. Muted chats and apps that hide message previews send no content, or nothing at all.
- It can't send while the phone is off or offline (it retries for a while once it's back online).
- It can't reply. It only lets you know.

## 2. Get started in 5 minutes

<img src="{{ site.baseurl }}/manual-img/en/1-top.jpg" alt="Get started in 5 minutes" width="300">

1. **Allow notification access** · Open the app, tap **Notification access settings** and turn on MissRelay. You're done when the top of the screen says "Notification access allowed".
2. **Choose where to receive** · Set up Telegram ([section 3](#3-receive-in-telegram)), email ([section 4](#4-receive-by-email--pro)) or both, and check delivery with **Send test message** / **Send test email**.
3. **Choose what to forward** · Under **Forwarding rules**, set up missed calls, SMS and other apps ([section 5](#5-forwarding-rules)).
4. **Turn it on** · Turn on **Auto-forward** at the bottom and tap **Save settings**. You're done when you see "Saved · applies to new notifications".

Changes take effect only after you tap **Save settings**. Saving cancels notifications that were waiting, and new notifications follow the new settings.

## 3. Receive in Telegram

You need a Telegram account and a **bot** that only you use. Making a bot is free and takes a minute.

### 3-1. Create a bot

1. In Telegram, find **@BotFather** and open the chat (the official account with a blue check mark).
2. Send `/newbot`, then choose a name for the bot and a username ending in `_bot`.
3. Copy the **token** BotFather gives you (it looks like `123456789:AA...`).
   The token works like a password. Don't show it to anyone.
4. A bot can only message you after you message it first. You'll do that in the next step.

### 3-2. Add it to the app

<img src="{{ site.baseurl }}/manual-img/en/2-telegram-email.jpg" alt="Add it to the app" width="300">

1. Turn on **Send via Telegram**.
2. Enter the **Bot token**.
3. In the **Telegram where you want to receive alerts** (another phone or a computer), open the chat with your bot and tap **Start (/start)** or send any message.
4. In the app, tap **Find chat ID automatically**. You'll see "Found: name" and the **Private chat ID** field is filled in. Check that the name is yours.
5. Tap **Send test message**. If "MissRelay · connection test" arrives in Telegram, it works.
6. Tap **Save settings** at the bottom to keep it.

- Messages sent to a bot stay on Telegram's servers for only 24 hours. Tap the button soon after sending the message.
- Anyone can search for a bot's username, so someone else may have messaged your bot. If several people did, the app fills in the most recent one and tells you, so always check the name.
- If you see "This bot uses a webhook, so its chats can't be read", the bot is used for something else. Create a new bot just for alerts.
- To enter it yourself: open `https://api.telegram.org/bot<token>/getUpdates` in a browser and use the number after `"chat":{"id":` in the result.

The token is stored encrypted on the phone and is never shown again ("Token saved · enter to change"). Enter it again only to change it.

> We recommend reading alerts in Telegram on **another device** (another phone or a computer). If you receive them in Telegram on the same phone, you just get the notification twice. In that case the app won't forward the returning notification again ([section 8](#8-privacy-and-security)).

## 4. Receive by email · Pro

MissRelay **sends mail from your own mail account to yourself** (or to another address). You need an **app password** for that mail account.

### 4-1. What is an app password?

It isn't the password you use to sign in. It's a **separate password your mail service creates for other programs**. Most services require 2-step verification before you can make one. If you later delete that app password, MissRelay loses access too.

An app password is a key to that entire mailbox. It is stored encrypted on the phone, but we recommend a **separate mail account just for alerts**.

### 4-2. Preparing each service

<img src="{{ site.baseurl }}/manual-img/en/5-mail-providers.jpg" alt="Preparing each service" width="300">

When you enter your address, the service is picked automatically and setup steps appear on screen. Gmail is listed first, then services from your phone's country.

| Service | What to do |
|---|---|
| Gmail | Google Account → Security → turn on 2-Step Verification, then create an **App password** |
| iCloud | Apple Account → Sign-In and Security → **App-Specific Passwords** |
| Yahoo | Account security → App passwords |
| AOL | Account security → App passwords |
| Zoho Mail | With 2-factor authentication on, Zoho Accounts → Security → Application-specific passwords (zoho.com accounts; for other regions use Custom) |
| GMX, WEB.DE | Settings → POP3 & IMAP: allow access from external programs; with 2-factor authentication on, use an application-specific password |
| T-Online | Telekom login settings: password for mail programs (E-Mail-Passwort) |
| Yandex | Yandex ID → Security → App passwords (for mail), and in mail settings allow access from mail programs |
| Mail.ru | Settings → Security → Passwords for external applications (a linked phone number is required) |
| ukr.net | In mail settings, allow access from mail programs (IMAP) |
| Yahoo! JAPAN | Mail settings → allow IMAP/POP/SMTP access |
| Naver, Daum, Kakao Mail, Nate (Korea) | In mail settings, turn on IMAP/SMTP; Naver, Daum and Kakao also need an app password after 2-step verification |
| Custom | Work mail and others. Enter the server address, port and encryption (465 TLS from the start / 587 STARTTLS) |

**Not supported:** Outlook, Hotmail and work Microsoft 365 accounts block app-password sign-in, so they can't be used. Mail servers without encryption aren't connected either.

### 4-3. Add it to the app

1. Turn on **Send via email**.
2. Enter the **Sender address (login account)** and the **App password**. If the app password has spaces, you can enter it as is.
3. Leave the **Recipient** empty to send to yourself.
4. Check delivery with **Send test email**. Look in your spam folder too.

The **subject is the first line** of the forwarded text and the body is the rest. The sender name shows as "MissRelay".

## 5. Forwarding rules

### 5-1. Missed calls

<img src="{{ site.baseurl }}/manual-img/en/3-rules.jpg" alt="Missed calls" width="300">

| Setting | Description | |
|---|---|---|
| Forward missed calls immediately | Sends as soon as the default phone app shows a missed-call notification | |
| Include caller | The name if the number is in your contacts, otherwise the number | |
| Number prefixes to ignore | E.g. `1800,1900`. Missed calls from numbers starting with these aren't forwarded | Pro |

- Ignore rules apply only to missed calls.
- Numbers saved in your contacts appear only as names in the phone app's notification, so ignore rules don't catch them. Use ignore rules for numbers that aren't in your contacts.
- Showing a number instead of the contact name for missed calls needs call log permission, so it isn't in version 1.0.
- Unanswered and declined calls aren't told apart (it follows the phone app's notification).

### 5-2. SMS (default SMS app)

| Setting | Description | |
|---|---|---|
| Don't forward / Forward immediately / Forward if unread | See [5-4](#5-4-forward-immediately-and-forward-if-unread) | |
| Wait (minutes) | How long Forward if unread waits, 1–1440 minutes | |
| Include sender | Contact name or number | |
| Show number instead of name | Sends the number even for saved contacts (no extra permission) | Pro |
| Include content | Sends the message text too | |

### 5-3. Other apps (WhatsApp, Signal, LINE and more)

<img src="{{ site.baseurl }}/manual-img/en/4-apps.jpg" alt="Other apps (WhatsApp, Signal, LINE and more)" width="300">

1. Tap **Choose apps** and pick the apps you want alerts from. Apps that recently showed message notifications are at the top, marked "recent messages".
2. All chosen apps **share** the rules below (forwarding mode, wait time, sender, content).

| Setting | Description | |
|---|---|---|
| 1 app | | Free |
| 2 or more apps | | Pro |
| Include sender | Plus the chat name for group chats | |
| Include content | The message text | |
| Also forward non-message notifications from chosen apps | By default only message notifications are sent. Turn this on to also send the app's other notifications (e.g. new mail in a mail app) | Pro |

- Most messengers **don't provide phone numbers**, so only names are sent.
- Your own replies aren't forwarded.
- Messages already forwarded from the same chat aren't sent again; only new ones are.

### 5-4. Forward immediately and Forward if unread

- **Forward immediately** · Sends the moment the notification appears.
- **Forward if unread** · Sends only if the notification is **still there** after the **wait time**. If you read the message or dismiss the notification before then, nothing is sent.
  - Especially useful for messengers that clear the phone's notification when you read the chat on a computer.
  - In battery-saving states it may be a few minutes late.

### 5-5. Battery

Turn on **Alert when the battery runs low**, pick levels next to **Alert at** (20% and 10% are on by default) and tap **Save settings**.

- Each level is sent **once** per discharge. Hovering around 20% doesn't send it again.
- Nothing is sent while charging. After charging to 10% above a level (for example to 30% for the 20% alert), that level can be sent again.
- **Alert when fully charged** sends one message per charge. Phones that stop charging early to protect the battery may never report a full charge.
- The phone tells MissRelay whenever the battery level changes. The app doesn't check on a timer, so it uses almost no battery.
- Battery alerts are free and go to the same Telegram chat or email, only while **Auto-forward** is on.

```
Battery low · 10%
```

## 6. What forwarded messages look like

The first line is `type · sender · chat name`, and the content starts on the next line (only the items you turned on are included).

```
SMS · Alex Kim
The meeting moved to 3 pm
```
```
WhatsApp · Sam · Family
Sam: Dinner at 7?
```
```
Missed call · +1 555-0123
```

- A Forward if unread alert with sender and content both off looks like `SMS · has unread notifications`.
- If an alert is sent more than 5 minutes after the notification arrived, the original time is added to the end of the first line, like `· arrived 2:10 PM` (with the date if it wasn't today).
- For other apps, the app name takes the place of the type (e.g. `WhatsApp · ...`).

## 7. Reading the status line

The latest result appears under the Telegram and email settings.

| Shown | Meaning |
|---|---|
| sent | It was sent |
| retrying in N min | It failed (for example, a network problem) and will retry after 1, 5, 15 and 30 minutes |
| stopped | An error that retrying won't fix (token, password and so on), so it stopped |
| expired after 1 hour | It couldn't be sent for more than an hour, so it gave up |
| response lost · possible duplicate | It was sent but no confirmation came back. The same alert may arrive twice |
| Last ignored · missed call … | Matched a number to ignore, so it wasn't sent |
| Last skipped echo · … | A forwarded message came back to this phone as a notification, so it wasn't sent again |

## 8. Privacy and security

- MissRelay **has no server.** The phone sends directly to Telegram's servers or your mail server.
- If you turn on sender or content, that information **stays in the receiving Telegram chat or mailbox.** With them off, only the fact that, say, "an SMS arrived" is sent.
- The bot token and app password are encrypted with the phone's secure storage (Android Keystore).
- Notification content isn't stored on the phone. Only times are recorded, to tell which messages were already sent.
- For the "recent messages" list, only the **app name and time** of message notifications are recorded (kept 30 days, never sent anywhere).
- If a forwarded message comes back as a notification in Telegram or a mail app on this phone, it isn't sent again. For this, the first line of messages sent in the last 10 minutes is kept briefly in memory only.
- No ads and no analytics tools.
- On Android 15 and later, sensitive notification content such as verification codes may be hidden from other apps. In that case the alert is sent without the content.

## 9. Pausing and turning off

- **Stop auto-forward now** · Stops immediately and cancels all waiting notifications and retries.
- Turn off **Auto-forward** and tap **Save settings** · Same effect.
- To stop completely, turn off MissRelay's **notification access** in the phone's settings, or uninstall the app.
- The test buttons work even when auto-forward is off.

## 10. Language

<img src="{{ site.baseurl }}/manual-img/en/6-languages.jpg" alt="Language" width="300">

Under **Language** at the top of the settings screen, choose System default or one of 12 languages (English, Español, Português (Brasil), Français, Deutsch, Türkçe, Русский, Українська, Bahasa Indonesia, Tiếng Việt, 한국어, 日本語). Forwarded text (such as "SMS" and "Missed call") follows this language too. On Android 12 and earlier, the app follows the phone's language.

## 11. Free and Pro

| | Free | Pro |
|---|---|---|
| Missed calls, SMS | ✓ | ✓ |
| Other apps | 1 | Unlimited |
| Receive in Telegram | ✓ | ✓ |
| Receive by email, also together with Telegram | | ✓ |
| Forward immediately / if unread | ✓ | ✓ |
| Include sender and content | ✓ | ✓ |
| Battery alerts | ✓ | ✓ |
| Numbers instead of names, numbers to ignore | | ✓ |
| Forward non-message notifications | | ✓ |

Pro is a one-time purchase. With the same Google account it is restored automatically after reinstalling or on a new phone. If you go back to the free version, your Pro settings aren't deleted; they stay off and come back as they were when you buy again.

## 12. Troubleshooting

**The test message doesn't arrive (Telegram)**
- "Send failed · check the network and token": copy the token again and re-enter it. Check your internet connection too.
- "Send failed · HTTP 400/403": the chat ID is wrong, or you haven't tapped **Start (/start)** in the chat with the bot. Try filling it in again with **Find chat ID automatically**.

**The test email doesn't arrive**
- "login failed · check the address and app password": make sure you entered the **app password**, not your normal password.
- "login refused · check the account's SMTP setting": Naver, Daum, Kakao and Nate need IMAP/SMTP turned on in mail settings.
- "secure connection failed": check the server address, port and encryption you entered for Custom.
- Check your spam folder.

**Auto-forward doesn't arrive**
- Check that the top of the screen says "Notification access allowed", that **Auto-forward** at the bottom is on, and that you tapped **Save settings**.
- With Forward if unread, check that you didn't open or dismiss the notification within the wait time.
- Check that the app shows a notification on the phone. Muted chats aren't forwarded.
- For other apps, check that you picked the app in **Choose apps**.
- On some phones, battery saving can block background work. Setting Phone settings → Apps → MissRelay → Battery to **Unrestricted** may help.

**The same alert arrives twice**
- If the status line said "response lost · possible duplicate", it was sent again because of a network problem.
- If both Telegram and email are on, you get one from each.

**Numbers don't show instead of names**
- Most messenger apps don't provide numbers.
- In version 1.0, missed calls from saved contacts show the name (switching to numbers isn't available yet).

## 13. Known limits

- It works from notifications, so depending on the phone maker and app version it may miss something or misjudge it. It has been checked on a Galaxy S20 FE (Android 13) with Samsung Phone, Samsung Messages and KakaoTalk.
- After a restart, or if the app is force-stopped, waiting notifications and retries may be lost.
- When several missed calls are combined into one notification ("3 missed calls"), only the most recent one is used.

## 14. Contact

Send questions, bug reports, suggestions and translation fixes through [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose). Pick the form that fits and fill in every field. You can write in your own language.

Issues are public. Never post the following; replace them with `xxx`, also in screenshots: Bot token, App password, Private chat ID, email addresses, phone numbers, contact names, message content.

For anything you can't share publicly, use the email address in the [Privacy Policy](https://textrix.github.io/missrelay-pub/privacy/).
