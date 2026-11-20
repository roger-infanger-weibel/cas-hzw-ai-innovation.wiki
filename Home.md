Welcome my cas-hzw-ai-innovation wiki!

# Reflektionsarbeit Kompendium

Begleitmaterial zur Reflektionsarbeit im CAS AI Innovation Management (HWZ).

| Seite | Inhalt |
| --- | --- |
| [Konzept- & Methodikübersicht Seminare](https://github.com/roger-infanger-weibel/cas-hzw-ai-innovation/wiki/Reflektionsarbeit-%E2%80%90-Konzept%E2%80%90-%26-Methodik%C3%BCbersicht-Seminare) | Kompakte Übersicht aller Frameworks, Scoring-Modelle und Methoden aus den HWZ-Seminaren und dem IBM AI Developer Certificate, mit Folien-Referenzen und Kürzelverzeichnis |
| [Grafiken](https://github.com/roger-infanger-weibel/cas-hzw-ai-innovation/wiki/Reflektionsarbeit-%E2%80%90-Grafiken) | Abbildungen der Arbeit als Mermaid-Diagramme: Learning Journey, Reifegradmodell, Value Proposition Canvas, Double Diamond, KI-Registrierung, Stakeholder-Matrix, Roadmap u. a. |
| [Onepager der Seminare](https://github.com/roger-infanger-weibel/cas-hzw-ai-innovation/wiki/Reflektionsarbeit-%E2%80%90-Onepager-der-Seminare) | Je ein Onepager pro Seminar (AI Management, AI Use Cases, KI-Projekte, AI & Analytical Thinking, KI im Innovationsprozess, Innovation im Führungsalltag, IBM AI Developer), erstellt mit Gemini Notebook |

# Parkhaus Crawler

## Portal Pages
Crawler Quality Dashboard: https://parkhaus-data-crawler.ai.studio/
Code: https://github.com/roger-infanger-weibel/parkhaus-data-crawler/blob/main/README.md


## Change Log
- 202601: First setup of Crawler - limited to Lucerne - hosted directly on Github (with Events) - created with Google Antigravity
- 202605: Rebuild solution based on Python Flask UI - hosted on Azure Cloud
- 202606: Created new Google Studio AI Page - with more Features
- 202607: Setup own Test-Database and own Crawler (Parking, Event,Weather) - MariaDB - and moved servers to Linux VPS IONOS
- 202607: Code changes to improve parsing data quality - Claude Opus 4.*
- 202608: Improved UX solution - based on personas
- 202609: Monitor R² Value - should be better next 2 weeks - as some parameters have been optimized
- 202609: First steps with Claude Agents / Cloud Routines - what will provide latest news and update my Glossary on a weekly base
- 202610: Dataquality-Issues with St.Gallen Datafeed - Reported and was fixed by Provider (https://daten.stadt.sg.ch/)
- 202611: Update Certificates and add monitoring for due dates

## Solution 
| Topic | App| Description | CodeURL | 
| --- | --- | --- | --- | 
| Parkhaus | [FastAPI](https://parkhaus-wetter.roil.ch/) | New User Portal | [Github-Folder](https://github.com/roger-infanger-weibel/parkhaus-data-crawler/tree/main/FastAPI-ML) |
| Parkhaus | [Flask WebApp](http://87.106.222.137/) | Old User Portal | [Github-Folder](https://github.com/roger-infanger-weibel/parkhaus-data-crawler/tree/main/flask) |
| Parkhaus | [Data Crawler](https://github.com/roger-infanger-weibel/parkhaus-data-crawler/blob/main/scanner/README.md)  | Get Weather, Event and Parking Data every 15 minutes | [Github-Folder](https://github.com/roger-infanger-weibel/parkhaus-data-crawler/tree/main/scanner) |

Impressions:

<img alt="image" src="https://github.com/user-attachments/assets/1196ee86-c2f1-4366-92db-8a661a3ea6a7" 
     style="background-color: #fff; padding: 15px 15px 40px 15px; border: 1px solid #ddd; box-shadow: 0 4px 8px rgba(0,0,0,0.15); transform: rotate(-1deg); max-width: 100%; height: auto;" />

# Google AI Studio - Solutions

| Topic | App| Description | PublicURL | CodeURL | 
| --- | --- | --- | --- | --- | 
| Parkhaus | [Belegungsprognose](https://aistudio.google.com/apps/c9717ed6-7241-4059-a818-3b9957f63911?showPreview=true&showAssistant=true) | Forecasting Parkhaus Slots | [Parkhaus-Belegung](https://parkhaus-belegungsprognose-1027643494096.europe-west2.run.app) | [Github-Repo](https://github.com/roger-infanger-weibel/Parkhaus-Belegungsprognose-AI-Studio-Google) |
| Parkhaus | [Crawler Quality Monitoring](https://aistudio.google.com/apps/491abf10-3d26-4eac-a21f-d48894301d5b?showPreview=true&showAssistant=true) | Check Crawler Issues from Log Tables | [Crawler](https://parkhaus-data-crawler.ai.studio) | [Github-Repo](https://github.com/roger-infanger-weibel/GoogleAIStudio-ParkhausCrawlerQualityMonitoring) |
| Billard | [Private Challenge](https://aistudio.google.com/u/1/apps/d25308f5-16c0-4db4-9ce1-a1ac55b77422?showPreview=true&showAssistant=true) | Scorecard | [Cup Tracker](https://erlencup-wanderpokal-tracker.ai.studio) | | 
| WebPageTracker | [WebPage Change Tracking](https://aistudio.google.com/u/1/apps/8dd11c26-ffbb-4b9b-a4bf-355c2428ea39?showPreview=true&showAssistant=true&project=gen-lang-client-0086328514) | Used e.g. for HWZ Page Monitoring | [AdminPage](https://web-page-change-tracker.ai.studio) | - | 

Code Impressions:

<img alt="image" src="https://github.com/user-attachments/assets/023cfcb9-ba88-4bc7-bda6-f531e7b6034a"
     style="background-color: #fff; padding: 15px 15px 40px 15px; border: 1px solid #ddd; box-shadow: 0 4px 8px rgba(0,0,0,0.15); transform: rotate(-1deg); max-width: 100%; height: auto;" />

UI Sample:

<img alt="image" src="https://github.com/user-attachments/assets/a2ad2c9f-d67c-4670-be69-40537e7ba16a" 
     style="background-color: #fff; padding: 15px 15px 40px 15px; border: 1px solid #ddd; box-shadow: 0 4px 8px rgba(0,0,0,0.15); transform: rotate(-1deg); max-width: 100%; height: auto;" />


# Google Antigravity

| Topic | App| Description | PublicURL | CodeURL | 
| --- | --- | --- | --- | --- | 
| Parkhaus | Belegungsprognose Luzern | Forecasting Parkhaus Slots | not active anymore | [Github-Repo](https://github.com/roger-infanger-weibel/luzern-parking-monitoring) |

Code Impression:
<img alt="image" src="https://github.com/user-attachments/assets/03b145af-5b5c-48ee-8271-e181ad28d784" 
     style="background-color: #fff; padding: 15px 15px 40px 15px; border: 1px solid #ddd; box-shadow: 0 4px 8px rgba(0,0,0,0.15); transform: rotate(-1deg); max-width: 100%; height: auto;" />

UI Sample:
<img alt="image" src="https://github.com/user-attachments/assets/567e1e3f-d8d7-4af2-a71c-5ca46b83bdda" 
     style="background-color: #fff; padding: 15px 15px 40px 15px; border: 1px solid #ddd; box-shadow: 0 4px 8px rgba(0,0,0,0.15); transform: rotate(-1deg); max-width: 100%; height: auto;" />






