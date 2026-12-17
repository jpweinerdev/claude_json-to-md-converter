# Claude JSON zu Markdown Konverter

![Offline](https://img.shields.io/badge/Offline-100%25%20lokal-067647)
![Single File](https://img.shields.io/badge/Architektur-Single%20HTML%20File-c96442)
![License](https://img.shields.io/badge/Lizenz-Apache%202.0-blue)

Ein schlankes, vollständig lokal und offline arbeitendes Browser-Tool, um exportierte Claude-Konversationen (`conversations.json`) in saubere Markdown-Dateien umzuwandeln – ohne Server, ohne externe Abhängigkeiten und ohne Tracking.

---

## ✨ Funktionen

- **100 % lokal & offline:** Die gesamte Verarbeitung findet direkt im Browser statt. Keine Daten verlassen deinen Computer.
- **Drag & Drop:** Einfach die `conversations.json` in das Browserfenster ziehen oder per Klick auswählen.
- **Flexible Export-Optionen:**
  - Einzelne Konversation als `.md`-Datei herunterladen
  - Alle Konversationen gesammelt in einer einzigen `.md`-Datei exportieren
  - Alle Konversationen einzeln verpackt in einem **ZIP-Archiv** (ohne externe Bibliotheken) herunterladen
- **Formatierungs-Einstellungen:**
  - Zeitstempel pro Nachricht ein- oder ausblenden
  - YAML-Frontmatter (`title`, `created_at`, `updated_at`, `uuid`) optional hinzufügen
  - `Thinking`-Blöcke sowie Tool-Aufrufe/Ergebnisse als aufklappbare `<details>`-Blöcke einbeziehen
- **Vorschau & Suche:** Volltextsuche über Titel und Nachrichteninhalte sowie integrierte Markdown-Vorschau mit Kopierfunktion.
- **Dateinamen-Bereinigung:** Automatische, eindeutige Dateinamen im Format `YYYY-MM-DD_titel.md` (inkl. Umlaut-Konvertierung).
- **Automatisches Dark-Mode-Design:** Passt sich automatisch an die Systemeinstellung an.

---

## 🚀 Schnellstart

### 1. Daten aus Claude exportieren

1. Öffne Claude im Browser und gehe zu den **Einstellungen** (*Settings*).
2. Wähle **Privacy** (Datenschutz) → **Export data** (Daten exportieren).
3. Lade die manifest.json Datei über den Link aus deiner E-Mail herunter.
4. Öffne manifest.json mit einem Text-Editor und lade conversations-000.zip über den übermittelten Link herunter und entpacke es.
5. Darin befindet sich die Datei `conversations.json`.

### 2. Konverter starten

1. Lade die Datei [`claude-to-markdown.html`](./claude-to-markdown.html) aus diesem Repository herunter.
2. Öffne sie per Doppelklick in einem beliebigen modernen Browser (Chrome, Firefox, Edge, Safari).
3. Es ist **keine Installation**, kein Webserver und keine Internetverbindung nötig.

### 3. Konvertieren & Herunterladen

1. Ziehe deine `conversations.json` auf das Drop-Feld oder klicke auf **Datei auswählen**.
2. Wähle bei Bedarf die gewünschten Optionen (Zeitstempel, YAML-Frontmatter, Thinking-/Tool-Blöcke).
3. Nutze die Suchleiste, um gezielt nach Konversationen zu filtern, oder klicke auf **Vorschau**, um das generierte Markdown vorab zu prüfen.
4. Lade einzelne Dateien mit **.md laden**, alles kombiniert mit **Alles als .md** oder alle Einzeldateien gebündelt mit **Alle als ZIP** herunter.

---

## 🔧 Technische Details

- **Single-File-Architektur:** HTML, CSS und JavaScript befinden sich vollständig in einer einzigen Datei (`claude-to-markdown.html`).
- **Keine externen Abhängigkeiten:** Es werden keine CDNs, Webfonts oder externen Skripte geladen.
- **Eigener ZIP-Builder:** Die ZIP-Erstellung nutzt reines JavaScript (Store-Methode inkl. CRC32-Prüfsumme und UTF-8-Dateinamen-Flag `0x0800`).
- **Unterstützte Nachrichtenformate:**
  - Klassische `msg.text`-Felder sowie strukturierte `msg.content`-Arrays (`text`, `thinking`, `tool_use`, `tool_result`).
  - Sowohl ein Array von Konversationen (Standard-Export) als auch ein einzelnes Konversations-Objekt mit `chat_messages`.
- **Browser-Kompatibilität:** Alle aktuellen Versionen von Firefox, Chrome, Edge und Safari.

---

## 🙏 Danksagung / Vorbild

Die Konvertierungslogik orientiert sich an Simon Willisons Observable-Notebook [Convert Claude JSON to Markdown](https://observablehq.com/@simonw/convert-claude-json-to-markdown).

---

## 📄 Lizenz

Dieses Projekt steht unter der **Apache License 2.0**.  
Den vollständigen Lizenztext findest du unter [apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0) (optional kannst du zusätzlich eine `LICENSE`-Datei ins Repository legen).

```text
Copyright 2026 [Dein Name / GitHub-Handle]

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```