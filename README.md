# Agentic RAG

**Framework agentique local et distribué pour le développement logiciel.**

RAG hybride · mémoire persistante · contexte dynamique · agents configurables · infrastructure d'inférence multi-modèles et multi-GPU.

> **État du développement — 7 décembre 2026 : J0 à J6 recettés, J7 à venir.**
> Cette publication présente les développements et les résultats des recettes internes. Le code source et les journaux bruts ne sont pas inclus à ce stade. Les jalons futurs sont des objectifs, non des fonctionnalités déjà livrées.

[Benchmarks Qwen4-35B-A3B : cognition, MTP, vision et contexte long](https://github.com/Fighter777/bench_qwen4-35b-a3b)

## Sommaire

- [Objectifs et architecture](#objectifs-et-architecture)
- [État des développements](#état-des-développements)
- [Infrastructure et inférence](#infrastructure-et-inférence)
- [Indexation et RAG hybride](#indexation-et-rag-hybride)
- [Gestion du contexte et mémoire persistante](#gestion-du-contexte-et-mémoire-persistante)
- [Agent Manager et Tool Manager](#agent-manager-et-tool-manager)
- [Feuille de route](#feuille-de-route)
- [Limites et méthodologie](#limites-et-méthodologie)

## Objectifs et architecture

Agentic RAG est conçu pour travailler sur des dépôts logiciels dont le volume dépasse la fenêtre de contexte d'un LLM. Le contexte est traité comme une mémoire de travail temporaire ; les connaissances, les décisions, les preuves et les checkpoints sont conservés indépendamment des sessions d'inférence.

Le projet privilégie les traitements déterministes pour l'indexation, la recherche et la validation. Le LLM intervient pour le raisonnement, l'analyse et la synthèse, sans devenir une dépendance obligatoire pour les opérations qui n'en ont pas besoin.

L'architecture cible sépare les agents, les services mutualisés, les fournisseurs d'inférence et les futurs workers d'exécution. Un même modèle peut être représenté par plusieurs profils de déploiement. L'architecture ne doit pas imposer de fournisseur spécifique.

![Architecture logique d’Agentic RAG](assets/architecture-generale.svg)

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

**7 jalons recettés sur 13 (53,8 % des jalons, pas une estimation du temps de travail restant).**

| Jalon | Fonctionnalités livrées | Validation |
|---|---|---|
| J0 — Architecture | Monolithe modulaire, contrats des services, documentation et roadmap | Validé |
| J1 — Projets et PostgreSQL | CRUD projets, dépôts multiples, archivage, événements persistants, rejeu WebSocket | 9 tests |
| J2 — Infrastructure et inférence | Modèles, endpoints, déploiements, réservations, files d'attente, bascule fournisseur, streaming, annulation et télémétrie | 18 tests |
| J3 — Indexation incrémentale | Analyse des commits Git, extraction syntaxique, fichiers et symboles, annulation et reprise | 23 tests |
| J4 — RAG hybride | Fragments, embeddings réutilisables, FTS, pgvector, graphe, fusion des résultats et provenance | 28 tests |
| J5 — Contexte et mémoire | Budgets, manifestes de contexte, mémoire versionnée, compression, checkpoints et contrôle des conflits | 31 tests + build Vue |
| J6 — Agents et outils | Définitions versionnées, instances indépendantes, 16 outils, boucle individuelle, permissions et approbations | 34 tests + build Vue + recette matérielle avec contrôle opérateur |

Les nombres de tests sont les totaux observés à chaque recette, et ne doivent pas être additionnés. Les migrations J2 à J6 ont été validées dans un environnement de test isolé ; leur déploiement en production n'est pas revendiqué. La consolidation J2 a également intégré les appels d'outils, JSON Schema et les compteurs spéculatifs.

![Progression des tests de J1 à J6](assets/progression-tests.svg)

## Infrastructure et inférence

Le J2 fournit un registre configurable des machines, modèles, endpoints et déploiements, un routeur avec suivi de disponibilité, réservations de capacité, files d'attente, annulation et suivi des requêtes. Les politiques de routage et la télémétrie tiennent compte des capacités annoncées par les fournisseurs ; les métriques indisponibles ne sont pas inventées.

![Fonctionnement du routeur d’inférence](assets/routeur-inference.svg)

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

![Architecture du RAG hybride](assets/rag-hybride.svg)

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

![Comparaison Recall, Precision et MRR](assets/pertinence-rag.svg)

*Première série : Recall@5 ; deuxième : Precision@5 ; troisième : MRR@5 exprimé sur 100.*

La recherche vectorielle place une réponse pertinente en première position dans 8 cas sur 10, contre 4 sur 10 en hybride. L'hybride utilisait des vecteurs de requête déjà en cache : les latences ne sont donc pas directement comparables. Le corpus est limité ; le réglage du classement sera approfondi sur des projets réels.

En mode dégradé, la recherche exacte, le lexical et le graphe restent disponibles lorsque le fournisseur d'embeddings est arrêté.

## Gestion du contexte et mémoire persistante

### J5 — Un contexte de travail reconstructible

Le Context Manager assemble les informations pertinentes dans le budget du déploiement sélectionné. Les informations sources sont conservées séparément des synthèses ; une réponse générée ne constitue pas automatiquement une preuve vérifiée.

![Cycle de gestion du contexte et de la mémoire](assets/contexte-memoire.svg)

![Mémoire PostgreSQL et trois contextes reconstruits dans le temps](assets/contextes-successifs.svg)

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

![Volume du dossier source et entrées LLM](assets/volume-contexte.svg)

![Répartition du slot 16K](assets/budget-contexte.svg)

Le volume source représente 8,19 fenêtres de 16K. Les entrées cumulées sont inférieures de 82,13 % au volume source, et l'entrée maximale ne représente que 35,26 % du slot, avant réserve de génération. Ces ratios décrivent ce scénario et ne constituent pas une mesure universelle de compression sans perte.

Le dernier appel retrouve le code de la première vague après six nouvelles notes. L'unique écart de format est un espace supplémentaire. La restauration après redémarrage, le rejeu WebSocket et l'isolation des mémoires ont été recettés. Deux écritures concurrentes sur une même révision produisent une réussite et un conflit HTTP 409. Les politiques de budget à 16K, 64K et 128K sont validées avec des fournisseurs simulés.

## Agent Manager et Tool Manager

### J6 — Agents configurables et exécution individuelle

Les définitions sont configurables dans Vue, versionnées, duplicables et archivables. Chaque instance conserve la révision de sa définition, un dossier de tâche et un état indépendants. Les outils sont sélectionnés par le modèle à partir d'un catalogue de 16 outils ; le serveur contrôle les schémas, les permissions, le périmètre du projet et les approbations avant exécution.

![Définitions et instances des agents](assets/agents-j6.svg)

La recette applicative (34 tests, build Vue, PostgreSQL réel et fournisseur simulé dans Chrome) couvre les refus, le versionnement, les checkpoints, la reprise après redémarrage, l'isolation des instances et le rejeu WebSocket. La migration J6 a préservé les données témoins J1 à J5 dans l'environnement de test.

### J6 bis — Première boucle agentique matérielle

Deux instances indépendantes ont été exécutées successivement via REST et WebSocket avec Qwen4 et E5 réels. Le modèle a sélectionné lui-même cinq outils distincts lors de l'analyse de facturation, sans plan d'appels imposé par le backend. Les six appels de lecture ont retrouvé les symboles, une arête d'appel et les deux sources Git. Le calcul indépendant confirme le résultat **(80 + 40) × 0,9 = 108,0**.

![Séquence observée des outils sélectionnés et de l'approbation](assets/j6-recette-agent.svg)

| Mesure (instances terminées) | Facturation | Contrôle de refus |
|---|---:|---:|
| Itérations | 5 | 2 |
| Appels réussis / refusés / en erreur | 7 / 0 / 0 | 0 / 1 / 0 |
| Tokens d'entrée cumulés | 28 697 | 4 702 |
| Tokens de sortie cumulés | 1 787 | 306 |
| Entrée maximale | 8 622 | 2 460 |
| Manifestes / checkpoints | 5 / 9 | 2 / 3 |
| Durée murale | 47,73 s | 9,73 s |

Sur les sept générations des deux instances terminées, le débit réel rapporté par le serveur varie de **109,55 à 136,57 tokens/s**. Le MTP a accepté 1 164 tokens sur 1 846 proposés (63,06 %). Les tokens de raisonnement sont inclus dans la sortie et leur décompte séparé n'est pas exposé. Les durées incluent les interventions opérateur ; les deux essais interrompus ne sont pas inclus dans le tableau.

![Budget maximal et entrée maximale du J6 bis](assets/j6-budget-contexte.svg)

Le contexte maximal comptabilisé avec réserve et marge atteint 10 250 tokens sur un slot de 16 384 (62,56 %). Le cumul des entrées n'est pas une occupation simultanée du contexte.

**Contrôle humain et reprise.** Les identifiants de fragments proposés par le modèle étaient corrects mais leur type était erroné (`item` au lieu de `fragment`), y compris lors d'un deuxième essai malgré des instructions explicites. Le passage terminé a nécessité la correction des références par l'opérateur. L'ancienne approbation a été invalidée (HTTP 409) et une nouvelle approbation a été exigée. Après un checkpoint et le redémarrage du backend, les objectifs, contraintes et appels terminés ont été restaurés sans rejouer les lectures ; le rejeu WebSocket a réussi. Un seul brouillon sourcé a été créé. Dans la seconde instance, le refus n'a produit aucune écriture de brouillon.

La conclusion de facturation et ses preuves Git ont été vérifiées. Une remarque supplémentaire hors sujet n'était pas étayée par les opérations de recherche de la tâche. La fiabilisation des types de références et la vérification des affirmations restent des axes d'amélioration ; cette recette ne démontre pas une autonomie complète sans intervention humaine.

### Ressources et garde mémoire

Le premier essai matériel a été interrompu par la garde d'engagement Windows. Le diagnostic a identifié une charge initiale supérieure, sans établir de régression applicative ni attribuer l'écart historique à un processus particulier. La relance dans une session moins chargée a réussi sans modifier les profils d'inférence.

| Mesure | J5 | J6 interrompu | J6 bis terminé |
|---|---:|---:|---:|
| Marge d'engagement initiale | 46 057 Mio | 41 267 Mio | 56 046 Mio |
| Marge minimale | 6 584 Mio | 3 919 Mio | 16 230 Mio |
| Pic VRAM globale | 23 303 Mio | 23 597 Mio | 23 155 Mio |

![Comparaison des marges d'engagement Windows](assets/j6-marge-memoire.svg)

La garde de 4 096 Mio a été respectée pendant le passage terminé. Le minimum de VRAM libre est de 1 168 Mio. Les pics de RAM résidente Qwen4 et E5 sont respectivement de 12 664 et 1 437 Mio, pour des pics de mémoire privée engagée de 34 428 et 4 035 Mio. E5 a calculé 20 vecteurs de 768 dimensions. Les fournisseurs et services de recette ont été arrêtés, sans réservation ni allocation GPU de recette résiduelle.

Le J6 est recetté sur le périmètre individuel avec contrôle opérateur. La concurrence entre agents, la distribution et l'automatisation des modifications de code restent des jalons distincts.

## Feuille de route

![Jalons J0 à J12](assets/roadmap.svg)

| Jalon à venir | Périmètre cible |
|---|---|
| J7 — Orchestration parallèle | Distribution des tâches, coordination des agents et gestion des ressources |
| J8 — Développement autonome | Worktrees isolés, modifications contrôlées, tests et intégration Git |
| J9 — Node Manager | Découverte et gestion de nœuds d'inférence distants, télémétrie, démarrage/arrêt des modèles |
| J10 — Interopérabilité MCP | Intégration avec des outils et clients externes |
| J11 — Recette réelle | Validation sur des projets logiciels représentatifs |
| J12 — Fédération et calcul collaboratif | Agents externes autonomes, mutualisation volontaire des ressources, coordination inter-instances et validation distribuée |

### J12 — Fédération et calcul collaboratif (objectif de recherche)

Le J12 étendrait l'orchestration à plusieurs installations indépendantes d'Agentic RAG et à des agents externes disposant de leur propre moteur, de leurs modèles et de leur infrastructure. Un agent collaboratif est distinct d'un endpoint d'inférence et d'un worker d'exécution. La participation doit rester volontaire, révocable et limitée aux ressources et projets autorisés par leur propriétaire.

Périmètre envisagé :

- Registre fédéré des agents et des capacités, découverte, identité et authentification, autorisation par projet, contrats d'échange versionnés et adaptateurs interchangeables.
- Attribution de tâches, baux, annulation, reprise et réaffectation malgré les déconnexions, avec quotas CPU/GPU, mémoire, réseau et temps d'utilisation configurables.
- Échanges de résultats structurés, preuves et références de versions ; partage minimal des données nécessaires, sans accès implicite aux mémoires privées ni aux secrets.
- Coordination hiérarchique entre orchestrateurs, déduplication des tâches, stockage des artefacts par empreinte, gestion de la charge et des dépendances.
- Frontières de confiance explicites : isolation des opérations, vérification des contributions non fiables, validation indépendante, gestion des conflits, résistance aux identités multiples et révocation. Aucune intégration automatique de code non vérifié.
- Validation progressive sur des corpus légalement accessibles : deux installations indépendantes, réseau de test, puis simulation de charge et mesure des coûts de coordination, du débit utile et de la tolérance aux pannes.

L'hypothèse exploratoire d'un réseau de 100 000 à 200 000 participants représente une ambition de passage à l'échelle, non une capacité démontrée ni une promesse de performance. La capacité utile dépendra de la disponibilité des nœuds, de leur hétérogénéité, du volume de tâches parallélisables et du coût de validation. Le J7 doit préserver des contrats d'exécution compatibles avec cette évolution, sans implémenter la fédération prématurément. Les standards et protocoles de communication seront évalués au moment du J12.

## Limites et méthodologie

- Les résultats sont issus de recettes internes, sur des corpus ciblés. Ils ne constituent ni une évaluation indépendante ni une garantie de performance sur tous les projets.
- Le RAG couvre actuellement les commits Git et quatre formats syntaxiques. L'indexation du working tree, le dispatch dynamique et l'inférence complète de types restent hors couverture actuelle.
- Les scores cognitifs et visuels ne remplacent pas la compilation, les tests ni la vérification des preuves.
- Le routeur rejette actuellement les messages image_url (HTTP 422), malgré la validation de la vision côté moteur d'inférence.
- La coexistence de Qwen4 et E5 à 16K est recettée ; les profils à contexte long et la vision simultanée avec E5 ne sont pas encore validés.
- La boucle agentique individuelle est recettée avec contrôle opérateur. L'autonomie de modification du code, l'orchestration parallèle, les workers distants et l'interopérabilité MCP complète restent à développer.

Les sources de cette synthèse sont les comptes rendus de recette J0 à J6 bis et les rapports expérimentaux Qwen4. Les chemins absolus, noms de machines, adresses réseau, identifiants locaux et secrets ont été exclus de la publication. Le matériel de référence et les versions logicielles sont conservés pour permettre l'interprétation des mesures.
