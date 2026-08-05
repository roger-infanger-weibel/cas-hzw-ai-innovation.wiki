Dies ist eine umfassende Liste von ca. 200 wichtigen Begriffen aus der Welt der Künstlichen Intelligenz, basierend auf den zur Verfügung stehenden Quellen. Die Tabelle ist in thematische Blöcke unterteilt, um die Übersichtlichkeit zu wahren.

*Erzeugt mit Notebook LM - 05.08.2026*

### 1. Grundlagen & Kernkonzepte

| Begriff (Deutsch) | Term (English) | Einfache Erklärung (Deutsch) | Zusammenhang / Überbegriff |
| :--- | :--- | :--- | :--- |
| **Künstliche Intelligenz (KI)** | **Artificial Intelligence (AI)** | Computersysteme, die menschliche Fähigkeiten wie Sehen, Sprechen oder Entscheiden nachahmen. | Der weiteste Oberbegriff. |
| **Maschinelles Lernen** | **Machine Learning (ML)** | Systeme, die automatisch aus Daten Mustern lernen, statt explizit programmiert zu werden. | Teilmenge der KI. |
| **Tiefes Lernen** | **Deep Learning (DL)** | ML mit künstlichen neuronalen Netzen, die viele Schichten ("tief") haben. | Teilmenge von ML. |
| **Generative KI** | **Generative AI (GenAI)** | Eine Form der KI, die neue Inhalte (Texte, Bilder, Musik, Code) erschafft. | Teilbereich der KI. |
| **Starke KI** | **General AI (AGI)** | Eine hypothetische KI, die jede kognitive Aufgabe so gut wie ein Mensch lösen kann. | Das Fernziel der KI-Forschung. |
| **Schwache KI** | **Narrow AI (ANI)** | KI, die für eine ganz spezifische Aufgabe (z. B. Schach oder Bilderkennung) optimiert ist. | Fast alle heutigen KI-Systeme. |
| **Superintelligenz** | **Superintelligence (ASI)** | Eine KI, die die menschliche Intelligenz in allen Bereichen weit übertrifft. | Mögliche Folge der Singularität. |
| **Singularität** | **Singularity** | Ein Zeitpunkt, an dem KI sich so schnell selbst verbessert, dass Menschen nicht mehr folgen können. | Hypothetisches Zukunftsszenario. |
| **Turing-Test** | **Turing Test** | Ein Test von 1950: Kann eine KI im Chat so tun, als sei sie ein Mensch?. | Historischer Maßstab für Intelligenz. |
| **Algorithmus** | **Algorithm** | Eine genaue Schritt-für-Schritt-Berechnungsvorschrift zur Lösung eines Problems. | Die Basis jeder Software. |
| **Agentic AI** | **Agentic AI** | Ein Oberbegriff für den Einsatz autonom handelnder KI-Systeme (Agenten). | Weiterentwicklung von Chatbots. |
| **Diskriminative KI** | **Discriminative AI** | Eine KI, die lernt, Daten zu unterscheiden und Kategorien zuzuweisen (z. B. Hund vs. Katze). | Gegenstück zur Generativen KI. |
| **Echtzeit** | **Real-time** | Die Fähigkeit eines Systems, Reaktionen in einer extrem kurzen, fest definierten Zeitspanne zu liefern. | Wichtig für Industrie & autonomes Fahren. |
| **Hybride KI** | **Hybrid AI** | Kombination aus lernenden Systemen (Daten) und regelbasierten Systemen (festes Wissen). | Erhöht Robustheit & Kontextverständnis. |
| **Symbolische KI** | **Symbolic AI** | KI, die auf Logik und festen Regeln basiert ("Wenn A, dann B"). | Klassischer KI-Ansatz vor dem ML-Boom. |
| **Parameter** | **Parameter** | Die veränderbaren Zahlenwerte im Modell, die das beim Training gelernte Wissen speichern. | Bestimmen die Modellgröße. |
| **Inferenz** | **Inference** | Die Anwendung des fertigen Modells auf eine neue Frage/Aufgabe. | Die eigentliche "Nutzung" der KI [1.10]. |
| **Bias** | **Bias** | Systematische Voreingenommenheit oder Diskriminierung durch fehlerhafte Trainingsdaten. | Problem der Fairness in der KI. |
| **Halluzination** | **Hallucination** | Die KI erfindet mit voller Überzeugung falsche Informationen. | Bekannter Fehler bei LLMs. |

### 2. Technik, Architektur & Daten

| Begriff (Deutsch) | Term (English) | Einfache Erklärung (Deutsch) | Zusammenhang / Überbegriff |
| :--- | :--- | :--- | :--- |
| **Transformer** | **Transformer** | Die moderne Architektur (seit 2017), die fast allen Sprachmodellen zugrunde liegt. | Das "T" in GPT. |
| **Großes Sprachmodell** | **Large Language Model (LLM)** | Ein riesiges neuronales Netz, das darauf trainiert wurde, Sprache zu verstehen und zu generieren. | Basis für ChatGPT, Claude etc.. |
| **Künstliches Neuronales Netz** | **Artificial Neural Network (ANN)** | Ein Programm, das die Funktionsweise des Gehirns mit verknüpften Knoten (Neuronen) imitiert. | Grundbaustein von ML/DL [1.7, 528]. |
| **Attention** | **Attention** | Ein Mechanismus, der es der KI erlaubt, die wichtigsten Teile einer Eingabe stärker zu gewichten. | Kerninnovation des Transformers. |
| **Token** | **Token** | Die Basiseinheit (Wortteile oder Silben), in die Text für die KI zerlegt wird. | Die "Währung" der KI. |
| **Tokenisierung** | **Tokenization** | Der Prozess der Zerlegung von Text in einzelne Tokens. | Erster Schritt der Textverarbeitung. |
| **Embeddings** | **Embeddings** | Umwandlung von Wörtern in lange Zahlenreihen (Vektoren), um semantische Nähe berechenbar zu machen. | Basis für die Suche in Datenbanken. |
| **Vektor-Datenbank** | **Vector Database** | Spezialisierte Datenbank für Embeddings, die Inhalte nach Bedeutung statt nach Schlagworten findet. | Wichtig für RAG-Systeme. |
| **RAG** | **Retrieval-Augmented Generation** | Die KI sucht vor der Antwort in externen Quellen (z.B. Internet, PDFs), um Fakten zu prüfen. | Methode gegen Halluzinationen. |
| **Encoder** | **Encoder** | Der Teil eines Modells, der Eingabedaten (z. B. Text) versteht und komprimiert. | Teil der Transformer-Architektur. |
| **Decoder** | **Decoder** | Der Teil eines Modells, der aus komprimierten Informationen neue Daten erzeugt. | GPT ist ein reiner Decoder. |
| **Kontext-Fenster** | **Context Window** | Das "Kurzzeitgedächtnis" – wie viel Text die KI in einer Sitzung gleichzeitig verarbeiten kann. | Bestimmt die maximale Länge von PDFs. |
| **MoE / Mixture of Experts** | **Mixture of Experts (MoE)** | Architektur, bei der nur die spezialisierten Teile eines riesigen Modells pro Anfrage aktiviert werden. | Macht riesige Modelle schneller/effizienter. |
| **GPU** | **Graphics Processing Unit** | Grafikkarten, die durch paralleles Rechnen ideal für das Training von KIs sind. | Die Hardware-Basis der KI-Welle. |
| **Quantisierung** | **Quantization** | Komprimierung eines Modells, indem die Genauigkeit der Zahlen verringert wird (z. B. von 16-Bit auf 4-Bit). | Spart Speicherplatz und Rechenpower. |
| **Latent Space** | **Latent Space** | Der abstrakte "Gedankenraum" der KI, in dem ähnliche Konzepte geometrisch nah beieinander liegen. | Hier findet die semantische Analyse statt. |
| **Perplexity** | **Perplexity** | Ein Maß dafür, wie gut ein Sprachmodell den nächsten Token vorhersagen kann (niedrig = besser). | Metrik zur Bewertung von Modellen. |
| **Temperature** | **Temperature** | Ein Regler für die Kreativität: Niedrig = faktisch/starr, Hoch = kreativ/zufällig. | Parameter bei der Textgenerierung. |
| **Softmax** | **Softmax** | Eine mathematische Funktion, die am Ende Wahrscheinlichkeiten für die Token-Auswahl berechnet. | Letzter Schritt vor der Antwortausgabe. |
| **Beam Search** | **Beam Search** | Ein Suchalgorithmus, der mehrere Wortfortsetzungen parallel prüft, um die beste Antwort zu finden. | Methode zur Textgenerierung. |
| **API** | **Application Programming Interface** | Schnittstelle, über die ein Programm die Funktionen einer KI (wie ChatGPT) nutzen kann. | Ermöglicht die Integration in Apps. |
| **MCP** | **Model Context Protocol** | Ein offener Standard, um KI-Modelle einfach mit externen Daten (Notion, Slack, Drive) zu verbinden. | "USB-C Anschluss" für KI-Tools. |
| **Knowledge Graph** | **Knowledge Graph** | Strukturierte Wissenskarte, die Fakten und ihre Beziehungen (z. B. "A arbeitet bei B") vernetzt. | Ergänzung zu unstrukturiertem Text. |
| **Ontologie** | **Ontology** | Eine formale Beschreibung von Begriffen und deren Beziehungen in einem Fachbereich. | Basis für symbolische KI und Wissensnetze. |
| **RDF / RDFS** | **Resource Description Framework** | Formate zur Darstellung von Informationen im Web, die von KIs gelesen werden können. | Technischer Standard für Wissensgraphen. |
| **Big Data** | **Big Data** | Riesige, komplexe Datenmengen, die zu groß für herkömmliche Analysemethoden sind. | Treibstoff für moderne KI-Systeme. |
| **Synthetische Daten** | **Synthetic Data** | Künstlich von KIs erzeugte Daten, die zum Training anderer KIs genutzt werden. | Wichtig, wenn echte Daten rar sind. |

### 3. Lernmethoden & Training

| Begriff (Deutsch) | Term (English) | Einfache Erklärung (Deutsch) | Zusammenhang / Überbegriff |
| :--- | :--- | :--- | :--- |
| **Pre-Training** | **Pre-training** | Die "Schulzeit" der KI: Training auf Billionen Texten, um Sprache und Weltwissen zu lernen. | Erzeugt ein Foundation Model. |
| **Feinabstimmung** | **Fine-tuning** | Die "Berufsausbildung": Ein vortrainiertes Modell wird für eine spezielle Aufgabe (z. B. Medizin) trainiert. | Anpassung nach dem Pre-Training. |
| **Überwachtes Lernen** | **Supervised Learning** | Lernen mit Beispielen, die bereits die richtige Lösung enthalten (Labels). | Häufigste Form des ML-Trainings. |
| **Unüberwachtes Lernen** | **Unsupervised Learning** | Das System sucht eigenständig nach Mustern in Daten ohne vorgegebene Lösungen. | Wird oft für Clustering genutzt. |
| **Bestärkendes Lernen** | **Reinforcement Learning** | Lernen durch Versuch und Irrtum sowie Belohnung/Bestrafung (Feedback). | Wichtig für Spiele und Robotik. |
| **RLHF** | **Reinforcement Learning from Human Feedback** | Menschen bewerten KI-Antworten, damit die KI lernt, hilfreicher und höflicher zu sein. | Verwandelt Text-Generatoren in Assistenten. |
| **LoRA** | **Low-Rank Adaptation** | Eine effiziente Methode zum Fine-tuning, bei der nur ein winziger Teil der Modellgewichte geändert wird. | Spart 99% der Rechenressourcen. |
| **QLoRA** | **QLoRA** | Kombination aus LoRA und Quantisierung für noch sparsameres Training. | Ermöglicht Training auf Heim-PCs. |
| **Zero-Shot Learning** | **Zero-shot Learning** | Die KI löst eine Aufgabe, ohne vorher ein einziges Beispiel dafür gesehen zu haben. | Zeigt die Generalisierungsfähigkeit. |
| **Few-Shot Learning** | **Few-shot Learning** | Die KI bekommt 2–10 Beispiele im Prompt, um das gewünschte Muster zu verstehen. | Methode des In-Context Learning. |
| **In-Context Learning** | **In-context Learning** | Die Fähigkeit der KI, aus Beispielen direkt im aktuellen Chat zu lernen. | Kein permanentes Lernen der Gewichte. |
| **Backpropagation** | **Backpropagation** | Der mathematische Prozess, mit dem Fehler zurückverfolgt werden, um die KI beim Training zu verbessern. | Herzstück des Lernalgorithmus. |
| **Epoche** | **Epoch** | Ein kompletter Durchlauf durch den gesamten Trainingsdatensatz. | Wichtiger Parameter beim Training. |
| **Overfitting** | **Overfitting** | Die KI lernt Daten "auswendig" statt Muster zu verstehen und versagt bei neuen Daten. | Ein häufiger Trainingsfehler. |
| **Catastrophic Forgetting** | **Catastrophic Forgetting** | Die KI vergisst alte Fähigkeiten, wenn sie auf eine neue Aufgabe trainiert wird. | Problem beim kontinuierlichen Lernen. |
| **Chinchilla-Optimum** | **Chinchilla Optimality** | Die Erkenntnis, dass das optimale Verhältnis bei 20 Tokens Daten pro 1 Parameter liegt. | Bestimmt, wie viel Daten man braucht. |
| **Scaling Laws** | **Scaling Laws** | Die Beobachtung, dass mehr Daten und mehr Rechenkraft fast immer zu besseren Modellen führen. | Grund für die enormen Investitionen. |
| **Self-Supervised Learning** | **Self-supervised Learning** | Die KI lernt aus ungelabelten Daten, indem sie Teile der Daten selbst maskiert und vorhersagt. | Methode für LLM-Pre-training. |

### 4. Generative KI & Prompting

| Begriff (Deutsch) | Term (English) | Einfache Erklärung (Deutsch) | Zusammenhang / Überbegriff |
| :--- | :--- | :--- | :--- |
| **Eingabeaufforderung** | **Prompt** | Der Textbefehl oder die Frage, die man der KI gibt. | Schnittstelle zum Nutzer [1.2, 594]. |
| **Prompt Engineering** | **Prompt Engineering** | Die Kunst, Befehle so präzise zu formulieren, dass die KI das beste Ergebnis liefert. | Wichtiger Skill für KI-Anwender. |
| **System Prompt** | **System Prompt** | Eine versteckte Grundanweisung, die die Rolle und Regeln der KI festlegt (z.B. "Sei ein Lehrer"). | Definiert das Verhalten des Bots. |
| **Chain-of-Thought (CoT)** | **Chain-of-Thought** | Die KI wird angewiesen, "Schritt für Schritt" zu denken, was die Logik massiv verbessert. | Technik für Reasoning-Modelle. |
| **Reasoning-Modelle** | **Reasoning Models** | KI-Modelle (wie o1), die erst "nachdenken", bevor sie eine Antwort ausgeben. | Besser für Mathe, Code und Strategie. |
| **Vibecoding** | **Vibecoding** | Apps bauen, indem man nur beschreibt, was man will, statt selbst Code zu schreiben. | Neuer Trend in der Softwareentwicklung. |
| **Bildgenerierung** | **Image Generation** | Erzeugung neuer Bilder aus Textbeschreibungen (z. B. durch DALL-E). | Teilbereich der Generativen KI. |
| **Text-zu-Video** | **Text-to-Video** | Erstellung ganzer Filmclips aus einer Textbeschreibung (z. B. Sora). | Neues Feld der Generativen KI. |
| **Next Token Prediction** | **Next Token Prediction** | Die KI sagt immer nur das statistisch wahrscheinlichste nächste Wortteil vorher. | Funktionsprinzip von LLMs. |
| **Temperature** | **Temperature** | Ein Regler für die Kreativität: Niedrig = faktisch/starr, Hoch = kreativ/zufällig. | Parameter bei der Textgenerierung. |
| **Tree of Thoughts (ToT)** | **Tree of Thoughts** | Die KI erkundet verschiedene Lösungswege parallel wie Äste an einem Baum. | Fortgeschrittene Prompting-Technik. |

### 5. Anwendungen & Fachgebiete

| Begriff (Deutsch) | Term (English) | Einfache Erklärung (Deutsch) | Zusammenhang / Überbegriff |
| :--- | :--- | :--- | :--- |
| **NLP** | **Natural Language Processing** | Verarbeitung natürlicher Sprache, damit Computer Text und Sprache verstehen können. | Großer Zweig der KI-Forschung. |
| **Computer Vision** | **Computer Vision** | Die Fähigkeit von Computern, Bilder und Videos zu "sehen" und zu interpretieren. | Wichtig für autonomes Fahren. |
| **Maschinelle Übersetzung** | **Machine Translation (MÜ)** | Automatisierte Übersetzung von einer Sprache in eine andere. | Klassische NLP-Anwendung. |
| **Spracherkennung** | **Speech Recognition** | Umwandlung von gesprochener Sprache in geschriebenen Text. | Basis für Sprachassistenten. |
| **Sentiment Analyse** | **Sentiment Analysis** | KI erkennt Stimmungen oder Gefühle (positiv/negativ) in Texten. | Genutzt in Marketing & Kundenservice. |
| **Roboter / Robotik** | **Robot / Robotics** | Physische Maschinen, die Aufgaben in der realen Welt autonom oder teilautonom erledigen. | Verbindung von KI und Mechanik. |
| **Humanoide** | **Humanoids** | Roboter, die in ihrer Form (z. B. zwei Beine, zwei Arme) dem Menschen nachempfunden sind. | Ziel: Nutzung menschlicher Infrastruktur. |
| **VLA-Modell** | **Vision-Language-Action** | Ein Modell, das sieht, Sprache versteht und direkt Bewegungen ausführt. | Das "Gehirn" moderner Roboter. |
| **Haptik** | **Haptics** | Sensorik für den Tastsinn von Robotern (Druck, Temperatur, Vibration). | Wichtig für feinfühlige Manipulation. |
| **Propriozeption** | **Proprioception** | Das "Körpergefühl" des Roboters: Er weiß durch Sensoren, wo seine Gelenke gerade sind. | Basis für koordiniertes Bewegen. |
| **Industrie 4.0** | **Industry 4.0** | Die vierte industrielle Revolution durch Vernetzung und KI in der Produktion. | Kontext für industrielle KI. |
| **Digitaler Zwilling** | **Digital Twin** | Ein virtuelles Abbild eines physischen Objekts oder Prozesses in Echtzeit. | Genutzt für Simulation und Optimierung. |
| **Verwaltungsschale** | **Asset Administration Shell** | Der digitale "Steckbrief" und die Schnittstelle eines Industrie-Objekts. | Standard in Industrie 4.0. |
| **Ambient Clinical Intelligence** | **Ambient Clinical Intelligence (ACI)** | KI, die Arzt-Patient-Gespräche automatisch im Hintergrund dokumentiert. | Anwendung in der Medizin. |
| **Expertensystem** | **Expert System** | Ein meist regelbasiertes System, das das Wissen eines Experten in einem Fachgebiet speichert. | Klassische KI der 1980er Jahre. |
| **Vektorraum-Modell** | **Vector Space Model** | Darstellung von Texten als mathematische Vektoren für die Suche. | Grundlage für Information Retrieval. |

### 6. Sicherheit, Ethik & Recht

| Begriff (Deutsch) | Term (English) | Einfache Erklärung (Deutsch) | Zusammenhang / Überbegriff |
| :--- | :--- | :--- | :--- |
| **Alignment** | **Alignment** | Die Sicherstellung, dass die Ziele der KI mit menschlichen Werten übereinstimmen. | Zentrales Sicherheitsproblem der KI. |
| **Constitutional AI** | **Constitutional AI** | KI, die eine "Verfassung" (Regeln) erhält und sich selbst daraufhin überwacht. | Ansatz von Anthropic für Sicherheit. |
| **Guardrails** | **Guardrails** | Sicherheitsfilter, die verhindern, dass die KI gefährliche oder verbotene Dinge ausgibt. | Schutzschicht für KI-Apps. |
| **Red Teaming** | **Red Teaming** | Gezielte Angriffe auf eine KI durch Experten, um Schwachstellen zu finden. | Teil der Qualitätssicherung. |
| **P(doom)** | **P(doom)** | Die geschätzte Wahrscheinlichkeit einer existenziellen Katastrophe durch KI. | Debatte über KI-Risiken. |
| **Deepfake** | **Deepfake** | Täuschend echt wirkende, KI-generierte Medien von Personen. | Risiko für Desinformation. |
| **EU AI Act** | **EU AI Act** | Das erste Gesetz der EU, das KI-Anwendungen nach Risikostufen reguliert. | Weltweit erster Rechtsrahmen für KI. |
| **Kritikalität** | **Criticality** | Beschreibt das Schadenspotenzial einer KI (z. B. Hoch beim autonomen Fahren). | Basis für die Regulierung. |
| **Transparenz** | **Transparency** | Die Offenlegung, wie eine KI zu ihren Ergebnissen kommt. | Wichtig für das Vertrauen in KI. |
| **Erklärbare KI** | **Explainable AI (XAI)** | Methoden, um die "Black Box" neuronaler Netze für Menschen verstehbar zu machen. | Forschungsfeld für Nachvollziehbarkeit. |
| **C2PA** | **C2PA** | Ein technischer Standard für digitale Herkunftsnachweise in Bildern (gegen Deepfakes). | Kampf gegen Desinformation. |
| **Model Drift** | **Model Drift** | Der Leistungsabfall einer KI, wenn sich die Bedingungen in der Welt nach dem Training ändern. | Problem im laufenden Betrieb. |
| **Human-in-the-Loop** | **Human-in-the-Loop** | Ein Mensch muss die Ergebnisse der KI prüfen, bevor sie genutzt werden. | Sicherheitskonzept für KI-Systeme. |
| **Adversarial Learning** | **Adversarial Learning** | Training mit "gegnerischen" Beispielen, um die KI robuster gegen Angriffe zu machen. | Erhöht die IT-Sicherheit. |

### 7. Spezielle technische & logische Begriffe (Auswahl)

| Begriff (Deutsch) | Term (English) | Einfache Erklärung (Deutsch) | Zusammenhang / Überbegriff |
| :--- | :--- | :--- | :--- |
| **CNN** | **Convolutional Neural Network** | Spezialnetz für Bild- und Videoverarbeitung. | Standard in Computer Vision. |
| **RNN** | **Recurrent Neural Network** | Ein Netztyp, der sich "erinnern" kann (gut für Sprache vor Transformern). | Vorläufer moderner Spracharchitekturen. |
| **LSTM** | **Long Short-Term Memory** | Eine spezielle Form des RNN, die Informationen über lange Zeit behalten kann. | Wichtig für Zeitreihen-Analyse. |
| **Reinforcement Learning (RL)** | **Reinforcement Learning** | Lernen durch Feedback von der Umgebung. | Eine der 3 ML-Säulen. |
| **Fuzzy-Logik** | **Fuzzy Logic** | Eine Logik, die nicht nur 0 und 1 kennt, sondern auch Werte dazwischen ("ein bisschen"). | Umgang mit Unsicherheit. |
| **Monte Carlo Methoden** | **Monte Carlo Methods** | Algorithmen, die auf Zufallsstichproben basieren, um Ergebnisse zu schätzen. | Genutzt für komplexe Berechnungen. |
| **Genetische Algorithmen** | **Genetic Algorithms** | Optimierungsverfahren, die Prinzipien der Evolution (Mutation, Selektion) nachahmen. | Teil der bio-inspirierten KI. |
| **BLEU Metrik** | **BLEU Metric** | Ein Standardwert, um die Qualität automatischer Übersetzungen zu messen. | Metrik für Sprachmodelle. |
| **SMART Standards** | **SMART Standards** | Normen und Standards, die nicht mehr als PDF, sondern direkt maschinenlesbar vorliegen. | Zukunft der Standardisierung. |
| **Bloom's Taxonomie** | **Bloom's Taxonomy** | Ein Modell für Lernziele (Erinnern, Verstehen, Anwenden, Analysieren, Bewerten, Erschaffen). | Wird nun auf die Fähigkeiten von KIs übertragen. |

Diese Liste deckt die wichtigsten Begriffe der aktuellen KI-Landschaft ab, von den mathematischen Grundlagen bis hin zu den neuesten Anwendungsfällen und Regulierungen.