# Abbildungen der Reflexionsarbeit als Mermaid-Diagramme

---

## Abbildung 1: Konzeptkarte der Learning Journey

Thematische Ordnung (Fundament, Rahmen, Prozess, Realisierung) mit chronologischer Besuchsreihenfolge (①–⑧); das Projekt lief ab Mai 2026 durchgehend parallel.

```mermaid
flowchart TB
    C(("Prädiktive Parkhaus-Lösung<br/>live seit Mai 2026"))
    F["<b>FUNDAMENT</b><br/>⑥ AI &amp; Analytical Thinking<br/><i>4 Analytics-Arten · Datenstrategie · Data Literacy</i>"]
    R["<b>RAHMEN</b><br/>① Innovationsmanagement im Führungsalltag<br/>③ AI Management<br/><i>Operating Model · Kultur · Ambidextrie</i>"]
    P["<b>PROZESS</b><br/>⑦ AI Use Cases<br/>⑧ KI im Innovationsprozess<br/><i>Opportunity Framing · Design Thinking · Muster</i>"]
    RE["<b>REALISIERUNG</b><br/>② IBM AI Developer Certificate<br/>⑤ KI-Projekte erfolgreich umsetzen<br/><i>Stakeholder · KPIs · Python &amp; LightGBM</i>"]
    A["④ Agentic AI<br/><i>Ausblick / Vision</i>"]
    F --> C
    R --> C
    P --> C
    RE --> C
    A -.-> C
    classDef fund fill:#dbeafe,stroke:#2563eb,color:#1f2937
    classDef rahm fill:#ccfbf1,stroke:#0d9488,color:#1f2937
    classDef proz fill:#fef3c7,stroke:#d97706,color:#1f2937
    classDef real fill:#ede9fe,stroke:#7c3aed,color:#1f2937
    classDef zentr fill:#1e3a8a,stroke:#1e3a8a,color:#ffffff
    classDef aus fill:#ffffff,stroke:#6b7280,color:#6b7280
    class F fund
    class R rahm
    class P proz
    class RE real
    class C zentr
    class A aus
```

> ①–⑧ = chronologische Reihenfolge der Besuche (Mai bis November 2026). Die thematische und die zeitliche Ordnung decken sich bewusst nicht.

---

## Abbildung 2: Reifegradmodell Data und AI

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

## Abbildung 3: LightGBM im Vergleich zu traditionellen Verfahren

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

## Abbildung 4: Umsetzungs-Roadmap 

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
