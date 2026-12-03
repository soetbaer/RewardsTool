<p align="center"><img src="web/logo.svg" alt="RewardsTool" width="360"></p>

<p align="center">
  Sammelt jeden Tag automatisch deine <b>Microsoft-Rewards-Punkte</b>, damit du nicht selbst klicken musst.<br>
  <a href="https://github.com/soetbaer/RewardsTool/releases/latest"><img src="https://img.shields.io/github/v/release/soetbaer/RewardsTool?label=Version&color=0f6cbd" alt="Aktuelle Version"></a>
  <img src="https://img.shields.io/badge/Windows%20%7C%20Linux-lightgrey" alt="Windows und Linux">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/soetbaer/RewardsTool?color=lightgrey" alt="Lizenz"></a>
</p>

Das Tool erledigt für dich:

| Aufgabe | Punkte pro Tag (ungefähr) |
|---|---|
| Tägliche Bing-Suchen am PC | bis zu 120 |
| Die 3 Kacheln „Tägliche Aktionen“ | ca. 30 |
| „Auf Bing erkunden“ (Suchen zu vorgegebenen Themen) | ca. 30 |
| „Weiter verdienen“ (weitere Kacheln, Quizze) | unterschiedlich |
| „Visuelle Suche“ (eine Bing-Suche mit einem Bild) | 5, am 7. Tag in Folge 100 |
| Events und Extra-Aktivitäten (z. B. die Halloween-Aufgaben), auch über mehrere Tage | unterschiedlich, oft 50 und mehr |
| Bonuspunkte unter **„Bereit zum Anfordern“** beanspruchen | sonst verfallen sie nach einem Monat |

**Nicht** abgedeckt: Punkte, die es nur in der **Bing-App auf dem Handy** gibt (z. B. Nachrichten lesen).

### Funktionen

- 🕗 **Läuft täglich von selbst** – zur Uhrzeit deiner Wahl (Windows-Aufgabenplanung oder Linux-Server)
- 🖥️ **Webinterface** – Punktestand, offene Aufgaben, Live-Protokoll und Verlauf; auch auf dem Handy
- 🔑 **Microsoft-Anmeldung im Browser** – ohne Bildschirm am Server, dein Passwort wird nie gespeichert
- 🔄 **Automatische Updates** – neue Versionen werden angezeigt und per Knopfdruck installiert, auf Wunsch
  ganz automatisch *(ab Version 1.1.0)*
- ⚙️ **Einstellungen** – Uhrzeit des täglichen Laufs, Update-Modus, Hell/Dunkel, Passwort ändern
- 🌙 **Dunkelmodus** – automatisch nach Geräteeinstellung oder fest eingestellt
- ☕ **Kostenlos** – wer mag, kann die Weiterentwicklung freiwillig [auf Ko-fi unterstützen](#rewardstool-unterstützen)

---

## ⚠️ Bitte zuerst lesen

- **Microsoft erlaubt das automatische Sammeln nicht.** Es verstößt gegen die Microsoft-Rewards-Bedingungen.
  Microsoft kann gesammelte Punkte streichen oder dein Rewards-Konto sperren. **Du nutzt das Tool auf eigenes Risiko.**
- Dein **Microsoft-Passwort wird nie gespeichert.** Du meldest dich einmal selbst an; gespeichert wird nur die
  Anmeldung (wie „angemeldet bleiben“ im Browser) im Ordner `profile`.
- **Gib den Ordner `profile` niemals weiter** – wer ihn hat, ist in deinem Microsoft-Konto angemeldet.
  Dasselbe gilt für die Ordner `data`, `logs` und `debug` und eine Datei `session.json`.

---

## Download

Die aktuelle Version gibt es auf der **[Releases-Seite](https://github.com/soetbaer/RewardsTool/releases/latest)**:
dort unter „Assets“ die Datei **`RewardsTool-….zip`** herunterladen (nicht „Source code“).

---

## So sieht es aus

Das **Webinterface** zeigt Punktestand, Suchfortschritt, offene Aufgaben und alle bisherigen Läufe –
und lässt dich Läufe starten und dich bei Microsoft anmelden, alles im Browser.
*(Screenshots mit Beispieldaten.)*

![Übersicht: Punktestand, PC-Suche, offene Aufgaben und Verlauf](docs/screenshots/uebersicht.png)

<table>
  <tr>
    <td width="68%"><img src="docs/screenshots/laufender-lauf.png" alt="Laufender Lauf mit Live-Protokoll"><br><sub><b>Laufender Lauf</b> mit Live-Protokoll</sub></td>
    <td width="32%"><img src="docs/screenshots/handy.png" alt="Ansicht auf dem Handy"><br><sub><b>Auf dem Handy</b></sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/einstellungen.png" alt="Einstellungen"><br><sub><b>Einstellungen:</b> Uhrzeit, Updates, Darstellung, Passwort</sub></td>
    <td width="50%"><img src="docs/screenshots/dunkel.png" alt="Dunkelmodus"><br><sub><b>Dunkelmodus</b></sub></td>
  </tr>
</table>

![Hinweis auf eine neue Version im Webinterface](docs/screenshots/update.png)
<sub><b>Updates:</b> Neue Versionen erscheinen oben im Webinterface – „Jetzt aktualisieren“ genügt.</sub>

![Microsoft-Anmeldung direkt im Webinterface](docs/screenshots/microsoft-anmeldung.png)
<sub><b>Microsoft-Anmeldung im Webinterface:</b> Live-Bild des Browsers – hineinklicken und tippen wie gewohnt.</sub>

---

## Welche Variante passt zu dir?

| | **A: Windows-PC** | **B: Linux-Server** (z. B. Heimserver, Raspberry Pi 64-Bit) |
|---|---|---|
| Geeignet für | alle, die nur einen PC haben | alle, die einen Rechner haben, der immer läuft |
| Läuft automatisch | nur wenn der PC an ist und du angemeldet bist | jeden Tag, auch wenn dein PC aus ist |
| Bedienung | Webinterface im Browser (Desktop-Verknüpfung) | Webinterface im Browser |
| Einrichtung | Doppelklick auf `Setup.bat` | einmalig ein paar Befehle eintippen |

---

## Variante A: Windows-PC

Du brauchst nur **eine Datei**: `Setup.bat`. Sie installiert alles Nötige – auch Python, falls es fehlt.

> **Schnellstart:** Statt Schritt 1 und 2 geht es auch mit einem einzigen Befehl. **Windows-Taste** drücken,
> `PowerShell` tippen, **Enter**, dann diese Zeile einfügen (Rechtsklick) und **Enter** drücken:
> ```
> $ProgressPreference='SilentlyContinue'; [Net.ServicePointManager]::SecurityProtocol='Tls12'; $z="$env:TEMP\RewardsTool.zip"; iwr https://github.com/soetbaer/RewardsTool/releases/latest/download/RewardsTool.zip -OutFile $z -UseBasicParsing; Expand-Archive $z $HOME -Force; del $z; & "$HOME\RewardsTool\Setup.bat"
> ```
> Das lädt die aktuelle Version von GitHub, entpackt sie nach `C:\Users\<Name>\RewardsTool` und startet
> `Setup.bat`. Weiter geht es mit der Tabelle unter Schritt 2.

### Schritt 1 – RewardsTool entpacken

1. Speichere die ZIP-Datei (z. B. `RewardsTool-1.1.0.zip`).
2. Rechtsklick darauf → **„Alle extrahieren …“** → als Ziel z. B. `C:\RewardsTool` wählen → **„Extrahieren“**.

### Schritt 2 – Doppelklick auf `Setup.bat`

Im entpackten Ordner liegt **`Setup.bat`**. Doppelklick darauf.

> Falls Windows „Der Computer wurde durch Windows geschützt“ meldet:
> auf **„Weitere Informationen“** und dann **„Trotzdem ausführen“** klicken.

Ein blaues bzw. schwarzes Fenster führt dich durch die Einrichtung. Es fragt nur wenige Dinge – im Zweifel
einfach **Enter** drücken, dann wird die empfohlene Einstellung genommen:

| Was passiert | Was du tun musst |
|---|---|
| Hinweis zum Risiko | Mit **Enter** bestätigen |
| Python wird geprüft und bei Bedarf **automatisch installiert** | nichts – warten (1–3 Minuten) |
| Programmpakete werden installiert | nichts – warten (1–3 Minuten) |
| **Microsoft-Anmeldung:** ein Browserfenster mit zwei Tabs öffnet sich | Tab 1: mit deinem Microsoft-Konto anmelden („Angemeldet bleiben?“ → **Ja**). Tab 2 (bing.com): oben rechts ebenfalls anmelden. Dann zurück ins Setup-Fenster und **Enter** drücken. |
| Frage nach der **Uhrzeit** für den täglichen Lauf | z. B. `09:00` eintippen oder einfach **Enter** |
| Frage nach einem **Passwort für das Webinterface** | Ein Passwort ausdenken (mind. 8 Zeichen) und zweimal eintippen – die Eingabe bleibt unsichtbar |
| Frage „Webinterface automatisch mit Windows starten?“ | **Enter** (= Ja) |
| „Fertig!“ – dein Browser öffnet das Webinterface | Mit dem eben festgelegten Passwort anmelden |

Das war's. Auf deinem Desktop liegt jetzt die Verknüpfung **„RewardsTool“** – darüber öffnest du jederzeit das
[Webinterface](#das-webinterface), siehst deine Punkte und kannst einen Lauf starten.

### Gut zu wissen

- Das Tool läuft ab jetzt **jeden Tag zur gewählten Uhrzeit** – wenn der PC an ist und du angemeldet bist.
  War der PC zu der Zeit aus, wird der Lauf beim nächsten Anmelden nachgeholt.
- Während eines Laufs erscheint ein **Browserfenster**, das von alleine sucht und klickt.
  **Nicht schließen und nicht hineinklicken** – nach 10–20 Minuten schließt es sich selbst.
- **Setup.bat erneut ausführen** ist harmlos: So reparierst oder aktualisierst du die Installation.
  Deine Anmeldung bleibt erhalten.
- Webinterface startet nicht automatisch? Doppelklick auf `windows\Webinterface-starten.bat`.

---

## Variante B: Linux-Server

Voraussetzungen: **Debian oder Ubuntu** (oder ein Abkömmling wie Raspberry Pi OS **64-Bit**), Internet, ein
Benutzer mit `sudo`-Rechten. Ein Bildschirm am Server ist **nicht** nötig.

### Schritt 1 – Herunterladen und installieren (einmalig, ca. 5–10 Minuten)

Am Server anmelden (z. B. mit PuTTY) und diese Befehle eintippen. Sie laden die aktuelle Version direkt von
GitHub – du musst vorher nichts herunterladen oder auf den Server kopieren. Die Uhrzeit am Ende ist die tägliche Startzeit:

```
cd ~
sudo apt-get install -y curl unzip
curl -fLO https://github.com/soetbaer/RewardsTool/releases/latest/download/RewardsTool.zip
unzip RewardsTool.zip && rm RewardsTool.zip
cd RewardsTool
bash deploy/install.sh 08:00
```

Zwischendurch wird ggf. dein Passwort für `sudo` abgefragt. Gegen Ende legst du ein **Passwort für das
Webinterface** fest (mind. 8 Zeichen, zweimal eintippen, die Eingabe bleibt unsichtbar). Am Ende steht die Adresse des Webinterfaces, z. B.
`Webinterface: http://192.168.178.20:3333`.

Tipp: Stelle die Zeitzone richtig ein, damit „08:00“ auch 8 Uhr deutscher Zeit ist:

```
sudo timedatectl set-timezone Europe/Berlin
```

### Schritt 2 – Webinterface öffnen und anmelden

1. Öffne die angezeigte Adresse (z. B. `http://192.168.178.20:3333`) im Browser an deinem PC oder Handy.
2. Melde dich mit dem **Passwort für das Webinterface** an, das du am Ende von `install.sh` festgelegt hast.
3. Klicke auf **„Microsoft-Anmeldung“** und melde dich an (siehe unten).

Ab jetzt läuft alles automatisch. Den Server musst du nicht mehr per PuTTY anfassen.

---

## Das Webinterface

Das Passwort für das Webinterface legst du bei der Einrichtung fest (`Setup.bat` bzw. `install.sh`). Im Browser
geht das nur am Rechner selbst – so kann dir niemand im Heimnetz zuvorkommen.

**Oben:** Punktestand (mit Punkten, die bereit zum Anfordern sind), Fortschritt der PC-Suche, dein in Rewards
gesetztes **Ziel** mit Fortschritt und Prognose („Noch X Tage bis zum Ziel“ bzw. bis x2, x3 …), letzter Lauf, nächster geplanter Lauf.
Rechts oben zeigt ein Schild, ob das Tool **„Bereit“** ist oder gerade arbeitet. Neben dem Logo führt der kleine Knopf **„Unterstützen“**
zur freiwilligen Ko-fi-Seite.

**Knöpfe:**

| Knopf | Was passiert |
|---|---|
| **Lauf starten** | Sammelt sofort Punkte. Darunter erscheinen der aktuelle Schritt und das Protokoll live; Punktestand, PC-Suche und offene Aufgaben werden während des Laufs aktualisiert. Mit **„Abbrechen“** lässt sich ein Lauf (auch ein Timer-Lauf) beenden. |
| **Status aktualisieren** | Holt den aktuellen Punktestand und die offenen Aufgaben (dauert ca. 20 Sekunden). |
| **Microsoft-Anmeldung** | Zum (erneuten) Anmelden bei Microsoft. |

**Darunter:** die Bereiche *Tägliche Aktionen*, *Auf Bing erkunden*, *Weiter verdienen* und *Visuelle Suche* – mit allem,
was noch offen ist. Ganz unten der **Verlauf** aller Läufe; mit **„Log“** siehst du das Protokoll eines Laufs.
Im Fuß der Seite steht die installierte Version.

**Einstellungen** (Zahnrad oben rechts):

| Einstellung | Was sie bewirkt |
|---|---|
| **Darstellung** | Automatisch (wie dein Gerät), Hell oder Dunkel |
| **Täglicher Lauf** | Mit dem Schieberegler an (grün) oder aus (rot) schalten, z. B. im Urlaub. Der Regler steht auch auf der Startseite. Außerdem die Uhrzeit ändern. |
| **Updates** | *Manuell* (Standard): neue Versionen werden angezeigt, du installierst per Knopfdruck. *Automatisch*: wird installiert, sobald kein Lauf aktiv ist. |
| **Passwort ändern** | Neues Passwort fürs Webinterface; andere Geräte werden abgemeldet |
| **RewardsTool unterstützen** | Link zur freiwilligen Unterstützung auf Ko-fi |

### Bei Microsoft anmelden über das Webinterface

1. **„Microsoft-Anmeldung“** klicken. Nach ein paar Sekunden siehst du ein **Live-Bild** des Browsers auf dem Server.
2. **In das Bild klicken** (z. B. ins E-Mail-Feld) und ganz normal **tippen**. Das Bild aktualisiert sich etwa jede Sekunde.
3. Passwort aus einem Passwort-Manager? Unten ins Feld **„Text ins aktive Feld senden“** einfügen → **„Senden“**.
4. Falls nötig: Code aus der Authenticator-App oder SMS genauso eintippen.
5. Oben auf den Tab **bing.com** wechseln (oder Knopf **„bing.com“**) und dort oben rechts ebenfalls anmelden.
6. **„Fertig – Anmeldung prüfen“** klicken. Es erscheint **„Angemeldet – Punktestand …“**.

> Das Live-Bild ist etwas träge. Lieber langsam tippen und kurz warten, bis die Eingabe erscheint.

---

## Hilfe bei Problemen

| Was du siehst | Was du tun kannst |
|---|---|
| **„Nicht eingeloggt“** / rotes Feld „Nicht bei Microsoft angemeldet“ | Die Anmeldung ist abgelaufen. Im Webinterface auf **„Microsoft-Anmeldung“** klicken und neu anmelden. |
| **„Das Browserprofil wird gerade benutzt“** | Es läuft schon ein Lauf oder eine Anmeldung. Warten, bis sie fertig ist. |
| Kacheln unter **„Auf Bing erkunden“ bleiben offen** | Diese zählen nur mit sichtbarem Browserfenster. Nicht mit `--headless` starten (die Windows-Dateien und der Server machen das automatisch richtig). |
| **Suchen werden nicht gezählt** | Im Verlauf „Log“ öffnen und nach „NICHT gezählt“ suchen. Meist hilft neu anmelden. |
| Setup meldet **„Python konnte nicht automatisch installiert werden“** | Python von <https://www.python.org/downloads/> installieren, dabei den Haken **„Add python.exe to PATH“** setzen, dann `Setup.bat` erneut starten. |
| Update-Prüfung meldet **„CERTIFICATE_VERIFY_FAILED … unable to get local issuer certificate“** | Python konnte das HTTPS-Zertifikat von GitHub nicht prüfen (fehlendes Stammzertifikat oder Virenscanner/Firmen-Proxy mit eigenem Zertifikat). Ab Version 1.1.6 behoben – dieses Update einmal **von Hand** installieren (siehe „Update auf eine neue Version“). |
| Webinterface meldet **„nicht freigegeben“** (Aufruf über eine eigene Domain) | Webinterface einmal über die IP-Adresse öffnen (z. B. `http://192.168.178.20:3333`), dann unter **Einstellungen → Zugriff über eigene Adressen** den Namen eintragen. |
| **„Zu viele Fehlversuche“** beim Anmelden am Webinterface | 15 Minuten warten. Passwort vergessen? Siehe „Webinterface-Passwort vergessen“ weiter unten. |
| Webinterface öffnet sich nicht (Windows) | Doppelklick auf `windows\Webinterface-starten.bat`. War es abgestürzt, steht der Grund in `logs\rewards.log` bzw. `logs\webui-crash.log`. |
| **Webinterface-Passwort vergessen** | **Windows:** `Setup.bat` erneut starten und bei „Passwort … ändern?“ **j** eingeben. **Server:** `~/RewardsTool/.venv/bin/python ~/RewardsTool/webui.py set-password`, danach `sudo systemctl restart rewardstool-web`. |
| Webinterface **nicht erreichbar** (Server) | Richtige IP-Adresse? Läuft der Dienst? Auf dem Server: `sudo systemctl restart rewardstool-web` |
| Ein Lauf bringt **+0 Punkte** | Alles für heute ist schon erledigt – das ist normal. |

---

## Sicherheit & Datenschutz

- Alles bleibt auf **deinem** Rechner. Das Tool schickt nichts an Dritte, nur die normalen Aufrufe an Microsoft/Bing.
- Das Webinterface ist **nur für dein Heimnetz** gedacht. Es nutzt keine Verschlüsselung (HTTP).
  **Richte im Router keine Portfreigabe dafür ein.** Für Zugriff von unterwegs: VPN ins Heimnetz (z. B. FRITZ!Box-VPN, WireGuard).
- Unter **Windows** ist das Webinterface nur am eigenen PC erreichbar. Soll es auch vom Handy aus gehen, in der
  `config.json` unter `webui` den Eintrag `"host": "auto"` in `"host": "0.0.0.0"` ändern und das Webinterface neu
  starten. Aufruf dann über `http://<IP-Adresse des PCs>:3333` (siehe [TECHNIK.md](TECHNIK.md)).
- Gespeichert werden: Anmeldung (`profile`), Punktestand und Verlauf (`data`), Protokolle (`logs`), Screenshots
  zur Fehlersuche (`debug`). Diese Ordner gehören nur dir – **nicht weitergeben**.

---

## Update auf eine neue Version

Ab Version 1.1.0 geht das **im Webinterface**: Gibt es eine neue Version, erscheint oben ein blauer Hinweis –
**„Jetzt aktualisieren“** klicken, nach etwa einer Minute ist die neue Version aktiv. Anmeldung, Verlauf und
deine Werte in der `config.json` bleiben erhalten. Das Tool sucht alle 6 Stunden auf GitHub nach neuen Versionen.

> [!IMPORTANT]
> **Kommst du von Version 1.0.0?** Dann musst du das Update auf 1.1.0 **einmal von Hand** installieren (siehe unten) –
> erst danach hat dein RewardsTool den Updater und alle weiteren Updates laufen über das Webinterface.

Von Hand:

- **Windows:** Neue ZIP in **denselben Ordner** entpacken und Dateien überschreiben lassen. Danach
  `Setup.bat` erneut starten. Deine Anmeldung bleibt erhalten. Hast du per Schnellstart installiert, genügt
  derselbe PowerShell-Befehl noch einmal:
  ```
  $ProgressPreference='SilentlyContinue'; [Net.ServicePointManager]::SecurityProtocol='Tls12'; $z="$env:TEMP\RewardsTool.zip"; iwr https://github.com/soetbaer/RewardsTool/releases/latest/download/RewardsTool.zip -OutFile $z -UseBasicParsing; Expand-Archive $z $HOME -Force; del $z; & "$HOME\RewardsTool\Setup.bat"
  ```
- **Server:** Diese Befehle laden die aktuelle Version direkt von GitHub und installieren sie:
  ```
  cd ~
  sudo apt-get install -y curl unzip
  curl -fLO https://github.com/soetbaer/RewardsTool/releases/latest/download/RewardsTool.zip
  unzip -o RewardsTool.zip && rm RewardsTool.zip
  cd RewardsTool && bash deploy/install.sh
  ```
  Die bisherige Uhrzeit des täglichen Laufs bleibt erhalten. Für eine andere Uhrzeit sie am Ende anhängen,
  z. B. `bash deploy/install.sh 07:30`.

Achtung: Dabei wird die `config.json` überschrieben. Falls du darin etwas geändert hast, vorher sichern.
Auf dem Server richtet `install.sh` dabei auch die Berechtigung ein, mit der das Webinterface die Uhrzeit des
täglichen Laufs ändern darf.

## Deinstallieren

- **Windows:** Doppelklick auf `windows\Deinstallieren.bat` (entfernt täglichen Lauf, Autostart und
  Verknüpfungen), danach den ganzen Ordner löschen.
- **Server:**
  ```
  sudo systemctl disable --now rewardstool.timer rewardstool-web.service
  sudo rm /etc/systemd/system/rewardstool.* /etc/systemd/system/rewardstool-web.service
  sudo rm /usr/local/sbin/rewardstool-set-time /etc/sudoers.d/rewardstool
  rm -rf ~/RewardsTool
  ```

---

## Einstellungen (optional)

In der Datei `config.json` (mit dem Editor öffnen):

| Einstellung | Bedeutung |
|---|---|
| `"search": { "delay": 10 }` | Höchstwert der zufälligen Pause zwischen zwei Suchen in Sekunden (5–600). Jede Pause liegt zufällig zwischen 5 s und diesem Wert. Bequemer im Webinterface unter Einstellungen → „Pause zwischen Suchen“; dieser Wert hat dann Vorrang |
| `"webui": { "port": 3333 }` | Port des Webinterfaces |
| `"activities": { "topic_queries": … }` | Suchbegriffe für „Auf Bing erkunden“-Themen (Text oder Liste mehrerer Begriffe) |

Alles Weitere für Fortgeschrittene (Befehle, Technik) steht in **[TECHNIK.md](TECHNIK.md)**.

---

## RewardsTool unterstützen

RewardsTool ist kostenlos und bleibt es auch. Ich entwickle es in meiner Freizeit. Wenn dir das Tool hilft und du
die Weiterentwicklung unterstützen möchtest, freue ich mich über einen Kaffee auf Ko-fi. Das ist natürlich völlig
freiwillig. Im Webinterface findest du den Link auch neben dem Logo und unter Einstellungen.

<a href="https://ko-fi.com/soetbaer"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="RewardsTool auf Ko-fi unterstützen"></a>

Genauso helfen Rückmeldungen, Fehlerberichte und Ideen unter [Issues](https://github.com/soetbaer/RewardsTool/issues).

---

## Lizenz

RewardsTool steht unter der **[MIT-Lizenz](LICENSE)**: Du darfst es kostenlos nutzen, verändern und weitergeben –
auch kommerziell –, solange der Lizenzhinweis erhalten bleibt. Es gibt **keine Gewährleistung**; die Nutzung
erfolgt auf eigenes Risiko (siehe [Bitte zuerst lesen](#️-bitte-zuerst-lesen)).
