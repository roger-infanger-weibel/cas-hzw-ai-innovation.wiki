:construction_worker: **Draft - Concept Idea  :construction_worker:

:construction_worker: Kern-Inhalt wurde von mir und Nachvalidierung/Erweiterung (Text/Mermaid) von Gemini & Claude erstellt  :construction_worker:


# KI-Lösungs-Registrierungs-Prozess (Big Picture)




```mermaid
---
config:
  theme: default
  themeCSS: |
    .label, .nodeLabel, .edgeLabel, text {
      font-size: 24px !important;
    }
---

block-beta
  columns 7

  L1["Dezentrale<br/>Organisation"]
  PT["KI-Projektteam<br/>oder KI-User"]
  DO["Data Owner<br/>der Domäne"]
  LC["Länder-Compliance<br/>und Legal"]
  PL["Plattform-Teams<br/>Windows, Unix, Mainframe"]
  BO["Business &<br/>Process Owner"]:2

  space:7

  L2["Zentrale<br/>KI-Registrierung"]
  P1(["<b>1 Registrieren</b><br/>UC1 Referenz erhalten"])
  P2(["<b>2 Vorbereiten</b><br/>UC2 Checkliste<br/>UC3 Ownership & Metadaten"])
  P3(["<b>3 Freigeben</b><br/>UC4 Review<br/>UC6 Pilot zulassen"])
  P4(["<b>4 Durchsetzen</b><br/>UC7 Referenz & Status prüfen<br/>UC12 Schatten-KI erkennen"])
  P5(["<b>5 Betreiben</b><br/>UC8 Inventar, UC9 Monitoring<br/>UC10 Rezertifizierung"])
  P6(["<b>6 Beenden</b><br/>UC11 Stilllegen &<br/>Referenz sperren"])

  space:7

  L3["Zentrale<br/>Organisation"]
  EN["<b>Befähigung</b><br/>KI Enablement<br/>& Training"]
  KO["<b>Kontrolle</b><br/>Security<br/>Data Management"]
  ST["<b>Steuerung</b><br/>KI Strategy, KI Council<br/>KI Governance, IT Governance"]
  TE["<b>Technik</b><br/>KI-Infrastruktur<br/>API Management"]:2
  space

  PT --- P1
  PT --- P2
  DO --- P2
  LC --- P3
  PL --- P4
  BO --- P5
  BO --- P6

  P1 --- EN
  P2 --- KO
  P3 --- KO
  P3 --- ST
  P4 --- TE
  P5 --- TE
  P5 --- ST
  P6 --- TE
  P6 --- ST

  classDef usecase fill:#FFFFFF,stroke:#444444,stroke-width:1.5px,color:#111111
  classDef dezTeam fill:#FFE3C2,stroke:#C46A12,stroke-width:2px,stroke-dasharray:6 4,color:#111111
  classDef zenTeam fill:#CFE0FF,stroke:#1F4FA3,stroke-width:2px,color:#111111
  classDef bandLabel fill:#FFFFFF,stroke:#FFFFFF,color:#111111,font-weight:bold
  class P1,P2,P3,P4,P5,P6 usecase
  class PT,DO,LC,PL,BO dezTeam
  class EN,KO,ST,TE zenTeam
  class L1,L2,L3 bandLabel
```

## KI-Registrierung: Use Cases und Akteure

### Use Cases kompakt

| Nr. | Use Case | Ph. | D | Z |
|---|---|:-:|:-:|:-:|
| UC1 | KI-Lösung registrieren, Referenz erhalten | 1 | 1 | 1 |
| UC2 | Dokumentation & Checkliste | 2 | 1 | 0 |
| UC3 | Ownership, Metadaten & Stakeholder | 2 | 3 | 0 |
| UC5 | Metadaten zentral zuliefern | 2 | 0 | 4 |
| UC4 | Review & Freigabe | 3 | 1 | 3 |
| UC6 | Pilot zulassen, Referenz freischalten | 3 | 0 | 1 |
| UC7 | Referenz & Status bei jeder KI-Anfrage prüfen | 4 | 1 | 2 |
| UC12 | Schatten-KI erkennen & nachregistrieren | 4 | 0 | 2 |
| UC8 | Inventar & Status führen und auswerten | 5 | 0 | 3 |
| UC9 | Betrieb überwachen, Incidents melden | 5 | 1 | 2 |
| UC10 | Rezertifizierung | 5 | 1 | 1 |
| UC11 | Stilllegen, Referenz sperren | 6 | 1 | 2 |

Ph. = Phase: 1 Registrieren, 2 Vorbereiten, 3 Freigeben, 4 Durchsetzen, 5 Betreiben, 6 Beenden.
D / Z = Anzahl beteiligter dezentraler / zentraler Akteure.

### Use Cases der KI-Registrierung

| Nr. | Use Case | Phase | Dezentrale Akteure | Zentrale Akteure |
|---|---|---|---|---|
| UC1 | KI-Lösung registrieren & Registrierungsreferenz erhalten | 1 Registrieren | KI-Projektteam oder KI-User | KI Enablement & Training Team |
| UC2 | Dokumentation einreichen & Checkliste bearbeiten | 2 Vorbereiten | KI-Projektteam oder KI-User | – |
| UC3 | Ownership, Metadaten & Stakeholderlist festlegen und pflegen | 2 Vorbereiten | KI-Projektteam oder KI-User, Business und Process Owner, Data Owner und Data Steward der Domäne | – |
| UC4 | Review durchführen & Freigabe erteilen | 3 Freigeben | Länder-Compliance und Legal | KI Governance Team, KI Strategy Team, KI Council |
| UC5 | Datafeed Central Config Mgmt (Metadaten an UC3 zuliefern) | 2 Vorbereiten | – | Security Team, Data Management Team, KI-Infrastruktur, API Management Team |
| UC6 | Pilot zulassen & Status der Referenz freischalten | 3 Freigeben | – | KI Governance Team |
| UC7 | Registrierungsreferenz & Status bei jeder KI-Anfrage prüfen | 4 Durchsetzen | Plattform-Teams Windows, Unix, Mainframe | KI-Infrastruktur, API Management Team |
| UC8 | Inventar & Status führen und auswerten | 5 Betreiben | – | KI Governance Team, KI Strategy Team, KI Council |
| UC9 | Betrieb überwachen & Incidents melden | 5 Betreiben | KI-Projektteam oder KI-User | KI-Infrastruktur, Security Team |
| UC10 | Rezertifizierung bei Änderung von Modell, Daten oder Regulierung | 5 Betreiben | Business und Process Owner | KI Governance Team |
| UC11 | KI-Lösung stilllegen & Referenz sperren | 6 Beenden | Business und Process Owner | KI Governance Team, KI-Infrastruktur |
| UC12 | Schatten-KI erkennen & nachregistrieren | 4 Durchsetzen | – | Security Team, API Management Team |

### Gates und Übergänge

| Von | Übergang | Nach |
|---|---|---|
| UC1 | Gate1-Onboarding | UC2 |
| UC2 | Gate2-Metadata | UC3 |
| UC3 | Gate3-AskSignoff | UC4 |
| UC4 | Gate4-Approved | UC6 |
| UC6 | Gate5-PilotLive | UC7 |
| UC1 | RefIssued (Referenz liegt ab Registrierung vor) | UC7 |
| UC1, UC3, UC6, UC11 | Status- und Owner-Meldungen | UC8 |
| UC9 | Findings | UC10 |
| UC10 | ReReview | UC4 |
| UC12 | ForceOnboarding | UC1 |

### Elementare Use Cases der Teams

| Nr. | Use Case | Organisation | Akteur |
|---|---|---|---|
| Z1 | KI-Vision, Roadmap & Use-Case-Portfolio steuern | zentral | KI Strategy Team |
| Z2 | KI-Grundsätze, Checkliste & Usage Policy pflegen | zentral | KI Governance Team |
| Z3 | Rollen & Betriebsstandards MLOps und LLMOps vorgeben | zentral | IT Governance Team |
| Z4 | Informationssicherheit & Zugriffsschutz durchsetzen | zentral | Security Team |
| Z5 | Datenkatalog, Lineage & Datenqualität pflegen | zentral | Data Management Team |
| Z6 | KI-Plattform, Modelle & Guardrails bereitstellen | zentral | KI-Infrastruktur |
| Z7 | API-Gateway & Zugriffsschlüssel verwalten | zentral | API Management Team |
| Z8 | AI Literacy schulen & Champions-Netzwerk führen | zentral | KI Enablement & Training Team |
| D1 | Use Case ideieren & mit AI Canvas validieren | dezentral | KI-Projektteam oder KI-User, KI-Champions im Fachbereich |
| D2 | Wertbeitrag messen & Akzeptanz sichern | dezentral | Business und Process Owner |
| D3 | Lokale Regulatorik prüfen | dezentral | Länder-Compliance und Legal |

### Checkliste (Detail zu UC2) und Review (Detail zu UC4)

| Checklisten-Block | Inhalt | Approval-Schritt | Prüfende Akteure |
|---|---|---|---|
| – | Vollständigkeit prüfen & Prüftiefe nach Risikoklasse festlegen | A0 | KI Governance Team |
| C1 Zweck & Nutzen | Use-Case-Beschreibung, Art der KI, Impact und Feasibility, erwarteter Nutzen | A1 | KI Strategy Team |
| C2 Betriebskonzept | Status im Lebenszyklus, Qualität, Kosten, Modell-Updates, Monitoring, Buy/Build/Customize | A2 (prüft zusätzlich die Ownership aus UC3) | IT Governance Team |
| C3 Technologie & Schnittstellen | Zielplattform, Modell und Hosting, Bill of Material, APIs, Guardrails | A3 | KI-Infrastruktur, API Management Team |
| C4 Daten | Datenquellen und Owner, Klassifikation, Datenqualität, Katalog und Lineage | A4 | Data Management Team, Security Team |
| C5 Compliance & Ethik | Risikoklasse EU AI Act, Länder-Regulatorik, Datenschutz, vertrauenswürdige KI | A5 | KI Governance Team, Länder-Compliance und Legal, Security Team |
| C6 Kompetenzen & Change Management | AI Literacy der Nutzenden, Einführungsplan | A6 | KI Enablement & Training Team |
| – | Schlussentscheid: Freigabe, Freigabe mit Auflagen oder Rückweisung | A7 | KI Governance Team, KI Council |

### Akteure

| Akteur | Organisation | Aufgabe | Use Cases | Review-Schritte |
|---|---|---|---|---|
| KI Strategy Team | zentral | Vision, Roadmap und Portfolio steuern | UC4, UC8, Z1 | A1 |
| KI Council (Decision Body) | zentral | Bereichsübergreifend entscheiden | UC4, UC8 | A7 |
| IT Governance Team | zentral | Rollen und Betriebsstandards vorgeben | Z3 | A2 |
| KI Governance Team | zentral | KI-Grundsätze, Checkliste und Freigabe verantworten | UC4, UC6, UC8, UC10, UC11, Z2 | A0, A5, A7 |
| Security Team | zentral | Informationssicherheit durchsetzen, Schatten-KI erkennen | UC5, UC9, UC12, Z4 | A4, A5 |
| Data Management Team | zentral | Datenkatalog, Lineage und Datenqualität pflegen | UC5, Z5 | A4 |
| KI-Infrastruktur | zentral | Plattform und Modelle bereitstellen, Referenz prüfen | UC5, UC7, UC9, UC11, Z6 | A3 |
| API Management Team | zentral | API-Gateway verwalten, Referenz prüfen | UC5, UC7, UC12, Z7 | A3 |
| KI Enablement & Training Team | zentral | Onboarding begleiten, AI Literacy schulen | UC1, Z8 | A6 |
| KI-Projektteam oder KI-User | dezentral | Lösung registrieren, dokumentieren und betreiben | UC1, UC2, UC3, UC9, D1 | – |
| Business und Process Owner | dezentral | Ownership tragen, Nutzen verantworten, stilllegen | UC3, UC10, UC11, D2 | – |
| Data Owner und Data Steward der Domäne | dezentral | Daten der Domäne verantworten | UC3 | – |
| Länder-Compliance und Legal | dezentral | Lokale Regulatorik prüfen | UC4, D3 | A5 |
| Plattform-Teams Windows, Unix, Mainframe | dezentral | Referenz auf ihrer Plattform verlangen | UC7 | – |
| KI-Champions im Fachbereich | dezentral | Use Cases im Fachbereich anstossen | D1 | – |


## KI-Solution-Registrierung - Use Cases - Visual

```mermaid
---
config:
  theme: default
  themeCSS: |
    .label, .nodeLabel, .edgeLabel, text {
      font-size: 18px !important;
    }
---

usecase-beta
direction TB

systemBoundary "Decentralized Orgs"
  actor ProjectTeam("KI-Projektteam oder KI-User")
  actor BusinessOwner("Business und Process Owner")
  actor DataSteward("Data Owner und Data Steward der Domäne")
  actor LocalCompliance("Länder-Compliance und Legal")
  actor PlatformTeams("Plattform-Teams Windows, Unix, Mainframe")
  actor AIChampion("KI-Champions im Fachbereich")
  D1("D1: Use Case ideieren & mit AI Canvas validieren")
  D2("D2: Wertbeitrag messen & Akzeptanz sichern")
  D3("D3: Lokale Regulatorik prüfen")
end

systemBoundary "KI-Registration-Process (Governance)"
  UC1("UC1: KI-Lösung registrieren & Registrierungsreferenz erhalten")
  UC2("UC2: Dokumentation einreichen & Checkliste bearbeiten")
  UC3("UC3: Ownership, Metadaten & Stakeholderlist festlegen und pflegen")
  UC4("UC4: Review durchführen & Freigabe erteilen")
  UC6("UC6: Pilot zulassen & Status der Referenz freischalten")
  UC7("UC7: Registrierungsreferenz & Status bei jeder KI-Anfrage prüfen")
  UC8("UC8: Inventar & Status führen und auswerten")
  UC9("UC9: Betrieb überwachen & Incidents melden")
  UC10("UC10: Rezertifizierung bei Änderung von Modell, Daten oder Regulierung")
  UC11("UC11: KI-Lösung stilllegen & Referenz sperren")
  UC12("UC12: Schatten-KI erkennen & nachregistrieren")
end

ProjectTeam --> UC1
ProjectTeam --> UC2
ProjectTeam --> UC3
ProjectTeam --> UC9
ProjectTeam --> D1
UC1 -- Gate1-Onboarding --> UC2
UC1 -- RefIssued --> UC7
UC1 -- StatusRegistered --> UC8
UC2 -- Gate2-Metadata --> UC3
UC3 -- Gate3-AskSignoff --> UC4
UC4 -- Gate4-Approved --> UC6
UC6 -- Gate5-PilotLive --> UC7
UC6 -- StatusUpdate --> UC8
UC9 -- Findings --> UC10
UC10 -- ReReview --> UC4
UC3 -- OwnerUpdate --> UC8
UC11 -- StatusRetired --> UC8
UC12 -- ForceOnboarding --> UC1

BusinessOwner --> UC11
BusinessOwner --> UC10
BusinessOwner --> D2
AIChampion --> D1
DataSteward --> UC3
BusinessOwner --> UC3
LocalCompliance --> UC4
LocalCompliance --> D3
PlatformTeams --> UC7

systemBoundary "Centralized Orgs"
  actor KIStrategyteam("KI Strategy Team")
  actor KICouncil("KI Council als Decision Body")
  actor ITGovernance("IT Governance Team")
  actor KIGovernance("KI Governance Team")
  actor SecurityTeam("Security Team")
  actor DataMgmtTeam("Data Management Team")
  actor KIInfra("KI-Infrastruktur")
  actor APIMgmtTeam("API Management Team")
  actor KIEnablement("KI Enablement & Training Team")
  UC5("UC5: Datafeed Central Config Mgmt")
  Z1("Z1: KI-Vision, Roadmap & Use-Case-Portfolio steuern")
  Z2("Z2: KI-Grundsätze, Checkliste & Usage Policy pflegen")
  Z3("Z3: Rollen & Betriebsstandards MLOps und LLMOps vorgeben")
  Z4("Z4: Informationssicherheit & Zugriffsschutz durchsetzen")
  Z5("Z5: Datenkatalog, Lineage & Datenqualität pflegen")
  Z6("Z6: KI-Plattform, Modelle & Guardrails bereitstellen")
  Z7("Z7: API-Gateway & Zugriffsschlüssel verwalten")
  Z8("Z8: AI Literacy schulen & Champions-Netzwerk führen")
end

KIStrategyteam -- UC4
KIGovernance -- KIStrategyteam
ITGovernance -- KIGovernance
ITGovernance -- SecurityTeam
ITGovernance -- DataMgmtTeam
KIGovernance -- KIInfra
ITGovernance -- APIMgmtTeam

SecurityTeam -- UC5
DataMgmtTeam -- UC5
KIInfra -- UC5
APIMgmtTeam -- UC5
UC5 ..> : include UC3

KICouncil -- UC4
KICouncil -- KIStrategyteam
KIGovernance -- UC4
KIGovernance -- UC6
KIGovernance -- UC8
KIGovernance -- UC10
KIInfra -- UC7
APIMgmtTeam -- UC7
KIInfra -- UC9
SecurityTeam -- UC9
SecurityTeam -- UC12
APIMgmtTeam -- UC12
KIStrategyteam -- UC8
KICouncil -- UC8

KIStrategyteam -- Z1
KIGovernance -- Z2
ITGovernance -- Z3
SecurityTeam -- Z4
DataMgmtTeam -- Z5
KIInfra -- Z6
APIMgmtTeam -- Z7
KIEnablement -- Z8
KIEnablement -- AIChampion
KIEnablement -- UC1
KIGovernance -- UC11
KIInfra -- UC11
Z2 -- Checklist --> UC2
```
