<div style="display: flex; align-items: center; gap: 14px; padding: 12px 16px; margin: 12px 0 20px 0; border-left: 4px solid #2563eb; border-radius: 6px; background: linear-gradient(90deg, rgba(37, 99, 235, 0.08) 0%, rgba(124, 58, 237, 0.05) 100%);">
  <div style="flex-shrink: 0; width: 36px; height: 36px; border-radius: 8px; background: #2563eb; color: #ffffff; display: flex; align-items: center; justify-content: center;">
    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M4 19.5v-15A2.5 2.5 0 0 1 6.5 2H20v20H6.5a2.5 2.5 0 0 1 0-5H20"/>
      <path d="m14 6 1 2 2 1-2 1-1 2-1-2-2-1 2-1Z"/>
    </svg>
  </div>
  <div style="line-height: 1.4;">
    <div style="font-weight: 600; font-size: 0.98em;">Erstellt mit Gemini Notebook</div>
    <div style="font-size: 0.86em; opacity: 0.82;">Quellengestützte Aufbereitung und Strukturierung im Rahmen des Dokuments.</div>
  </div>
</div>

# HWZ CAS AI Innovation Management: Kompakte KI-Tools, Technologien & Tech-Stack Übersicht 

*Basierend auf 27 Quellen*

Dieses Referenzdokument bietet eine hochkonzentrierte, schnell scannbare Übersicht aller relevanten KI-Tools, Entwickler-Plattformen, Programmiersprachen, ML-Frameworks und Automations-Infrastrukturen aus dem Studiengang CAS AI Innovation Management (HWZ Hochschule für Wirtschaft Zürich) sowie dem IBM AI Developer Professional Certificate. Alle Technologien sind prägnant beschrieben, in ihren primären Einsatzbereichen eingeordnet und mit exakten Kurs-Kürzeln sowie PDF-Foliensätzen beziehungsweise Seitenzahlen referenziert (das vollständige Kürzelverzeichnis befindet sich in Kapitel 6).

## 1. Generative KI-Tools & KI-Assistenten (LLMs & Multi-Modal)

Generative KI-Tools und Large Language Models (LLMs) bilden das Fundament moderner Wissensarbeit, Inhaltsgenerierung und multimodaler Analyse. Sie variieren hinsichtlich Kontextfenster, Datenschutz, Ökosystem-Anbindung und Agenten-Fähigkeiten.

| Tool / Plattform | Kurzbeschreibung & Primärer Einsatzbereich | Seminar-Referenz |
|---|---|---|
| **ChatGPT (OpenAI)** | Führender Allround-Assistent (Modelle: GPT-6, GPT-6.1, Codex). Einsatz für allgemeine Textarbeit, Code-Generierung, multimodale Analyse (Sprache/Bild) und autonome Browser-Agenten-Tasks. | [AUC] S. 56, 60, [AAT] S. 16 |
| **Anthropic Claude** | Leistungsfähiger KI-Assistent (Modelle: Claude 5.5 Opus, Sonnet, Haiku). Spezialisiert auf präzises Schreiben, tiefgehende Dokumentenanalyse, komplexes Coding und lokale Desktop-Steuerung. | [AUC] S. 56, 60, [AGA] S. 21 |
| **Google Gemini** | Multimodaler Assistent mit nativer Anbindung an Google Workspace (Modell: Gemini 4 Argon, 3.8 Flash). Bietet extrem lange Kontextfenster, Deep Research und konfigurierbare KI-Gems. | [AUC] S. 57, 76, [AAT] S. 16 |
| **Mistral AI / Le Chat** | Europäische KI-Plattform (Frankreich) mit Open-Weight-Modellen (Mistral Large 4). Ideal für datenschutzsensible Unternehmenskontexte mit striktem EU/CH-Hosting. | [AUC] S. 57, 61, [AMG] S. 18 |
| **Apertus 1.5** | Schweizer Open-Weight LLM (entwickelt von ETH Zürich, EPFL und CSCS). Vollständig transparent (Code, Daten, Gewichte), mehrsprachig und lokal/On-Premises betreibbar. | [AUC] S. 61, [AMG] S. 18 |
| **Perplexity AI** | KI-gestützte Such- und Recherchemaschine mit direkter Quellennachweisung in Echtzeit. Einsatz für schnelle Marktüberblicke, Recherchen und Faktenchecks ohne Halluzinationen. | [AUC] S. 58 |
| **Google NotebookLM** | Quellenbasierter Wissensassistent. Verarbeitet ausschliesslich hochgeladene Dokumente (PDFs, Notizen) ohne Halluzinationen und generiert automatische Audio-Overviews. | [AUC] S. 58, [AAT] S. 14 |
| **Midjourney & FLUX** | Spezialisierte Generative-KI-Modelle für fotorealistische Bildgenerierung, Grafikerstellung, Konzept-Design und visuelle Prototypen via Text-Prompts. | [AUC] S. 59 |
| **HeyGen & Synthesia** | Plattformen zur automatisierten Erstellung KI-generierter Video-Avatare und Schulungsvideos mit mehrsprachiger Stimm-Synchronisation. | [AUC] S. 59 |
| **ElevenLabs** | KI-Sprachsynthese-Plattform für fotorealistisches Text-to-Speech, Stimmklonen und automatisiertes Dubbing von Audioinhalten. | [AUC] S. 59 |

## 2. Vibe-Coding, Prototyping & Entwickler-Tools

Neue KI-native Entwicklungsumgebungen und Prompt-to-App-Plattformen ermöglichen das sogenannte «Vibe Coding» – die rapid-iterative Applikationserstellung mittels natürlicher Sprache und agiler Interaktion.

| Tool / Plattform | Kurzbeschreibung & Primärer Einsatzbereich | Seminar-Referenz |
|---|---|---|
| **Google Antigravity** | Prompt-Driven Development (PDD) Plattform für rapid-iteratives Prototyping. Ermöglicht die automatisiert unterstützte Erstellung von Data-Crawlern, REST-APIs und Web-Interfaces. | [AUC] S. 143, [AGA] S. 13 |
| **Bolt.new & Bolt.diy** | KI-gestütztes UI- und Fullstack-Generierungstool. Erstellt aus einem einzelnen Prompt vollständige, lauffähige Single-Page Web-Apps und CRUD-Dashboards inklusive API-Anbindung. | [BOLT-PRJ] S. 1–5, [IBM-09] S. 1–3 |
| **Cursor & Claude Code** | KI-native Code-Editoren und Terminal-Agenten. Bieten kontextbewusste Autovervollständigung, automatisierte Fehlerbehebung und mehrdateiliges Refactoring. | [AUC] S. 55, 142, [IBM-09] S. 2 |
| **GitHub Copilot & Copilot Studio** | KI-Programmierassistent für etablierte IDEs (VS Code) sowie Baukasten zur Erstellung benutzerdefinierter Copiloten im Microsoft M365-Ökosystem. | [AUC] S. 55, 60, [IBM-01] S. 3 |
| **Replit & Lovable** | Cloud-basierte Entwicklungsumgebungen und KI-Web-App-Builder für schnelles Prototyping, Hosting und kollaborative Software-Entwicklung direkt im Browser. | [AUC] S. 55 |

## 3. Programmiersprachen & Web-Standard-Technologien

Die Kernsprachen und Webstandards bilden die technologische Brücke zwischen KI-Algorithmen, Datenverarbeitung und benutzerfreundlichen Frontends.

| Sprache / Standard | Kurzbeschreibung & Primärer Einsatzbereich | Seminar-Referenz |
|---|---|---|
| **Python 3.x** | Die universelle Hauptprogrammiersprache für Künstliche Intelligenz, Machine Learning, Data Science, Web-Backend-APIs (Flask/FastAPI) und Automations-Scripte. | [IBM-06] S. 1–4, [AAT] S. 15 |
| **JavaScript (ES6+)** | Die Standard-Programmiersprache des Webs. Steuert clientseitige Interaktivität, dynamische UI-Updates, Asynchronität (Fetch/Promises) und REST-API-Kommunikation. | [IBM-05] S. 1–3, [CODE-TR] S. 1–4 |
| **HTML5** | Auszeichnungssprache zur strukturellen Definition von Webseiten, Chatbot-Interfaces, Formularen, Dashboards und Datenvisualisierungen. | [IBM-05] S. 1–3, [BOT-PY] S. 1–3 |
| **CSS3** | Gestaltungssprache für visuelles Styling, responsive Layouts (Flexbox/Grid), Farbschemata und Benutzeroberflächen auf mobilen und Desktop-Endgeräten. | [IBM-05] S. 1–3, [BOT-PY] S. 1–3 |
| **SQL (Structured Query Language)** | Standardisierte Abfragesprache für relationale Datenbanken (z. B. SQLite, PostgreSQL) zur strukturierten Datenspeicherung, Filtern und Aggregation. | [IBM-06] S. 3, [AAT] S. 16 |
| **Bash / Shell Scripting** | Unix/Linux-Kommandozeilensprache zur Ausführung von Server-Scripten, System-Monitoring, Cronjobs, Prozesssteuerung und Umgebungsverwaltung. | [IBM-07] S. 2, [BOT-PY] S. 2 |

## 4. KI-Frameworks, ML-Bibliotheken & Daten-Pipelines

Algorithmenbibliotheken und mathematische Frameworks bilden das analytische Triebwerk für prädiktive Modelle, Text-Embeddings und Datenaufbereitung.

| Framework / Bibliothek | Kurzbeschreibung & Primärer Einsatzbereich | Seminar-Referenz |
|---|---|---|
| **LightGBM & XGBoost** | Hochleistungsfähige Gradient Boosted Decision Tree Bibliotheken für tabellarische Daten. Einsatz für prädiktive Vorhersagemodelle (z. B. Belegungsprognosen). | [AAT] S. 16, [AUC] S. 21 |
| **Pandas** | Führende Python-Datenanalysebibliothek zur Manipulation struktureller Daten (DataFrames), Zeitreihenverarbeitung, Aggregation und Transformation. | [IBM-06] S. 1–4 |
| **NumPy** | Mathematische Python-Bibliothek für hochperformante multidimensionale Array-Berechnungen, Vektoroperationen und numerische Matrizenrechnung. | [IBM-06] S. 1–4 |
| **Sentence Transformers / MiniLM** | Lokale Vektor-Embedding-Modelle (~120 MB Speicherauslastung). Ermöglichen semantische Textsuche und Absichts-Erkennung auf eigenen Servern ohne Cloud-Kosten. | [AUC] S. 88, [AAT] S. 17 |
| **Scikit-Learn** | Etablierte Python-Bibliothek für klassisches Machine Learning (Klassifikation, Regression, Clustering, Dimensionreduktion) im CRISP-DM Standard. | [IBM-06] S. 3 |
| **PyTorch & TensorFlow** | Führende Deep-Learning-Frameworks zur Entwicklung, zum Training und zum Deployment komplexer neuronaler Netzwerke und Transformer-Architekturen. | [IBM-02] S. 2 |

## 5. MLOps, APIs, Workflow-Automation & Agentic Frameworks

Die Integrations- und Infrastrukturschicht stellt die Verbindung zwischen KI-Modellen, Unternehmensdatenbanken, APIs und automatisierten Geschäftsprozessen her.

| Tool / Framework | Kurzbeschreibung & Primärer Einsatzbereich | Seminar-Referenz |
|---|---|---|
| **Flask** | Schlankes Python-Web-Framework zur Erstellung von RESTful APIs, Backend-Microservices und Server-Routing für KI-Webapplikationen. | [IBM-07] S. 1–4, [BOT-PY] S. 1–3 |
| **OpenAI API & Gemini API** | Programmierschnittstellen zur direkten Einbindung führender Sprachmodelle, Embeddings und multimodaler Endpunkte in eigene Softwareanwendungen. | [IBM-08] S. 1–4, [BOT-PY] S. 3 |
| **Model Context Protocol (MCP)** | Offener Standard zur sicheren Verbindung von KI-Modellen mit lokalen Werkzeugen, Dateisystemen, Datenbanken und externen API-Diensten. | [AUC] S. 88 |
| **n8n** | Low-Code / Open-Source Workflow-Automatisierung mit integriertem KI-Agenten-Baukasten. Ermöglicht volle Datenkontrolle durch Self-Hosting. | [AUC] S. 60, 89 |
| **Make.com & Zapier** | No-Code Cloud-Automationsplattformen zur Verknüpfung von über 1'500 SaaS-Anwendungen über visuelle Multi-Step-Workflows und Webhooks. | [AUC] S. 60, 63 |
| **LangChain & LangGraph** | Agentische Orchestrierungs-Frameworks zur Entwicklung komplexer, mehrstufiger KI-Workflows, RAG-Systeme und robuster Zustandsmaschinen. | [AUC] S. 89, 129 |
| **Pinecone & Azure AI Search** | Spezialisierte Vektordatenbanken und semantische Suchdienste für performante Retrieval-Augmented Generation (RAG) auf Enterprise-Daten. | [AUC] S. 88, 129 |
| **Git & GitHub** | Verteiltes Versionskontrollsystem und Plattform zur Code-Verwaltung, Team-Kollaboration, CI/CD-Pipelines und Issue-Tracking. | [IBM-01] S. 2, [BOLT-PRJ] S. 4 |

## 6. Kürzel- & Seminarverzeichnis

Dieses Verzeichnis entschlüsselt alle im Dokument verwendeten Kurzreferenzen in der Spalte Seminar-Referenz (ausschliesslich tatsächlich referenzierte HWZ-Seminare, IBM-Kurse und technische Praxisleitfäden mit exakten PDF-Foliensätzen bzw. Seitenzahlen):

| Kürzel | Vollständiger Name des Seminars / Kurses | Anbieter / Dozent | Beschreibung & PDF-Referenz |
|---|---|---|---|
| [IFK] | Innovationsmanagement im Führungsalltag | HWZ / M. Kakuschke & K. Messerschmidt | Modul (Mai 2026): Value Proposition Canvas, Ambidextrie & Design Thinking ([IFK] S. 9–12) |
| [AIM] | AI Management & Führung im KI-Zeitalter | HWZ | Modul (Juli 2026): Schatten-KI zu Known AI, Model Selection & Governance ([AIM] S. 16–22) |
| [AUC] | AI Use Cases – Von der Idee zur praxistauglichen Lösung | HWZ / Sven Ruoss | Tagesseminar (17. Nov. 2026): 7-Schritte-Framework, Scoring, Risks & Tools ([AUC] Folien 1–162) |
| [KII] | KI im Innovationsprozess | HWZ / Cyrill Striedner | Tagesseminar (19. Nov. 2026): Mensch-KI-Regel, 4 Rollenpaare, Double Diamond & Triade ([KII] Folien 1–28) |
| [AAT] | AI & Analytical Thinking | HWZ | Modul (Nov. 2026): Four Types of Analytics, Data Literacy & Value Chain ([AAT] S. 12–18) |
| [KIP] | KI-Projekte erfolgreich umsetzen | HWZ / Nick Kakuschke | Modul (Nov. 2026): 5 Gates, 3 Reifestufen, IOOI-Wirkungsmodell & TCO ([KIP] Folien 11–98) |
| [AGA] | Agentic AI & Hands-on Agents | HWZ | Modul (Okt. 2026): Agent-Level 1–5, Autonomous Workflows & Tool Use ([AGA] Folien 13–86) |
| [IBM-01] | Course 1: Introduction to Software Engineering | IBM / Coursera | IBM AI Dev Cert: Software Engineering Grundlagen, SDLC & Agile/Scrum ([IBM-01] S. 1–4) |
| [IBM-02] | Course 2: Introduction to Artificial Intelligence (AI) | IBM / Coursera | IBM AI Dev Cert: KI-Grundlagen, ML-Typen (Supervised/Unsupervised) & Responsible AI ([IBM-02] S. 1–4) |
| [IBM-03] | Course 3: Generative AI: Introduction and Applications | IBM / Coursera | IBM AI Dev Cert: Grundlagen generativer KI, LLMs, RAG & Anwendungsfelder ([IBM-03] S. 1–4) |
| [IBM-04] | Course 4: Generative AI: Prompt Engineering Basics | IBM / Coursera | IBM AI Dev Cert: Systematisches Prompt Engineering, Rollen, Formate & CoT ([IBM-04] S. 1–4) |
| [IBM-05] | Course 5: Introduction to HTML, CSS, & JavaScript | IBM / Coursera | IBM AI Dev Cert: Frontend-Entwicklungsgrundlagen für KI-Web-Apps ([IBM-05] S. 1–3) |
| [IBM-06] | Course 6: Python for Data Science, AI & Development | IBM / Coursera | IBM AI Dev Cert: Python-Data-Science, Pandas/Numpy Pipelines & Data Analytics ([IBM-06] S. 1–4) |
| [IBM-07] | Course 7: Developing AI Applications with Python and Flask | IBM / Coursera | IBM AI Dev Cert: Backend-Entwicklung, Microservices & Flask REST APIs ([IBM-07] S. 1–4) |
| [IBM-08] | Course 8: Building Generative AI-Powered Applications with Python | IBM / Coursera | IBM AI Dev Cert: Anbindung von GenAI/Watson APIs, RAG & Python Apps ([IBM-08] S. 1–4) |
| [IBM-09] | Course 9: Generative AI: Elevate your Software Development Career | IBM / Coursera | IBM AI Dev Cert: GenAI-gestützte Softwareentwicklung, Code Refactoring & Vibe Coding ([IBM-09] S. 1–4) |
| [IBM-10] | Course 10: Software Developer Career Guide & Interview Preparation | IBM / Coursera | IBM AI Dev Cert: Berufs- & Karriereleitfaden im Bereich AI Software Engineering ([IBM-10] S. 1–4) |
| [CODE-TR] | Code Translation with Generative AI | Technical Lab Guide (IBM) | Praxisleitfaden: Code-Konvertierung zwischen JS, Java & Python via LLMs ([CODE-TR] S. 1–4) |
| [BOT-PY] | Erstellen eines Chatbots mit OpenAI und Python | Technical Lab Guide (IBM) | Praxisleitfaden: Aufbau eines interaktiven Chatbots mit HTML/JS & Flask ([BOT-PY] S. 1–3) |
| [GEN-DOC] | Generate Software Documentation with AI | Technical Lab Guide (IBM) | Praxisleitfaden: Automatische Code-Dokumentation & Docstring-Erstellung ([GEN-DOC] S. 1–4) |
| [BOLT-PRJ] | Bolt-Abschlussprojekt (CRUD Dashboard & GenAI) | Technical Lab Guide (IBM) | Praxis-Projekt: Prompt-basierte Generierung eines CRUD-Dashboards mit Bolt ([BOLT-PRJ] S. 1–5) |
