# Agentic RAG

**Framework agentique local et distribué pour le développement logiciel.**

RAG hybride · mémoire persistante · contexte dynamique · agents configurables · infrastructure d'inférence multi-modèles et multi-GPU.

> **État du développement — 7 décembre 2026 : J0 à J5 validés, J6 à venir.**
> Cette publication présente les développements et les résultats des recettes internes. Le code source et les journaux bruts ne sont pas inclus à ce stade. Les jalons futurs sont des objectifs, non des fonctionnalités déjà livrées.

[Benchmarks Qwen4-35B-A3B : cognition, MTP, vision et contexte long](https://github.com/Fighter777/bench_qwen4-35b-a3b)

## Sommaire

- [Objectifs et architecture](#objectifs-et-architecture)
- [État des développements](#état-des-développements)
- [Infrastructure et inférence](#infrastructure-et-inférence)
- [Indexation et RAG hybride](#indexation-et-rag-hybride)
- [Gestion du contexte et mémoire persistante](#gestion-du-contexte-et-mémoire-persistante)
- [Feuille de route](#feuille-de-route)
- [Limites et méthodologie](#limites-et-méthodologie)

## Objectifs et architecture

Agentic RAG est conçu pour travailler sur des dépôts logiciels dont le volume dépasse la fenêtre de contexte d'un LLM. Le contexte est traité comme une mémoire de travail temporaire ; les connaissances, les décisions, les preuves et les checkpoints sont conservés indépendamment des sessions d'inférence.

Le projet privilégie les traitements déterministes pour l'indexation, la recherche et la validation. Le LLM intervient pour le raisonnement, l'analyse et la synthèse, sans devenir une dépendance obligatoire pour les opérations qui n'en ont pas besoin.

L'architecture cible sépare les agents, les services mutualisés, les fournisseurs d'inférence et les futurs workers d'exécution. Un même modèle peut être représenté par plusieurs profils de déploiement. L'architecture ne doit pas imposer de fournisseur spécifique.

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

*Les composants pointillés sont prévus dans les prochains jalons. Ce schéma logique ne représente pas une topologie réseau réelle.*

### Stack technique

| Couche | Technologies |
|---|---|
| Backend | Python 3.12, FastAPI, asyncio |
| Frontend | Vue 3, TypeScript, Vite |
| Persistance | PostgreSQL 18, SQLAlchemy, psycopg, Alembic |
| Recherche | PostgreSQL FTS, pgvector, recherche exacte, graphe SQL |
| Analyse syntaxique | Tree-sitter, Git |
| Temps réel | WebSocket, événements persistants et rejeu |
| Inférence de référence | llama.cpp, Qwen4, E5 multilingue |
| Validation | pytest, recettes navigateur, corpus déterministes |

## État des développements

**6 jalons validés sur 12 (50 % des jalons, pas une estimation du temps de travail restant).**

| Jalon | Fonctionnalités livrées | Validation |
|---|---|---|
| J0 — Architecture | Monolithe modulaire, contrats des services, documentation et roadmap | Validé |
| J1 — Projets et PostgreSQL | CRUD projets, dépôts multiples, archivage, événements persistants, rejeu WebSocket | 9 tests |
| J2 — Infrastructure et inférence | Modèles, endpoints, déploiements, réservations, files d'attente, bascule fournisseur, streaming, annulation et télémétrie | 18 tests |
| J3 — Indexation incrémentale | Analyse des commits Git, extraction syntaxique, fichiers et symboles, annulation et reprise | 23 tests |
| J4 — RAG hybride | Fragments, embeddings réutilisables, FTS, pgvector, graphe, fusion des résultats et provenance | 28 tests |
| J5 — Contexte et mémoire | Budgets, manifestes de contexte, mémoire versionnée, compression, checkpoints et contrôle des conflits | 31 tests + build Vue |

Les nombres de tests sont les totaux observés à chaque recette, et ne doivent pas être additionnés. Les migrations J2 à J5 ont été validées dans un environnement de test isolé ; leur déploiement en production n'est pas revendiqué. La consolidation J2 a également intégré les appels d'outils, JSON Schema et les compteurs spéculatifs.

```mermaid
xychart-beta
    title "Progression des tests automatisés"
    x-axis ["J1","J2","J3","J4","J5"]
    y-axis "Tests validés" 0 --> 35
    bar [9,18,23,28,31]
```

## Infrastructure et inférence

Le J2 fournit un registre configurable des machines, modèles, endpoints et déploiements, un routeur avec suivi de disponibilité, réservations de capacité, files d'attente, annulation et suivi des requêtes. Les politiques de routage et la télémétrie tiennent compte des capacités annoncées par les fournisseurs ; les métriques indisponibles ne sont pas inventées.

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

La recette J2 a notamment distribué dix requêtes simulées entre deux endpoints, vérifié l'annulation d'une génération réelle et la libération de son slot. La consolidation a ajouté les formats structurés et appels d'outils compatibles avec les fournisseurs qui les proposent.

**Profil de référence retenu :** Qwen4-35B-A3B UD-IQ4_XS, raisonnement Low, décodage MTP de profondeur 2, E5 multilingue pour les embeddings (768 dimensions).

Le J5 utilise un slot de 16 384 tokens et valide la coexistence Qwen4 + E5 sur une RTX 3090. Les profils de contexte plus larges sont documentés et les politiques de budget sont indépendantes de la taille native du modèle.

Les résultats expérimentaux sur les quantifications, la cognition, la vision, le débit MTP et les contextes longs sont regroupés dans le [dépôt de benchmarks dédié](https://github.com/Fighter777/bench_qwen4-35b-a3b).

## Indexation et RAG hybride

### J3 — Indexation syntaxique incrémentale

L'indexation analyse les fichiers versionnés en UTF-8 d'un commit Git, avec une limite de 2 Mio par fichier dans la recette actuelle. Python, TypeScript, TSX et Markdown sont pris en charge.

| Scénario | Fichiers analysés | Extractions réutilisées |
|---|---:|---:|
| Indexation initiale | 6 | 0 |
| Même commit | 0 | 6 |
| Un fichier modifié | 1 | 5 |
| Ajout, renommage et suppression | 1 | 5 |

L'interface permet de déclencher, suivre, annuler ou reprendre une indexation, puis de consulter les fichiers, symboles et erreurs. La persistance après redémarrage du backend et le rejeu WebSocket ont été recettés.

### J4 — Recherche hybride et graphe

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

Les embeddings E5 de 768 dimensions sont calculés via le routeur J2. Les vecteurs compatibles sont réutilisés ; la provenance Git demeure associée aux fragments. Le graphe conserve les relations syntaxiques vérifiables et signale les ambiguïtés plutôt que de présenter une résolution incertaine comme un fait.

| Construction RAG | Nouveaux vecteurs |
|---|---:|
| Initiale | 20, en 3 lots |
| Reconstruction du même commit | 0 — 20 réutilisés |
| Modification d'un fragment | 1 |

**Pertinence sur un corpus de dix requêtes prédéfinies :**

| Mode | Résultat pertinent dans le top 5 | Recall@5 | Precision@5 | MRR@5 | Latence médiane |
|---|---:|---:|---:|---:|---:|
| Lexical | 8/10 | 80 % | 18 % | 0,670 | 24,5 ms |
| Vectoriel | 10/10 | 100 % | 22 % | 0,867 | 368,5 ms |
| Hybride | 10/10 | 100 % | 22 % | 0,667 | 54,8 ms |

```mermaid
xychart-beta
    title "Pertinence du RAG — Recall@5, Precision@5 et MRR@5"
    x-axis ["Lexical","Vectoriel","Hybride"]
    y-axis "Score normalisé (%)" 0 --> 100
    bar [80,100,100]
    bar [18,22,22]
    bar [67,86.7,66.7]
```

*Première série : Recall@5 ; deuxième : Precision@5 ; troisième : MRR@5 exprimé sur 100.*

La recherche vectorielle place une réponse pertinente en première position dans 8 cas sur 10, contre 4 sur 10 en hybride. L'hybride utilisait des vecteurs de requête déjà en cache : les latences ne sont donc pas directement comparables. Le corpus est limité ; le réglage du classement sera approfondi sur des projets réels.

En mode dégradé, la recherche exacte, le lexical et le graphe restent disponibles lorsque le fournisseur d'embeddings est arrêté.

## Gestion du contexte et mémoire persistante

### J5 — Un contexte de travail reconstructible

Le Context Manager assemble les informations pertinentes dans le budget du déploiement sélectionné. Les informations sources sont conservées séparément des synthèses ; une réponse générée ne constitue pas automatiquement une preuve vérifiée.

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

*La continuité de la tâche repose sur des états persistants, et non sur la conservation du cache KV du modèle.*

### Recette matérielle J5

Qwen4 Low + MTP à 16 384 tokens et E5 CUDA ont fonctionné conjointement sur une RTX 3090.

| Mesure | Résultat |
|---|---:|
| Dossier cumulé | 292 055 octets / 134 260 tokens |
| Entrées cumulées transmises | 23 989 tokens |
| Plus grande entrée | 5 777 tokens |
| Reconstructions du contexte | 7 |
| Compressions | 28 |
| Connaissances persistées | 7 |
| Checkpoints | 8 |
| Éléments obligatoires conservés | **21/21** |
| Codes retrouvés | **7/7** |
| Format strict | 6/7 |
| Pic VRAM globale | 23 303 Mio |
| Pic RAM résidente Qwen4 / E5 | 12 650 / 1 437 Mio |

```mermaid
xychart-beta
    title "J5 · Volume cumulé (tokens)"
    x-axis ["Dossier source", "Entrées LLM"]
    y-axis "Tokens" 0 --> 140000
    bar [134260,23989]
```

```mermaid
pie showData
    title "Slot 16K — entrée maximale et capacité restante"
    "Entrée maximale" : 5777
    "Capacité restante avant génération" : 10607
```

Le volume source représente 8,19 fenêtres de 16K. Les entrées cumulées sont inférieures de 82,13 % au volume source, et l'entrée maximale ne représente que 35,26 % du slot, avant réserve de génération. Ces ratios décrivent ce scénario et ne constituent pas une mesure universelle de compression sans perte.

Le dernier appel retrouve le code de la première vague après six nouvelles notes. L'unique écart de format est un espace supplémentaire. La restauration après redémarrage, le rejeu WebSocket et l'isolation des mémoires ont été recettés. Deux écritures concurrentes sur une même révision produisent une réussite et un conflit HTTP 409. Les politiques de budget à 16K, 64K et 128K sont validées avec des fournisseurs simulés.

## Feuille de route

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

| Jalon à venir | Périmètre cible |
|---|---|
| J6 — Agents et outils | Définitions configurables et versionnées, instances distinctes, catalogue d'outils, permissions et exécution individuelle |
| J7 — Orchestration parallèle | Distribution des tâches, coordination des agents et gestion des ressources |
| J8 — Développement autonome | Worktrees isolés, modifications contrôlées, tests et intégration Git |
| J9 — Node Manager | Découverte et gestion de nœuds d'inférence distants, télémétrie, démarrage/arrêt des modèles |
| J10 — Interopérabilité MCP | Intégration avec des outils et clients externes |
| J11 — Recette réelle | Validation sur des projets logiciels représentatifs |

### J6 — Architecture cible (non livrée)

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

Les rôles ne doivent pas être codés en dur. Une définition décrit notamment les instructions, modèles autorisés, politiques de contexte et de mémoire, outils et permissions ; chaque instance conserve son propre état d'exécution. L'exécution parallèle est prévue au J7.

## Limites et méthodologie

- Les résultats sont issus de recettes internes, sur des corpus ciblés. Ils ne constituent ni une évaluation indépendante ni une garantie de performance sur tous les projets.
- Le RAG couvre actuellement les commits Git et quatre formats syntaxiques. L'indexation du working tree, le dispatch dynamique et l'inférence complète de types restent hors couverture actuelle.
- Les scores cognitifs et visuels ne remplacent pas la compilation, les tests ni la vérification des preuves.
- Le routeur rejette actuellement les messages image_url (HTTP 422), malgré la validation de la vision côté moteur d'inférence.
- La coexistence de Qwen4 et E5 à 16K est recettée ; les profils à contexte long et la vision simultanée avec E5 ne sont pas encore validés.
- Les agents autonomes, l'orchestration parallèle, les workers distants et l'interopérabilité MCP complète restent à développer.

Les sources de cette synthèse sont les comptes rendus de recette J0 à J5 et les rapports expérimentaux Qwen4. Les chemins absolus, noms de machines, adresses réseau, identifiants locaux et secrets ont été exclus de la publication. Le matériel de référence et les versions logicielles sont conservés pour permettre l'interprétation des mesures.
