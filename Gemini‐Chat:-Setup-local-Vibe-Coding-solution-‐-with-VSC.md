# End-to-End Handbuch: Unlimitiertes & Kostenloses Vibe Coding

Dieses Handbuch führt dich durch das vollständige Setup für dein 100 % kostenloses, unlimitiertes Vibe Coding System. Die Konfiguration ist exakt auf deinen **HP Pavilion Desktop** (Intel Core i5-11400, 16 GB RAM, Windows 11) optimiert. Da die Berechnungen auf deiner CPU stattfinden, nutzen wir extrem effiziente Sprachmodelle, um maximale Geschwindigkeit zu garantieren.

---

## 1. Schritt: Ollama installieren & Modell herunterladen

Ollama fungiert als dein lokaler Server. Er führt das Gehirn der KI komplett offline auf deinem PC aus.

1. **Herunterladen:** Besuche die offizielle Webseite [ollama.com](https://ollama.com) und lade den Installer für **Windows** herunter.
2. **Installieren:** Führe die Datei `OllamaSetup.exe` aus und folge den Anweisungen. Nach der Installation siehst du ein kleines Lama-Symbol unten rechts in der Windows-Taskleiste.
3. **Modell laden:**
   * Drücke die **Windows-Taste** auf deiner Tastatur.
   * Tippe `cmd` ein und drücke **Enter** (die Windows-Eingabeaufforderung öffnet sich).
   * Kopiere den folgenden Befehl, füge ihn in das Fenster ein und bestätige mit **Enter**:
     ```cmd
     ollama run qwen2.5-coder:1.5b
     ```
   * *Hinweis:* Ollama lädt das ca. 1 GB große Modell herunter. Sobald der Fortschrittsbalken 100 % erreicht hat, ist das Modell einsatzbereit auf deiner Festplatte gespeichert. Du kannst das CMD-Fenster danach schließen.

---

## 2. Schritt: VS Code & KI-Erweiterung einrichten

Wir nutzen **Visual Studio Code** in Kombination mit der Open-Source-Erweiterung **Continue**. Diese Kombination erlaubt es dir, die KI direkt in deinen Code-Dateien arbeiten zu lassen.

1. **Erweiterung installieren:**
   * Öffne **VS Code**.
   * Klicke in der linken vertikalen Leiste auf das **Erweiterungen-Symbol** (vier Quadrate).
   * Suche nach `Continue` und klicke beim Eintrag **"Continue - Llama 3, GPT-4o, and Claude 3.5"** auf **Installieren**.
     https://docs.continue.dev/
   * Nach der Installation erscheint ein neues **"C"-Symbol** in der linken Leiste.

2. **Verbindung zur lokalen KI konfigurieren:**
   * Klicke auf das neue **Continue-Symbol**, um die Seitenleiste zu öffnen.
   * Klicke ganz unten in dieser Leiste auf das kleine **Zahnrad-Symbol** (Settings). Es öffnet sich die Datei `config.json`.
   * Ersetze den Inhalt komplett durch die folgende Konfiguration, damit die Erweiterung dein lokales Modell anspricht:

```json
{
  "models": [
    {
      "title": "Qwen 1.5B Coder",
      "provider": "ollama",
      "model": "qwen2.5-coder:1.5b"
    }
  ],
  "tabAutocompleteModel": {
    "title": "Qwen 1.5B Coder Autocomplete",
    "provider": "ollama",
    "model": "qwen2.5-coder:1.5b"
  }
}
```

3. **Speichern:** Drücke **Strg + S**, um die Datei zu speichern, und schließe sie wieder.

---

## 3. Schritt: Vibe-Coding-Befehle im Alltag

Dein System läuft jetzt unlimitiert und ohne Kosten. Wähle im Continue-Chatfenster (unten im Dropdown) das Modell **"Qwen 1.5B Coder"** aus. Hier sind die wichtigsten Tastenkombinationen für dein Vibe Coding:

* **KI-Chat (Strg + L):** Markiere Code in deinem Editor und drücke `Strg + L`. Der Code wird in die Chat-Seitenleiste geladen. Du kannst der KI jetzt auf Deutsch Fragen dazu stellen oder Änderungen verlangen (z. B. *"Schreibe eine Funktion, die diesen Datensatz filtert"*).
* **Inline-Generierung (Strg + I):** Klicke an eine beliebige Stelle in deiner Code-Datei und drücke `Strg + I`. Tippe deinen Wunsch ein (z. B. *"Erstelle ein HTML-Grundgerüst für eine moderne Rezept-Webseite"*). Die KI schreibt den Code in Echtzeit direkt in deine Datei.

---

## 4. Upgrade-Optionen bei Bedarf

Solltest du komplexere Logik programmieren wollen und die Wartezeit zweitrangig sein, kannst du im Windows-CMD-Fenster stärkere Modelle herunterladen und analog in der `config.json` eintragen:

* **Die goldene Mitte (Klüger, leicht langsamer):** `ollama run qwen2.5-coder:3b`
* **Das Maximum für deine CPU (Sehr klug, aber träge):** `ollama run qwen2.5-coder:7b`
