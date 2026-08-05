Dies ist eine umfassende Liste von wichtigen Begriffen aus der Welt der Künstlichen Intelligenz, basierend auf den zur Verfügung stehenden Quellen. Die Tabelle ist in thematische Blöcke unterteilt, um die Übersichtlichkeit zu wahren. Diese Liste fasst die Kernbegriffe der ueber 350 Seiten Quellenmaterial kompakt zusammen. 
*Erzeugt mit Notebook LM - 05.08.2026*

## 1. Grundlagen & Kernkonzepte

```mermaid
graph TD
    AI[Kuenstliche Intelligenz] --> ML[Maschinelles Lernen]
    AI --> SKI[Symbolische KI / Regelbasiert]
    ML --> DL[Tiefes Lernen / Deep Learning]
    DL --> GenAI[Generative KI]
    
    AI -- Unterteilt in --> WeakAI[Schwache KI / ANI]
    AI -- Ziel --> StrongAI[Starke KI / AGI]
    StrongAI --> ASI[Superintelligenz]
    ASI --> Singularity[Singularitaet]
    
    WeakAI --- Turing[Turing-Test]
```
**Quellen:** [Moterra](https://moterra.com/ai-map-simplified-understanding-ai-ml-dl-and-genai/), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf), [Coursera](https://www.coursera.org/de-DE/articles/ai-vs-deep-learning-vs-machine-learning-beginners-guide), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025)

| Begriff (DE) | Term (EN) | Einfache Erklaerung | Zusammenhang | Quelle (URL) |
| :--- | :--- | :--- | :--- | :--- |
| **Kuenstliche Intelligenz** | **Artificial Intelligence (AI)** | Computersysteme, die menschliche Faehigkeiten wie Sehen, Sprechen oder Entscheiden nachahmen. | Der umfassende Oberbegriff. | [Moterra](https://moterra.ai/blog/ai-map-simplified-understanding-ai-ml-dl-and-genai), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Maschinelles Lernen** | **Machine Learning (ML)** | Systeme lernen automatisch aus Mustern in Daten, statt explizit programmiert zu werden. | Teilmenge der KI. | [Coursera](https://www.coursera.org/de-DE/articles/ai-vs-deep-learning-vs-machine-learning-beginners-guide), [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/) |
| **Tiefes Lernen** | **Deep Learning (DL)** | ML mit kuenstlichen neuronalen Netzen, die viele Schichten („tief“) besitzen. | Teilmenge von ML. | [Coursera](https://www.coursera.org/de-DE/articles/ai-vs-deep-learning-vs-machine-learning-beginners-guide), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) |
| **Generative KI** | **Generative AI (GenAI)** | Eine Form der KI, die neue Inhalte (Texte, Bilder, Musik, Code) erschaft. | Teilbereich der KI. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **Starke KI** | **General AI (AGI)** | Eine theoretische KI, die jede kognitive Aufgabe so gut wie ein Mensch loesen kann. | Fernziel der Forschung. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [Canada.ca](https://our-languages.canada.ca/en/artificial-intelligence-terminology-concept-map-eng) |
| **Schwache KI** | **Narrow AI (ANI)** | KI, die fuer eine ganz spezifische Aufgabe (z.B. Schach) optimiert ist. | Fast alle heutigen Systeme. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Superintelligenz** | **Superintelligence (ASI)** | Eine KI, die die menschliche Intelligenz in allen Bereichen weit uebertrifft. | Folgt theoretisch auf die AGI. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Singularitaet** | **Singularity** | Zeitpunkt, ab dem KI sich so schnell selbst verbessert, dass Menschen nicht mehr folgen koennen. | Zukunftsszenario (ca. 2045). | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Turing-Test** | **Turing Test** | Ein Test von 1950: Kann eine KI im Chat so tun, als sei sie ein Mensch?. | Historischer Masstab fuer Intelligenz. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/) |
| **Algorithmus** | **Algorithm** | Eine genaue Schritt-fuer-Schritt-Vorschrift zur Loesung einer Aufgabe. | Mathematische Basis jeder Software. | [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |

## 2. Technik, Architektur & Sprachverarbeitung (NLP)

```mermaid
graph LR
    NLP[Sprachverarbeitung] --> LLM[Large Language Models]
    LLM --> Trans[Transformer-Architektur]
    Trans --> Att[Attention-Mechanismus]
    
    Data[Text-Input] --> Tok[Tokenisierung]
    Tok --> Emb[Embeddings / Vektoren]
    Emb --> VDB[Vektor-Datenbank]
    
    VDB --> RAG[RAG / Retrieval-Augmented Generation]
    RAG -- Verhindert --> Hallu[Halluzinationen]
    
    Trans --> MoE[MoE / Mixture of Experts]
    MoE -- Erhoeht --> Eff[Effizienz]
```

| Begriff (DE) | Term (EN) | Einfache Erklaerung | Zusammenhang | Quelle (URL) |
| :--- | :--- | :--- | :--- | :--- |
| **Grosses Sprachmodell** | **Large Language Model (LLM)** | Ein riesiges neuronales Netz, das darauf trainiert wurde, Sprache zu verstehen und zu erzeugen. | Basis fuer ChatGPT, Claude etc.. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/) |
| **Transformer** | **Transformer** | Die moderne Architektur, die paralleles Verarbeiten von Textzusammenhaengen erlaubt. | Das „T“ in GPT. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/) |
| **Attention-Mechanismus** | **Attention Mechanism** | Erlaubt der KI, die wichtigsten Teile einer Eingabe staerker zu gewichten. | Kerninnovation des Transformers. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Token** | **Token** | Die Basiseinheit (Wortteile oder Silben), in die Text fuer die KI zerlegt wird. | „Waehrung“ der KI-Verarbeitung. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **Tokenisierung** | **Tokenization** | Der Prozess der Zerlegung von Text in einzelne Tokens. | Erster Schritt der Textverarbeitung. | [dno](https://digitaleneuordnung.de/blog/ki-begriffe), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Embeddings** | **Embeddings** | Umwandlung von Woertern in Zahlenreihen (Vektoren), um Bedeutung berechenbar zu machen. | Basis fuer semantische Suche. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **RAG** | **Retrieval-Augmented Generation** | Die KI sucht vor der Antwort in externen Quellen (z.B. Internet), um Fakten zu pruefen. | Methode gegen Halluzinationen. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) |
| **Vektor-Datenbank** | **Vector Database** | Spezialisierte Datenbank, die Inhalte nach Bedeutung statt nach Schlagworten findet. | Essenziell fuer RAG-Systeme. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **Halluzination** | **Hallucination** | Die KI behauptet selbstbewusst falsche Fakten oder erfindet Quellen. | Bekanntes Problem bei LLMs. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/) |
| **Kontext-Fenster** | **Context Window** | Das „Kurzzeitgedaechtnis“ – wie viel Text die KI gleichzeitig verarbeiten kann. | Begrenzt die Laenge von PDFs/Chats. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) |
| **MoE / Sparse Models** | **Mixture of Experts (MoE)** | Architektur, bei der nur spezialisierte Teile eines Modells pro Anfrage aktiv sind. | Macht riesige Modelle effizienter. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Inferenz** | **Inference** | Die eigentliche Anwendung des fertigen Modells auf eine neue Frage. | Phase nach dem Training [1.10]. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Encoder** | **Encoder** | Teil des Modells, der Input verarbeitet und Repraesentationen erstellt. | Teil der Transformer-Architektur. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Decoder** | **Decoder** | Teil des Modells, der Output basierend auf Repraesentationen generiert. | GPT nutzt primuer den Decoder. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Softmax** | **Softmax** | Mathematische Funktion, die Ausgaben in Wahrscheinlichkeiten umwandelt. | Letzter Schritt vor der Token-Wahl. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Beam Search** | **Beam Search** | Algorithmus, der mehrere Textpfade parallel prueft, um das beste Ergebnis zu finden. | Methode zur Textgenerierung. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Latent Space** | **Latent Space** | Hochdimensionaler Raum, in dem das Netz seine internen Konzepte speichert. | Geometrie der Semantik. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Flash Attention** | **Flash Attention** | Ein technischer Trick, der die Attention-Berechnung massiv beschleunigt. | Ermoeglicht riesige Kontextfenster. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |

## 3. Training, Anpassung & Daten

```mermaid
graph TD
    Data[Big Data / Trainingsdaten] --> Pre[Pre-Training]
    Pre --> FM[Foundation Model / Basismodell]
    
    FM --> Fine[Fine-Tuning / Feinabstimmung]
    Fine --> SFT[Supervised Fine-Tuning]
    Fine --> LoRA[LoRA / QLoRA]
    
    FM --> Align[Alignment / RLHF & DPO]
    Align --> Asst[KI-Assistent]
    
    Train[Training] --> Over[Vermeidung von Overfitting]
    Train --> Epoch[Messung in Epochen]
```
**Quellen:** [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf)


| Begriff (DE) | Term (EN) | Einfache Erklaerung | Zusammenhang | Quelle (URL) |
| :--- | :--- | :--- | :--- | :--- |
| **Pre-Training** | **Pre-training** | Die „Schulzeit“: Training auf Billionen von Texten fuer Weltwissen. | Erzeugt ein Foundation Model. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Feinabstimmung** | **Fine-tuning** | Die „Berufsausbildung“: Anpassung an Spezialaufgaben (z.B. Medizin). | Schritt nach dem Pre-Training. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/) |
| **Ueberwachtes Lernen** | **Supervised Learning** | Lernen mit gelabelten Beispielen (Eingabe + richtige Ausgabe). | Haeufigste ML-Methode. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/) |
| **Unueberwachtes Lernen** | **Unsupervised Learning** | Das System sucht eigenstaendig nach Mustern ohne Vorgaben. | Genutzt fuer Clustering. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/) |
| **Bestaerkendes Lernen** | **Reinforcement Learning (RL)** | Lernen durch Belohnung und Bestrafung (Feedback) in einer Umgebung. | Wichtig fuer Spiele/Robotik. | [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **RLHF** | **Reinforcement Learning from Human Feedback** | Menschen bewerten KI-Antworten fuer mehr Hilfreichkeit und Sicherheit. | Macht aus Generatoren Assistenten. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **DPO** | **Direct Preference Optimization** | Modernere Methode zum Alignment ohne separates Belohnungsmodell. | Alternative zu PPO im Training. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **LoRA** | **Low-Rank Adaptation** | Effizientes Fine-tuning, bei dem nur winzige Teile geaendert werden. | Spart 99% der Rechenressourcen. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **QLoRA** | **QLoRA** | Kombination aus LoRA und Quantisierung fuer sparsamstes Training. | Training auf normalen PCs moeglich. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Epoch** | **Epoch** | Ein kompletter Durchlauf durch den gesamten Trainingsdatensatz. | Parameter fuer Trainingsdauer. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Overfitting** | **Overfitting** | Die KI lernt Daten auswendig statt Muster zu verstehen (versagt bei Neuem). | Haeufiger Trainingsfehler. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Catastrophic Forgetting** | **Catastrophic Forgetting** | KI vergisst altes Wissen, wenn sie auf eine neue Aufgabe trainiert wird. | Problem beim kontinuierlichen Lernen. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Zero-Shot Learning** | **Zero-shot Learning** | Die KI loest eine Aufgabe ohne vorheriges Beispiel, nur per Befehl. | Zeigt Generalisierungsfaehigkeit. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **Few-Shot Learning** | **Few-shot Learning** | Die KI bekommt 2–10 Beispiele im Prompt, um ein Muster zu verstehen. | Methode des In-Context Learning. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **Synthetische Daten** | **Synthetic Data** | Kuenstlich von KIs erzeugte Daten zum Training anderer KIs. | Loesung bei Datenknappheit. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **Scaling Laws** | **Scaling Laws** | Regel: Mehr Daten und Rechenkraft fuehren fast immer zu besserer KI. | Grund fuer enorme Investitionen. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Chinchilla-Optimum** | **Chinchilla Optimality** | Erkenntnis: Das optimale Verhaeltnis ist 20 Tokens pro Parameter. | Bestimmt effiziente Modellgroesse. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |

## 4. Prompting & Interaktion (Agenten & Protokolle)

```mermaid
graph TD
    User[Nutzer] --> Prompt[Eingabeaufforderung / Prompt]
    Prompt --> PE[Prompt Engineering]
    
    PE --> Tech[Techniken: Zero-Shot / Few-Shot / CoT]
    
    Agent[AI Agent / KI-Agent] --> Task[Aufgabenerledigung]
    Agent --> Tools[Tool Use / Function Calling]
    Agent --> MCP[Model Context Protocol]
    
    Reason[Reasoning Modelle] --> Think[Schrittweises Denken]
```
**Quellen:** [Digital Neuordnung](https://digitaleneuordnung.de/blog/ki-begriffe), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025)


| Begriff (DE) | Term (EN) | Einfache Erklaerung | Zusammenhang | Quelle (URL) |
| :--- | :--- | :--- | :--- | :--- |
| **Eingabeaufforderung** | **Prompt** | Die Anweisung oder Frage, die ein Mensch der KI gibt. | Schnittstelle zum Nutzer. | [dno](https://digitaleneuordnung.de/blog/ki-begriffe), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) |
| **Prompt Engineering** | **Prompt Engineering** | Die Kunst, Befehle so praezise zu formulieren, dass die KI optimal liefert. | Wichtiger Skill fuer Anwender. | [dno](https://digitaleneuordnung.de/blog/ki-begriffe), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **System Prompt** | **System Prompt** | Versteckte Grundanweisung, die Rolle/Regeln der KI festlegt (z.B. „Sei Lehrer“). | Definiert das Bot-Verhalten. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Chain-of-Thought** | **Chain-of-Thought (CoT)** | Technik, die KI anzuweisen „Schritt fuer Schritt“ zu denken. | Verbessert Logik massiv. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **Reasoning** | **Reasoning** | Faehigkeit einer KI, logisch zu schlussfolgern und Probleme zu durchdenken. | Kennzeichnet neue Modelle (o1). | [dno](https://digitaleneuordnung.de/blog/ki-begriffe), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) |
| **KI-Agent** | **AI Agent** | Autonomes System, das selbststaendig Aufgaben erledigt (z.B. Reise buchen). | Weiterentwicklung von Chatbots. | [dno](https://digitaleneuordnung.de/blog/ki-begriffe), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **AgentOps** | **AgentOps** | Die Bereitstellung, Ueberwachung und Verwaltung von KI-Agenten. | Infrastruktur fuer Agenten. | [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **MCP** | **Model Context Protocol** | Offener Standard, um KI-Modelle einfach mit Datenquellen zu verbinden. | „USB-C Anschluss“ fuer KI-Daten. | [dno](https://digitaleneuordnung.de/blog/ki-begriffe), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) |
| **Vibecoding** | **Vibecoding** | Apps bauen, indem man sie nur beschreibt, statt Code zu schreiben. | Neuer Trend in der Entwicklung. | [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) |
| **Multimodalitaet** | **Multimodality** | Faehigkeit, verschiedene Datentypen (Bild, Text, Audio) gleichzeitig zu verarbeiten. | Eigenschaft moderner Modelle. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) |
| **Prompt Injection** | **Prompt Injection** | Angriff, bei dem Nutzer Sicherheitsregeln durch Tricks umgehen. | Sicherheitsrisiko bei LLMs. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |

## 5. Computer Vision & Robotik

```mermaid
graph LR
    CV[Computer Vision] --> Obj[Objekterkennung]
    CV --> Diff[Diffusionsmodelle / Bildgenerierung]
    
    Robot[Robotik] --> Hum[Humanoide Roboter]
    Hum --> VLA[VLA-Modell / Vision-Language-Action]
    
    Lernen[Lernen] --> Imit[Imitation Learning]
    Lernen --> S2R[Sim2Real]
    
    Mech[Mechanik] --> Akt[Aktuatoren / Muskeln]
    Mech --> Prop[Propriozeption / Koerpergefuehl]
```
**Quellen:** [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [Digital Neuordnung](https://digitaleneuordnung.de/blog/ki-begriffe), [Canada.ca](https://our-languages.canada.ca/en/artificial-intelligence-terminology-concept-map-eng)

| Begriff (DE) | Term (EN) | Einfache Erklaerung | Zusammenhang | Quelle (URL) |
| :--- | :--- | :--- | :--- | :--- |
| **Computer Vision** | **Computer Vision** | Die Faehigkeit von Computern, Bilder/Videos zu „sehen“ und zu verstehen. | Genutzt fuer autonomes Fahren. | [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) |
| **Objekterkennung** | **Object Detection** | Das Identifizieren und Lokalisieren von Objekten in einem Bild. | Teilaufgabe von Computer Vision. | [Canada.ca](https://our-languages.canada.ca/en/artificial-intelligence-terminology-concept-map-eng) |
| **Diffusionsmodelle** | **Diffusion Models** | KI-Modelle, die Bilder durch schrittweises „Entrauschen“ erzeugen. | Basis fuer Midjourney/DALL-E. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Humanoider Roboter** | **Humanoid Robot** | Roboter in menschenaehnlicher Form (zwei Beine, zwei Arme). | Ziel: Nutzung menschl. Infrastruktur. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **VLA-Modell** | **Vision-Language-Action** | Modell, das sieht, Sprache versteht und direkt Bewegungen steuert. | „Gehirn“ fuer Allzweck-Roboter. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Aktuatoren** | **Actuators** | Die „Muskeln“ eines Roboters (Motoren), die Befehle in Bewegung umsetzen. | Kernkomponente der Hardware. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Propriozeption** | **Proprioception** | Das „Koerpergefuehl“ des Roboters (Wissen, wo die Gelenke sind). | Basis fuer koordinierte Bewegung. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Imitation Learning** | **Imitation Learning** | Roboter lernt durch Beobachtung und Nachahmung von Menschen. | Schneller als reines Ausprobieren. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Sim2Real** | **Sim2Real** | Faehigkeiten aus einer Computersimulation in die echte Welt uebertragen. | Ermoeglicht Millionen Uebungsstunden. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Moravec-Paradox** | **Moravec's Paradox** | Erkenntnis: Was fuer uns schwer ist (Schach), ist fuer KI leicht (und umgekehrt). | Erklaert langsame Robotik-Fortschritte. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |

## 6. Sicherheit, Ethik & Recht

```mermaid
graph TD
    Law[EU AI Act] --> Risk[Risikoklassen / Kritikalitaet]
    
    Safety[KI-Sicherheit] --> Align[Alignment / Werte-Anpassung]
    Safety --> Guard[Guardrails / Schutzschichten]
    Safety --> Red[Red Teaming / Stresstests]
    Safety --> HitL[Human-in-the-Loop]
    
    Ethics[Ethik] --> Trans[Transparenz & Erklaerbare KI]
    Ethics --> Bias[Vermeidung von Bias]
    
    Media[Medien] --> C2PA[Herkunftsnachweise]
    Media --> DF[Abwehr von Deepfakes]
```
**Quellen:** [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/), [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/)

| Begriff (DE) | Term (EN) | Einfache Erklaerung | Zusammenhang | Quelle (URL) |
| :--- | :--- | :--- | :--- | :--- |
| **EU AI Act** | **EU AI Act** | Weltweit erstes Gesetz zur Regulierung von KI nach Risikoklassen. | Rechtsrahmen in Europa. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/) |
| **Kritikalitaet** | **Criticality** | Mass fuer das Schadenspotenzial einer KI-Anwendung. | Basis fuer risikoadaptierte Regulierung. | [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Alignment** | **Alignment** | Sicherstellen, dass KI-Ziele mit menschlichen Werten uebereinstimmen. | Zentrales Sicherheitsproblem. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **P(doom)** | **P(doom)** | Geschaetzte Wahrscheinlichkeit einer existenziellen Katastrophe durch KI. | Debatte ueber KI-Risiken. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Constitutional AI** | **Constitutional AI** | KI trainiert sich selbst anhand einer „Verfassung“ (Regeln) auf Sicherheit. | Ansatz von Anthropic (Claude). | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Red Teaming** | **Red Teaming** | Gezielte Experten-Angriffe, um Sicherheitsluecken in KIs zu finden. | Teil der Qualitaetssicherung. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Guardrails** | **Guardrails** | Sicherheitsfilter, die verhindern, dass KI gefährliche Dinge ausgibt. | Schutzschicht fuer KI-Apps. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Human-in-the-Loop** | **Human-in-the-Loop** | Ein Mensch muss KI-Ergebnisse pruefen, bevor sie genutzt werden. | Sicherheitskonzept; Mensch bleibt im Loop. | [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Bias / Voreingenommenheit** | **Bias** | Systematische Fehler oder Diskriminierung durch einseitige Daten. | Problem der Fairness. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/) |
| **Erklaerbare KI** | **Explainable AI (XAI)** | Methoden, um die Entscheidungen „schwarzer Boxen“ verstehbar zu machen. |Fuer Vertrauen und Nachvollziehbarkeit. | [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/) |
| **Deepfake** | **Deepfake** | KI-generierte Medien, die Personen taeuschend echt imitieren. | Risiko fuer Desinformation. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **C2PA** | **C2PA** | Technischer Standard fuer digitale Herkunftsnachweise in Bildern. | Kampf gegen Deepfakes. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Model Drift** | **Model Drift** | Leistungsabfall einer KI, wenn sich die Aussenwelt nach dem Training aendert. | Problem im laufenden Betrieb. | [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/) |

## 7. Industrie, Medizin & Spezifikationen

```mermaid
graph TD
    I40[Industrie 4.0] --> DZ[Digitaler Zwilling]
    
    Norm[SMART Standards] --> Machine[Maschinenlesbarkeit]
    
    Ont[Ontologien] --> KG[Knowledge Graphs]
    KG --> Triple[Semantische Tripel]
    
    Med[KI in der Medizin] --> ACI[Ambient Clinical Intelligence]
    Med --> CDSS[Entscheidungshilfe]
```
**Quellen:** [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf), [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/)

| Begriff (DE) | Term (EN) | Einfache Erklaerung | Zusammenhang | Quelle (URL) |
| :--- | :--- | :--- | :--- | :--- |
| **Industrie 4.0** | **Industry 4.0** | Vernetzung der Produktion durch KI und Internet der Dinge (IoT). | Rahmen fuer industrielle KI. | [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Digitaler Zwilling** | **Digital Twin** | Virtuelles Abbild eines Objekts fuer Echtzeit-Simulationen. | Optimierung in der Produktion. | [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **SMART Standards** | **SMART Standards** | Normen, die direkt maschinenlesbar und fuer KIs ausfuehrbar sind. | Zukunft der Standardisierung. | [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Ontologie** | **Ontology** | Formale Beschreibung von Begriffen und Logik eines Fachgebiets. | Ermoeglicht Maschinensprache. | [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **Semantisches Tripel** | **Semantic Triple** | Fakten in der Form Subjekt-Praedikat-Objekt (z.B. „A arbeitet bei B“). | Basis fuer Wissensgraphen. | [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **ACI** | **Ambient Clinical Intelligence** | KI, die Arzt-Patient-Gespraeche automatisch dokumentiert. | Anwendung in der Medizin. | [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/) |
| **CDSS** | **Clinical Decision Support Systems** | Systeme, die Aerzten medizinische Empfehlungen geben. | Unterstuetzungssysteme. | [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/) |

## 8. Hardware & Kennzahlen

```mermaid
graph LR
    HW[Hardware] --> GPU[Grafikkarten / GPUs]
    HW --> Compute[Rechenleistung]
    
    Model[Modell-Groesse] --> Param[Parameter]
    Model --> Scaling[Scaling Laws]
    
    Opt[Optimierung] --> Chin[Chinchilla-Optimum]
    
    Eval[Bewertung] --> Perp[Perplexity / Vorhersageguete]
    Eval --> Soft[Softmax / Wahrscheinlichkeiten]
```
**Quellen:** [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf)

| Begriff (DE) | Term (EN) | Einfache Erklaerung | Zusammenhang | Quelle (URL) |
| :--- | :--- | :--- | :--- | :--- |
| **Parameter** | **Parameter** | Die „Stellschrauben“ im Modell, die gelerntes Wissen speichern. | Bestimmen Modellgroesse/-kraft. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf) |
| **GPU / Grafikkarte** | **Graphics Processing Unit** | Spezialchips, ideal fuer parallele KI-Berechnungen. | Hardware-Basis des KI-Booms. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Perplexity** | **Perplexity** | Mass fuer die Vorhersageguete eines Modells (niedrig = besser). | Metrik zur Modellbewertung. | [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) |
| **Big Data** | **Big Data** | Riesige Datenmengen, zu komplex fuer normale Programme. | Treibstoff fuer KI-Training. | [KI.NRW](https://www.ki.nrw/ki-schluesselbegriffe/), [Coursera](https://www.coursera.org/de-DE/articles/ai-vs-deep-learning-vs-machine-learning-beginners-guide) |
