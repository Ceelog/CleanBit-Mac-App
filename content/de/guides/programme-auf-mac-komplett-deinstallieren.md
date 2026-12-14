---
title: Programme auf dem Mac komplett deinstallieren (ohne Reste in ~/Library)
description: App in den Papierkorb ziehen reicht oft nicht: So deinstallieren Sie Programme auf dem Mac sauber per Finder, Terminal-Check & Sandbox-App ohne Datenverlust.
target_query: programme deinstallieren mac
category: Mac-Speicher
date: 2026-12-10
updated: 2026-12-14
alt_slug: how-to-uninstall-apps-on-mac-completely
alt_en: how-to-uninstall-apps-on-mac-completely
alt_ja: mac-uninstall-apps-completely
image: /assets/screens/en-uninstall.webp
ai_disclosure: Verfasst vom CleanBit-Entwickler mit KI-Unterstützung. Alle Speicher-Messwerte wurden auf einem realen Entwickler-Mac erhoben.
---

**Wenn Sie eine App unter macOS einfach aus dem Ordner „Programme“ in den Papierkorb ziehen, entfernen Sie nur das `.app`-Paket – Caches, Einstellungen, Sandbox-Container, Logs und `Application Support`-Daten bleiben in `~/Library` (und bei `.pkg`-Installern teils auch als System-Daemons in `/Library`) zurück.** Um Programme auf dem Mac wirklich komplett zu deinstallieren, beenden Sie die App zuerst vollständig, nutzen bei `.pkg`-Software den offiziellen Hersteller-Uninstaller, verschieben das `.app`-Paket in den Papierkorb und prüfen anschließend gezielt die zugehörigen Restordner in `~/Library` – oder lassen sich alle Reste visuell in einer Sandbox-App aus dem Mac App Store wie **CleanBit** anzeigen ([CleanBit im Mac App Store laden](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) – unbegrenztes Scannen und erste 2 Bereinigungen kostenlos), bei der persönliche App-Daten standardmäßig abgewählt bleiben und jeder entfernte Eintrag wiederherstellbar im Papierkorb landet.

Bei kleinen Alltags-Utilities hinterlässt das einfache Ziehen in den Papierkorb oft nur wenige Megabyte und ist unkritisch. Wirklich spürbar wird App-Ballast dagegen bei Electron-Apps, Kreativ-Suiten, IDEs, Browsern, Messengern, Spielen und KI-Coding-Tools: Deren Ordner unter `~/Library/Application Support` oder `~/Library/Caches` belegen nicht selten **2 bis über 10 GB**, lange nachdem die eigentliche App entfernt wurde.

> [!TIP]
> **Erst nachsehen, nichts blind löschen:** Möchten Sie ohne Installation prüfen, wohin Ihr Mac-Speicher geflossen ist? Unser kostenloser, zu 100 % schreibgeschützter [Mac Speicher-Check-Befehlsgenerator](/tools/disk-check/) erzeugt sichere Terminal-Prüfbefehle (null Löschbefehle). Oder prüfen Sie installierte Apps samt verwaisten Resten visuell mit **[CleanBit im Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

## Warum „In den Papierkorb legen“ beim Mac App-Reste zurücklässt

macOS trennt das ausführbare Programm-Paket strikt von den Daten, die eine App im Betrieb erzeugt. Das Löschen von `/Applications/Beispiel.app` entfernt lediglich das Bundle selbst, während die zugehörigen Dateien über Ihre persönliche Library (`~/Library`) verteilt bleiben – und bei Programmen mit `.pkg`-Installer vereinzelt auch im systemweiten Ordner `/Library`:

| Speicherort | Was dort liegt | Risiko beim Entfernen | Können App-Store-Sandbox-Uninstaller das prüfen? |
|---|---|---|---|
| `~/Library/Caches/` | Wiederaufbaubare Web-Daten, Vorschaubilder, Update-Downloads (z. B. `.ShipIt`) | **Niedrig** (baut sich bei Neuinstallation neu auf; App vorher beenden) | **Ja** |
| `~/Library/Logs/` | Diagnose- und Absturzprotokolle | **Niedrig** | **Ja** |
| `~/Library/Application Support/` | App-Datenbanken, Plug-ins, Electron-Caches, lokale Projekte oder Modelle | **Mittel–Hoch** (kann lokale Profile, Projekte oder Einstellungen enthalten – vorher prüfen) | **Ja** (im freigegebenen Benutzerordner) |
| `~/Library/Containers/` & `~/Library/Group Containers/` | Sandbox-App-Daten und geteilte App-Group-Daten (`<TeamID>.<BundleID>`) | **Mittel–Hoch** (enthält Nutzerdaten; Group Containers können Begleit-Apps versorgen) | **Ja** (optional mit Festplattenvollzugriff) |
| `~/Library/Preferences/` (& `ByHost/`) | `.plist`-Einstellungsdateien | **Niedrig–Mittel** (setzt Einstellungen bei Neuinstallation zurück) | **Ja** |
| `~/Library/Saved Application State/` | Gespeicherte Fensterpositionen (`.savedState`) | **Niedrig** | **Ja** |
| `~/Library/HTTPStorages/`, `WebKit/`, `Cookies/` | App-eigener Web-Speicher und Sitzungs-Cookies | **Mittel** (meldet Sie bei Neuinstallation ab) | **Ja** |
| `~/Library/LaunchAgents/` & `~/Library/Application Scripts/` | Benutzer-Anmeldehelfer und App-Skripte | **Mittel** (exakte Bundle-ID prüfen; aktive Begleit-Apps nicht antasten) | **Ja** |
| `/Library/LaunchDaemons/`, `/Library/Application Support/`, `/Library/Extensions/` | Systemweite Root-Hilfsdienste, VPNs, Treiber, Lizenzdienste | **Hoch** (erfordert Admin-Passwort oder Hersteller-Uninstaller) | **Nein** (strikt außerhalb der Apple App Sandbox) |

## Reale Messwerte von einem Entwickler-Mac

Wie viel Platz App-Daten und Caches außerhalb von `/Applications` beanspruchen können, zeigen schreibgeschützte Messungen auf **einem realen Entwickler-Mac** (getrennt nach `du`-Gesamtgrößen und CleanBit-Scan-Engine – beachten Sie, dass `du` die Gesamtbelegung misst und nicht pauschal als löschbar gilt):

- **Einzelne App-Support- & Tool-Ordner (`du`-Gesamtbelegung):** Allein **5,9 GB** im `~/Library/Application Support`-Ordner von VS Code, **4,8 GB** in `~/.codex`, **1,5 GB** in `~/.claude` und **983 MB** in `~/.local/share/claude` (hinzu kommen **17,7 GB** in `~/.cache/huggingface` für lokale Modelle).
- **CleanBit Scan-Engine (schreibgeschützter Probelauf):** Entdeckte **160,57 GB** über eingebaute Regeln und stufte **93,25 GB** in 9,8 Sekunden als sicher bereinigbar ein – darunter **6,6 GB** über 74 Benutzer-`App Caches` (`~/Library/Caches`), **4,92 GB** Chrome-Disk-Cache, **25,89 GB** Xcode `DerivedData`, **40,21 GB** `iOS DeviceSupport` (**25,9 GB** bereinigbar, die 2 neuesten bleiben gesperrt) sowie **34,09 GB** Caches in Simulatoren (**27,06 GB** bereinigbar).

Auch auf einem normalen Arbeits- oder Uni-Mac reichen zwei oder drei alte Electron-Apps, Messenger oder Kreativ-Programme in `~/Library/Application Support` und `~/Library/Caches`, um unbemerkt 10 bis 30 GB im grauen Balken **Systemdaten** zu binden.

## Teil 1: Programme auf dem Mac ohne Terminal komplett deinstallieren (Finder-Schritte)

Wenn Sie das Terminal nicht nutzen möchten, arbeiten Sie diese vier Schritte im Finder der Reihe nach ab. Für normale Drag-and-Drop-Programme ist kein Administrator-Passwort erforderlich.

### Schritt 1: Programm vollständig beenden (inklusive Menüleisten-Helfer)

1. Drücken Sie `Command + Q`, solange das Programm aktiv ist, oder klicken Sie mit der rechten Maustaste auf das Dock-Symbol → **Beenden**.
2. Prüfen Sie die **Menüleiste** oben rechts auf kleine Begleit-Symbole desselben Programms und beenden Sie diese ebenfalls.
3. Meldet macOS beim Löschen, das Objekt sei noch geöffnet, öffnen Sie die **Aktivitätsanzeige** (über Spotlight), suchen den Programmnamen, markieren den Prozess und klicken oben auf das Stopp-Symbol (`X`) → **Beenden**.

### Schritt 2: Zuerst nach einem eingebauten Hersteller-Uninstaller suchen

Prüfen Sie vor dem manuellen Löschen immer, ob das Programm einen eigenen Uninstaller mitbringt – besonders wenn bei der Installation ein `.pkg`-Paket Ihr Mac-Passwort abgefragt hat (typisch für Adobe Creative Cloud, Microsoft Office, Docker Desktop, VPN-Clients, Audio-/Druckertreiber oder Sicherheits-Suiten):

- Schauen Sie unter **Finder → Programme** nach einem Unterordner mit dem Programmnamen und einer App wie `Uninstall <Programm>`, oder öffnen Sie das ursprüngliche `.dmg`-Installationspaket.
- Offizielle Hersteller-Uninstaller melden auch **systemweite `/Library/LaunchDaemons` und Systemerweiterungen** sauber ab, die weder der Papierkorb noch eine Sandbox-App anfassen dürfen.

### Schritt 3: Das `.app`-Paket entfernen

- **Programme aus dem Web:** Öffnen Sie **Finder → Programme**, markieren Sie die `.app`-Datei und drücken Sie `Command + Rückschritt` (oder ziehen Sie sie in den **Papierkorb**).
- **Programme aus dem Mac App Store:** Öffnen Sie das **Launchpad**, halten Sie ein Symbol gedrückt, bis die Symbole wackeln, und klicken Sie auf das `X` neben der App – oder verschieben Sie die App aus `/Applications` in den **Papierkorb** (macOS fragt nach Passwort oder Touch ID).
- **Installationen per Homebrew Cask (falls genutzt):** Führen Sie im Terminal `brew uninstall --cask <app-name>` aus, damit Homebrew synchron bleibt.

### Schritt 4: Zugehörige Reste in `~/Library` sicher im Finder prüfen

1. Öffnen Sie den **Finder**, drücken Sie `Shift + Command + G` („Gehe zum Ordner“) und fügen Sie `~/Library` ein (die Tilde `~` ist wichtig – sie öffnet Ihre persönliche Benutzer-Library statt des Systemordners `/Library`).
2. Kontrollieren Sie zuerst diese vier Ordner – hier liegen über 90 % aller App-Reste:
   - `~/Library/Application Support`
   - `~/Library/Caches`
   - `~/Library/Containers`
   - `~/Library/Preferences`
3. Wechseln Sie mit `Command + 2` in die Listenansicht, drücken Sie `Command + J` und aktivieren Sie **Alle Größen berechnen**, damit große Restordner sofort auffallen.
4. Markieren Sie **ausschließlich** Dateien oder Ordner, deren Name oder Reverse-DNS-Bundle-ID (z. B. `com.hersteller.programmname`) eindeutig zur gerade gelöschten App gehört, und verschieben Sie sie mit `Command + Rückschritt` in den **Papierkorb**.

> [!WARNING]
> **Was Sie in `~/Library` NICHT löschen sollten:**
> - **Niemals `com.apple.*`-Ordner** oder macOS-Systemordner (`CloudKit`, `FontRegistry`, `Keychains`, `Mobile Documents`) entfernen.
> - **Keine gemeinsamen Hersteller-Ordner** (z. B. `Adobe`, `Microsoft`, `Google`, `JetBrains`) löschen, solange Sie andere Programme desselben Anbieters weiter nutzen.
> - **Achtung bei parallelen Kanälen** (etwa Chrome + Chrome Canary, VS Code + VS Code Insiders oder Beta neben Stable): Sie teilen sich oft Konfigurationsdaten oder sehr ähnliche Ordnernamen.
> - **Papierkorb nicht sofort leeren:** Nutzen Sie Ihren Mac einen Tag lang normal weiter. Vermissen Sie danach keine Einstellung, leeren Sie den Papierkorb – andernfalls genügt ein Rechtsklick im Papierkorb → **Zurücklegen**.

## Teil 2: Schreibgeschützter Terminal-Check für exakte Bundle-IDs & Reste

Wenn Sie das Terminal nutzen und vor dem Löschen jede zugehörige Datei eindeutig zuordnen möchten, lesen Sie die exakte `CFBundleIdentifier` aus, **bevor** Sie das `.app`-Paket in den Papierkorb verschieben – alle folgenden Befehle sind zu 100 % schreibgeschützt:

```bash
# 1. Exakte Bundle-ID auslesen, BEVOR die App entfernt wird (schreibgeschützt)
mdls -name kMDItemCFBundleIdentifier -raw "/Applications/Beispiel.app" && echo ""

# 2. Benutzer-Library nach passenden Ordnern/Dateien durchsuchen (Bundle-ID ersetzen, schreibgeschützt)
find ~/Library -maxdepth 2 -iname "*com.hersteller.beispiel*" 2>/dev/null

# 3. Prüfen, ob Benutzer- oder System-Startdienste auf die App verweisen (schreibgeschützt)
ls -la ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons 2>/dev/null | grep -i "beispiel"
```

Taucht in Schritt 3 ein Treffer unter `/Library/LaunchDaemons` (ohne `~`) auf, handelt es sich um einen systemweiten Hintergrunddienst – nutzen Sie in diesem Fall den offiziellen Hersteller-Uninstaller (oder `launchctl bootout` gemäß Hersteller-Anleitung), statt die `.plist`-Datei blind zu löschen.

Wenn der graue Balken **Systemdaten** auch nach dem Entfernen alter Programme sehr groß bleibt, helfen unsere deutschen Anleitungen [Mac Systemdaten bereinigen & Cache sicher leeren (2026)](/de/guides/mac-systemdaten-und-cache-sicher-loeschen/) sowie der englische Guide zu [`~/Library/Caches`](/guides/is-it-safe-to-delete-library-caches-mac/).

## Teil 3: Programme und verwaiste App-Reste visuell mit CleanBit entfernen

Ich bin der Entwickler von **CleanBit: Disk Space Cleaner** (v1.0.2, macOS 15+, 9 Oberflächensprachen inkl. Deutsch), einer nativen SwiftUI-App ausschließlich im **Mac App Store** innerhalb von Apples **App Sandbox** – ohne Root-Passwort und ohne dauerhaften Hintergrund-Helper.

CleanBit deckt sowohl **gezielte Deinstallationen** (über den Tab **App-Uninstaller**) als auch **verwaiste Reste** bereits früher gelöschter Programme (über den **Smart Scan**) ab:

![CleanBit App-Uninstaller zeigt App-Paket, Caches und abgewählte persönliche Daten vor dem Verschieben in den Papierkorb](/assets/screens/en-uninstall.webp "CleanBit trennt löschbare Caches von persönlichen App-Daten und verschiebt jeden entfernten Eintrag in den Papierkorb.")

1. **Zugehörige Dateien präzise einsehen:** Öffnen Sie in CleanBit den **App-Uninstaller** (Zugriff auf `/Applications` gewähren Sie erst bei Bedarf über den normalen macOS-Öffnen-Dialog). Wählen Sie eine App aus, um das `.app`-Paket samt zugehöriger Reste an 12 `~/Library`-Orten zu sehen – `Caches`, `Logs`, `Application Support`, `Preferences` (inkl. exakter `ByHost`-UUID-Dateien), `Saved Application State`, `HTTPStorages`, `WebKit`, `Cookies`, `LaunchAgents`, `Application Scripts`, `Containers` und `Group Containers`.
2. **Schutz gegen Fehlzuordnungen und gemeinsame App-Familien:** CleanBit gleicht streng über die exakte Reverse-DNS-Bundle-ID, 10-stellige Team-ID-Group-Containers sowie exakte Namensvarianten ab (und schließt über 50 generische Begriffe wie `code`, `sync`, `helper`, `cache`, `google` oder `adobe` aus). Ist eine weitere Kopie, ein Begleitprodukt oder ein Beta-/Canary-Kanal derselben Familie installiert, bleiben gemeinsame Daten automatisch geschützt. Seit **v1.0.2** ignoriert die Reste-Erkennung zudem `.app`-benannte Installer-Aliase und verhindert, dass ein einzelnes unlesbares oder auf einer abgesteckten externen Festplatte liegendes `.app`-Paket die Reste unbeteiligter Apps blockiert.
3. **Persönliche Daten bleiben abgewählt – und alles geht in den Papierkorb:** Caches und Logs sind vorausgewählt, während **Preferences, Application Support, Containers, Group Containers, Saved State, Cookies, WebKit und LaunchAgents standardmäßig abgewählt bleiben**, damit Sie bewusst zustimmen. Jeder Eintrag aus dem App-Uninstaller – ebenso wie jede verwaiste Reste-Regel im Smart Scan – **wandert immer in den Papierkorb** (niemals endgültig gelöscht), sodass Sie ihn bei Bedarf per **Zurücklegen** wiederherstellen können.
4. **App schon vor Wochen gelöscht?** Starten Sie den **Smart Scan** und prüfen Sie die Regeln für **Deinstallierte Apps** (*Uninstalled App Data*, *Containers*, *Preferences*, *Network Storage* und *Web Data*). Sie liegen in der Stufe **Prüfen** (nie vorausgewählt) und landen erst nach Ihrer Bestätigung im Papierkorb.

**Preise:** Unbegrenztes Scannen, Speicheranalyse, Große Dateien, Duplikat-Suche und Inspektion im App-Uninstaller – plus Ihre **ersten 2 Bereinigungen** – sind im Mac App Store **kostenlos**. Unbegrenzte weitere Bereinigungen sind optional für **$4,99/Monat**, **$19,99/Jahr** oder als **Lifetime-Einmalkauf ($29,99)** verfügbar (US-Referenzpreise; exakte Euro-Beträge zeigt der deutsche Mac App Store vor dem Kauf an).

> [!NOTE]
> **Ehrliche Sandbox-Grenzen – was CleanBit entfernt (und was bewusst nicht):**
> - **Apple-eigene Programme, Mac-App-Store-Apps (inkl. iPhone-/iPad-Apps) und CleanBit selbst:** CleanBit schützt deren `.app`-Pakete vor dem Löschen. Entfernen Sie Mac-App-Store-Apps wie gewohnt über Finder oder Launchpad; zugehörige Caches und Benutzer-Library-Reste kann CleanBit dennoch prüfen (mit optionalem **Festplattenvollzugriff** auch `~/Library/Containers` anderer Apps).
> - **Systemweite Root-Dateien (`/Library/LaunchDaemons`, `/Library/Extensions`, `/Library/Application Support`):** Da CleanBit ohne Root-Rechte in Apples App Sandbox läuft, entfernt die App keine systemweiten Daemons oder Erweiterungen. Nutzen Sie für `.pkg`-Software mit Root-Diensten stets den offiziellen Hersteller-Uninstaller.

**[CleanBit im Mac App Store laden →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Weiterführende Guides & Vergleiche

- Mac-Cleaner im App Store mit Einmalkauf und App Sandbox direkt vergleichen? Lesen Sie **[Beste Cleaner-App für Mac (2026): Mac App Store, App Sandbox & Einmalkauf im Vergleich](/de/guides/beste-cleaner-app-mac-app-store/)** oder besuchen Sie die [CleanBit-Startseite auf Deutsch](/de/).
- Nach dem Deinstallieren noch immer viele graue Systemdaten? Weiter zu **[Mac Systemdaten bereinigen & Cache sicher leeren (2026)](/de/guides/mac-systemdaten-und-cache-sicher-loeschen/)** oder direkt zum schreibgeschützten [Mac Speicher-Check-Befehlsgenerator](/tools/disk-check/).
- Englische & japanische Versionen und weitere Vergleiche: [How to Uninstall Apps on a Mac Completely (Englisch)](/guides/how-to-uninstall-apps-on-mac-completely/), [Mac・MacBook アプリの完全な消し方・アンインストール方法（Japanisch）](/ja/guides/mac-uninstall-apps-completely/) und [Best Free Mac Cleaners (2026)](/guides/best-free-mac-cleaners/) (vergleicht unter anderem **AppCleaner** und **Pearcleaner** mit CleanBit).

## Häufige Fragen (FAQ)

### Reicht es auf dem Mac, ein Programm in den Papierkorb zu ziehen?
Für sehr kleine Apps oft ja, für größere Programme meist nicht. Das Verschieben von `/Applications/Programm.app` in den Papierkorb löscht nur das Programm-Paket selbst. Begleitdaten wie `~/Library/Caches`, `~/Library/Application Support`, `~/Library/Containers`, `~/Library/Preferences`, Logs und Anmelde-Agenten bleiben auf dem Mac zurück, bis Sie sie manuell entfernen, den Hersteller-Uninstaller nutzen oder einen App-Uninstaller einsetzen.

### Wo speichert macOS Reste deinstallierter Programme?
Bei den meisten Apps liegen die Reste in Ihrer persönlichen Benutzer-Library (`~/Library`): vor allem in `~/Library/Application Support`, `~/Library/Caches`, `~/Library/Containers`, `~/Library/Group Containers`, `~/Library/Preferences` (samt `ByHost`), `~/Library/Saved Application State`, `~/Library/Logs`, `~/Library/HTTPStorages`, `~/Library/WebKit` und `~/Library/LaunchAgents`. Programme aus `.pkg`-Installern können zusätzlich systemweite Dienste in `/Library/LaunchDaemons` oder `/Library/Application Support` ablegen.

### Darf ich Ordner in `~/Library/Application Support` einfach löschen?
Nur dann, wenn Sie sicher sind, dass der Ordner ausschließlich zu einer bereits deinstallierten App gehört und Sie keine lokalen Projekte, Profile oder Einstellungen mehr benötigen. Löschen Sie niemals Ordner laufender oder genutzter Programme, Apple-Ordner (`com.apple.*`) oder gemeinsame Hersteller-Ordner (wie `Adobe` oder `Microsoft`), solange weitere Programme desselben Anbieters installiert sind. Verschieben Sie Ordner immer zuerst in den Papierkorb, um sie bei Bedarf per **Zurücklegen** wiederherzustellen.

### Warum kann ein Sandbox-Uninstaller aus dem Mac App Store keine System-Daemons oder App-Store-Apps löschen?
Apples **App Sandbox** verhindert bewusst, dass Mac-App-Store-Apps Root-Rechte anfordern oder geschützte Systemverzeichnisse unter `/Library` verändern; zudem schützen Tools wie CleanBit Apple- und Mac-App-Store-`.app`-Pakete vor automatischem Löschen. Bei normalen Drittanbieter-Apps verschiebt ein Sandbox-Uninstaller das `.app`-Paket und die Benutzer-Reste in `~/Library` sicher in den Papierkorb; bei `.pkg`-Programmen mit Root-Daemons oder Treibern bleibt der offizielle Hersteller-Uninstaller der sicherste Weg.

### Wie finde ich Reste von Programmen, die ich schon vor Monaten gelöscht habe?
Sie können in `~/Library/Application Support`, `~/Library/Caches`, `~/Library/Containers` und `~/Library/Preferences` per Finder (`Shift + Command + G`, Listenansicht + **Alle Größen berechnen**) nach eindeutig verwaisten Ordnern suchen – oder den **CleanBit Smart Scan** ausführen, der verwaiste Reste in der Stufe **Prüfen** auflistet (nie vorausgewählt; erst nach Ihrer Bestätigung in den Papierkorb verschoben).

### Mac-App-Store-Uninstaller oder kostenloses Einzeltool wie AppCleaner oder Pearcleaner?
Wenn Sie ausschließlich ein kostenloses Einzelwerkzeug außerhalb des Mac App Store suchen, sind **AppCleaner** (Freeware, Fokus auf Drag-and-Drop-Deinstallation) und **Pearcleaner** (Open Source, erkennt auch verwaiste Dateien und Homebrew-Apps) bewährte Optionen. Wenn Sie dagegen eine **Mac-App-Store-Sandbox-App** ohne Root-Helper bevorzugen, die App-Deinstallation mit Alltags-Cache-Bereinigung, visueller Speicheranalyse, Duplikat-Suche sowie Entwickler- und KI-Coding-Regeln vereint (mit 2 Gratis-Bereinigungen und Einmalkauf-Option), ist **CleanBit** genau dafür gebaut.
