Diese Diagramme zeigen die technischen Datenfluesse, mathematischen Abhaengigkeiten und die Architektur moderner KI-Systeme (LLMs, RAG und Agenten), wie sie in den Quellen beschrieben werden.

**Erzeugt mot Notebook LM, 05.08.2026**

### 1. Die technische Pipeline (Vom Token zur Inferenz)
Dieses Diagramm visualisiert den "Forward Pass" innerhalb eines Transformers unter Beruecksichtigung von Optimierungen wie **Flash Attention** und **MoE**.

```mermaid
graph LR
    Input[Input Text] --> Tok[Tokenisierung / BPE]
    Tok --> Emb[Embeddings / Latent Space]
    Emb --> PE[Positional Encoding]
    
    subgraph "Transformer Block (Stacked L-times)"
        subgraph "Attention Layer"
            Att[Multi-Head Attention]
            FA[Flash Attention / O-N Speedup]
            Att --- FA
        end
        
        subgraph "Processing Layer"
            MoE[Mixture of Experts / Routing]
            Expert1[Expert 1]
            Expert2[Expert 2]
            MoE --> Expert1
            MoE --> Expert2
        end
        
        Att --> MoE
    end
    
    PE --> Att
    Expert1 --> Norm[Layer Norm / Softmax]
    Expert2 --> Norm
    
    Norm --> Logits[Logits / Wahrscheinlichkeiten]
    Logits --> NTP[Next Token Prediction]
    NTP --> Output[Inferenz Ergebnis]
```
**Quellen:** [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [dno](https://digitaleneuordnung.de/blog/ki-begriffe) [2.2, 2.18, 2.20, 4.9, 4.10]

---

### 2. Der Modell-Lebenszyklus (Training, Alignment & Optimierung)
Visualisierung der Evolution eines Modells von den Rohdaten bis zum spezialisierten, ausgerichteten (aligned) Assistenten unter Einsatz von **LoRA** und **DPO**.

```mermaid
graph TD
    Data[Big Data / Unlabeled Corpus] --> Pre[Pre-Training / Self-Supervised]
    Pre --> FM[Foundation Model / Base Model]
    
    FM --> SFT[Supervised Fine-Tuning]
    
    subgraph "Alignment / Value Tuning"
        RLHF[RLHF / Reward Model / PPO]
        DPO[Direct Preference Optimization]
        CAI[Constitutional AI / Rules]
    end
    
    SFT --> RLHF
    SFT --> DPO
    SFT --> CAI
    
    subgraph "Post-Processing & Efficiency"
        LoRA[LoRA / QLoRA Adapter]
        Quant[Quantisierung / 4-Bit]
    end
    
    RLHF & DPO & CAI --> LoRA
    LoRA --> Quant
    Quant --> Deploy[Production Inferenz / Agentic AI]
```
**Quellen:** [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [Coursera](https://www.coursera.org/de-DE/articles/ai-vs-deep-learning-vs-machine-learning-beginners-guide) [1.8, 3.3, 3.5, 3.6, 6.5]

---

### 3. Agentic AI & Reasoning (Loop-Architektur)
Dieses Diagramm zeigt, wie **Reasoning-Modelle** (wie o1) externe Protokolle (**MCP**) und Werkzeuge (**Function Calling**) nutzen, um autonom zu handeln.

```mermaid
graph TD
    Goal[Zielsetzung / User Prompt] --> SP[System Prompt / Persona]
    SP --> Loop{Reasoning Loop}
    
    subgraph "Internal Processing"
        CoT[Chain-of-Thought]
        ToT[Tree of Thoughts]
        SelfCorr[Selbst-Korrektur]
    end
    
    Loop --> CoT
    CoT --> ToT
    ToT --> SelfCorr
    SelfCorr --> Loop
    
    Loop -- "Action Required" --> Tools[Function Calling / JSON]
    
    subgraph "External Ecosystem"
        MCP[Model Context Protocol]
        Web[Web Search / APIs]
        RAG[RAG / Vektor-DB]
    end
    
    Tools --> MCP
    MCP --> Web
    MCP --> RAG
    
    Web & RAG --> Obs[Observation / Feedback]
    Obs --> Loop
    
    Loop -- "Task Complete" --> Final[Final Answer / Agentic Action]
```
**Quellen:** [dno](https://digitaleneuordnung.de/blog/ki-begriffe), [Felicia Simon](https://www.youtube.com/watch?v=KI-Lernen) [3.13, 3.51, 4.6, 4.7, 613]

---

### 4. Advanced RAG & Wissensmodellierung
Die Verbindung von unstrukturierten Daten (Chunks) mit strukturierten Normen (**SMART Standards**) und **Knowledge Graphs**.

```mermaid
graph LR
    subgraph "Unstructured Data"
        Docs[Dokumente / PDFs] --> Chunk[Chunking / Overlap]
        Chunk --> Emb[Embedding Model]
        Emb --> VDB[Vektor-Datenbank]
    end
    
    subgraph "Structured Knowledge"
        Norms[Normen / Prosa] --> Triple[Semantische Tripel / RDF]
        Triple --> KG[Knowledge Graphs]
        KG --> Ont[Ontologien / OWL]
    end
    
    VDB --> Retrieval[Retrieval Engine]
    Ont --> Retrieval
    
    Retrieval -- "Augmentation" --> Prompt[Enhanced Prompt]
    Prompt --> LLM[LLM / Generator]
    LLM --> Fact[Faktentreue Antwort / Grounding]
```
**Quellen:** [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025) [4.1, 4.3, 4.4, 4.5, 308, 324]

---

### 5. Risiko- & Compliance-Framework (EU AI Act & NIST)
Ein hierarchisches Modell zur Einordnung von Systemen nach **Kritikalitaet** und notwendigen Schutzschichten (**Guardrails**).

```mermaid
graph TD
    subgraph "EU AI Act Risikoklassen"
        Unacceptable[Unvertretbar / Verboten]
        High[Hoch / Zertifizierungspflicht]
        Limited[Begrenzt / Transparenzpflicht]
        Minimal[Gering / Keine Auflagen]
    end
    
    subgraph "Sicherheits-Stack (Pro)"
        InGuard[Input Guardrails / Prompt Injection Defense]
        Red[Red Teaming / Vulnerability Probing]
        HitL[Human-in-the-Loop / Validierung]
        OutGuard[Output Guardrails / PII-Filter]
    end
    
    User[User] --> InGuard
    InGuard --> LLM[Modell / Inferenz]
    LLM --> Red
    Red --> HitL
    HitL --> OutGuard
    OutGuard --> SafeOutput[Sicheres Ergebnis]
    
    High --- HitL
    Limited --- OutGuard
```
**Quellen:** [DIN](https://www.din.de/resource/blob/772610/e96445ca1cbb372071981604ca9f07a2/normungsroadmap-ki-data.pdf), [webconsulting](https://www.webconsulting.at/blog/ki-kompendium-business-bildung-2025), [SwissMed AI](https://mdai.ch/blog/von-llm-bis-halluzination/) [6.1, 4.13, 6.6, 6.9, 619]

