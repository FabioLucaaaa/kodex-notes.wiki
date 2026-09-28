# 📖 KODEX — Architektur, Vision & Dokumentation

> **KODEX** ist ein Open-Source-Prototyp und Referenzentwurf für eine persönliche Notiz-, Wissens- und Datenbankanwendung, die strikt nach den Prinzipien **Local-First**, **Client-Side Encryption** und **Zero-Knowledge** konzipiert ist[cite: 1].

🌐 **Live Web-App (Demo):** [fabiolucaaaa.github.io/kodex-notes](https://fabiolucaaaa.github.io/kodex-notes/)  
📦 **Repository:** [github.com/FabioLucaaaa/kodex-notes](https://github.com/FabioLucaaaa/kodex-notes)

---

## 🎯 Vision & Konzept: Eine Blaupause für Zero-Knowledge Notes

Viele moderne Wissens- und Notiz-Apps basieren auf proprietären Cloud-Lösungen, proprietären Datenbankformaten und fehlender clientseitiger Ende-zu-Ende-Verschlüsselung[cite: 1]. KODEX demonstriert, dass moderne Produktivitätstools — von flexiblen Block-Editoren über relationale Datenbanken bis hin zu Kollaborationsräumen — vollständig autark, datensparsam und kryptografisch abgesichert betrieben werden können[cite: 1]:

1. **Echte Datenhoheit (Local-First):** Die Kernanwendung läuft vollständig im Browser ohne externe Skripte, Drittanbieter-Tracker oder Account-Zwang[cite: 1]. Der Zustand ist ein standardisiertes JSON-Objekt, das jederzeit vollständig exportiert oder als universelles Markdown gesichert werden kann[cite: 1].
2. **Zero-Knowledge-Tresor:** Notizen und Datenbanken werden direkt auf dem Endgerät versiegelt[cite: 1]. Selbst bei einer Übertragung über ein Relay oder bei Speicherung auf externen Laufwerken liegen Daten ausschließlich als Chiffrat vor[cite: 1].
3. **Inspirationsquelle für Privacy-Ökosysteme:** KODEX versteht sich als funktionierender Proof of Concept für Entwicklerteams im Bereich digitaler Privatsphäre (wie etwa das Proton-Ökosystem), die zeigen wollen, wie ein sicheres, modulares und privates Notiz-Tool in der Praxis aussehen kann[cite: 1].

---

## 🔒 Kryptografische Sicherheitsarchitektur

KODEX setzt auf standardisierte Implementierungen über die native **Web Crypto API** des Browsers:

* **Schlüsselableitung (Key Derivation):** **PBKDF2** mit **SHA-256**, **150.000 Runden** und kryptografisch sicherem Zufalls-Salt[cite: 1].
* **Verschlüsselungsverfahren:** **AES-256-GCM** mit frischem 12-Byte Initialisierungsvektor (IV) für jeden einzelnen Speichervorgang[cite: 1].
* **Zero-Knowledge-Garantie:** Passwörter und abgeleitete Schlüssel werden niemals persistent im Storage oder auf der Festplatte abgelegt, sondern verbleiben flüchtig im Arbeitsspeicher[cite: 1].
* **Integritätsschutz:** GCM verhindert Manipulationen; beschädigte Blöcke oder falsche Passwörter schlagen kryptografisch fehl, anstatt defekte Zustände auszugeben[cite: 1].

---

## ⚙️ Funktionsmatrix & Kern-Features

### 1. Moderner Block-Editor
* Autarke Einzel-Block-Architektur mit flexiblen Block-Typen (Absatz, Überschriften H1–H3, To-do-Listen, Aufzählungen, nummerierte Listen, Callouts, Code-Blöcke, Trenner, Lesezeichen)[cite: 1].
* Verschachtelung bis zu drei Einrückungsebenen (`Tab` / `Shift+Tab`)[cite: 1].
* Reines Schreiben durch Markdown-Kürzel (`#`, `-`, `[]`, `>`, ` ``` `)[cite: 1].
* Bi-direktionale Seitenverlinkung via `[[Seitenname]]` mit automatischer Rückverweis-Berechnung (Backlinks)[cite: 1].

### 2. Datenbank-Engine (5 Ansichten auf einen Datensatz)
* **Tabelle:** Strukturierte Spaltenansicht mit dynamischen Datentypen und Filterung[cite: 1].
* **Board (Kanban):** Aufgabenverwaltung mit Drag & Drop nach Status oder Kategorie[cite: 1].
* **Kalender:** Monatsübersicht für terminierte Aufgaben und Fälligkeiten[cite: 1].
* **Liste & Galerie:** Kompakte Einträge oder visuelle Kartenlayouts[cite: 1].
* **Eigenschaftstypen:** Text, Zahl, Datum, Status, Auswahl, Mehrfachauswahl, Checkbox, URL, Erstellungsdatum sowie eine eigenständige **Formel-Engine** (Parser ohne `eval()`, z. B. `if(prop("Erledigt"), 0, round(100 - prop("Fortschritt")))`)[cite: 1].

### 3. Zusammenarbeit & Offline-Merge
* Kollaborationsräume über `BroadcastChannel` (gleicher Rechner/Browser) oder über ein schlankes WebSocket-Relay[cite: 1].
* Deterministisches Zusammenführen (`mergeStates`): Änderungen werden auf Blockebene aufgelöst, sodass gleichzeitiges Schreiben in unterschiedlichen Absätzen ohne Datenverlust möglich ist[cite: 1].
* Verschlüsselte Tresor-Seiten werden niemals über Übertragungskanäle geteilt[cite: 1].

---

## ⌨️ Tastatur-Navigation (Cheatsheet)

| Tastenkürzel | Funktion |
| :--- | :--- |
| `Strg + K` | Universelle Befehlszeile (Command Palette)[cite: 1] |
| `Strg + Shift + F` | Volltextsuche über Titel, Blöcke und Datenbanken[cite: 1] |
| `Strg + Alt + N` | Neue Seite sofort erstellen[cite: 1] |
| `/` | Blockwähler öffnen[cite: 1] |
| `[[` | Seite verknüpfen oder Unterseite anlegen[cite: 1] |
| `Tab` / `Shift + Tab` | Block einrücken / ausrücken[cite: 1] |
| `Strg + Shift + ↑ / ↓` | Aktiven Block verschieben[cite: 1] |
| `Strg + D` | Block duplizieren[cite: 1] |
| `Strg + J` | Theme wechseln (Hell / Dunkel)[cite: 1] |

---

## 🗺️ Entwicklungsstand & Roadmap

* [x] **v0.1.0-beta (Web):** Single-File-Architektur, vollständiger Block-Editor, Datenbanken mit 5 Ansichten, WebCrypto-Verschlüsselung, Exportfunktionen (JSON, Markdown)[cite: 1].
* [ ] **Mobile App:** Native Portierung mit flüssiger Touch-Bedienung und nativer Offline-Dateisystem-Anbindung.
* [ ] **Cloud-freier P2P-Sync:** Sichere Synchronisation über verschlüsselte Relay-Endpunkte oder Ordnerabgleich.