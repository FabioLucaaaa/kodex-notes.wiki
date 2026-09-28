# 📖 Willkommen im KODEX Wiki

**KODEX** ist eine persönliche Notiz-, Wissens- und Datenbank-App, die vollständig nach dem **Local-First- und Zero-Knowledge-Prinzip** gebaut ist[cite: 1]. Alles läuft direkt im Browser ohne Account, ohne Tracking und ohne Cloud-Zwang in einer einzigen autarken Datei[cite: 1].

🌐 **Live Web-App ausprobieren:** [fabiolucaaaa.github.io/kodex-notes](https://fabiolucaaaa.github.io/kodex-notes/)

---

## 🎯 Kernprinzipien

* **Local-First & Datenhoheit:** Deine Daten gehören dir[cite: 1]. Gespeichert wird primär im Browser (`localStorage` / Storage-API), jederzeit exportierbar als vollständiges JSON-Backup oder sauberes Markdown[cite: 1].
* **Zero-Knowledge-Verschlüsselung:** Einzelne Seiten oder der gesamte Arbeitsbereich lassen sich per AES-256-GCM und PBKDF2 (150.000 Runden) versiegeln[cite: 1]. Passwörter und Schlüssel werden nie persistent auf der Festplatte gespeichert[cite: 1].
* **Struktur statt Ordner:** Jede Zeile einer Datenbank ist eine vollwertige Seite[cite: 1]. Bi-direktionale Verlinkungen (`[[Seitenname]]`) und automatische Rückverweise ersetzen starre Ordnerbäume[cite: 1].
* **Tastatur-Fokus:** Schnelles Arbeiten durch intuitive Markdown-Shortcuts und eine universelle Befehlszeile (`Strg + K`)[cite: 1].

---

## ⚡ Wichtigste Tastenkürzel

| Tastenkombination | Aktion |
| :--- | :--- |
| `Strg + K` | Universelle Befehlsleiste / Palette öffnen[cite: 1] |
| `Strg + Shift + F` | Volltextsuche über alle Seiten und Datenbanken[cite: 1] |
| `Strg + Alt + N` | Sofort neue Seite anlegen[cite: 1] |
| `/` | Blockwähler öffnen (Absatz, Überschriften, Code etc.)[cite: 1] |
| `[[` | Seite verknüpfen / Unterseite anlegen[cite: 1] |
| `Tab` / `Shift + Tab` | Block einrücken / ausrücken[cite: 1] |
| `Strg + Shift + ↑ / ↓` | Aktuellen Block nach oben / unten verschieben[cite: 1] |
| `Strg + D` | Block duplizieren[cite: 1] |

---

## 🗂️ Datenbank-Engine & Ansichten

Eine Datenbank in KODEX unterstützt fünf verschiedene Ansichten auf denselben Daten[cite: 1]:
1. **Tabelle:** Klassische Tabellenansicht mit Filterung, Sortierung und Spaltenberechnungen[cite: 1].
2. **Board (Kanban):** Aufgaben-Board mit Drag & Drop nach Status oder Kategorie[cite: 1].
3. **Kalender:** Monatsübersicht für terminierte Notizen und Deadlines[cite: 1].
4. **Liste:** Kompakte Übersicht mit schnellem Zugriff[cite: 1].
5. **Galerie:** Visuelle Kartenansicht[cite: 1].

### Unterstützte Eigenschaftstypen
Text, Zahl, Auswahl, Mehrfachauswahl, Status, Datum, Checkbox, URL, Erstellungsdatum und **eigene Formeln** (ohne `eval()`, z. B. `if(prop("Erledigt"), 0, round(100 - prop("Fortschritt")))`)[cite: 1].

---

## 🔒 Sicherheitsarchitektur

KODEX implementiert echte Kryptografie im Client über die standardisierte **Web Crypto API**:
* **Schlüsselableitung:** PBKDF2 mit SHA-256, 150.000 Iterationen und kryptografischem Salt[cite: 1].
* **Verschlüsselung:** AES-256-GCM mit frischem Initialisierungsvektor (IV) für jeden Speichervorgang[cite: 1].
* **GCM-Integritätsprüfung:** Manipulierte Blöcke oder falsche Passwörter schlagen kryptografisch fehl, anstatt fehlerhafte Daten zu liefern[cite: 1].

---

## 🗺️ Roadmap & Entwicklungsstand

* [x] **Phase 1: Web Beta (v0.1.0-beta)** — Vollständiger Block-Editor, Datenbanken, Formel-Engine, WebCrypto-Tresor, P2P/Broadcast-Kollaborationsräume[cite: 1].
* [ ] **Phase 2: Mobile App (In Entwicklung)** — Native App für Android & iOS mit flüssiger Gestenbedienung und lokaler Dateisystem-Anbindung.
* [ ] **Phase 3: Erweiterte Synchronisation** — P2P-Sync und optionales Lightweight-Relay für geräteübergreifende Synchronisation ohne zentrale Cloud.