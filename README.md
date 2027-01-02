# Agentic RAG

**Plateforme de développement agentique souveraine, locale et distribuée.**

RAG hybride · mémoire persistante · contexte dynamique · agents configurables · infrastructure d'inférence multi-modèles et multi-GPU.

> **État du développement — 2 janvier 2027 : J0 à J9 recettés dans leur périmètre de confiance ; J9a clôturé avec réserves (8 lots, S01–S07 et E08). J9b en cours : lots 0 à 3 validés, adaptateur Docker J9b-4 livré et soumis à validation.**
> Cette publication présente les développements et les résultats des recettes internes. Le code source et les journaux bruts ne sont pas inclus à ce stade. Les jalons futurs sont des objectifs, non des fonctionnalités déjà livrées.

[Benchmarks Qwen4-35B-A3B : cognition, MTP, vision et contexte long](https://github.com/Fighter777/bench_qwen4-35b-a3b)

## Sommaire

- [Objectifs et architecture](#objectifs-et-architecture)
- [État des développements](#état-des-développements)
- [Infrastructure et inférence](#infrastructure-et-inférence)
- [Indexation et RAG hybride](#indexation-et-rag-hybride)
- [Gestion du contexte et mémoire persistante](#gestion-du-contexte-et-mémoire-persistante)
- [Agent Manager et Tool Manager](#agent-manager-et-tool-manager)
- [Orchestrator et Worker Manager](#orchestrator-et-worker-manager)
- [Git Manager et développement autonome](#git-manager-et-développement-autonome)
- [Node Manager — J9](#node-manager--j9)
- [J9a — Node Agent autonome et sécurité](#j9a--node-agent-autonome-et-sécurité)
- [J9b — Environment Manager](#j9b--environment-manager)
- [Qualification d'un second poste](#qualification-dun-second-poste)
- [Feuille de route](#feuille-de-route)
- [Limites et méthodologie](#limites-et-méthodologie)

## Objectifs et architecture

L'objectif principal est l'autonomie du développement logiciel sur une infrastructure maîtrisée : inférence locale, dépôts Git privés, données et index auto-hébergés, mémoire persistante, orchestration, compilation, tests et contrôle humain. Les services d'IA cloud doivent rester facultatifs. La cible est un fonctionnement sans accès Internet lorsque les modèles, sources et dépendances nécessaires sont disponibles localement. Ce parcours entièrement hors ligne reste à qualifier de bout en bout.

La distribution des calculs ne transfère pas la maîtrise du projet : le coordinateur conserve les politiques et l'état des tâches ; chaque propriétaire de nœud garde la priorité sur ses ressources. Les échanges externes et la future fédération restent facultatifs, explicitement autorisés par projet.

Agentic RAG est conçu pour travailler sur des dépôts logiciels dont le volume dépasse la fenêtre de contexte d'un LLM. Le contexte est traité comme une mémoire de travail temporaire ; les connaissances, les décisions, les preuves et les checkpoints sont conservés indépendamment des sessions d'inférence.

Le projet privilégie les traitements déterministes pour l'indexation, la recherche et la validation. Le LLM intervient pour le raisonnement, l'analyse et la synthèse, sans devenir une dépendance obligatoire pour les opérations qui n'en ont pas besoin.

L'architecture cible sépare les agents, les services mutualisés, les fournisseurs d'inférence et les workers d'exécution. Un même modèle peut être représenté par plusieurs profils de déploiement. L'architecture ne doit pas imposer de fournisseur spécifique.

![Architecture logique d’Agentic RAG](assets/architecture-generale.svg)

*Ce schéma logique couvre les composants J0 à J8 ; les jalons suivants ne sont pas représentés. Il ne représente pas une topologie réseau réelle.*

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

**10 jalons historiques recettés sur 13 (76,9 %, pas une estimation du temps restant). Les extensions J9a et J9b ne sont pas comptées séparément dans ce référentiel.**

| Jalon | Fonctionnalités livrées | Validation |
|---|---|---|
| J0 — Architecture | Monolithe modulaire, contrats des services, documentation et roadmap | Validé |
| J1 — Projets et PostgreSQL | CRUD projets, dépôts multiples, archivage, événements persistants, rejeu WebSocket | 9 tests |
| J2 — Infrastructure et inférence | Modèles, endpoints, déploiements, réservations, files d'attente, bascule fournisseur, streaming, annulation et télémétrie | 18 tests |
| J3 — Indexation incrémentale | Analyse des commits Git, extraction syntaxique, fichiers et symboles, annulation et reprise | 23 tests |
| J4 — RAG hybride | Fragments, embeddings réutilisables, FTS, pgvector, graphe, fusion des résultats et provenance | 28 tests |
| J5 — Contexte et mémoire | Budgets, manifestes de contexte, mémoire versionnée, compression, checkpoints et contrôle des conflits | 31 tests + build Vue |
| J6 — Agents et outils | Définitions versionnées, instances indépendantes, 16 outils, boucle individuelle, permissions et approbations | 34 tests + build Vue + recette matérielle avec contrôle opérateur |
| J7 — Orchestration | Graphe de tâches, concurrence, workers, baux, reprise et contrats versionnés | 38 tests + build Vue + recette multi-agent réelle à un slot |
| J8 — Développement autonome | Worktrees, écritures contrôlées, profils d'exécution, validation et intégration Git | 41 tests + contrôle du bail + build Vue + recette matérielle avec reprises opérateur |
| J9 — Node Manager | Enrôlement, inventaire, cycle de vie des fournisseurs, affinité du stockage, drainage et reprise des processus supervisés | 45 tests + 7 contrôles ciblés après correction + recettes Chrome, RTX 3090 et WSL ; nœuds de confiance uniquement |

Les nombres de tests sont les totaux observés à chaque recette, et ne doivent pas être additionnés. Les migrations J2 à J9 ont été validées dans un environnement de test isolé ; leur déploiement en production n'est pas revendiqué. La consolidation J2 a également intégré les appels d'outils, JSON Schema et les compteurs spéculatifs.

![Progression des tests de J1 à J9, des lots J9a et de la consolidation](assets/progression-tests.svg)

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

Le J6 est recetté sur le périmètre individuel avec contrôle opérateur. L'orchestration concurrente est traitée au J7 et les modifications de code au J8.

## Orchestrator et Worker Manager

### J7 — Orchestration parallèle et distribution

Le J7 relie le moteur agentique au graphe persistant de tâches et aux réservations du routeur existant. Les étapes peuvent être confiées à un exécuteur interchangeable. Les workers d'exécution sont distincts des fournisseurs d'inférence ; la recette utilise des processus locaux de confiance. Les enveloppes JSON versionnées et les identifiants par installation préparent le J12 sans implémenter la fédération.

Les 38 tests automatisés passent (140,41 s), ainsi que le typecheck et le build Vue. La migration J7 a été recettée uniquement dans l'environnement de test, avec conservation des données témoins J1 à J6. Les contrôles portent notamment sur les dépendances, les permissions, le renouvellement et l'expiration des baux, les réaffectations, le rejet des écritures tardives et la reprise.

### Recette Chrome avec fournisseurs simulés

| Mesure | Résultat |
|---|---:|
| Instances / définitions | 4 / 2 |
| Endpoints HTTP simulés / processus workers | 2 / 2 |
| Pic d'inférences simultanées | 2 |
| Chevauchement des deux branches | 2,035 s |
| Pic d'étapes d'outil simultanées | 1 |
| Durée murale | 14,36 s |
| Tokens simulés imputés | 2 915 |
| Tentatives d'inférence / baux | 5 / 31 |
| Messages de résultats | 2 (342 octets sérialisés) |

La synthèse attend les deux branches et peut progresser pendant qu'une quatrième tâche attend une approbation. La pause, le redémarrage du backend, la reprise, le rejeu WebSocket et l'annulation ont été exercés dans Chrome réel avec PostgreSQL. Les fournisseurs d'inférence sont simulés : ces durées ne constituent pas des mesures de performance d'un LLM.

### Recette multi-agent avec Qwen4 et E5

![Graphe multi-agent et validation de la jonction](assets/j7-orchestration.svg)

Le passage terminé utilise deux instances d'une même définition pour les analyses, puis une seconde définition pour la synthèse. Le contrôle indépendant confirme une relation d'import et d'appel entre deux composants et la normalisation d'un nom. Les trois preuves Git attendues concordent avec le corpus témoin. La synthèse cite également des références RAG accessoires, dont la sélection reste à affiner.

Deux passages antérieurs n'ont pas abouti à la synthèse : le premier a produit deux montants dans le même texte, le second un JSON conforme contenant un montant erroné (120 au lieu de 108). Le validateur a rejeté le premier format et le second résultat a été contesté. La synthèse est restée bloquée dans les deux cas. Le scénario final a été recentré sur la vérification d'une dépendance de code ; il ne valide pas le calcul de facturation initial dans la recette J7.

| Tâche (passage terminé) | Itérations | Outils réussis | Entrée / sortie observées | Tokens imputés | Entrée maximale | Durée murale |
|---|---:|---:|---:|---:|---:|---:|
| Dépendance de facturation | 4 | 5 | 14 492 / 528 | 15 020 | 5 615 | 96,78 s |
| Normalisation du nom | 5 | 3 | 9 470 / 603 | 12 680 | 3 260 | 105,24 s |
| Synthèse | 1 | 0 | 3 473 / 344 | 3 817 | 3 477 | 6,01 s |

Le parcours complet dure **111,90 s**, avec deux tâches actives simultanément, mais au plus une inférence à la fois sur le slot 16K. La synthèse reçoit deux messages de résultats (3 257 octets sérialisés) après la fin des deux branches. Le routeur a déclaré abandonnée la tentative interrompue au redémarrage, puis libéré sa capacité. Les identifiants des instances sont conservés et l'événement final est rejoué via WebSocket.

![Budget global et entrées maximales par tâche](assets/j7-budget.svg)

Le budget imputé est de 31 517 tokens sur 120 000 (26,26 %). Les tokens imputés incluent la comptabilisation du parcours interrompu et ne se confondent pas avec les seuls usages observés. Neuf générations réussies sur dix tentatives présentent des débits de 86,52 à 132,55 tokens/s. Le MTP accepte 837 tokens sur 1 258 (66,53 %). Le nombre séparé de tokens de raisonnement n'est pas disponible.

![Temps d'attente et d'inférence des deux branches](assets/j7-attentes.svg)

Les attentes enregistrées sont de 69,58 s et 7,59 s pour les deux branches, et les temps d'inférence de 11,02 s et 8,37 s. Le parcours comporte une interruption et une reprise ; ces valeurs ne constituent pas un benchmark isolé de l'ordonnanceur. Aucun gain de parallélisme n'est calculé sans référence séquentielle comparable.

| Ressources | J6 bis | J7 |
|---|---:|---:|
| Pic VRAM globale | 23 155 Mio | 23 157 Mio |
| Pic RAM résidente Qwen4 | 12 664 Mio | 12 646 Mio |
| Pic RAM résidente E5 | 1 437 Mio | 1 438 Mio |
| Pic mémoire privée engagée Qwen4 | 34 428 Mio | 34 428 Mio |
| Marge minimale d'engagement Windows | 16 230 Mio | 15 504 Mio |

Le profil Low + MTP (profondeur 2), caches FP16 et un slot de 16 384 tokens est inchangé. E5 CUDA a calculé 20 vecteurs de 768 dimensions. La garde de 4 096 Mio est respectée sur 224 relevés. Le passage matériel enregistre 59 baux d'étape, deux identités de workers au fil du redémarrage, et au plus une étape d'outil simultanée. Le nettoyage confirme zéro exécution en cours, bail actif, réservation ou allocation GPU de recette.

**Portée :** la progression concurrente et l'alternance sur un slot sont validées avec les modèles réels. Le chevauchement de deux générations est mesuré uniquement avec les fournisseurs simulés. Le J7 ne valide pas une infrastructure fédérée ni une exécution sur des machines tierces non fiables.

## Git Manager et développement autonome

### J8 — Worktrees, modifications, tests et intégration

Le moteur agentique peut désormais modifier des fichiers, vérifier leur empreinte, exécuter des profils de validation autorisés et proposer des contributions Git. Chaque tâche de développement dispose d'un worktree distinct. Le dépôt de référence et les modifications locales de l'utilisateur sont préservés. L'intégration combine les contributions sur un candidat distinct, soumis à des validations et à une approbation explicite.

La migration J8 a été appliquée uniquement dans l'environnement de test. Les témoins J1 à J7 ont été conservés, et Alembic confirme la cohérence du schéma. La suite PostgreSQL passe **41 tests en 233,59 s**, ainsi qu'un contrôle complémentaire de révocation du bail avant écriture. Le typecheck et le build Vue réussissent.

### Recette Chrome et compatibilité Linux

Avec PostgreSQL réel et deux fournisseurs simulés, Chrome a exercé la création de deux tâches de développement et de leurs worktrees, les différences Git, les journaux de tests, la suspension, le redémarrage, la reprise et le rejeu WebSocket. Un conflit sur une même ligne a été conservé avec ses contributions originales. L'opérateur a refusé puis approuvé le même candidat combiné dont le test indépendant avait réussi. Les worktrees propres déjà intégrés ont été nettoyés ; le candidat en conflit est conservé pour inspection.

Une sortie de format invalide a été conservée dans la trace initiale. La reprise avec le schéma natif déclaré a produit une sortie conforme, dont la valeur a été vérifiée indépendamment.

Sous Ubuntu WSL, les contrôles Git et sous-processus sur le système de fichiers Linux ont confirmé l'indépendance des worktrees, leurs empreintes, le refus d'un accès via un lien symbolique et le code de sortie réel d'un profil. Les invariants PostgreSQL ont été exercés sous Windows. Il ne s'agit pas encore d'une recette complète sur une seconde machine physique.

### Développement réel avec Qwen4 et E5

![Deux agents, reprises ciblées et intégration des contributions](assets/j8-developpement.svg)

Le dépôt témoin comporte deux critères d'acceptation indépendants : le bornage numérique et la normalisation des espaces. Ils échouent initialement pour les raisons attendues. Deux agents choisissent les outils de recherche, lecture, modification, vérification syntaxique et tests. La pause après le premier patch et la relance du backend conservent le snapshot et l'empreinte du diff.

Le premier passage produit le correctif de chaque composant et un commit de normalisation. La facturation est validée, mais son commit échoue lorsque plusieurs bancs d'essai partagent la base de test avec des racines de stockage différentes. Une reprise répétant un profil déjà réussi est arrêtée par la limite de répétition.

La finalisation ciblée réutilise le commit de normalisation à l'identique. L'opérateur restaure les octets du correctif de facturation déjà généré par le modèle. Qwen4 vérifie le diff et finalise le second commit et sa proposition. Les deux contributions sont approuvées et intégrées localement. Les validations individuelles et les tests indépendants combinés réussissent.

Le parcours réel comprend donc deux reprises ciblées et une intervention opérateur pour restaurer le correctif et vérifier les preuves. Il ne démontre pas une autonomie complète sans intervention humaine.

| Mesure | Passage initial | Reprise après répétition bloquée | Finalisation ciblée |
|---|---:|---:|---:|
| Itérations | 31 | 6 | 4 |
| Appels d'outils enregistrés | 34 | 9 | 3 |
| Tokens d'entrée remontés | 117 761 | 21 666 | 5 840 |
| Tokens de sortie remontés | 2 714 | 482 | 389 |
| Tokens imputés | 142 531 | 22 148 | 6 229 |
| Tentatives sans comptage fournisseur | 4 | 0 | 0 |
| Temps en file J2 cumulé | 96,27 s | 1,19 s | 0,84 s |
| Durée J2 d'inférence cumulée | 63,03 s | 12,46 s | 6,16 s |
| Débit de génération médian remonté | 124,80 t/s | 125,77 t/s | 123,89 t/s |
| Acceptation MTP | 1 504 / 2 366 | 267 / 418 | 217 / 338 |
| Pic VRAM globale | 22 804 Mio | 22 802 Mio | 22 802 Mio |
| Marge minimale d'engagement | 19 569 Mio | 19 811 Mio | 19 478 Mio |

Les trois passages totalisent 41 itérations, 46 appels d'outils enregistrés, 145 267 tokens d'entrée et 3 585 tokens de sortie rapportés, pour 170 908 tokens imputés. Les tentatives sans comptage fournisseur empêchent d'établir la consommation réelle exacte à partir de ces seules mesures.

Le premier passage dure 174,69 s ; la finalisation ciblée dure 33,19 s, préparation de la validation, intégration et nettoyage inclus. Les durées de ces deux passages ne constituent pas une mesure murale exhaustive de la campagne.

![Tokens imputés et entrée maximale du J8](assets/j8-budget.svg)

L'entrée maximale rapportée lors du passage initial atteint 6 644 tokens, soit 40,55 % du slot physique de 16 384 tokens avant réserve de génération. Le contexte cumulé n'est pas une occupation simultanée du slot.

### Indexation des worktrees et ressources

La recherche sur les fichiers courants couvre le texte, les symboles et les observations de dépendance syntaxique. Pendant le premier passage, l'index temporaire recalcule sept entrées et en réutilise quatorze, soit 14/21 opérations de réutilisation ou recalcul. E5 CUDA construit les deux embeddings de référence en un lot. Le score vectoriel des nouveaux fragments du worktree n'est pas encore couvert.

![Comparaison descriptive des ressources J5 à J8](assets/j8-ressources.svg)

Le profil Qwen4 Low + MTP profondeur 2, caches FP16 et un slot 16K est conservé. Les pics résidents Qwen4 et E5 atteignent respectivement 12 660 et 1 429 Mio. La garde d'engagement de 4 096 Mio n'est jamais franchie. Le nettoyage final confirme l'arrêt des services de recette, l'absence de réservation, de bail actif et d'exécution en cours, ainsi que la libération des allocations GPU.

**Limites et suites :** l'exécution locale est réservée aux dépôts de confiance et utilise les droits de l'hôte. Un worktree n'est pas une sandbox de sécurité. Le placement des workers doit tenir compte de l'accessibilité effective du stockage. La récupération supervisée des processus orphelins après arrêt brutal, le score vectoriel des nouveaux fragments et l'exécution de code non fiable restent à traiter. Les tests combinés vérifient les incompatibilités fonctionnelles exercées par ce corpus limité ; aucun gain de parallélisme n'est établi en l'absence de référence séquentielle comparable.

## Node Manager — J9

**Recette des 7 et 11 décembre 2026 — périmètre fonctionnel de confiance validé.**

Le Node Manager supervise les profils d'inférence déclarés localement : enrôlement sortant, inventaire, contrôle des ressources, démarrage, annulation, drainage et arrêt. La migration J9 est restée dans l'environnement de test ; les témoins J1 à J8 ont été conservés.

### Recette matérielle Windows

Le Node Agent a lancé Qwen4 Low + MTP 2 et E5 sur la même RTX 3090, dans deux processus CUDA distincts. Le profil de génération conserve un slot de 16 384 tokens. Le premier chargement E5 avait nécessité la transmission explicite des variables de cache de son profil habituel.

| Mesure | Résultat |
|---|---:|
| Enrôlement du nœud | 2,52 s |
| Disponibilité Qwen4 / E5 | 13,19 / 17,03 s |
| Arrêt E5 / Qwen4 | 2,03 / 4,31 s |
| Génération (une requête) | 116,25 tokens/s |
| MTP | 259 / 478 propositions acceptées |
| Embedding reçu via le routeur | 768 dimensions |
| Pic VRAM globale | 23 087 Mio |
| Marge minimale d'engagement Windows | 17 275 Mio |

La suite PostgreSQL a réussi 45 tests, puis sept tests ciblés après le dernier contrôle de bail. Ces nombres ne sont pas additionnés. Chrome et deux Node Agents distincts ont exercé les décisions d'enrôlement, le placement selon le stockage, l'annulation, le drainage, la maintenance et la reprise d'un fournisseur après interruption brutale de l'agent. Le placement vers un stockage incompatible est refusé. L'autre fournisseur est resté disponible pendant le drainage.

Sous Ubuntu WSL, un client indépendant a exercé un profil CPU, l'inventaire, l'annulation et la reconnexion en HTTPS contre un coordinateur témoin. La liaison PostgreSQL distante n'a pas été exercée depuis WSL. Les ports, processus, baux et réservations de recette ont été libérés à la clôture.

**Limites :** la récupération des processus concerne ceux supervisés par le Node Agent. La gestion directe du J8, l'indexation vectorielle des nouveaux fragments des worktrees, le stockage partagé multi-hôte et l'inférence distribuée entre machines restent à valider. Une liaison physique de gestion a depuis été exercée au J9a. Le J9 ne qualifie pas des hôtes tiers ni l'exécution de code non fiable.

## J9a — Node Agent autonome et sécurité

Le client de supervision a été extrait dans un dépôt privé indépendant, sans dépendance au backend ni à PostgreSQL. Les recettes physiques ont confirmé la découverte automatique, l'appairage mTLS, la remontée d'inventaire, la reconnexion après interruption, l'administration LAN et la déconnexion acquittée suivie d'une révocation. Le cycle de vie réel de fournisseurs a été qualifié séparément via le superviseur historique sur des postes de confiance. Le protocole v2 gère les identités et l'arbitrage ; le transport d'inférence distant et le lancement effectif des fournisseurs v2 ne sont pas livrés.

| Lot | Périmètre | État au 2 janvier 2027 |
|---|---|---|
| A | Contrôleur de cycle de vie, pause, reprise, drainage et arrêt | Validé avec réserves : 20 tests client + 2 intégrations |
| B | Profils, appairage, invitations à usage unique, QR, identité et TLS/mTLS | Validé avec réserves : 22 tests client + 14 intégrations |
| C | Inventaire et gestion du parc, groupes, politiques et historique | Validé avec réserves : 42 tests |
| D | Ordonnanceur local multi-coordinateurs, offres et réservations | Validé avec réserves : 56 tests |
| E | Interface graphique native et distribution portable | Validé avec réserves : 60 tests, ergonomie générale acceptée |
| F | Administration locale facultative et découverte | Validé avec réserves : 65 tests |
| G | Infrastructure : machines, catalogue de modèles, allocations ; centre de notifications persistant | Validé avec réserves : 12 tests ciblés puis 3 finaux |
| H | Distribution centralisée locale des mises à jour signées | Validé avec réserves : 18 tests ciblés et cycle physique |
| Consolidation | Non-régression, sécurité, recettes physiques et levée des réserves applicables | S01 à S07 validées avec réserves ; 148 tests de non-régression finale |
| E08 | Qualification opérateur du package de référence | Clôturée avec acceptation opérateur dans le périmètre démontré |

Le lot A sépare les primitives de cycle de vie de la présentation. La pause bloque les admissions et arrête les fournisseurs supervisés ; la reprise ne rejoue pas les anciennes demandes. L'arrêt volontaire peut attendre la fin d'un traitement, avec possibilité d'escalade. Les tests sur témoins ont confirmé la disparition des processus et la fermeture acquittée d'une session. La restitution matérielle après arrêt a depuis été démontrée sur les profils Windows testés en S04 ; le drainage de requêtes réelles simultanées reste à qualifier.

Le lot B introduit des profils de coordinateurs indépendants, des invitations atomiques à usage unique, des certificats individuels et un protocole de gestion v2. Les essais sur banc isolé ont exercé TLS 1.3 et mTLS réels, la consommation concurrente d'une invitation, le renouvellement, la révocation, la récupération après expiration, la découverte locale sur loopback et la migration de la base de test. L'appairage ne confère aucun droit de calcul. La limitation initiale à une seule session active a été levée par le lot D.

Le lot C livre la gestion centrale du parc : identités, inventaire matériel, groupes, politiques et historique ; les mécanismes de rétention restent à compléter. Les permissions ne découlent ni du nom d'affichage ni de l'appairage.

Le lot D met en œuvre l'arbitrage local commun à plusieurs coordinateurs connectés simultanément en mTLS. Les demandes sont annulables et non bloquantes, les ressources compatibles peuvent être allouées en parallèle, et les offres expirées ne peuvent pas être confirmées. La pause manuelle du propriétaire reste prioritaire. L'arbitrage et les refus ont été testés sur fournisseurs témoins ; la qualification des allocations physiques et des applications extérieures reste à compléter.

Le lot E livre une application native Qt Widgets Windows/Linux et une CLI autonome. La fermeture de l'application entraîne la fin contrôlée de l'agent et de ses sessions ; réduire la fenêtre conserve l'activité. Le lot F ajoute une sixième vue pour l'administration locale facultative, la découverte mDNS, l'association sécurisée des clients, les permissions et la révocation individuelle. L'API est désactivée par défaut. Un package Windows autonome de recette (Python embarqué) et une distribution Linux ont été testés. Le candidat 0.1.0.11 a été reconstruit après S07 ; Linux a été exercé sous WSL, pas sur un bureau physique. Les artefacts restent privés à ce stade.

Le lot G centralise dans une rubrique Infrastructure les machines, les profils d'exécution regroupés par modèle et les allocations, avec navigation croisée, filtres et télémétrie. Un centre de notifications persistant dans PostgreSQL distingue lecture, acquittement et décisions opérateur ; les demandes à traiter restent visibles indépendamment de l'historique. Les canaux externes restent des extensions possibles, non livrées.

Le lot H ajoute la gestion des versions et la distribution directe de packages depuis l'orchestrateur, sur la connexion mTLS existante. Trois politiques locales (manuelle, approbation, automatique autorisée), signature, SHA-256, reprise par blocs, historique et restauration sont recettés. SFTP/SSH, SMB, FTPS, S3 et miroirs/CDN restent des connecteurs différés ; aucune infrastructure externe n'est requise.

### Consolidation J9a — S01 à S07

Les sept séquences de consolidation ont été réalisées et validées avec réserves. La campagne finale S07 a réussi **148 tests automatisés : 84 côté coordinateur et 64 côté Node Agent**. Ce total ne s'additionne pas aux recettes précédentes.

| Séquence | Périmètre | Résultat dans le périmètre testé |
|---|---|---|
| S01 | Socle et sécurité centrale | Authentification opérateur, WebSocket, frontières historiques |
| S02 | Identités et API LAN | Découverte et appairage physiques, mTLS, reconnexion (2,76 s), renouvellement client et révocation |
| S03 | Interface et distribution | HTTPS, manifeste signé, SHA-256, consentement, mise à jour témoin et restauration ; déploiement public non qualifié |
| S04 | Cycle de vie réel | Qwen4 et E5 sur RTX 3090 via le superviseur v1, arrêt et restitution des ressources |
| S05 | Ressources, télémétrie et rétention | Comparaison aux compteurs système, fraîcheur des observations, arbitrage et quotas ; multi-GPU simulé |
| S06 | Isolation et frontières fonctionnelles | Contrôles applicatifs interprojets, permissions et protection des données de recette |
| S07 | Bilan et non-régression | 148 tests réussis sur les deux composants, rapprochement du registre |

À la clôture J9a, le registre compte **80 réserves : 15 vérifiées, 19 ouvertes, 21 planifiées et 25 reportées**, soit 65 non levées. Les 148 tests correspondent au socle S07, pas à une nouvelle campagne globale sur la version finale. Une réserve reportée n'est pas résolue. Les limitations portant sur l'isolation forte des exécutions, les frontières de confiance, les gardes matérielles et les plateformes non recettées restent documentées.

### Qualification du package de référence — E08

Le candidat portable **0.1.0.11** a été reconstruit depuis le socle S07 sans changement fonctionnel ni de dépendances. Les signatures, les empreintes SHA-256 et l'intégrité de 3 141 fichiers par archive ont été contrôlées ; les 22 composants recensés dans le SBOM restent inchangés. Le parcours des six vues et la fermeture acquittée sont vérifiés sur Windows et WSL offscreen. La zone de notification a été exercée sur Windows ; elle est indisponible en offscreen.

**E08 clôturée dans le périmètre accepté par l'opérateur.** Une mise à jour autonome 0.1.0.14 → 0.1.0.15 a été réalisée sur une seconde machine Windows, avec reconnexion, identité conservée et notification. La fermeture acquittée lors d'un redémarrage Windows a été confirmée en 0.1.0.17. Le candidat signé 0.1.0.18 a passé des tests ciblés d'appairage mais n'a pas été exercé physiquement. Le drainage avec allocation encore active et la qualification Linux physique restent partiels. Les packages et preuves détaillées restent privés. Les résultats actuels ne qualifient ni une exposition publique des services ni un déploiement sur des hôtes tiers non maîtrisés. Le transport d'inférence distant, les comptes participants et l'application mobile restent distincts de J9a.

## J9b — Environment Manager

L'Environment Manager étend les agents de développement à la préparation des environnements, dépendances, profils d'exécution et opérations de restitution. Les agents proposent eux-mêmes les outils et runtimes adaptés à leur tâche ; l'application d'un plan reste soumise à une politique explicite, à des autorisations liées à son empreinte et à un exécuteur admissible. L'architecture est extensible par adaptateurs.

| Lot | Périmètre | État au 2 janvier 2027 |
|---|---|---|
| J9b-0 | Cadrage, architecture et matrice de 25 scénarios | Validé |
| J9b-1 | Socle, inventaire, plans, approbations, exécuteur témoin, interface | Validé ; 8 tests ciblés |
| J9b-2 | Python et Node.js : générations, dépendances verrouillées, cache, restauration | Validé avec réserves ; recette hors ligne Windows/WSL |
| J9b-3 | Intégration agents, orchestration, Git, compilation, tests et services | Validé avec réserves ; recette locale avec agents à inférence simulée |
| J9b-4 | Docker local administré | Livré ; 7 tests distincts dont 1 non-régression, soumis à validation |
| J9b-5 | Installations natives Windows/Linux | À venir |
| J9b-6 | Consolidation et qualification finale | À venir |

**Résultats J9b-2 :** création de venv Python et installation npm verrouillée à partir d'artefacts vérifiés, générations indépendantes, conservation de la génération précédente après échec réel, versions incompatibles gérées séparément, cache à portée projet. Un agent avec fournisseur d'inférence simulé a proposé et déclenché une préparation Python réelle via le Tool Manager et son approbation. La campagne ciblée J9b-1/J9b-2 compte 6 réussites et un contrôle graphique ignoré ; les rejeux ciblés ne sont pas cumulés. La migration a été exercée uniquement en recette.

**Résultats J9b-3 :** intégration des générations vérifiées aux profils d'exécution J8, compilation et tests réels Python et Node.js (CommonJS), cycle de correction après échec, contributions Git avec preuves et restitution. Deux agents de l'orchestrateur, sur des worktrees indépendants et avec un fournisseur d'inférence simulé, ont réalisé le parcours complet ; le rejeu renforcé a réussi en 105,88 s, avec approbations non bloquantes. La validation indépendante et l'acceptation opérateur des contributions restent nécessaires. Le démarrage et l'arrêt d'un service de développement local ont été vérifiés, ainsi que le refus d'un port occupé et la restitution. Une anomalie de concurrence PostgreSQL a été corrigée et la non-régression J8 rejouée avec succès. Build Vue réussi ; parcours Chrome spécifique non réalisé. La migration a été appliquée uniquement à la base de recette.

**Résultats J9b-4 :** moteur Docker local existant, images approuvées par identifiant immuable, approbation opérateur obligatoire. Construction réelle limitée à un Dockerfile `FROM scratch` et `COPY` de fichiers contrôlés ; conteneur non privilégié, réseau isolé, limites CPU/RAM/PID et stockage temporaire, service HTTP interne, arrêt et nettoyage vérifiés. Sept tests distincts ont réussi, dont une non-régression J9b-3 ; le scénario agent utilise une inférence simulée. Build Vue réussi, sans recette Chrome spécifique. Aucun accès réseau externe, aucun montage hôte ni port publié. Compose, volumes persistants, Dockerfiles complexes, quotas disque globaux du moteur, Linux physique et reprise après perte complète du moteur restent à qualifier. Migration appliquée uniquement en recette.

**Limites actuelles :** dépendances importées et approuvées, installations hors ligne. Les contrôles HTTPS sur banc isolé sont réussis, mais l'accès externe des agents reste désactivé (registries réels, téléchargement privé et contrôle réseau des processus non qualifiés). Les scripts d'installation, l'activation automatique des nouveaux profils proposés, certains usages avancés Node.js, les services Linux physiques et la récupération après perte du worker restent à qualifier. Le scénario multi-agent n'a chargé aucun LLM réel ; il démontre le parcours fonctionnel des outils, pas les performances cognitives. Aucun confinement de code hostile ni exécution effective sur un nœud distant ne sont revendiqués.

## Qualification d'un second poste

**14–16 décembre 2026 — inférence locale sur matériel ancien et supervision physique.**

Une machine équipée d'un Core i7-920 sans AVX, de 24 Gio de RAM et d'une GTX 980 de 4 Gio a été qualifiée séparément, sans connexion au coordinateur. Le moteur officiel llama.cpp b13171 (CUDA 12.4, backend CPU SSE4.2) fonctionne sur Maxwell CC 5.2 avec Qwen3.5-2B Q4_K_M en texte, un slot et 2 048 tokens, sans MTP ni Flash Attention.

| Mesure | Résultat |
|---|---:|
| Couches déportées | 25 / 25 |
| Préremplissage médian | 162,96 tokens/s |
| Génération médiane | 23,66 tokens/s |
| Premier contenu à chaud (256 tokens) | 1,575 s |
| Premier chargement / relance | 99,63 / 3,14 s |
| Pic VRAM dédiée globale Windows | 1 906 Mio |
| VRAM libre minimale NVIDIA | 2 146 Mio |
| Température maximale | 40 °C |
| Puissance GPU maximale échantillonnée | 59,46 W |
| Routage exact | 3 / 10 |
| JSON analysable / conforme au schéma | 10 / 10 ; 9 / 10 |

Les débits sont les médianes de trois passages de 256 tokens d'entrée et 128 de sortie. Le premier chargement peut inclure la compilation PTX et des effets de cache non isolés. Le contrôle de contexte à 1 792 tokens n'a pas obtenu une restitution strictement conforme. Les API modèles et chat, avec et sans streaming, ont été exercées localement. Les processus sont arrêtés et leurs ressources libérées.

**Verdict : compatibilité matérielle confirmée.** Le profil de routage 2B n'est pas retenu sur ce corpus limité ; la qualification cognitive comparative des modèles spécialisés reste distincte de la qualification matérielle.

| Fournisseur | Configuration | Mesure locale |
|---|---|---|
| Qwen3.5-2B | Q4_K_M, 2K, 25/25 couches GPU | 23,66 tokens/s |
| Qwen3.5-4B | Q4_K_M, 2K et 4K, 33/33 couches GPU | 30,41 tokens/s |
| Qwen3.5-4B | Q4_K_M, 8K, 31/33 couches GPU | 14,19 tokens/s |
| multilingual-e5-base | CUDA FP32, 768 dimensions, 128 tokens, lot de 8 | 93,68 textes/s |
| Cisco SecureBERT 2.0 | CUDA FP32, classification, lot de 8 | 140,32 fragments/s |

Les quatre fournisseurs sont qualifiés matériellement sur ce poste, dans des essais séparés. Les débits ne sont pas directement comparables entre moteurs ou tâches. Les embeddings et la classification ont été testés via Python, sans adaptateur HTTP livré. Le corpus de classification ne permet pas de conclure à une qualité de détection suffisante. La parité des embeddings entre machines reste à vérifier. Aucun de ces profils n'est activé par défaut.

Le 16 décembre, un cycle physique de supervision du profil 4B 2K via le coordinateur a confirmé le démarrage (79,155 s côté coordinateur), l'arrêt (3,491 s) et le retour de la VRAM libre à son niveau initial à 1 Mio près. La cause du délai de chargement n'est pas établie. La liaison portait sur la gestion, pas sur l'inférence distante.

## Feuille de route

![Jalons J0 à J12 et extensions J9](assets/roadmap.svg)

| Jalon ou extension à venir | Périmètre cible |
|---|---|
| J9a — Durcissement | Clôturé avec réserves : huit lots livrés, S01–S07 et E08 acceptées dans leur périmètre |
| J9b — Environment Manager (en cours) | J9b-0 à 3 validés avec leurs limites, J9b-4 livré ; adaptateurs natifs et consolidation à venir |
| J10 — Interopérabilité MCP | Intégration avec des outils et clients externes |
| J11 — Recette réelle | Validation sur des projets logiciels représentatifs et comparaison de parcours autonomes |
| J12 — Fédération et calcul collaboratif | Agents externes autonomes, mutualisation volontaire des ressources, coordination inter-instances et validation distribuée |

Les extensions J9a et J9b sont présentées séparément sans réviser le nombre historique de jalons. Les choix détaillés de sécurité et d'isolation restent soumis à validation.

### J12 — Fédération et calcul collaboratif (objectif de recherche)

Le J12 étendrait l'orchestration à plusieurs installations indépendantes d'Agentic RAG et à des agents externes disposant de leur propre moteur, de leurs modèles et de leur infrastructure. Un agent collaboratif est distinct d'un endpoint d'inférence et d'un worker d'exécution. La participation doit rester volontaire, révocable et limitée aux ressources et projets autorisés par leur propriétaire.

Périmètre envisagé :

- Registre fédéré des agents et des capacités, découverte, identité et authentification, autorisation par projet, contrats d'échange versionnés et adaptateurs interchangeables.
- Attribution de tâches, baux, annulation, reprise et réaffectation malgré les déconnexions, avec quotas CPU/GPU, mémoire, réseau et temps d'utilisation configurables.
- Échanges de résultats structurés, preuves et références de versions ; partage minimal des données nécessaires, sans accès implicite aux mémoires privées ni aux secrets.
- Coordination hiérarchique entre orchestrateurs, déduplication des tâches, stockage des artefacts par empreinte, gestion de la charge et des dépendances.
- Frontières de confiance explicites : isolation des opérations, vérification des contributions non fiables, validation indépendante, gestion des conflits, résistance aux identités multiples et révocation. Aucune intégration automatique de code non vérifié.
- Validation progressive sur des corpus légalement accessibles : deux installations indépendantes, réseau de test, puis simulation de charge et mesure des coûts de coordination, du débit utile et de la tolérance aux pannes.

L'hypothèse exploratoire d'un réseau de 100 000 à 200 000 participants représente une ambition de passage à l'échelle, non une capacité démontrée ni une promesse de performance. La capacité utile dépendra de la disponibilité des nœuds, de leur hétérogénéité, du volume de tâches parallélisables et du coût de validation. Le J7 livre les contrats JSON versionnés, les identifiants par installation et une abstraction d'exécuteur. La fédération, le transport inter-installations et la coordination hiérarchique restent des objectifs. Les standards et protocoles de communication seront évalués au moment du J12.

## Limites et méthodologie

- Les résultats sont issus de recettes internes, sur des corpus ciblés. Ils ne constituent ni une évaluation indépendante ni une garantie de performance sur tous les projets.
- Le RAG couvre les commits Git et les analyses lexicales et syntaxiques des worktrees sur les formats pris en charge. Le score vectoriel des nouveaux fragments, le dispatch dynamique et l'inférence complète de types restent hors couverture actuelle.
- Les scores cognitifs et visuels ne remplacent pas la compilation, les tests ni la vérification des preuves.
- Le routeur rejette actuellement les messages image_url (HTTP 422), malgré la validation de la vision côté moteur d'inférence.
- La coexistence de Qwen4 et E5 à 16K est recettée ; les profils à contexte long et la vision simultanée avec E5 ne sont pas encore validés.
- La boucle individuelle, l'orchestration et les modifications de code multi-agent sont recettées avec les interventions opérateur documentées. L'isolation des exécutables non fiables, la qualification complète multi-hôte (gestion physique déjà exercée, inférence distante non qualifiée), le durcissement complémentaire des frontières de confiance, la qualification complète de l'Environment Manager, l'interopérabilité MCP complète et la fédération restent à réaliser.

Les sources de cette synthèse sont les comptes rendus de recette J0 à J9, les recettes J9a A à H, les bilans de consolidation S01 à S07, E08 et le bilan de clôture J9a, ainsi que les comptes rendus J9b-0 à J9b-4, la qualification locale du second poste, la liaison physique de gestion et les rapports expérimentaux Qwen4. Les chemins absolus, noms de machines, adresses réseau, identifiants locaux et secrets ont été exclus de la publication. Le matériel de référence et les versions logicielles sont conservés pour permettre l'interprétation des mesures.
