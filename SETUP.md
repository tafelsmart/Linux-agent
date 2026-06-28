# 🤖 Telegram KI-Agent – Setup & Dokumentation

Dein persönlicher KI-Assistent der über Telegram deinen Linux Mint Laptop vollständig steuert.

---

## Inhaltsverzeichnis

1. [Was du brauchst (Vorbereitung)](#1-was-du-brauchst)
2. [Dateien auf den Laptop übertragen](#2-dateien-übertragen)
3. [Installation (1 Befehl)](#3-installation)
4. [Bot testen](#4-bot-testen)
5. [Was der Agent alles kann](#5-fähigkeiten)
6. [Was du manuell machen musst](#6-manuelle-schritte)
7. [Fehlerbehebung](#7-fehlerbehebung)
8. [Projektstruktur](#8-projektstruktur)

---

## 1. Was du brauchst

Bevor du anfängst, stelle sicher dass du diese 3 Dinge hast:

### Telegram Bot Token
1. Öffne Telegram und suche nach **@BotFather**
2. Schreib `/newbot`
3. Gib deinem Bot einen Namen, z.B. `Mein Linux Assistent`
4. Gib ihm einen Username, z.B. `mein_linux_bot`
5. BotFather gibt dir einen Token wie: `7123456789:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
6. Diesen Token notieren!

### Deine Telegram User-ID
1. Suche in Telegram nach **@userinfobot**
2. Schreib `/start`
3. Du bekommst deine ID, z.B. `123456789`
4. Diese Zahl notieren!

### Google Gemini API Key (Flash)
1. Gehe zu [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Klicke auf "Create API Key"
3. Den Key notieren!

---

## 2. Dateien übertragen

### Option A: USB-Stick (einfachste Methode)
1. Kopiere den `telegram-agent` Ordner auf einen USB-Stick
2. Stecke den USB-Stick in den Laptop
3. Kopiere den Ordner nach `~/telegram-agent` (dein Home-Verzeichnis)

### Option B: Direkt herunterladen (wenn Internet vorhanden)
Öffne ein Terminal auf dem Laptop (`Strg+Alt+T`) und führe aus:
```bash
# Wenn du die Dateien von einem anderen Computer per SCP schickst:
scp -r telegram-agent/ DEIN_USERNAME@LAPTOP_IP:~/telegram-agent/

# Oder einfach den Ordner manuell erstellen und Dateien reinkopieren
mkdir -p ~/telegram-agent
```

### Option C: GitHub (optional)
Du kannst die Dateien auch in ein privates GitHub-Repo pushen und dann auf dem Laptop klonen.

---

## 3. Installation

Öffne ein Terminal auf dem Linux Mint Laptop und führe aus:

```bash
# 1. In den Projektordner wechseln
cd ~/telegram-agent

# 2. Script ausführbar machen
chmod +x install.sh

# 3. Installation starten
bash install.sh
```

Das Script macht **automatisch**:
- ✅ System-Pakete installieren (python3, git, curl, etc.)
- ✅ Python Virtual Environment erstellen
- ✅ Alle Python-Bibliotheken installieren
- ✅ Dich nach deinen API-Keys fragen und die `.env` befüllen
- ✅ Sudo-Rechte für apt, systemctl etc. einrichten (ohne Passwort-Eingabe)
- ✅ Systemd-Service installieren (startet automatisch bei Boot)
- ✅ Den Bot sofort starten

**Das gesamte Setup dauert ca. 2-5 Minuten.**

---

## 4. Bot testen

Nach der Installation:

1. Öffne Telegram auf deinem Handy
2. Suche nach deinem Bot (den Username den du bei BotFather angegeben hast)
3. Schreibe `/start`

Du solltest diese Antwort bekommen:
```
🤖 KI-Agent aktiv!

Ich bin dein persönlicher Linux-Assistent.
Schreib mir einfach was du brauchst...
```

### Erste Test-Befehle
```
Zeig mir den Systemstatus
```
```
Erstelle eine Datei ~/test.txt mit dem Inhalt "Hallo Welt"
```
```
Welche Python-Version ist installiert?
```
```
Erstelle ein Python Script das jeden Tag um 8 Uhr die aktuelle Uhrzeit in ~/zeitlog.txt schreibt
```

---

## 5. Fähigkeiten

### 🖥️ System & Shell
- Beliebige Terminal-Befehle ausführen
- System-Informationen abrufen (RAM, CPU, Festplatte)
- Prozesse anzeigen und beenden
- Pakete installieren/deinstallieren (apt, pip, snap, flatpak)
- Systemd-Services steuern

### 📁 Dateiverwaltung
- Dateien erstellen, lesen, bearbeiten, löschen
- Dateien verschieben und kopieren
- Verzeichnisse auflisten und durchsuchen
- Dateien nach Name oder Inhalt suchen

### ⏰ Zeitplanung
- Cron-Jobs erstellen (z.B. täglich 8 Uhr, jeden Montag, etc.)
- Cron-Jobs auflisten und löschen
- Zeitgesteuerte Scripts einrichten

### 🌐 Internet & Netzwerk
- Im Web recherchieren (DuckDuckGo)
- URLs abrufen und Inhalte lesen
- Netzwerkstatus prüfen
- IP-Adressen anzeigen

### 🚀 Anwendungen
- Programme öffnen (Firefox, VLC, etc.)
- Programme schließen
- Git-Repositories verwalten

### 🧠 Intelligente Planung
- Aufgaben analysieren und in Schritte aufteilen
- Bei Unsicherheit zuerst im Internet recherchieren
- Fehler erkennen und alternative Wege finden
- Auf Deutsch antworten und erklären was gemacht wurde

---

## 6. Manuelle Schritte

Es gibt wenige Dinge die der Agent **nicht** automatisch erledigen kann:

| Aufgabe | Warum manuell | Wie |
|---------|---------------|-----|
| Sudo-Passwort eingeben | Sicherheitsmaßnahme von Linux | Im Terminal direkt eingeben |
| GUI-Dialoge bedienen | Agent hat kein Sichtfeld | Bildschirm anschauen und klicken |
| SSH-Keys generieren | Interaktive Eingabe nötig | `ssh-keygen` im Terminal |
| VPN mit GUI einrichten | Erfordert GUI-Interaktion | NetworkManager nutzen |
| Passwörter in Browser speichern | Browser-Sicherheit | Manuell im Browser |

Der Agent **sagt dir immer** am Ende einer Aufgabe wenn etwas manuell erledigt werden muss.

---

## 7. Fehlerbehebung

### Bot antwortet nicht
```bash
# Service-Status prüfen
sudo systemctl status telegram-agent

# Logs in Echtzeit anschauen
sudo journalctl -u telegram-agent -f

# Bot neustarten
sudo systemctl restart telegram-agent
```

### "Permission denied" Fehler
```bash
# Sudo-Regeln neu anwenden
sudo visudo -c  # Syntax prüfen
cat /etc/sudoers.d/telegram-agent  # Datei anschauen
```

### Gemini API Fehler
- Prüfe ob dein API-Key noch gültig ist
- Prüfe das Kontingent auf [https://aistudio.google.com](https://aistudio.google.com)
- Schaue in `~/telegram-agent/logs/agent.log`

### Python-Fehler beim Start
```bash
cd ~/telegram-agent
source venv/bin/activate
python main.py  # Direkt starten um Fehler zu sehen
```

### Netzwerk-Probleme
```bash
# Ist das Internet da?
ping -c 3 8.8.8.8

# DNS funktioniert?
nslookup api.telegram.org
```

---

## 8. Projektstruktur

```
~/telegram-agent/
│
├── main.py                    # Telegram Bot – Einstiegspunkt
├── agent.py                   # KI-Gehirn (Gemini + ReAct-Loop)
├── tools.py                   # Alle Tools (Shell, Dateien, Web, etc.)
├── security.py                # Berechtigungsprüfung (nur du!)
├── config.py                  # Konfiguration aus .env
├── logger.py                  # Logging-Setup
│
├── requirements.txt           # Python-Abhängigkeiten
├── install.sh                 # Automatisches Setup-Script
├── telegram-agent.service     # Systemd Service-Definition
│
├── .env                       # 🔒 Deine API-Keys (NIEMALS teilen!)
├── .env.example               # Vorlage für die .env Datei
│
└── logs/
    └── agent.log              # Was der Agent alles gemacht hat
```

---

## Wichtige Befehle auf dem Laptop

```bash
# Bot-Status
sudo systemctl status telegram-agent

# Logs live verfolgen
sudo journalctl -u telegram-agent -f

# Bot neustarten (nach Code-Änderungen)
sudo systemctl restart telegram-agent

# Bot stoppen
sudo systemctl stop telegram-agent

# Autostart deaktivieren
sudo systemctl disable telegram-agent

# Agent-Log lesen
cat ~/telegram-agent/logs/agent.log

# Log leeren
> ~/telegram-agent/logs/agent.log
```

---

## Sicherheitshinweise

- 🔒 Die `.env` Datei enthält deine API-Keys – niemals teilen oder in Git committen
- 🛡️ Nur deine Telegram-ID kann Befehle senden – alle anderen werden ignoriert
- 📋 Jede Aktion wird in `logs/agent.log` protokolliert
- ⛔ Destruktive Befehle (rm -rf /, Festplatten formatieren) sind intern geblockt
- 🤖 Der Agent fragt nach bevor er etwas wirklich Gefährliches macht

---

*Bei Fragen: Schau in die Logs oder starte den Bot neu.*
