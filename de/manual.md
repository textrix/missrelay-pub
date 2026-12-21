---
title: "MissRelay Benutzerhandbuch"
lang: de
permalink: /de/manual/
---

# MissRelay Benutzerhandbuch

> 2026-12-20 · Für App-Version 1.0. Funktionen, die in den Tabellen mit **Pro** markiert sind, werden mit dem Kauf von Pro freigeschaltet.

## 1. Was MissRelay macht

Wenn du dein Smartphone zu Hause liegen lässt oder dein Diensthandy in der Tasche steckt, sagt dir MissRelay **nur, was du verpasst hast**, und zwar woanders.

- Es leitet verpasste Anrufe, SMS und Benachrichtigungen von Messengern wie WhatsApp, Signal oder LINE an **Telegram** oder per **E-Mail** weiter.
- Du kannst nur Benachrichtigungen weiterleiten lassen, die du **seit 1 Minute (oder einer beliebigen Zeit) nicht angesehen hast**. So wirst du nicht mit Nachrichten überflutet, die ankamen, während du ohnehin aufs Smartphone geschaut hast.
- Es gibt keinen Server dazwischen. Das Smartphone sendet direkt an deinen eigenen Telegram-Bot und dein eigenes E-Mail-Konto. Keine Werbung.

Was es nicht kann:

- Es erfährt nichts von dem, was **keine Benachrichtigung** auf dem Smartphone anzeigt. Stummgeschaltete Chats und Apps, die die Nachrichtenvorschau ausblenden, liefern keinen Inhalt oder gar nichts.
- Es kann nicht senden, solange das Smartphone aus oder offline ist (sobald es wieder online ist, versucht es eine Zeit lang erneut).
- Es kann nicht antworten. Es sagt dir nur Bescheid.

## 2. In 5 Minuten loslegen

<img src="{{ site.baseurl }}/manual-img/de/1-top.jpg" alt="In 5 Minuten loslegen" width="300">

1. **Benachrichtigungszugriff erlauben** · Öffne die App, tippe auf **Einstellungen für Benachrichtigungszugriff** und schalte MissRelay ein. Fertig, wenn oben auf dem Bildschirm „Benachrichtigungszugriff erlaubt“ steht.
2. **Empfangsweg wählen** · Richte Telegram ([Abschnitt 3](#3-in-telegram-empfangen)), E-Mail ([Abschnitt 4](#4-per-e-mail-empfangen--pro)) oder beides ein und prüfe den Empfang mit **Testnachricht senden** / **Test-E-Mail senden**.
3. **Festlegen, was weitergeleitet wird** · Richte unter **Weiterleitungsregeln** verpasste Anrufe, SMS und andere Apps ein ([Abschnitt 5](#5-weiterleitungsregeln)).
4. **Einschalten** · Schalte unten **Automatisch weiterleiten** ein und tippe auf **Einstellungen speichern**. Fertig, wenn „Gespeichert · gilt für neue Benachrichtigungen“ erscheint.

Änderungen gelten erst, nachdem du auf **Einstellungen speichern** getippt hast. Beim Speichern werden wartende Benachrichtigungen verworfen, und neue Benachrichtigungen folgen den neuen Einstellungen.

## 3. In Telegram empfangen

Du brauchst ein Telegram-Konto und einen **Bot**, den nur du nutzt. Einen Bot zu erstellen ist kostenlos und dauert eine Minute.

### 3-1. Bot erstellen

1. Suche in Telegram nach **@BotFather** und öffne den Chat (das offizielle Konto mit blauem Haken).
2. Sende `/newbot` und wähle dann einen Namen für den Bot und einen Benutzernamen, der auf `_bot` endet.
3. Kopiere das **Token**, das dir BotFather gibt (es sieht aus wie `123456789:AA...`).
   Das Token funktioniert wie ein Passwort. Zeig es niemandem.
4. Ein Bot kann dir erst schreiben, nachdem du ihm zuerst geschrieben hast. Das machst du im nächsten Schritt.

### 3-2. In der App eintragen

<img src="{{ site.baseurl }}/manual-img/de/2-telegram-email.jpg" alt="In der App eintragen" width="300">

1. Schalte **Über Telegram senden** ein.
2. Gib das **Bot-Token** ein.
3. Öffne im **Telegram, in dem du die Benachrichtigungen empfangen willst** (anderes Smartphone oder Computer), den Chat mit deinem Bot und tippe auf **„Starten“ (/start)** oder sende eine beliebige Nachricht.
4. Tippe in der App auf **Chat-ID automatisch finden**. Es erscheint „Gefunden: Name“, und das Feld **Privatchat-ID** wird ausgefüllt. Prüfe, ob der Name deiner ist.
5. Tippe auf **Testnachricht senden**. Wenn „MissRelay · Verbindungstest“ in Telegram ankommt, funktioniert alles.
6. Tippe unten auf **Einstellungen speichern**, um die Einstellungen zu behalten.

- Nachrichten an einen Bot bleiben nur 24 Stunden auf den Telegram-Servern. Tippe also bald nach dem Senden der Nachricht auf die Schaltfläche.
- Jeder kann nach dem Benutzernamen eines Bots suchen, daher hat vielleicht jemand anderes deinem Bot geschrieben. Wenn das mehrere Personen getan haben, trägt die App die neueste ein und weist dich darauf hin. Prüfe also immer den Namen.
- Wenn „Dieser Bot nutzt einen Webhook, daher sind seine Chats nicht lesbar“ erscheint, wird der Bot schon für etwas anderes verwendet. Erstelle einen neuen Bot nur für Benachrichtigungen.
- Zum manuellen Eintragen: Öffne `https://api.telegram.org/bot<Token>/getUpdates` im Browser und verwende die Zahl nach `"chat":{"id":` im Ergebnis.

Das Token wird verschlüsselt auf dem Smartphone gespeichert und nie wieder angezeigt („Token gespeichert · zum Ändern neu eingeben“). Gib es nur neu ein, wenn du es ändern willst.

> Wir empfehlen, die Benachrichtigungen in Telegram auf einem **anderen Gerät** zu lesen (anderes Smartphone oder Computer). Wenn du sie in Telegram auf demselben Smartphone empfängst, bekommst du die Benachrichtigung einfach doppelt. In diesem Fall leitet die App die zurückkommende Benachrichtigung nicht erneut weiter ([Abschnitt 8](#8-datenschutz-und-sicherheit)).

## 4. Per E-Mail empfangen · Pro

MissRelay **sendet E-Mails von deinem eigenen E-Mail-Konto an dich selbst** (oder an eine andere Adresse). Dafür brauchst du ein **App-Passwort** für dieses E-Mail-Konto.

### 4-1. Was ist ein App-Passwort?

Es ist nicht das Passwort, mit dem du dich anmeldest. Es ist ein **separates Passwort, das dein E-Mail-Anbieter für andere Programme erstellt**. Bei den meisten Anbietern musst du dafür zuerst die Zwei-Faktor-Authentifizierung einschalten. Wenn du dieses App-Passwort später löschst, verliert auch MissRelay den Zugriff.

Ein App-Passwort ist ein Schlüssel zum gesamten Postfach. Es wird verschlüsselt auf dem Smartphone gespeichert, trotzdem empfehlen wir ein **eigenes E-Mail-Konto nur für Benachrichtigungen**.

### 4-2. Vorbereitung je Anbieter

<img src="{{ site.baseurl }}/manual-img/de/5-mail-providers.jpg" alt="Vorbereitung je Anbieter" width="300">

Wenn du deine Adresse eingibst, wird der Anbieter automatisch erkannt und die Einrichtungsschritte erscheinen auf dem Bildschirm. Gmail steht an erster Stelle, danach folgen Anbieter aus dem Land deines Smartphones.

| Anbieter | Was zu tun ist |
|---|---|
| Gmail | Google-Konto → Sicherheit → Bestätigung in zwei Schritten aktivieren, dann ein **App-Passwort** erstellen |
| iCloud | Apple Account → Anmelden und Sicherheit → **App-spezifische Passwörter** |
| Yahoo | Kontosicherheit → App-Passwörter |
| AOL | Kontosicherheit → App-Passwörter |
| Zoho Mail | Bei aktiver Zwei-Faktor-Authentifizierung Zoho Accounts → Sicherheit → anwendungsspezifische Passwörter (zoho.com-Konten; für andere Regionen „Benutzerdefiniert“ wählen) |
| GMX, WEB.DE | Einstellungen → POP3 & IMAP: Zugriff über externe E-Mail-Programme erlauben; bei aktiver Zwei-Faktor-Authentifizierung ein anwendungsspezifisches Passwort verwenden |
| T-Online | Telekom Login-Einstellungen: Passwort für E-Mail-Programme (E-Mail-Passwort) |
| Yandex | Yandex ID → Sicherheit → App-Passwörter (für Mail) und in den Mail-Einstellungen den Zugriff durch Mailprogramme erlauben |
| Mail.ru | Einstellungen → Sicherheit → Passwörter für externe Anwendungen (eine verknüpfte Telefonnummer ist nötig) |
| ukr.net | In den Mail-Einstellungen den Zugriff für Mailprogramme (IMAP) erlauben |
| Yahoo! JAPAN | Mail-Einstellungen → IMAP/POP/SMTP-Zugriff erlauben |
| Naver, Daum, Kakao Mail, Nate (Korea) | In den Mail-Einstellungen IMAP/SMTP einschalten; Naver, Daum und Kakao brauchen außerdem ein App-Passwort nach der Bestätigung in zwei Schritten |
| Benutzerdefiniert | Geschäftliche Mail und andere. Serveradresse, Port und Verschlüsselung eingeben (465 TLS von Anfang an / 587 STARTTLS) |

**Nicht unterstützt:** Outlook-, Hotmail- und geschäftliche Microsoft-365-Konten blockieren die Anmeldung mit App-Passwort und können daher nicht verwendet werden. Mailserver ohne Verschlüsselung werden ebenfalls nicht verbunden.

### 4-3. In der App eintragen

1. Schalte **Per E-Mail senden** ein.
2. Gib die **Absenderadresse (Anmeldekonto)** und das **App-Passwort** ein. Enthält das App-Passwort Leerzeichen, kannst du es so eingeben, wie es ist.
3. Lass **Empfänger** leer, um an dich selbst zu senden.
4. Prüfe den Empfang mit **Test-E-Mail senden**. Schau auch in deinen Spam-Ordner.

Der **Betreff ist die erste Zeile** des weitergeleiteten Texts, der Rest steht im Nachrichtentext. Als Absendername erscheint „MissRelay“.

## 5. Weiterleitungsregeln

### 5-1. Verpasste Anrufe

<img src="{{ site.baseurl }}/manual-img/de/3-rules.jpg" alt="Verpasste Anrufe" width="300">

| Einstellung | Beschreibung | |
|---|---|---|
| Verpasste Anrufe sofort weiterleiten | Sendet, sobald die Standard-Telefon-App eine Benachrichtigung über einen verpassten Anruf anzeigt | |
| Anrufer mitsenden | Der Name, wenn die Nummer in deinen Kontakten steht, sonst die Nummer | |
| Zu ignorierende Nummernanfänge | Z. B. `0900,0137`. Verpasste Anrufe von Nummern, die so beginnen, werden nicht weitergeleitet | Pro |

- Ignorierregeln gelten nur für verpasste Anrufe.
- In deinen Kontakten gespeicherte Nummern erscheinen in der Benachrichtigung der Telefon-App nur als Namen, daher greifen Ignorierregeln bei ihnen nicht. Nutze Ignorierregeln für Nummern, die nicht in deinen Kontakten sind.
- Für verpasste Anrufe die Nummer statt des Kontaktnamens anzuzeigen, erfordert die Anrufliste-Berechtigung; das ist daher in Version 1.0 nicht enthalten.
- Nicht angenommene und abgelehnte Anrufe werden nicht unterschieden (es richtet sich nach der Benachrichtigung der Telefon-App).

### 5-2. SMS (Standard-SMS-App)

| Einstellung | Beschreibung | |
|---|---|---|
| Nicht weiterleiten / Sofort weiterleiten / Weiterleiten, wenn ungelesen | Siehe [5-4](#5-4-sofort-weiterleiten-und-weiterleiten-wenn-ungelesen) | |
| Wartezeit (Minuten) | Wie lange „Weiterleiten, wenn ungelesen“ wartet, 1–1440 Minuten | |
| Absender mitsenden | Kontaktname oder Nummer | |
| Nummer statt Name zeigen | Sendet die Nummer auch bei gespeicherten Kontakten (keine zusätzliche Berechtigung) | Pro |
| Inhalt mitsenden | Sendet auch den Nachrichtentext | |

### 5-3. Andere Apps (WhatsApp, Signal, LINE und mehr)

<img src="{{ site.baseurl }}/manual-img/de/4-apps.jpg" alt="Andere Apps (WhatsApp, Signal, LINE und mehr)" width="300">

1. Tippe auf **Apps auswählen** und wähle die Apps, von denen du Benachrichtigungen erhalten willst. Apps, die kürzlich Nachrichten-Benachrichtigungen angezeigt haben, stehen oben und sind mit „letzte Nachrichten“ markiert.
2. Alle ausgewählten Apps **teilen sich** die folgenden Regeln (Weiterleitungsmodus, Wartezeit, Absender, Inhalt).

| Einstellung | Beschreibung | |
|---|---|---|
| 1 App | | Kostenlos |
| 2 oder mehr Apps | | Pro |
| Absender mitsenden | Bei Gruppenchats auch der Chatname | |
| Inhalt mitsenden | Der Nachrichtentext | |
| Auch andere Benachrichtigungen der ausgewählten Apps weiterleiten | Standardmäßig werden nur Nachrichten-Benachrichtigungen gesendet. Schalte dies ein, um auch die anderen Benachrichtigungen der App zu senden (z. B. neue E-Mails in einer Mail-App) | Pro |

- Die meisten Messenger **liefern keine Telefonnummern**, daher werden nur Namen gesendet.
- Deine eigenen Antworten werden nicht weitergeleitet.
- Bereits weitergeleitete Nachrichten aus demselben Chat werden nicht erneut gesendet, nur neue.

### 5-4. Sofort weiterleiten und Weiterleiten, wenn ungelesen

- **Sofort weiterleiten** · Sendet, sobald die Benachrichtigung erscheint.
- **Weiterleiten, wenn ungelesen** · Sendet nur, wenn die Benachrichtigung nach der **Wartezeit** **noch da** ist. Liest du die Nachricht oder schließt du die Benachrichtigung vorher, wird nichts gesendet.
  - Besonders praktisch bei Messengern, die die Benachrichtigung auf dem Smartphone entfernen, wenn du den Chat am Computer liest.
  - Im Energiesparmodus kann es ein paar Minuten später ankommen.

### 5-5. Akku

Schalte **Benachrichtigen, wenn der Akku schwach ist** ein, wähle die Stufen neben **Benachrichtigen bei** (20 % und 10 % sind vorausgewählt) und tippe auf **Einstellungen speichern**.

- Jede Stufe wird pro Entladung **nur einmal** gesendet. Schwankt der Akku um 20 %, kommt sie nicht erneut.
- Beim Laden wird nichts gesendet. Nach dem Laden auf 10 % über einer Stufe (z. B. auf 30 % für die 20-%-Meldung) kann sie wieder gesendet werden.
- **Benachrichtigen, wenn voll geladen** sendet eine Nachricht pro Ladevorgang. Handys, die zum Schutz des Akkus früher aufhören zu laden, melden eventuell nie „voll“.
- Das Handy meldet MissRelay jede Änderung des Akkustands. Die App fragt nicht regelmäßig nach und verbraucht daher kaum Akku.
- Akku-Meldungen sind kostenlos und gehen an denselben Telegram-Chat bzw. dieselbe E-Mail, nur wenn **Automatisch weiterleiten** eingeschaltet ist.

```
Akku schwach · 10 %
```

## 6. So sehen weitergeleitete Nachrichten aus

Die erste Zeile lautet `Art · Absender · Chatname`, der Inhalt beginnt in der nächsten Zeile (enthalten ist nur, was du eingeschaltet hast).

```
SMS · Anna Schmidt
Das Meeting ist auf 15 Uhr verschoben
```
```
WhatsApp · Jonas · Familie
Jonas: Abendessen um 19 Uhr?
```
```
Verpasster Anruf · 0170 0000000
```

- Eine Benachrichtigung mit „Weiterleiten, wenn ungelesen“, bei der Absender und Inhalt ausgeschaltet sind, sieht so aus: `SMS · hat ungelesene Benachrichtigungen`.
- Wird eine Benachrichtigung mehr als 5 Minuten nach ihrem Eingang gesendet, wird die ursprüngliche Uhrzeit am Ende der ersten Zeile angehängt, z. B. `· eingegangen 14:10` (mit Datum, wenn es nicht heute war).
- Bei anderen Apps steht statt der Art der App-Name (z. B. `WhatsApp · ...`).

## 7. Die Statuszeile lesen

Das letzte Ergebnis wird unter den Telegram- und E-Mail-Einstellungen angezeigt.

| Anzeige | Bedeutung |
|---|---|
| gesendet | Es wurde gesendet |
| neuer Versuch in N Min. | Es ist fehlgeschlagen (z. B. wegen eines Netzwerkproblems) und wird nach 1, 5, 15 und 30 Minuten erneut versucht |
| abgebrochen | Ein Fehler, den ein neuer Versuch nicht behebt (Token, Passwort usw.), daher wurde abgebrochen |
| nach 1 Stunde abgelaufen | Es konnte über eine Stunde lang nicht gesendet werden, daher wurde aufgegeben |
| Antwort verloren · evtl. doppelt gesendet | Es wurde gesendet, aber es kam keine Bestätigung zurück. Dieselbe Benachrichtigung kann doppelt ankommen |
| Zuletzt ignoriert · verpasster Anruf … | Passte zu einer zu ignorierenden Nummer und wurde daher nicht gesendet |
| Zuletzt übersprungenes Echo · … | Eine weitergeleitete Nachricht kam als Benachrichtigung auf dieses Smartphone zurück und wurde daher nicht erneut gesendet |

## 8. Datenschutz und Sicherheit

- MissRelay **hat keinen Server.** Das Smartphone sendet direkt an die Telegram-Server oder an deinen Mailserver.
- Wenn du Absender oder Inhalt einschaltest, **bleiben diese Daten im empfangenden Telegram-Chat oder Postfach.** Sind sie ausgeschaltet, wird nur gesendet, dass z. B. „eine SMS eingegangen ist“.
- Bot-Token und App-Passwort werden mit dem sicheren Speicher des Smartphones (Android Keystore) verschlüsselt.
- Inhalte von Benachrichtigungen werden nicht auf dem Smartphone gespeichert. Nur Uhrzeiten werden festgehalten, um zu erkennen, welche Nachrichten schon gesendet wurden.
- Für die Liste „letzte Nachrichten“ werden nur **App-Name und Uhrzeit** von Nachrichten-Benachrichtigungen gespeichert (30 Tage aufbewahrt, nie irgendwohin gesendet).
- Kommt eine weitergeleitete Nachricht in Telegram oder einer Mail-App auf diesem Smartphone als Benachrichtigung zurück, wird sie nicht erneut gesendet. Dafür wird die erste Zeile der in den letzten 10 Minuten gesendeten Nachrichten kurz und nur im Arbeitsspeicher behalten.
- Keine Werbung und keine Analysetools.
- Ab Android 15 können sensible Benachrichtigungsinhalte wie Bestätigungscodes vor anderen Apps verborgen werden. In diesem Fall wird die Benachrichtigung ohne Inhalt gesendet.

## 9. Pausieren und ausschalten

- **Weiterleitung jetzt stoppen** · Stoppt sofort und verwirft alle wartenden Benachrichtigungen und erneuten Versuche.
- **Automatisch weiterleiten** ausschalten und auf **Einstellungen speichern** tippen · Gleiche Wirkung.
- Um ganz aufzuhören, schalte in den Einstellungen des Smartphones den **Benachrichtigungszugriff** für MissRelay aus oder deinstalliere die App.
- Die Test-Schaltflächen funktionieren auch, wenn die automatische Weiterleitung ausgeschaltet ist.

## 10. Sprache

<img src="{{ site.baseurl }}/manual-img/de/6-languages.jpg" alt="Sprache" width="300">

Unter **Sprache** oben im Einstellungsbildschirm kannst du „Systemstandard“ oder eine von 12 Sprachen wählen (English, Español, Português (Brasil), Français, Deutsch, Türkçe, Русский, Українська, Bahasa Indonesia, Tiếng Việt, 한국어, 日本語). Der weitergeleitete Text (z. B. „SMS“ und „Verpasster Anruf“) folgt ebenfalls dieser Sprache. Unter Android 12 und älter folgt die App der Sprache des Smartphones.

## 11. Kostenlos und Pro

| | Kostenlos | Pro |
|---|---|---|
| Verpasste Anrufe, SMS | ✓ | ✓ |
| Andere Apps | 1 | Unbegrenzt |
| Empfang in Telegram | ✓ | ✓ |
| Empfang per E-Mail, auch zusammen mit Telegram | | ✓ |
| Sofort / wenn ungelesen weiterleiten | ✓ | ✓ |
| Absender und Inhalt mitsenden | ✓ | ✓ |
| Akku-Meldungen | ✓ | ✓ |
| Nummern statt Namen, zu ignorierende Nummern | | ✓ |
| Andere Benachrichtigungen als Nachrichten weiterleiten | | ✓ |

Pro ist ein Einmalkauf. Mit demselben Google-Konto wird es nach einer Neuinstallation oder auf einem neuen Smartphone automatisch wiederhergestellt. Wenn du zur kostenlosen Version zurückkehrst, werden deine Pro-Einstellungen nicht gelöscht; sie bleiben ausgeschaltet und kommen beim erneuten Kauf so zurück, wie sie waren.

## 12. Fehlerbehebung

**Die Testnachricht kommt nicht an (Telegram)**
- „Senden fehlgeschlagen · prüfe Netzwerk und Token“: Kopiere das Token erneut und gib es neu ein. Prüfe auch deine Internetverbindung.
- „Senden fehlgeschlagen · HTTP 400/403“: Die Chat-ID ist falsch, oder du hast im Chat mit dem Bot nicht auf **„Starten“ (/start)** getippt. Lass sie mit **Chat-ID automatisch finden** erneut ausfüllen.

**Die Test-E-Mail kommt nicht an**
- „Anmeldung fehlgeschlagen · prüfe Adresse und App-Passwort“: Achte darauf, dass du das **App-Passwort** eingegeben hast und nicht dein normales Passwort.
- „Anmeldung abgelehnt · prüfe die SMTP-Einstellung des Kontos“: Bei Naver, Daum, Kakao und Nate muss IMAP/SMTP in den Mail-Einstellungen eingeschaltet sein.
- „sichere Verbindung fehlgeschlagen“: Prüfe Serveradresse, Port und Verschlüsselung, die du unter „Benutzerdefiniert“ eingegeben hast.
- Schau in deinen Spam-Ordner.

**Automatische Weiterleitungen kommen nicht an**
- Prüfe, ob oben auf dem Bildschirm „Benachrichtigungszugriff erlaubt“ steht, ob unten **Automatisch weiterleiten** eingeschaltet ist und ob du auf **Einstellungen speichern** getippt hast.
- Prüfe bei „Weiterleiten, wenn ungelesen“, dass du die Benachrichtigung nicht innerhalb der Wartezeit geöffnet oder geschlossen hast.
- Prüfe, ob die App auf dem Smartphone überhaupt eine Benachrichtigung anzeigt. Stummgeschaltete Chats werden nicht weitergeleitet.
- Prüfe bei anderen Apps, ob du die App unter **Apps auswählen** ausgewählt hast.
- Auf manchen Smartphones kann der Energiesparmodus Hintergrundarbeit blockieren. Es kann helfen, unter Einstellungen → Apps → MissRelay → Akku **Nicht eingeschränkt** zu wählen.

**Dieselbe Benachrichtigung kommt doppelt an**
- Wenn in der Statuszeile „Antwort verloren · evtl. doppelt gesendet“ stand, wurde sie wegen eines Netzwerkproblems erneut gesendet.
- Wenn Telegram und E-Mail beide eingeschaltet sind, bekommst du von beiden je eine.

**Statt Namen werden keine Nummern angezeigt**
- Die meisten Messenger-Apps liefern keine Nummern.
- In Version 1.0 zeigen verpasste Anrufe von gespeicherten Kontakten den Namen an (das Umschalten auf Nummern ist noch nicht verfügbar).

## 13. Bekannte Einschränkungen

- Die App arbeitet mit Benachrichtigungen. Je nach Hersteller und App-Version kann sie daher etwas verpassen oder falsch einordnen. Getestet wurde sie auf einem Galaxy S20 FE (Android 13) mit Samsung Phone, Samsung Messages und KakaoTalk.
- Nach einem Neustart oder wenn die App zwangsweise beendet wird, können wartende Benachrichtigungen und erneute Versuche verloren gehen.
- Werden mehrere verpasste Anrufe zu einer Benachrichtigung zusammengefasst („3 verpasste Anrufe“), wird nur der neueste verwendet.

## 14. Kontakt

Fragen, Fehlerberichte, Vorschläge und Übersetzungskorrekturen kannst du über [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose) einreichen. Wähle das passende Formular und fülle alle Felder aus. Du kannst auf Deutsch schreiben.

Issues sind öffentlich. Veröffentliche niemals Folgendes, sondern ersetze es durch `xxx`, auch in Screenshots: Bot-Token, App-Passwort, Privatchat-ID, E-Mail-Adressen, Telefonnummern, Kontaktnamen, Nachrichteninhalte.

Für alles, was du nicht öffentlich teilen kannst, nutze die E-Mail-Adresse in der [Datenschutzerklärung (auf Englisch)](https://textrix.github.io/missrelay-pub/privacy/).
