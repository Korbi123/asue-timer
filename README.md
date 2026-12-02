# ASÜ-Timer

Stoppuhr und Rechenhilfe für die Atemschutzüberwachung nach FwDV 7, als installierbare Web-App (PWA).

**App öffnen und installieren:** https://korbi123.github.io/asue-timer/

> ⚠️ **Wichtiger Hinweis**
> Maßgeblich ist allein die von der jeweiligen Wehrführung angeordnete Methode der Atemschutzüberwachung,
> in der Regel die Atemschutzüberwachungstafel. Der ASÜ-Timer ist ein privates Hilfsmittel und kein geprüftes
> oder freigegebenes Einsatzmittel. Abstürze, ein leerer Akku, verzögerte Alarme oder Rechenfehler lassen sich
> nicht ausschließen. Nutze die App deshalb nie als einzige Überwachung. Die Nutzung erfolgt auf eigene
> Verantwortung und ohne Gewähr.

## ☕ Coffeeware

Der ASÜ-Timer ist frei und quelloffen. Wenn er dir hilft und wir uns mal sehen: Ein Kaffee geht auf dich.
Kontrolliert oder eingefordert wird das nie, es ist ein Dankeschön mit Augenzwinkern.

## ✉️ Feedback

Feedback ist ausdrücklich erwünscht, auch wenn du die App einfach nur nutzt. Ein kurzes
„Wir nutzen den ASÜ-Timer in der Feuerwehr XY“ freut mich und zeigt, wo die App im Einsatz ist.

**FeuerwehrApps@korbi.site** – oder in der App unter *Einstellungen → Feedback senden*.

## Installieren

- **Android (Chrome):** Seite öffnen → *Einstellungen → App installieren* oder Browsermenü → *App installieren*.
- **iOS (Safari):** Seite öffnen → *Teilen* → *Zum Home-Bildschirm*.

Nach dem ersten Laden läuft die App vollständig offline.

## Bedienung in Kürze

1. **Neuer Einsatz** oder **Neue Übung**.
2. **Trupp anlegen**: Kennung, Namen, Gerät, Zeitmodus → **Anfangsdruck** von TF und TM eingeben
   (zum Beispiel im Fahrzeug beim Anlegen des Geräts) → *Anlegen*. Mit *Anlegen & starten* läuft der Trupp sofort.
3. **Start (Anschluss)** beim Losgehen. Die Druckeingabe ist hier optional: *Unverändert* übernimmt den Anfangsdruck,
   ein neu eingegebener Wert ersetzt ihn als Startdruck.
4. Bei ⅓ und ⅔ alarmiert die App, bis die Druckabfrage quittiert ist.
5. Jeder Wert ist korrigierbar (✎), jede Aktion 5 Sekunden lang rückgängig zu machen.

Beim ersten Start erscheint der Hinweis mit Bestätigung, danach bei jedem Start für 2 Sekunden eine Kurzfassung
(Tippen schließt sie sofort; bei einem laufenden Alarm entfällt sie). *Einstellungen → Hinweis erneut anzeigen*
zeigt den vollen Text.

## Rechenregeln

- **Startdruck** = Druck beim Anschluss, falls erfasst, sonst Druck beim Anlegen.
- **Zeiten** (⅓, ⅔, Ende, Verbrauch) laufen ab dem Anschluss.
- Erwartete Einsatzzeit: fester Wert, Atemluft ÷ Verbrauch oder Startdruck × l/bar ÷ Verbrauch (abgerundet).
- Rückzugsdruck: mit Ziel `max(2 × (Start − Ziel), Warnsignal)`, sonst Drittel-Regel `Start − (Start − Warnsignal) ÷ 3`.
- Verbrauch: Standardwert bis zur ersten Druckabfrage, danach gemessen seit Anschluss.

## Grenzen einer Web-App

- Zuverlässig alarmiert die App nur **im Vordergrund**. Solange ein Trupp läuft, hält sie den Bildschirm an.
  Im Hintergrund kommen Alarme als Benachrichtigung, das System kann sie aber verzögern.
- Der Alarmton läuft über die **Medienlautstärke**. Den Lautlos-Modus kann eine Web-App nicht übersteuern.
  Vor jedem Dienst *Einstellungen → Alarm testen*.
- Nach dem Öffnen braucht der Browser **einen Fingertipp**, bevor Ton möglich ist. Die Kopfleiste zeigt dann „🔇 Ton aktivieren“.
- Daten liegen nur im Browser-Speicher dieses Geräts. Wer die Website-Daten löscht, löscht auch Einsätze und Verlauf.

## Datenschutz

Die App speichert alle Eingaben (Einsätze, Namen, Drücke, Einstellungen) nur lokal auf dem jeweiligen Gerät.
Sie sendet keine Daten an den Autor oder an Dritte und nutzt keine Cookies, kein Tracking und keine Werbung.
Ausgeliefert wird sie über GitHub Pages; beim Laden verarbeitet GitHub technisch notwendige Zugriffsdaten wie die
IP-Adresse, siehe [Datenschutzerklärung von GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
Feedback per E-Mail ist freiwillig; Nachricht und Absenderadresse werden nur genutzt, um zu antworten und die App
zu verbessern. Verantwortlich: Korbinian Schraml, FeuerwehrApps@korbi.site.

## Lizenz

Copyright (C) 2026 Korbinian Schraml

Dieses Programm ist freie Software: Du darfst es unter den Bedingungen der **GNU Affero General Public License**,
Version 3 oder (nach deiner Wahl) jeder späteren Version, weitergeben und verändern. Wer es verändert und
weitergibt oder über ein Netzwerk anbietet, muss den Quellcode unter derselben Lizenz offenlegen.
Der vollständige Lizenztext steht in [`LICENSE`](LICENSE); rechtlich maßgeblich ist das englische Original.

Bitte erhalte bei jeder Weitergabe die Urheberhinweise und den Sicherheitshinweis oben.
Die Coffeeware-Bitte ist kein Teil der Lizenz.

## Für Entwickler

**Lokal testen:** `python3 -m http.server 8000`, dann `http://localhost:8000` öffnen
(localhost gilt als sicherer Kontext, der Service Worker funktioniert).

**Updates:** Versionsnummer in `sw.js` (`VERSION`) **und** in `js/core.js` (`APP_VERSION`) erhöhen und hochladen.
Die App zeigt „Neue Version verfügbar“ und aktualisiert erst auf Knopfdruck, nie mitten im Einsatz.

| Datei | Zweck |
|---|---|
| `index.html` | Einstieg |
| `js/core.js` | Rechenkern (reine Funktionen, Selbsttest) |
| `js/app.js` | Oberfläche, Dialoge, Speicherung, PWA-Anbindung |
| `css/app.css` | Gestaltung (Dunkel/Hell) |
| `sw.js` | Service Worker: Offline-Cache, Updates, Benachrichtigungs-Klick |
| `manifest.webmanifest` | App-Name, Icons, Startverhalten |
| `icons/` | App-Icons (inkl. maskable und Apple-Touch-Icon) |
| `LICENSE` | GNU AGPL 3.0 |
