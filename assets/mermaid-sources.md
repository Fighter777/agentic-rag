# Sources des schémas

Archive des définitions Mermaid initiales (état J5). Les SVG du README constituent la version actualisée ; les statuts historiques ci-dessous ne décrivent pas la livraison J6.
Définitions Mermaid d'origine, conservées pour référence.

## architecture-generale.svg

```mermaid
flowchart TD
    UI["Interface Web · Vue 3"] --> API["API FastAPI · événements WebSocket"]
    API --> PM["Gestion des projets et dépôts"]
    API --> CM["J5 · Context Manager"]
    API --> MM["J5 · Memory Manager / checkpoints"]
    PM --> IDX["J3 · Indexation Tree-sitter"]
    IDX --> RAG["J4 · RAG hybride et graphe"]
    RAG --> CM
    MM --> CM
    CM --> IR["J2 · Routeur d'inférence"]
    RAG --> IR
    IR --> LLM["LLM génératif · Qwen4"]
    IR --> EMB["Embeddings · E5"]
    IR --> OTHER["Autres endpoints configurables"]
    IDX --> DB[("PostgreSQL · pgvector · FTS")]
    RAG --> DB
    MM --> DB
    API -.-> AG["J6 · Agents et outils"]
    AG -.-> ORCH["J7 · Orchestration distribuée"]
    ORCH -.-> WORK["J8 · Workers / worktrees"]
    ORCH -.-> IR
    AG -.-> CM
    classDef done fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef future fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-dasharray:5 4
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d
    class UI,API,PM,CM,MM,IDX,RAG,IR,LLM,EMB,OTHER done
    class AG,ORCH,WORK future
    class DB storage
```

## progression-tests.svg

```mermaid
xychart-beta
    title "Progression des tests automatisés"
    x-axis ["J1","J2","J3","J4","J5"]
    y-axis "Tests validés" 0 --> 35
    bar [9,18,23,28,31]
```

## routeur-inference.svg

```mermaid
flowchart TD
    U["Requête de génération ou d'embeddings"] --> R["Routeur d'inférence"]
    CFG["Registre · modèles / déploiements / capacités"] --> R
    R --> Q["File d'attente et réservation"]
    Q --> A["Endpoint A · LLM"]
    Q --> B["Endpoint B · embeddings"]
    Q --> C["Endpoint C · fournisseur alternatif"]
    A --> E["Streaming / usage / résultat"]
    B --> E
    C --> E
    E --> W["Événements persistants · interface Web"]
    E --> X["Libération de réservation"]
    H["Supervision disponibilité et capacité"] --> R
    classDef service fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef provider fill:#dcfce7,stroke:#16a34a,color:#14532d
    class R,Q,CFG,H service
    class A,B,C provider
```

## rag-hybride.svg

```mermaid
flowchart TD
    G["Dépôts Git · snapshots"] --> T["Tree-sitter · fichiers / symboles"]
    T --> C["Fragments syntaxiques · empreintes · provenance"]
    C --> E["Recherche exacte"]
    C --> F["Recherche lexicale · FTS"]
    C --> V["Recherche vectorielle · E5 / pgvector"]
    T --> D["Graphe de dépendances"]
    E --> R["Fusion et classement"]
    F --> R
    V --> R
    D --> R
    R --> P["Résultats · scores · fichier · commit · lignes"]
    P --> M["J5 · Context Manager"]
    classDef lexical fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef vector fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef graph fill:#f3e8ff,stroke:#9333ea,color:#581c87
    class E,F,R,M lexical
    class V vector
    class D graph
```

## pertinence-rag.svg

```mermaid
xychart-beta
    title "Pertinence du RAG — Recall@5, Precision@5 et MRR@5"
    x-axis ["Lexical","Vectoriel","Hybride"]
    y-axis "Score normalisé (%)" 0 --> 100
    bar [80,100,100]
    bar [18,22,22]
    bar [67,86.7,66.7]
```

## contexte-memoire.svg

```mermaid
flowchart TD
    R["RAG hybride · code et symboles"] --> C["Context Manager"]
    M["Mémoire versionnée · connaissances et preuves"] --> C
    T["Tâche active · objectifs et contraintes"] --> C
    C --> B["Budget de tokens · priorisation · déduplication"]
    B --> L["LLM · contexte temporaire"]
    L --> O["Résultats · observations · décisions"]
    O --> P["Memory Manager · validation / persistance"]
    P --> M
    P --> K["Checkpoints · reprise"]
    K --> T
    classDef context fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef inference fill:#dcfce7,stroke:#16a34a,color:#14532d
    class C,B,R context
    class M,P,K memory
    class L inference
```

## contextes-successifs.svg

```mermaid
flowchart LR
    S[("Connaissances persistantes")] --> A["Contexte A · budget limité"]
    A --> P1["Checkpoint A"]
    P1 --> B["Contexte B · reconstruit"]
    S --> B
    B --> P2["Checkpoint B"]
    P2 --> C["Contexte C · reconstruit"]
    S --> C
    C --> P3["Checkpoint C"]
    P1 -.-> S
    P2 -.-> S
    P3 -.-> S
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef context fill:#dbeafe,stroke:#2563eb,color:#172554
    class S,P1,P2,P3 memory
    class A,B,C context
```

## volume-contexte.svg

```mermaid
xychart-beta
    title "J5 · Volume cumulé (tokens)"
    x-axis ["Dossier source", "Entrées LLM"]
    y-axis "Tokens" 0 --> 140000
    bar [134260,23989]
```

## budget-contexte.svg

```mermaid
pie showData
    title "Slot 16K — entrée maximale et capacité restante"
    "Entrée maximale" : 5777
    "Capacité restante avant génération" : 10607
```

## roadmap.svg

```mermaid
flowchart TD
    J0["J0 · Architecture"] --> J1["J1 · Projets"] --> J2["J2 · Inférence"]
    J2 --> J3["J3 · Indexation"] --> J4["J4 · RAG"] --> J5["J5 · Mémoire"]
    J5 --> J6["J6 · Agents / outils"]
    J6 --> J7["J7 · Orchestration"]
    J7 --> J8["J8 · Développement autonome"]
    J8 --> J9["J9 · Nodes distants"]
    J9 --> J10["J10 · MCP"]
    J10 --> J11["J11 · Projets réels"]
    classDef done fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef next fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef future fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-dasharray:5 4
    class J0,J1,J2,J3,J4,J5 done
    class J6 next
    class J7,J8,J9,J10,J11 future
```

## agents-j6.svg

```mermaid
flowchart TD
    U["Interface · Agent Manager"] --> D["Définition versionnée"]
    D --> A["Instance A · tâche 1"]
    D --> B["Instance B · tâche 2"]
    A --> T["Tool Manager · permissions · schémas · journal"]
    B --> T
    A --> C["Context Manager"]
    B --> C
    T --> R["RAG · mémoire · Git · checkpoints"]
    C --> I["Inference Router"]
    I --> L["Déploiements de modèles"]
    classDef future fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-dasharray:5 4
    classDef done fill:#dbeafe,stroke:#2563eb,color:#172554
    class U,D,A,B,T future
    class C,R,I,L done
```
