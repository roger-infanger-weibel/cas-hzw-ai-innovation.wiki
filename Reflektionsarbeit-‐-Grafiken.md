# Abbildungen der Reflexionsarbeit als Mermaid-Diagramme

---

## Abbildung 1: Konzeptkarte der Learning Journey

```mermaid
flowchart TB
    subgraph F["<b>FUNDAMENT</b>"]
        F1["⑥ AI &amp; Analytical Thinking<br/>"]
    end
    subgraph R["<b>RAHMEN</b>"]
        R1["① Innovationsmanagement<br/>im Führungsalltag<br/>"]
        R2["② AI Management<br/>"]
    end
    subgraph P["<b>PROZESS</b>"]
        P1["⑦ AI Use Cases<br/>"]
        P2["⑧ KI im Innovationsprozess<br/>"]
    end
    subgraph RE["<b>REALISIERUNG</b>"]
        RE1["③ IBM AI Developer<br/>Professional Certificate<br/>"]
        RE2["④ Agentic AI<br/>"]
        RE3["⑤ KI-Projekte<br/>erfolgreich umsetzen<br/>"]
    end

    C(("<b>Prädiktive<br/>Parkhaus-Lösung (PPL)</b><br/>"))

    F <-- "Input ⇄ Anpassung" --> C
    R <---> C
    P <---> C
    RE <-- "Input ⇄ Anpassung" --> C

    subgraph Z["<b>ZEITACHSE 2026</b> — chronologische Besuchsreihenfolge ①–⑧"]
        direction LR
        Mai["<b>Mai</b><br/>①<br/>▶ PPL Flask"] --> Jun["Jun"] --> Jul["<b>Jul</b><br/>② ③<br/>▶ PPL ML"] --> Aug["Aug"] --> Sep["Sep"] --> Okt["<b>Okt</b><br/>④"] --> Nov["<b>Nov</b><br/>⑤ ⑥ ⑦ ⑧"]
    end

    C <-. "Lösung läuft durchgehend parallel,<br/>kontinuierliche Weiterentwicklung" .-> Z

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
    class R1,R2 rahmKurs
    class P1,P2 prozKurs
    class RE1,RE2,RE3 realKurs
    class C zentr
    class Z achse
    class Mai,Jul,Okt,Nov monatAktiv
    class Jun,Aug,Sep monatLeer
```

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
