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

Möchtest du zu einer dieser Stufen ein konkretes Code-Beispiel oder einen tieferen Einblick?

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

Möchtest du zu einer dieser Stufen ein konkretes Code-Beispiel oder einen tieferen Einblick?