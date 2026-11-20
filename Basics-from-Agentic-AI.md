<img width="785" height="88" alt="image" src="https://github.com/user-attachments/assets/71a6acb2-4963-430e-a566-8d422b61f78c" />

# Vom Prompt zum KI-Agenten: Die 3 Stufen der KI-Entwicklung

<img alt="Gemini_Generated_Image_fnuc53fnuc53fnuc" src="https://github.com/user-attachments/assets/f79bff86-c5b4-43a9-99e4-817205956f33" />

Hier sind klare Beispiele für die drei Stufen anhand eines praktischen Anwendungsfalls (z. B. einem KI-Assistenten für die Verwaltung oder den Kundenservice):

---

### 1. Stufe: Prompt Engineering (Was soll das Modell tun?)

* **Beispiel für die Anweisung:**
> „Du bist ein freundlicher Kundenservice-Mitarbeiter einer Schweizer Gemeinde. Antworte höflich auf Schweizerdeutsch, halte dich kurz und formatiere deine Antwort immer als Stichwortliste.“
> 
> 


* **Was hier passiert:** Du definierst rein über den Text, **wie** die KI sich verhalten, welche Rolle sie einnehmen und wie die Ausgabe aussehen soll. Es gibt noch keinen Zugriff auf externe Daten oder Steuerungssysteme.



---

### 2. Stufe: Context Engineering (Welche Informationen erhält das Modell?)

* **Beispiel für den Kontext:**
* **Retrieved Knowledge (RAG):** Die KI bekommt zusätzlich das offizielle Reglement der Gemeinde zum Thema „Hundehalter-Abmeldung“ aus einer PDF-Datei oder Datenbank eingespeist.


* **Memory / Gesprächsverlauf:** Die KI weiß bereits aus vorherigen Nachrichten, dass der Bürger in Zürich wohnt und seinen Hund gestern schon erwähnte.


* **Tool Results:** Die KI hat im Hintergrund frisch die aktuellen Öffnungszeiten des Gemeindeamts per Schnittstelle abgerufen.


* **Was hier passiert:** Der reine Prompt wird mit **wichtigem Zusatzwissen und Daten** angereichert, damit die KI eine präzise und auf den Nutzer zugeschnittene Antwort geben kann.



---

### 3. Stufe: Harness Engineering (Wie steuern und sichern wir den Prozess verlässlich?)

* **Beispiel für das System-Rumherum (Harness = das schützende und steuernde „Geschirr“):**
* **Tool Infrastructure & Control Flow:** Der Agent entscheidet eigenständig, ob er zuerst das Reglement liest, danach die Öffnungszeiten prüft und ob er im System ein Ticket eröffnen muss.


* **Validation & Security:** Bevor die Antwort an den Bürger rausgeht, prüft ein automatisierter Filter (Guardrail), ob sensible Personendaten enthalten sind oder ob die KI etwas Falsches behauptet hat.


* **Human Oversight:** Wenn die KI sich bei einer rechtlichen Auskunft unsicher ist, stoppt das System den Prozess automatisch und übergibt den Fall zur Freigabe an einen menschlichen Mitarbeiter.




* **Was hier passiert:** Die KI läuft nicht mehr isoliert, sondern ist eingebettet in eine **kontrollierte Software-Architektur**, die Sicherheit, Fehlerbehandlung und echte Arbeitsabläufe garantiert.



---

Hier sind klare Beispiele für die drei Stufen anhand eines praktischen Anwendungsfalls (z. B. einem KI-Assistenten für die Verwaltung oder den Kundenservice):

---

### 1. Stufe: Prompt Engineering (Was soll das Modell tun?)

* **Beispiel für die Anweisung:**
> „Du bist ein freundlicher Kundenservice-Mitarbeiter einer Schweizer Gemeinde. Antworte höflich auf Schweizerdeutsch, halte dich kurz und formatiere deine Antwort immer als Stichwortliste.“
> 
> 


* **Was hier passiert:** Du definierst rein über den Text, **wie** die KI sich verhalten, welche Rolle sie einnehmen und wie die Ausgabe aussehen soll. Es gibt noch keinen Zugriff auf externe Daten oder Steuerungssysteme.



---

### 2. Stufe: Context Engineering (Welche Informationen erhält das Modell?)

* **Beispiel für den Kontext:**
* **Retrieved Knowledge (RAG):** Die KI bekommt zusätzlich das offizielle Reglement der Gemeinde zum Thema „Hundehalter-Abmeldung“ aus einer PDF-Datei oder Datenbank eingespeist.


* **Memory / Gesprächsverlauf:** Die KI weiß bereits aus vorherigen Nachrichten, dass der Bürger in Zürich wohnt und seinen Hund gestern schon erwähnte.


* **Tool Results:** Die KI hat im Hintergrund frisch die aktuellen Öffnungszeiten des Gemeindeamts per Schnittstelle abgerufen.


* **Was hier passiert:** Der reine Prompt wird mit **wichtigem Zusatzwissen und Daten** angereichert, damit die KI eine präzise und auf den Nutzer zugeschnittene Antwort geben kann.



---

### 3. Stufe: Harness Engineering (Wie steuern und sichern wir den Prozess verlässlich?)

* **Beispiel für das System-Rumherum (Harness = das schützende und steuernde „Geschirr“):**
* **Tool Infrastructure & Control Flow:** Der Agent entscheidet eigenständig, ob er zuerst das Reglement liest, danach die Öffnungszeiten prüft und ob er im System ein Ticket eröffnen muss.


* **Validation & Security:** Bevor die Antwort an den Bürger rausgeht, prüft ein automatisierter Filter (Guardrail), ob sensible Personendaten enthalten sind oder ob die KI etwas Falsches behauptet hat.


* **Human Oversight:** Wenn die KI sich bei einer rechtlichen Auskunft unsicher ist, stoppt das System den Prozess automatisch und übergibt den Fall zur Freigabe an einen menschlichen Mitarbeiter.




* **Was hier passiert:** Die KI läuft nicht mehr isoliert, sondern ist eingebettet in eine **kontrollierte Software-Architektur**, die Sicherheit, Fehlerbehandlung und echte Arbeitsabläufe garantiert.



---



# Architektur-Vergleich: Von Agenten bis zu modularem Code

Bei der Architektur moderner KI-Systeme (insbesondere LLM-basierten Anwendungen) gibt es neben den klassischen Ansätzen **Single-Agent**, **Multi-Agent** und **Code-Sharing modular** (Modularen Code-Bibliotheken) eine Reihe anderer, innovativer Architekturmuster. 

Hier ist eine Übersicht über die bekanntesten Ansätze und die wichtigsten Alternativen, die dazwischen oder darüber hinaus existieren.

---

## Die 3 klassischen Ansätze im Schnellüberblick

*   **Single-Agent:** Ein zentrales LLM steuert den gesamten Ablauf (oft angereichert mit Tools/Funktionen). Einfach umzusetzen, stösst aber bei hochkomplexen Aufgaben schnell an Grenzen.
*   **Multi-Agent:** Mehrere spezialisierte Agenten arbeiten kollaborativ zusammen (z. B. AutoGen, CrewAI). Stark für komplexe, verteilte Aufgaben, aber teuer (viele API-Calls) und schwer zu steuern (Gefahr von Endlosschleifen).
*   **Code-Sharing modular (Klassisch):** Kein "Agent" im autonomen Sinne, sondern deterministischer Code (Funktionen/Klassen), den verschiedene Systemteile aufrufen. Bietet maximale Kontrolle, ist aber unflexibel bei unstrukturierten Aufgaben.

---

## Weitere Optionen & Hybrid-Architekturen

Wenn Ihnen Single-Agenten zu limitiert und Multi-Agenten-Systeme zu komplex oder unberechenbar sind, gibt es hervorragende Zwischenstufen und alternative Paradigmen:

### 1. Router-basierte Architekturen (LLM-Routing)
Anstatt dass Agenten autonom miteinander diskutieren, gibt es einen zentralen, deterministischen **Router** (entweder ein sehr schnelles, günstiges LLM oder klassischer Code). 
*   **Funktionsweise:** Der User stellt eine Frage. Der Router analysiert die Absicht (Intent) und leitet die Anfrage gezielt an *genau ein* spezialisiertes Modul oder ein kleineres Modell weiter.
*   **Vorteil:** Extrem kosteneffizient, schnell und vorhersagbar. Kein unkontrolliertes "Ping-Pong" wie bei Multi-Agenten-Systemen.

### 2. State Graphs & Feste Pipelines (Linear/Graph-basiert)
Dieses Muster wird durch Frameworks wie **LangGraph** oder **LlamaIndex Workflows** umgesetzt. 
*   **Funktionsweise:** Statt autonomen Agenten baut man einen gerichteten Graphen (State Graph) oder eine feste Pipeline (Chain). Das LLM entscheidet an Weggabelungen nur, welchen vordefinierten Pfad (Code oder LLM-Schritt) es als Nächstes nimmt.
*   **Vorteil:** Perfekte Mischung aus Code-Kontrolle und LLM-Flexibilität. Der Zustand (State) wird sauber über den gesamten Prozess mitgeführt.

### 3. Das "Manager-Worker" (Hierarchisches) Muster
Eine kontrolliertere, top-down strukturierte Form des Multi-Agenten-Ansatzes. 
*   **Funktionsweise:** Ein "Manager-Agent" erhält die Aufgabe, bricht sie in Teilaufgaben auf und delegiert sie an "Worker-Agenten" oder reine Code-Skripte. Die Worker dürfen *nicht* untereinander kommunizieren, sondern reporten ausschliesslich an den Manager.
*   **Vorteil:** Verhindert das Chaos und die unkontrollierten API-Kosten von autonomen Peer-to-Peer-Multi-Agenten-Systemen.

### 4. Semantic Kernel / Plugin-Architekturen
Bekannt durch Microsofts Semantic Kernel oder native OpenAI Plugins.
*   **Funktionsweise:** Ein Single-Agent wird mit einer dynamisch ladbaren Bibliothek von "Plug-ins" (Code oder Prompts) ausgestattet. Das System verhält sich modular wie beim Code-Sharing, aber die Orchestrierung (welches Plugin wann geladen wird) übernimmt das LLM nativ über Vektorsuchen (Semantic Chunking von Fähigkeiten).

### 5. Small Language Models (SLMs) Edge-Verbund
Anstatt ein riesiges Agenten-Netzwerk mit teuren Modellen (wie GPT-4o oder Claude 3.5) zu betreiben, geht der Trend hin zu hochspezialisierten, lokal laufenden Mini-Modellen (z. B. Phi-Reihe, Llama-Mini-Modelle).
*   **Funktionsweise:** Jedes Modul ist ein winziges, auf genau *eine* Aufgabe feingetuntes Modell (z. B. eines nur für SQL-Generierung, eines nur für Textzusammenfassung).
*   **Vorteil:** Extrem datenschutzfreundlich, läuft lokal, minimale Latenz und keine API-Kosten.

---

## Direkter Vergleich der Optionen

| Architektur | Flexibilität | Vorhersagbarkeit (Determinismus) | Kosten / Ressourcen | Komplexität bei der Entwicklung |
| :--- | :--- | :--- | :--- | :--- |
| **Single-Agent** | Mittel | Mittel | Niedrig-Mittel | Niedrig |
| **Multi-Agent (Peer-to-Peer)** | Riesig | Sehr niedrig | Sehr hoch | Sehr hoch |
| **Code-Sharing (Modular)** | Niedrig | Perfekt (100%) | Minimal | Niedrig-Mittel |
| **Router-Architektur** | Mittel-Hoch | Hoch | Niedrig | Mittel |
| **State Graph (LangGraph)** | Hoch | Hoch | Mittel | Hoch |

---

## Fazit & Empfehlung

Wenn Sie nach dem besten Weg suchen, der **Modularität (Code-Sharing)** mit der **Intelligenz von Agenten** verbindet, ohne im Multi-Agenten-Chaos zu versinken, ist eine **Graph- bzw. Pipeline-Architektur** oder eine **Router-Architektur** meistens die beste Wahl für produktionsreife Software.
