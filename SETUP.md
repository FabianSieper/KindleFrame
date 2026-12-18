# SETUP — Deployment auf einem neuen Kindle Voyage

Diese Anleitung beschreibt den kompletten Weg von einem sauberen Kindle Voyage bis zum laufenden Dashboard.

## Voraussetzungen

- Kindle Voyage (KV, 7th gen, 2014)
- Firmware **5.13.6** (nicht 5.14+ — dort bricht die Legacy-Jailbreak-Kette)
- Mac oder Linux-Rechner mit USB-Anschluss
- n8n-Instanz (lokal oder gehostet) mit aktivem Workflow
- Go 1.23.x (für eigenen Build) — **nicht** 1.24+ (erfordert Linux ≥3.2, Kindle-Kernel ist 3.0.35)

---

## Schritt 1: Jailbreak (WatchThis Legacy)

**Dauer:** ~20–30 Minuten (Demo-Mode-Phase + Hotfix-Phase + KUAL).

### 1a. Firmware- + Modell-Check (Gate — zuerst!)

Zwei Gates vor dem Jailbreak.

**① Firmware ∈ [5.13.4, 5.13.6].** Die KV-Jailbreak-Kette existiert nur bis **5.13.6** (WatchThis-README R2: KV-Payloads nur 5.13.4/5.13.5/5.13.6). Prüfen:

- **per USB:** `/Volumes/Kindle/system/version.txt` (Altgerät verifiziert: `Kindle 5.13.6 (373199 038)`). `[verified]`
- **auf dem Device:** `Einstellungen → Device Info`.

**Zu alt (< 5.13.4) → erst updaten** (frisches Gerät auf 5.8.1): `update_kindle_voyage_5.13.6.bin` (Amazon S3, ~247 MB) auf die **Karten-Root** kopieren → **„Update Your Kindle"** bzw. Auto-Detect beim Reboot. Danach `version.txt` = **5.13.6** prüfen. OTA boykottieren, damit der Pin hält (kein `5.14+`). `[assumption]` 5.8.1 → 5.13.6 als Ein-Sprung-Voll-Image, offline.
**5.13.4–5.13.6 → weiter. Höher (5.14+) → Abbruch:** KV-Kette bricht, anderes Jailbreak nötig.

**② Modell = Kindle Voyage (KV).** Payload + Update-Bin sind **modell-spezifisch**; ein falsches Modell wird ignoriert.

- **per USB-Serial-Praefix:** `B013`/`9013`/`B053`/`B054`/`B02A`/… = **Kindle Voyage (7. Gen, KV)**. `[verified]` Praefix-Tabelle, mehrere Quellen. (Dieses Gerät: `B013…` → Voyage.)
- **physisch:** Glas-Panel (bündig), Seitenwende-Tasten, Auto-Licht, **nicht touch** (`docs/01`).

### 1b. Phase A — Demo-Mode-Jailbreak (Quelle: `watchthis-release/README.md` R2)

1. **Factory Reset** → Sprache zwingend **`en_GB` / "English (United Kingdom)"**.
2. `;enter_demo` in die Suchleiste eingeben → **Reboot**. *(Rebootet i. d. R. automatisch; bleibt der Screen unverändert → einmal selbst neu starten: Power-Taste halten → „Restart".)*
3. Demo-Setup-Wizard durchklicken:
   - **WiFi überspringen.**
   - **Store-Registration** (Prompt „Register this demo" / Account-Screen): der Wizard will einen Amazon-Account — **umgehbar**. Entweder **„Skip"** antippen, oder Dummy-Werte eintragen (E-Mail `a@b.co`, Passwort `test1234`) → **„Register"**. Kein echter Account nötig.
   - **„demo payload"-Suche** überspringen → Demo-Typ **„standard"** wählen.
   - Bei der **ersten „Done"-Aufforderung** → drücken, aber **noch nicht** sideloaden.
   - ⚠️ Es gibt **zwei „Done"-Prompts**: dieser erste (= Setup fertig) und der zweite in Schritt 7 (= installiert das Jailbreak-Script). Nicht verwechseln.
4. **Zustands-Check:** Zeigt der Device jetzt **Demo-Screensaver**, ist der Demo-Mode aktiv + Setup fertig ✓ (erwarteter Zustand). **Misconfiguration-Lockout umgehen: Secret-Gesture** (Doppelfinger-Tap unten-rechts, dann Swipe links).
5. `;demo` in die Suchleiste → **„Sideload Content"** wählen.
6. USB verbinden. ⚠️ **Im Demo-Mode mountet der Storage nicht automatisch** → auf dem Kindle **`;uzb`** eintippen → **Enter** (USB-Storage-Mode). Erst danach erscheint `/Volumes/Kindle` am Mac. Dann:
   - Verzeichnis **`.demo/`** auf der Karten-Root anlegen
   - `watchthis-release/KV/KV-5.13.6/KV-5.13.6.zip` → `.demo/`
   - `watchthis-release/KV/KV-5.13.6/demo.json` → `.demo/`
   - leeres Verzeichnis `.demo/goodreads/` anlegen
7. **„Done"** drücken (installiert das Jailbreak-Script).
8. Demo-Menü verlassen → `;dsts` oder Swipe-down → Settings-Symbol.
   - ⚠️ **„Application error" beim Exit ist ein bekannter/häufiger Fall** (nicht abnormal). Recovery: **Power-Taste ~20 s halten** (Hard-Reboot) → nach dem Reboot **`;demo`** → **„Sideload Content" → „Done"** nochmal, **ohne** USB → danach mit Schritt 9 weiter.
9. **„Help & User Guides" → „Get started"** wählen → Device rebootet → **Jailbreak-Script läuft beim nächsten Boot**.

> **Fallstricks aus dem Feldlauf 18.12.2026** (zweites Gerät, KV, 5.8.1 → 5.13.6) — die typischen Verständnisschwierigkeiten:
> - **Account-Prompt im Demo-Setup** („Register this demo") → umgehbar: „Skip" oder Dummy `a@b.co` / `test1234`. Kein echter Account nötig.
> - **Demo-Screensaver am Screen** = Demo-Mode aktiv + Setup fertig (erwarteter Zustand vor der Secret-Gesture).
> - **`;enter_demo`** bootet i. d. R. selbst neu; bleibt der Screen gleich → einmal selbst neu starten.
> - **USB mountet im Demo-Mode nicht automatisch** → **`;uzb`** eintippen, erst dann erscheint `/Volumes/Kindle`.
> - **„Application error" beim Demo-Menü-Exit** = bekannter Fall → Hard-Reboot + „Sideload Content → Done" **ohne** USB.
> - **Zwei „Done"-Prompts** (Setup-fertig vs. Jailbreak-Install) — nicht verwechseln.

### 1c. Phase B — Hotfix (verlässt Demo-Mode, installiert den Custom-Hotfix)

10. `;uzb` in die Suchleiste → USB-Storage-Mode.
11. `Update_hotfix_watchthis_custom.bin` (**Tree-Root**, nicht `KV/` — `KV/` enthält nur Modell-Zips + demo.json) → **`/mnt/us/`** (Karten-Root):
    ```
    /mnt/us/Update_hotfix_watchthis_custom.bin
    ```
12. Eject → `;dsts`/Settings → **„Update Your Kindle"**.
    - Verlässt Demo-Mode, rebuilt die Application-Registry, räumt Jailbreak-Dateien auf.
    - Der stock `mkk/bridge.conf`-Hook (rev. 17398) kommt **mit dem Hotfix** → Boot-Kette für `emergency.sh` (Schritt 4c).

### 1d. Phase C — WLAN + MRPI installieren (für `;log`)

13. **WLAN verbinden:** `Einstellungen → Wireless` → WPA2-Netz wählen (+ ggf. Registrierung). Voraussetzung für MRPI-Install **und** für `dl ok` (der Frame lädt Bilder über den n8n-Webhook). Erscheint ein OTA-Prompt: **nicht anwenden** (Pin bleibt 5.13.6).

    > **WLAN vorabspeichern (optional — Ziel-Netz außerhalb Reichweite).** Ist das Ziel-Netz
    > grad nicht in Reichweite (kein UI-Connect möglich), lässt es sich **vorabspeichern**
    > statt zu connecten: läuft **offline**, überlebt den Reboot (Schreibpfad
    > `/var/local/system/wifid.conf`), kein Tippen. Auslösung `;log runme` → `/mnt/us/RUNME.sh`
    > (root via `mkk/dispatch.sh`). `[verified]` Syntax + createProfile-Wirkung;
    > Reboot-Persistenz auf diesem Gerät `[assumption]`.
    >
    > ```sh
    > # Pro SSID (root, via ;log runme):
    > echo '{essid="DEIN-SSID", smethod="wpa2", secured="yes", psk="DEIN-PSK"}' \
    >   | lipc-hash-prop com.lab126.wifid createProfile
    > ```
    >
    > - `smethod` = `open`|`wep`|`wpa`|`wpa2` — **kein `wpa3`** (wpa_supplicant kennt keins;
    >   WPA3-Transition-Routers sind wpa2-kompatibel).
    > - **Mehrere Kandidaten-SSIDs** (z. B. I/l-Ambiguität im Namen): jede einzeln anlegen,
    >   gleicher PSK — harmlos. Das **echte** Netz verbindet sich in Reichweite automatisch; das
    >   andere liegt brach. **Kein erzwungener Connect** — das laufende Dashboard bleibt
    >   ungestört.
    > - **SSID/PSK bleiben nur auf dem Gerät** (PII-Regel — nie ins Repo). **Verifikation
    >   (zwei Quellen):** `profileData`-Read-back (`{}` = alle Profile, `{index=(N)}` =
    >   Einzel-Index) **+** `wpa_cli -iwlan0 list_networks`. `rc=0` allein ist **kein**
    >   Garant → False-Positive-Falle + Index-Enumerierung: `TROUBLESHOOTING.md`
    >   §„WLAN vorabspeichern".

14. Aus `artifacts/jailbreak/kual-mrpi/`:
    - `extracted/extensions/MRInstaller` → `/mnt/us/extensions/MRInstaller` (für `;log mrpi`).
    - `PEKI/` (`KUAL.jar` + `KUAL.sh`) → `/mnt/us/documents/` — **optional** (KUAL-Menü-Launcher; der Frame braucht ihn nicht, `;log mrpi` reicht). Feld-Befund Altgerät: KUAL.sh lief nie.
15. MRInstaller öffnen → **MRPI** installieren (MRPI wird zur Laufzeit nachgeladen).

> **Hinweis:** MRInstaller-Bundle-Header sagt „Patched for FW ≥ 5.16.3" — Seltsamkeit für ein 5.13.6-Gerät; Kompatibilität `[assumption]` (auf dem Altgerät gelaufen).

**Ergebnis / Verifikation:**
- `/mnt/us/` voll beschreibbar und executable (via Staging)
- `busybox`, `wget` verfügbar; `/dev/fb0` mmap-fähig; `eips` verfügbar
- `;log` funktioniert (`;log mrpi`, `;log runme`)

> **Detail:** `docs/02-jailbreak.md`

---

## Schritt 2: Dateisystem vorbereiten

**Nichts manuell anzulegen.** `refresh.sh` v10 erstellt/verwendet seine Verzeichnisse selbst:

- `/tmp/dashboard.png`, `/tmp/dash`, `/tmp/kf_fb_*.raw`, `/tmp/refresh.pid` — tmpfs-Staging (noexec-Mount `/mnt/us`)
- `/mnt/us/kf_fb` — Framebuffer-Archive (legt `fb_archive` selbst an)
- `/mnt/us/dashboard.png` — Boot-Cache (wird in Schritt 4d abgelegt)

> Frühere SETUP-Versionen legten `/tmp/kindle-dash` + `/mnt/us/.kindle-dash` an — werden von **keinem** Artefakt verwendet (v10 nutzt die Pfade oben). `[verified]` 0 Treffer für `kindle-dash` in `refresh.sh`/`emergency.sh`.

---

## Schritt 3: `dash`-Binary deployen

### Option A: Vorgebautes Binary verwenden

Das Binary `artifacts/binaries/dash` (Go 1.23.12, ARM static, ~5 MB) ist bereit:

```sh
# Auf die SD-Karte kopieren
cp artifacts/binaries/dash /Volumes/Kindle/dash
chmod 755 /Volumes/Kindle/dash
```

### Option B: Eigenen Build erstellen

```sh
cd src/kindle-dash/
CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -ldflags="-s" -o dash .
```

Ergebnis: Statische ARM-Binary, ~5 MB, keine Abhängigkeiten.

> **Build-Regel:** Go ≤1.23 zwingend. Go 1.24+ linkt gegen neuere glibc und crasht auf Kernel 3.0.35.

> **Detail:** `docs/05-building.md`

---

## Schritt 4: `refresh.sh` konfigurieren und deployen

### 4a. Platzhalter ersetzen

Datei `artifacts/refresh.sh` — folgende Platzhalter mit eigenen Werten ersetzen:

| Platzhalter | Wert |
|---|---|
| `REPLACE_WITH_WEBHOOK_URL` | Vollständige n8n-Webhook-URL (z. B. `https://dein-n8n.host/webhook/...`) |

### 4b. Auf die Karte kopieren

```sh
cp artifacts/refresh.sh /Volumes/Kindle/refresh.sh
chmod 700 /Volumes/Kindle/refresh.sh
```

### 4c. Autostart einrichten (`emergency.sh`)

Der WatchThis-Jailbreak bringt die Upstart-Konfiguration `mkk/bridge.conf` **stock** mit (NiLuJe/WatchThis, rev. 17398 — kommt mit dem Hotfix, muss **nicht** deployt oder geändert werden). Ihr `pre-start`-Hook führt bei jedem Boot automatisch `/mnt/us/emergency.sh` aus (detect → `chmod +x` → exec → `return 0`, umgeht den normalen Bridge-Start). Es fehlt also nur das Start-Script:

```sh
cp artifacts/emergency.sh /Volumes/Kindle/emergency.sh
chmod 700 /Volumes/Kindle/emergency.sh
```

`emergency.sh` wartet kurz auf `eips` (≤30 s) und startet `refresh.sh` (Double-Fork, detacht — überlebt auch, wenn der Upstart-Job endet). Nach dem Reboot ist der Loop ohne weiteres Zutun aktiv.

### 4d. Boot-Cache deployen (`dashboard.png`)

`refresh.sh` rendert beim Boot **nur**, wenn ein valide Cache-Bild existiert (`/tmp/dashboard.png` oder `/mnt/us/dashboard.png`). Ohne Cache: `boot: no valid cached image yet`, erster Download erst bei Tick 30 ≈ **300 s**. Mit Cache: Boot-Render in Sekunden.

```sh
cp artifacts/dashboard.png /Volumes/Kindle/dashboard.png
```

`artifacts/dashboard.png` (557.731 B) ist spec-verifiziert: 1072×1448, 8-bit, colortype 0, **1 IDAT**. `[verified]` PNG-Chunk-Walk. (Auf der Alt-Karte liegt das letzte gute Bild als `dashboard.png` — identisch nutzbar.)

> **Hinweis:** `artifacts/.boot` (510 B) stammt aus der Frühphase des Projekts (wartet auf `eips` + `lipc-set-prop`, startet `refresh.sh` via `nohup`, loggt nach `/mnt/us/boot.log`) und wird vom aktuellen Boot-Pfad **nicht** verwendet (Field: keine `boot.log` nach 2 Reboots). Es liegt im Repo nur der Vollständigkeit halber — nicht deployen.

---

## Schritt 5: n8n-Workflow einrichten

### 5a. Workflow importieren

`n8n/rabbit-recognition-workflow.json` in die n8n-Instanz importieren.

### 5b. Platzhalter ersetzen

Im Workflow folgende Werte anpassen. **Jeder Token kommt 2× vor** (einmal in `nodes[]`, einmal in `activeVersion.nodes[]`) — beide ersetzen (n8n re-synced sie beim ersten Editor-Save):

| Platzhalter | Wert |
|---|---|
| `REPLACE_WITH_WEBHOOK_UUID_1` | Webhook-Pfad-UUID des Kindle-Cache-Webhooks (den der Kindle pollt) |
| `REPLACE_WITH_WEBHOOK_UUID_2` | Webhook-Pfad-UUID des Discord-Webhooks |
| `REPLACE_WITH_DISCORD_GUILD_ID` | Discord-Server-ID |
| `REPLACE_WITH_DISCORD_CHANNEL_ID` | Discord-Kanal-ID |
| `REPLACE_WITH_YOUR_CREDENTIAL_NAME` | Name der Discord-Credential in n8n |
| `REPLACE_WITH_YOUR_DISCORD_CREDENTIAL_ID` | ID dieser Discord-Credential |
| `REPLACE_WITH_N8N_HOST` | Host des Recognize-Services (Port 8011) |

> Vollständige Tabelle + Pipeline: `n8n/README.md`.

### 5c. PNG-Formatierung im Workflow

**Hinweis:** `dash` konvertiert das vom Webhook gelieferte PNG **auf dem Device** in das korrekte Format (Grayscale, 1 IDAT). Der n8n-Workflow **darf** RGB mit mehreren IDAT-Chunks senden — die Konvertierung übernimmt `dash`.

**Empfehlung:** n8n sollte trotzdem folgende Empfehlungen beachten (reduziert Dateigröße, entlastet das Device):

| Empfehlung | Wert | Grund |
|---|---|---|
| **Farbraum** | Grayscale (IHDR color type `00`) | Reduziert Dateigröße; ohne Grayscale rendert `dash` korrekt, aber die Datei ist größer |
| **IDAT-Chunks** | Genau **1** IDAT | Sharp macht das standardmäßig; ohne 1 IDAT rendert `dash` korrekt, aber die Datei ist größer |
| **Auflösung** | 1448×1072 Pixel (Framebuffer-Rotation) | Passt exakt auf den E-Ink-Framebuffer |
| **Bit-Tiefe** | 8-bit | E-Ink-Display unterstützt 256 Graustufen |
| **Interlace** | 0 (keine) | Nicht erforderlich, vereinfacht Decodierung |

**n8n-Implementierung (Sharp-Bildverarbeitung):**

```javascript
// Im n8n „Edit Image"-Node (Sharp):
{
  "resize": {
    "width": 1448,
    "height": 1072
  },
  "greyscale": true,
  "format": "png",
  "png": {
    "compressionLevel": 9  // Maximale Kompression → kleinere Datei
  }
}
```

**Wichtig:** Sharp schreibt standardmäßig Grayscale-PNGs mit 1 IDAT — das passt. Falls du einen anderen Encoder verwendest, die Empfehlungen oben als Richtwert nehmen; `dash` korrigiert Formatabweichungen device-seitig.

> **Detail:** `docs/04-n8n-integration.md` §PNG-Formatierung

### 5d. Workflow aktivieren

Workflow in n8n aktivieren und den Webhook-Endpoint testen:

```sh
# Vom Mac aus (der Endpoint ist aus dem LAN erreichbar):
curl -o /tmp/test.png "REPLACE_WITH_WEBHOOK_URL"
# Prüfen: Datei existiert, Größe > 0, ist ein gültiges PNG
```

> **Hinweis:** Vom Device selbst ist der Endpoint nur über ein Test-Script prüfbar (`RUNME.sh`-Stil auf `/mnt/us/`, läuft beim nächsten Reboot — es gibt kein freies Terminal). In der Regel ist das nicht nötig: `refresh.sh`/`dash` testen den Download ohnehin im 300-s-Takt und loggen das Ergebnis nach `/mnt/us/refresh.log`.

---

## Schritt 6: Erstes Deployment testen

### 6a. Starten

Auf dem Device gibt es **kein freies Terminal und kein SSH** — ein interaktives `sh /mnt/us/refresh.sh &` ist nicht möglich. `refresh.sh` startet:

- **automatisch** über `emergency.sh` (stock `mkk/bridge.conf`-Hook) nach jedem Reboot (Schritt 4c),
- **ohne Reboot (Test)** über ein Test-Script im `RUNME.sh`-Stil auf `/mnt/us/`, das `refresh.sh` detacht startet (läuft beim nächsten Reboot).

### 6b. Logs überprüfen

```sh
# refresh.log — Download- und Render-Status
cat /mnt/us/refresh.log

# diag.log — eips-Return-Codes und Dauer
cat /mnt/us/diag.log
```

**Erwartete Ausgabe:**
- `dl ok ...` — Download erfolgreich
- `render rc=0` — eips-Render erfolgreich
- `image changed` — Bildwechsel erkannt

### 6c. Display überprüfen

- Bild sollte vollständig sichtbar sein (kein Zoom, keine Verzerrung)
- Orientierung: Landschaftsmodus, Text lesbar
- Kein Flicker beim Render

---

## Schritt 7: Auto-Restore + Anti-Ghosting (v10)

`refresh.sh` v10 hat zwei Schutzmechanismen: den **Auto-Restore** gegen UI-Overpaint (Kindle-UI malt nach dem Boot oder bei Button-Druck über das Dashboard) und das **`eips -c`-Clear** gegen Ghosting.

### Konfiguration (in `refresh.sh`)

| Variable | Standard | Wirkung |
|---|---|---|
| `AUTO_RESTORE` | `1` | `0` = Auto-Restore deaktivieren (Killer-Schalter) |
| `RESTORE_COOLDOWN` | `60` | Sekunden zwischen zwei Restore-Versuchen |
| `RESTORE_MAX_H` | `3` | Max. Restore-Versuche pro Stunde |
| `STABLE_WINDOW` | `30` | Sekunden Stabilität nach Change-Detektion vor Restore |
| `CLEAR_ON_NEW` | `1` | `0` = `eips -c`-Clear vor Neu-Bild-Render deaktivieren (Killer-Schalter) |

### Verhalten

1. **Auto-Restore:** Nach jedem eigenen Render wird ein Framebuffer-Baseline gespeichert (`/tmp/kf_fb_base.raw`). Alle 10 s wird ein aktueller Snapshot (`/tmp/kf_fb_cur.raw`) dagegen verglichen; bei Unterschied (UI-Overpaint) wird nach `STABLE_WINDOW` s Stabilität neu gerendert. Rate-Limit: max. 3 Restore/h, 60 s Cooldown.
2. **Anti-Ghosting (v10):** Vor jedem **NEUEN**-Bild-Render läuft `eips -c` (Screen-Clear), dann `render rc=0` geloggt. Boot/Wake/Restore-Renders bleiben partial (kein Clear). `[verified]` 5.693× `clear rc=0` auf dem Altgerät seit 30.09.

> **Hinweis:** Der Auto-Restore verbraucht bei aktivem Overpaint ~3 Render pro 10 Minuten. Im Normalbetrieb (kein Overpaint) ist der Overhead minimal (~25 ms pro fb-Read).

---

## Schritt 8: Device wach halten

**Das Dashboard funktioniert nur, wenn das Device wach bleibt.** Im Deep-Sleep friert der `refresh.sh`-Loop ein (resumiert beim Aufwachen).

### KEEP AWAKE (manuell, nach jedem Reboot neu)

1. Auf dem Kindle die **Suchleiste** öffnen
2. `~ds` eingeben und Enter drücken
3. Der Screensaver aktiviert sich nicht mehr, das Device bleibt wach

**Nebenwirkung:** Manueller Short-Press-Bildschirm-Schaltungs-Stopp funktioniert nicht mehr.

> **Wichtig:** `~ds` wird nach einem Reboot zurückgesetzt — nach jedem Neustart neu eingeben. Es gibt keinen script-seitigen Keep-Awake-Mechanismus.

---

## Schritt 9: Neustart testen

1. Kindle neu starten
2. Warten, bis `refresh.sh` über `emergency.sh` (stock `bridge.conf`-Hook) gestartet wird
3. Nach ~5–10 Sekunden sollte das erste Bild erscheinen (**mit** Boot-Cache aus Schritt 4d; ohne Cache erst nach ~300 s)
4. Boot-Window-Re-Renders bei +20/+60/+150/+300 s (v10)
5. Bei neuem Bild: kurzer `eips -c`-Clear, dann ghostfreies Render (v10)
6. Auto-Restore übernimmt falls UI-Overpaint auftritt

---

## Fehlerbehebung

Alle dokumentierten Fehlerfälle und Lösungen: **`TROUBLESHOOTING.md`**

Häufigste Probleme:
- **Bild zeigt Zoom/Vergrößerung** → PNG hat mehrere IDAT-Chunks (Regel 2 verletzt)
- **Bild zerläuft/farbig** → PNG ist RGB statt Grayscale (Regel 1 verletzt)
- **Kein Bild nach Reboot** → `emergency.sh` fehlt auf der Karte (oder `~ds` nicht eingegeben)
- **Deep-Sleep-Probleme** → Device schläft ein → Loop friert ein → `~ds` neu eingeben