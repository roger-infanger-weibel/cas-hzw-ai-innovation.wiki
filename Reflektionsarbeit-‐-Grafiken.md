# Abbildungen der Reflexionsarbeit als Mermaid-Diagramme

Erstellung der Bilder mit mermaid.live - wie auch mit Support von Claude und Gemini - zur grafischen Verbesserung der Anordnung und dem Style.

---

## Learning Journey

```mermaid
flowchart TB
    subgraph F["<b>FUNDAMENT</b>"]
        F1["⑥ AI & Analytical Thinking"]
    end
    subgraph R["<b>RAHMEN</b>"]
        R1["① Innovationsmanagement im Führungsalltag\n② AI Management"]
    end
    subgraph P["<b>PROZESS</b>"]
        P1["⑦ AI Use Cases\n⑧ KI im Innovationsprozess"]
    end
    subgraph RE["<b>REALISIERUNG</b>"]
        RE1["③ IBM AI Developer Professional Certificate\n④ Agentic AI\n⑤ KI-Projekte erfolgreich umsetzen"]
    end
    C(("<b>Prädiktive\nParkhaus-Lösung (PPL)</b>\n"))

    F <---> C
    R <---> C
    P <---> C
    RE <---> C

    subgraph Z["<b>ZEITACHSE 2026</b> — chronologische Besuchsreihenfolge ①–⑧"]
        direction LR
        Mai["<b>Mai</b>\n①\n▶ PPL Flask"] --> Jun["Jun"] --> Jul["<b>Jul</b>\n② ③\n▶ PPL ML"] --> Aug["Aug"] --> Sep["Sep"] --> Okt["<b>Okt</b>\n④"] --> Nov["<b>Nov</b>\n⑤ ⑥ ⑦ ⑧"]
    end

    C <---> Z

    classDef fundBox fill:#dbeafe,stroke:#2563eb,color:#1f2937
    classDef rahmBox fill:#ccfbf1,stroke:#0d9488,color:#1f2937
    classDef prozBox fill:#fef3c7,stroke:#d97706,color:#1f2937
    classDef realBox fill:#ede9fe,stroke:#7c3aed,color:#1f2937
    classDef fundKurs fill:#ffffff,stroke:#2563eb,color:#1f2937
    classDef rahmKurs fill:#ffffff,stroke:#0d9488,color:#1f2937
    classDef prozKurs fill:#ffffff,stroke:#d97706,color:#1f2937
    classDef realKurs fill:#ffffff,stroke:#7c3aed,color:#1f2937
    classDef zentr fill:#1e3a8a,stroke:#1e3a8a,color:#ffffff
    classDef achse fill:#f9fafb,stroke:#6b7280,color:#1f2937
    classDef monatAktiv fill:#1e3a8a,stroke:#1e3a8a,color:#ffffff
    classDef monatLeer fill:#f3f4f6,stroke:#d1d5db,color:#9ca3af

    class F fundBox
    class R rahmBox
    class P prozBox
    class RE realBox
    class F1 fundKurs
    class R1 rahmKurs
    class P1 prozKurs
    class RE1 realKurs
    class C zentr
    class Z achse
    class Mai,Jul,Okt,Nov monatAktiv
    class Jun,Aug,Sep monatLeer
```

---



## Four types of analytics
```mermaid
flowchart LR
    Q["Question<br/><i>Auto oder ÖV?</i>"]:::band --> D["Data<br/><i>Crawler · 5 Städte<br/>Wetter · Events</i>"]:::band
    D --> DE["Descriptive<br/>«Was ist jetzt frei?»<br/>Parkleitsystem heute"]:::a1
    D --> DI["Diagnostic<br/>«Warum war es voll?»<br/>historische Muster"]:::a2
    D --> PR["Predictive ◀ heute<br/>«Was wird frei sein?»<br/>LightGBM-Prognose"]:::a3
    D --> PS["Prescriptive ◀ Vision<br/>«Was soll ich tun?»<br/>Ampel-Antwort → Agent"]:::a4
    DE --> DEC["Decision<br/><i>Auto oder ÖV?</i>"]:::band
    DI --> DEC
    PR --> DEC
    PS --> DEC
    DEC --> AC["Action<br/><i>rechtzeitig umsteigen</i>"]:::band
    AC --> VA["Value<br/><i>planbar ankommen,<br/>ÖV entlastet</i>"]:::val
    VA -. "Feedback = Learning Loops" .-> D
    classDef band fill:#2563eb,stroke:#1e3a8a,color:#ffffff
    classDef val fill:#bbf7d0,stroke:#16a34a,color:#1f2937
    classDef a1 fill:#dbeafe,stroke:#2563eb,color:#1f2937
    classDef a2 fill:#bfdbfe,stroke:#2563eb,color:#1f2937
    classDef a3 fill:#60a5fa,stroke:#1d4ed8,color:#1f2937
    classDef a4 fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
```


## Reifegradmodell Data und AI

Einordnung des Projekts: Städte/Parkleitsysteme heute auf Stufe 2–3, Zielbild Stufe 4 (Stufe 5 als Vision).

```mermaid
flowchart LR
    S1["<b>1 Initial</b>\nsporadische, manuelle Erfassung\n<i>keine Analytik</i>"]
    S2["<b>2 Experimentell</b>\nSensordaten, einfache Dashboards\n<i>Descriptive</i>"]
    S3["<b>3 Definiert</b>\nDatenstrategie, historische Muster\n<i>Diagnostic</i>"]
    S4["<b>4 Operational</b>\nPrognosen im Prozess integriert\n<i>Predictive</i>"]
    S5["<b>5 Optimiert</b>\nautomatisierte Empfehlungen\n<i>Prescriptive</i>"]
    S1 --> S2 --> S3 --> S4 --> S5
    HEUTE["Städte / Parkleitsysteme\nheute: Stufe 2–3"]:::mark -.-> S3
    ZIEL["Zielbild Projekt: Stufe 4\nStufe 5 als Vision"]:::mark2 -.-> S4
    classDef mark fill:#fef3c7,stroke:#d97706,color:#1f2937
    classDef mark2 fill:#ccfbf1,stroke:#0d9488,color:#1f2937
    style S1 fill:#dbeafe,stroke:#3b82f6,color:#1f2937
    style S2 fill:#bfdbfe,stroke:#3b82f6,color:#1f2937
    style S3 fill:#93c5fd,stroke:#2563eb,color:#1f2937
    style S4 fill:#3b82f6,stroke:#1d4ed8,color:#ffffff
    style S5 fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
```

---

## LightGBM im Vergleich zu traditionellen Verfahren

Modellwahl für die Belegungsprognose: tabellarische Zeitreihendaten mit kategorialen Merkmalen.

```mermaid
flowchart LR
    subgraph T["TRADITIONELLE VERFAHREN · z.B. lineare Regression"]
        direction TB
        T1["− setzt lineare Zusammenhänge voraus"]
        T2["− kategoriale Merkmale manuell umkodieren"]
        T3["− Interaktionen manuell modellieren"]
        T4["− einfach interpretierbar, begrenzte Genauigkeit"]
    end
    subgraph G["GRADIENT BOOSTING · LightGBM (Ke et al., 2017)"]
        direction TB
        G1["+ erfasst nichtlineare Muster automatisch"]
        G2["+ verarbeitet kategoriale Merkmale direkt"]
        G3["+ lernt Interaktionen selbständig aus den Daten"]
        G4["+ hohe Genauigkeit bei geringem Rechenaufwand"]
    end
    T ==> G
    style T fill:#ffffff,stroke:#6b7280,color:#1f2937
    style G fill:#eff6ff,stroke:#2563eb,color:#1f2937
```

---

## Umsetzungs-Roadmap 

Vier Phasen vom Fundament bis zum Weiterführungsentscheid.

```mermaid
timeline
    title Umsetzungs-Roadmap (12 Monate)
    Monat 1–2 · Phase 1 : Fundament & Datenstrategie : Crawler-Ausbau · Anreicherung (Wetter, Events, Ferien) · Datenkatalog
    Monat 2–4 · Phase 2 : Modellreife & Nutzererlebnis : LightGBM-Ausbau · Unsicherheitsintervalle · UI nach Value Proposition · öffentlicher Prototyp
    Monat 4–8 · Phase 3 : Pilotpartnerschaft & Governance : Betreiber gewinnen · Datennutzungs-Rahmenwerk · 3 Monate Testbetrieb
    Monat 8–12 · Phase 4 : Bewährung & Entscheidung : KPI-Auswertung · Weiterführungsentscheid (skalieren / weiterbetreiben / abschliessen)
```

> Meilensteine: M1 Datenkatalog · M2 öffentlicher Prototyp · M3 Pilotvereinbarung · M4 Weiterführungsentscheid

---


## KI-Registration-Process (Big Picture)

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


### Alternative (Gantt)

```mermaid
gantt
    title Umsetzungs-Roadmap (12 Monate)
    dateFormat X
    axisFormat %s
    section Phase 1
    Fundament & Datenstrategie      :0, 2
    section Phase 2
    Modellreife & Nutzererlebnis    :2, 4
    section Phase 3
    Pilotpartnerschaft & Governance :4, 8
    section Phase 4
    Bewährung & Entscheidung        :8, 12
```



## Value Proposition Canvas der Parkhaus-Lösung

Das Lösungsangebot (Value Map) passt zum Kundenprofil (Jobs, Pains, Gains). Kernbotschaft: Der Fit entsteht nicht durch die Prognosekurve, sondern durch die Entscheidungsantwort.

```mermaid
flowchart LR
    subgraph VM["◻ LÖSUNGSANGEBOT (Value Map)"]
        direction TB
        VM1["<b>Produkte &amp; Services</b><br/>Prädiktive Web-App (Cloud Run)<br/>Belegungsvorhersage auf Zielzeitpunkt (LightGBM)"]:::vm
        VM2["<b>Pain Relievers</b><br/>Entscheidungsantwort statt Kurve<br/>«Parkhaus X um 19:00 Uhr fast voll»<br/>vor dem Entscheid verfügbar"]:::vm
        VM3["<b>Gain Creators</b><br/>frühzeitige, planbare Verkehrsmittelwahl<br/>bewusster ÖV-Umstieg möglich"]:::vm
    end
    subgraph KP["◯ KUNDENPROFIL"]
        direction TB
        KP1["<b>Kundentätigkeiten (Jobs)</b><br/>rechtzeitig am Zielort ankommen (KKL Luzern)<br/>~30 Min vor Abfahrt: Auto oder ÖV?"]:::kp
        KP2["<b>Schmerzen (Pains)</b><br/>Info «jetzt frei» kommt zu spät<br/>Unsicherheit zum Ankunftszeitpunkt"]:::kp
        KP3["<b>Gewinne (Gains)</b><br/>Planbarkeit · Zeitersparnis<br/>gutes Gewissen bei der Wahl"]:::kp
    end
    VM1 -.-> KP1
    VM2 ==>|Fit| KP2
    VM3 -.-> KP3
    classDef vm fill:#eff6ff,stroke:#2563eb,color:#1f2937
    classDef kp fill:#fef3c7,stroke:#d97706,color:#1f2937
```

> Fit-Prinzip: Pain Relievers antworten auf die Pains, Gain Creators auf die Gains. Quelle: nach Osterwalder et al. (2014); Kundenprofil-Struktur nach HWZ (2026d).

---

## Reifegradmodell Data und AI

Einordnung des Projekts: Städte/Parkleitsysteme heute auf Stufe 2–3, Zielbild Stufe 4 (Stufe 5 als Vision).

```mermaid
flowchart LR
    S1["<b>1 Initial</b><br/>sporadische, manuelle Erfassung<br/><i>keine Analytik</i>"]
    S2["<b>2 Experimentell</b><br/>Sensordaten, einfache Dashboards<br/><i>Descriptive</i>"]
    S3["<b>3 Definiert</b><br/>Datenstrategie, historische Muster<br/><i>Diagnostic</i>"]
    S4["<b>4 Operational</b><br/>Prognosen im Prozess integriert<br/><i>Predictive</i>"]
    S5["<b>5 Optimiert</b><br/>automatisierte Empfehlungen<br/><i>Prescriptive</i>"]
    S1 --> S2 --> S3 --> S4 --> S5
    HEUTE["Städte / Parkleitsysteme<br/>heute: Stufe 2–3"]:::mark -.-> S3
    ZIEL["Zielbild Projekt: Stufe 4<br/>Stufe 5 als Vision"]:::mark2 -.-> S4
    classDef mark fill:#fef3c7,stroke:#d97706,color:#1f2937
    classDef mark2 fill:#ccfbf1,stroke:#0d9488,color:#1f2937
    style S1 fill:#dbeafe,stroke:#3b82f6,color:#1f2937
    style S2 fill:#bfdbfe,stroke:#3b82f6,color:#1f2937
    style S3 fill:#93c5fd,stroke:#2563eb,color:#1f2937
    style S4 fill:#3b82f6,stroke:#1d4ed8,color:#ffffff
    style S5 fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
```

---

## LightGBM im Vergleich zu traditionellen Verfahren

Modellwahl für die Belegungsprognose: tabellarische Zeitreihendaten mit kategorialen Merkmalen.

```mermaid
flowchart LR
    subgraph T["TRADITIONELLE VERFAHREN · z.B. lineare Regression"]
        direction TB
        T1["− setzt lineare Zusammenhänge voraus"]
        T2["− kategoriale Merkmale manuell umkodieren"]
        T3["− Interaktionen manuell modellieren"]
        T4["− einfach interpretierbar, begrenzte Genauigkeit"]
    end
    subgraph G["GRADIENT BOOSTING · LightGBM (Ke et al., 2017)"]
        direction TB
        G1["+ erfasst nichtlineare Muster automatisch"]
        G2["+ verarbeitet kategoriale Merkmale direkt"]
        G3["+ lernt Interaktionen selbständig aus den Daten"]
        G4["+ hohe Genauigkeit bei geringem Rechenaufwand"]
    end
    T ==> G
    style T fill:#ffffff,stroke:#6b7280,color:#1f2937
    style G fill:#eff6ff,stroke:#2563eb,color:#1f2937
```

---

## Design-Thinking-Doppeldiamant

Der Prozess gemappt auf die Parkhaus-Lösung, mit Ampel-Selbstbewertung pro Phase (grün = sauber angewandt, gelb = teilweise, rot = Lücke).

```mermaid
flowchart LR
    E["1 Empathize<br/><i>eigenes Entscheidungsverhalten<br/>(KKL, 30-Min-Entscheid)</i>"]:::rot
    D["2 Define<br/><i>Value Proposition Canvas<br/>(→ Kap. 2.1)</i>"]:::gelb
    I["3 Ideate<br/><i>Prognose-Ansätze,<br/>Vorbild SBB-App</i>"]:::rot
    P["4 Prototype<br/><i>LightGBM + Crawler + Web-App<br/>(live MVP)</i>"]:::gruen
    T["5 Test<br/><i>Nutzertest 9 Personen<br/>(Anhang D)</i>"]:::gruen
    PR(["◆ PROBLEMRAUM"]):::raum
    LR(["◆ LÖSUNGSRAUM"]):::raum
    PR --- E --> D
    D --> LR --- I --> P --> T
    T -. "Learning Loop" .-> D
    classDef gruen fill:#dcfce7,stroke:#16a34a,color:#1f2937
    classDef gelb fill:#fef3c7,stroke:#d97706,color:#1f2937
    classDef rot fill:#fee2e2,stroke:#dc2626,color:#1f2937
    classDef raum fill:#e0e7ff,stroke:#4338ca,color:#1f2937
```

## KI-Registrierung Checkliste - Detail UC2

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

actor ProjectTeam("KI-Projektteam oder KI-User")

systemBoundary "UC2: KI-Checkliste zur Vorbereitung (Detail)"
  UC2("UC2: Dokumentation einreichen & Checkliste bearbeiten")
  C1("C1: Zweck & Nutzen")
  C2("C2: Betriebskonzept")
  C3("C3: Technologie & Schnittstellen")
  C4("C4: Daten")
  C5("C5: Compliance & Ethik")
  C6("C6: Kompetenzen & Change Management")
  UC3("UC3: Ownership, Metadaten & Stakeholderlist festlegen und pflegen")
  UC4("UC4: Review durchführen & Freigabe erteilen")
end

ProjectTeam --> UC2
ProjectTeam --> UC3
UC2 -- includes --> C1
UC2 -- includes --> C2
UC2 -- includes --> C3
UC2 -- includes --> C4
UC2 -- includes --> C5
UC2 -- includes --> C6
UC2 -- Gate2-Metadata --> UC3
UC3 -- Gate3-AskSignoff --> UC4
```

## KI-Registrierung Review - Detail zu UC4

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

actor ProjectTeam("KI-Projektteam oder KI-User")

systemBoundary "UC4: Review & Freigabe (Detail)"
  UC2("UC2: Dokumentation einreichen & Checkliste bearbeiten")
  A0("A0: Vollständigkeit prüfen & Prüftiefe nach Risikoklasse festlegen")
  A1("A1: Approval Zweck & Nutzen")
  A2("A2: Approval Ownership & Betrieb")
  A3("A3: Approval Technologie & Schnittstellen")
  A4("A4: Approval Daten")
  A5("A5: Approval Compliance & Ethik")
  A6("A6: Approval Kompetenzen & Change Management")
  A7("A7: Schlussentscheid treffen")
  UC6("UC6: Pilot zulassen & Status der Referenz freischalten")
  UC10("UC10: Rezertifizierung bei Änderung von Modell, Daten oder Regulierung")
end

ProjectTeam --> UC2
UC2 -- Gate3-AskSignoff --> A0
A0 -- Incomplete --> UC2
A0 -- StartReview --> A1
A0 -- StartReview --> A2
A0 -- StartReview --> A3
A0 -- StartReview --> A4
A0 -- StartReview --> A5
A0 -- StartReview --> A6
A1 -- Signoff --> A7
A2 -- Signoff --> A7
A3 -- Signoff --> A7
A4 -- Signoff --> A7
A5 -- Signoff --> A7
A6 -- Signoff --> A7
A7 -- Gate4-Approved --> UC6
A7 -- ApprovedWithConditions --> UC10
A7 -- Rejected --> UC2

systemBoundary "Reviewer"
  actor KIGovernance("KI Governance Team")
  actor KICouncil("KI Council als Decision Body")
  actor KIStrategyteam("KI Strategy Team")
  actor ITGovernance("IT Governance Team")
  actor KIInfra("KI-Infrastruktur")
  actor APIMgmtTeam("API Management Team")
  actor DataMgmtTeam("Data Management Team")
  actor SecurityTeam("Security Team")
  actor LocalCompliance("Compliance und Legal")
  actor KIEnablement("KI Enablement & Training Team")
end

KIGovernance -- A0
KIStrategyteam -- A1
ITGovernance -- A2
KIInfra -- A3
APIMgmtTeam -- A3
DataMgmtTeam -- A4
SecurityTeam -- A4
KIGovernance -- A5
LocalCompliance -- A5
SecurityTeam -- A5
KIEnablement -- A6
KIGovernance -- A7
KICouncil -- A7

```

## Stakeholder-Matrix nach Einfluss und Interesse

Kernaussage: Die Parkhausbetreiber sind vom Risikoträger zum Nutzniesser zu entwickeln.

```mermaid
quadrantChart
    title Stakeholder nach Einfluss und Interesse
    x-axis "Geringes Interesse" --> "Hohes Interesse"
    y-axis "Geringer Einfluss" --> "Hoher Einfluss"
    quadrant-1 "Eng einbinden"
    quadrant-2 "Zufrieden halten"
    quadrant-3 "Beobachten"
    quadrant-4 "Informieren"
    "Parkhausbetreiber": [0.32, 0.80]
    "Städte / Open Data": [0.72, 0.68]
    "Endnutzende": [0.72, 0.34]
    "ÖV-Anbieter (SBB)": [0.22, 0.30]
```

> Die Parkhausbetreiber liegen im Feld «Zufrieden halten» (hoher Einfluss, zunächst geringes Interesse); Ziel ist ihre Bewegung Richtung «Eng einbinden».

---

## Umsetzungs-Roadmap über zwölf Monate

Vier Phasen vom Fundament bis zum Weiterführungsentscheid.

```mermaid
timeline
    title Umsetzungs-Roadmap (12 Monate)
    Monat 1–2 · Phase 1 : Fundament & Datenstrategie : Crawler-Ausbau · Anreicherung (Wetter, Events, Ferien) · Datenkatalog
    Monat 2–4 · Phase 2 : Modellreife & Nutzererlebnis : LightGBM-Ausbau · Unsicherheitsintervalle · UI nach Value Proposition · öffentlicher Prototyp
    Monat 4–8 · Phase 3 : Pilotpartnerschaft & Governance : Betreiber gewinnen · Datennutzungs-Rahmenwerk · 3 Monate Testbetrieb
    Monat 8–12 · Phase 4 : Bewährung & Entscheidung : KPI-Auswertung · Weiterführungsentscheid (skalieren / weiterbetreiben / abschliessen)
```

> Meilensteine: M1 Datenkatalog · M2 öffentlicher Prototyp · M3 Pilotvereinbarung · M4 Weiterführungsentscheid
