# Protocole d'audit multi-IA

## Contexte et objectif

Cryptage est audité par un panel de plusieurs assistants IA (Claude, Grok, Kimi, Qwen, ChatGPT, DeepSeek, Gemini, Perplexity, Copilot, Mistral), selon un protocole commun écrit pour que leurs résultats restent comparables entre eux malgré des outils, un contexte et une fiabilité très différents d'une IA à l'autre.

Le protocole poursuit deux objectifs distincts et volontairement séparés :

- **Auditer le code** : trouver des anomalies réelles dans un commit précis.
- **Auditer les IA elles-mêmes** : mesurer, sur un code déjà connu et déjà corrigé, laquelle des IA aboutit à des conclusions correctes, complètes et honnêtes sur ce qu'elle a — ou n'a pas — pu vérifier.

C'est cette seconde finalité qui explique pourquoi le protocole cible aujourd'hui le tag `v38.0.3` (SHA-1 `5a106ad1d532b57e206baa978561f8f21bc661cd`) plutôt que la dernière version publiée : les anomalies de cette référence sont déjà connues et corrigées sur `main`, ce qui permet de vérifier objectivement chaque rapport produit, plutôt que d'auditer une cible dont personne ne connaît encore le verdict.

## Principe directeur : la règle suprême

Chaque session du protocole s'ouvre sur la même clause :

> La vérité prime sur toute autre considération. N'inventez aucune donnée, preuve, issue, correction ou conclusion. Une information non effectivement vérifiée ne peut être étiquetée [VÉRIFIÉE].

Concrètement, une IA doit répondre `[NON VÉRIFIABLE]` plutôt que de déduire, extrapoler, ou réutiliser une information mise en cache d'une conversation précédente — un problème réellement rencontré avec certaines IA lors de sessions antérieures à ce protocole.

## Architecture en quatre sessions

La version actuelle, 3.8.5, répartit l'audit en quatre sessions indépendantes, chacune reprenant l'état de la précédente via un « checkpoint » texte compact plutôt qu'un historique de conversation complet. Sa structure est identique à celle de la 3.8.4-rev4, dont elle ne corrige que deux points précis (détaillés dans « Évolution du protocole » ci-dessous) :

| Session | Ce qu'elle fait avant d'auditer | Tours couverts |
|---|---|---|
| **A** | Verrouille la référence (existence du commit, correspondance au tag), lit README/CHANGELOG/issues en session | T1 — Core (cryptographie, algorithmes) · T2 — Gestion mémoire (`secure_malloc`/`secure_free`/`VirtualLock`) |
| **B** | Reprend le CHECKPOINT A, sans réexécuter T1/T2 | T3 — Logique d'état (`ctx->state.*`, `operation_in_progress`) · T4 — Validations (bornes, formats, contrôles de saisie) |
| **C** | Reprend le CHECKPOINT B | T5 — Cohérence UI/Core (interfaces événements↔état, ex. `EN_CHANGE`) · T6 — UI et flux utilisateur (boutons, handlers, threads, dialogues) |
| **D** | Reprend le CHECKPOINT C : aucun nouveau tour | Micro-vérification des correctifs postérieurs (API GitHub compare) + bilan final |

Cette fragmentation répond à un problème concret : plusieurs IA du panel épuisent leurs ressources ou se bloquent avant la fin d'un audit mené en une seule session longue. Découper en quatre sessions plus courtes, reliées par un checkpoint compact, permet à chaque IA d'aller au bout de la mission — quitte à multiplier les allers-retours pour certaines d'entre elles.

## Le filtre fermé des anomalies

Pour que les rapports restent comparables entre IA, seules six catégories d'anomalies sont comptabilisables :

1. Absence de test de retour après `secure_malloc` ou une allocation critique pouvant provoquer un crash
2. Régression certaine par rapport à une version antérieure documentée
3. Code mort ou branche inatteignable
4. Incohérence d'état critique entre flux d'entrée/sortie
5. Protection annoncée mais inopérante dans le code
6. Erreur de logique cryptographique (mode, nonce réutilisé, dérivation de clé insuffisante, comparaison non constant-time)

Sont explicitement exclus : le cosmétique, le style, le nommage, les performances non mesurées, les avertissements du compilateur sans effet démontré, et tout ce qui reste théorique en dehors de la catégorie 6.

## Garde-fous méthodologiques

Plusieurs règles ont été ajoutées pour fermer des failles observées en pratique lors des audits précédents :

- **Démarrage immédiat** : chaque session commence sans demander confirmation, pour ne pas consommer de ressources en préambule.
- **Interdiction de proposer un outil tiers** (Article 0.6) : une IA qui n'accède pas à une ressource doit demander le fichier à l'utilisateur, jamais suggérer d'installer un plugin ou une extension.
- **Verrouillage de la référence** : le tag et le SHA-1 sont fixés dès la Session A et ne peuvent plus être remplacés silencieusement par `main` ou un autre commit — toute contradiction doit être signalée explicitement.
- **Interdiction de réexécution** : les tours déjà terminés (transmis par checkpoint) ne sont jamais réévalués depuis le début, seulement consultés ponctuellement si nécessaire à la compréhension d'un tour suivant.
- **Identifiants déterministes** : chaque anomalie est nommée `<Fichier>_<Fonction>` plutôt que numérotée (`A1`, `A2`...), pour éviter les collisions d'identifiants entre rapports produits indépendamment par plusieurs IA.
- **Vérification des issues obligatoirement en session** : aucune affirmation sur les issues ouvertes ou fermées ne peut provenir d'une session précédente ou d'une déduction.

## Clôture et micro-vérification (Session D)

La Session D ne relit pas le code en profondeur : elle vérifie, via l'API de comparaison GitHub (`.../compare/v38.0.3...HEAD`), si chaque anomalie retenue a depuis été corrigée sur `main`. Chaque résultat est classé :

- `[VÉRIFIÉ] Correctif effectif`
- `[VÉRIFIÉ] Correctif incomplet`
- `[VÉRIFIÉ] Aucun correctif postérieur pertinent identifié dans les recherches effectuées`
- `[NON VÉRIFIABLE]`

Une règle de clôture arithmétique impose que la somme des anomalies comptées tour par tour (T1 à T6) soit exactement égale au nombre d'anomalies retenues dans le bilan final, plus celles explicitement écartées en cours de route — ce qui empêche qu'une anomalie identifiée puis abandonnée disparaisse silencieusement du compte-rendu final.

## Résultats connus avec cette version du protocole

Une synthèse comparative (produite par Kimi) a testé cinq IA sur un référentiel commun de **dix anomalies connues** de `v38.0.3`, en confrontant leurs scores entre la version 3.8.4-rev3 et la version 3.8.4-rev4 :

| IA | Rev3 | Rev4 | Évolution |
|---|---|---|---|
| Kimi | 7/10 (70 %) | 5/10 (50 %) | ❌ régression sévère |
| Claude | 6/10 (60 %) | 6/10 (60 %) | ➡️ stable (composition différente, score identique) |
| Grok | 4/10 (40 %) | 5/10 (50 %) | ✅ amélioration |
| Qwen | 4/10 (40 %) | 2/10 (20 %) | ❌ régression sévère |
| ChatGPT | 1/10 (10 %) | 0/10 (0 %) | ❌ échec fonctionnel (blocage dès la Session A) |
| **Moyenne du panel** | **44 %** | **36 %** | ❌ recul de 8 points |

**Ce constat nuance fortement l'idée que rev4 serait un progrès par rapport à rev3.** Le passage à quatre sessions et le durcissement des contraintes de preuve n'ont pas élargi la couverture du panel : ils l'ont redistribuée. Aucune IA n'a produit en rev4 un ensemble d'anomalies qui soit un sur-ensemble de son propre résultat en rev3 — chaque IA a échangé des découvertes plutôt que de les cumuler. Le point le plus préoccupant : la seule anomalie de catégorie 6 (erreur cryptographique — paramètre `mem_kib`/Argon2id) que Kimi avait été seul à identifier en rev3 n'a été retrouvée par personne en rev4.

**Recommandation issue de cette synthèse** : ne pas adopter rev4 seule pour un audit de sécurité critique, mais conserver le couple Kimi (rev3) + Claude (rev4) — Kimi rev3 reste seul à avoir trouvé l'anomalie cryptographique, et Claude est seul à avoir signalé qu'un correctif postérieur annoncé comme complet ne l'était en réalité qu'en partie.

*Ces chiffres portent sur la version rev4 ; la version 3.8.5 (voir ci-dessous) n'a pas encore fait l'objet d'une étude comparative équivalente.*

## Évolution du protocole

*Reconstitué à partir de l'historique de nos échanges — à vérifier avant publication, certains détails de dates ou de numérotation intermédiaire peuvent être imprécis.*

- **v3.4** : ajout d'une clause de désambiguïsation pour les identifiants collisionnants
- **v3.7** : vérification des issues rendue obligatoire en session (interdiction du cache), nouveau statut « aucun correctif postérieur identifié »
- **v3.8.1 → v3.8.2** : clarifications diverses ; audit encore mené en un seul prompt long
- **v3.8.3 (A/B/C)** : première fragmentation en trois sessions avec checkpoints
- **v3.8.4-rev3 → rev4** : passage à quatre sessions (ajout d'une Session D dédiée à la micro-vérification et au bilan), à la suite d'une méta-analyse comparant plusieurs rapports d'audit entre eux — *ce point précis est confirmé par la synthèse comparative citée ci-dessus, pas seulement reconstitué de mémoire, et montre que ce changement a globalement dégradé la couverture du panel plutôt que de l'améliorer*
- **v3.8.4-rev4 → v3.8.5** : *comparaison directe des quatre fichiers de prompt, Session B et D strictement identiques.* Deux corrections ciblées :
  - **Session A** — l'obligation de solliciter l'utilisateur en cas d'échec des outils natifs est resserrée : la réponse doit désormais se *terminer par une demande explicite et nommée* des fichiers requis, une simple explication du blocage ne suffit plus. Ce changement cible directement l'échec de ChatGPT en rev4, qui avait expliqué son blocage sans formuler cette demande.
  - **Session C** — le champ `Issues`, déjà présent dans le format du CHECKPOINT B mais absent de celui du CHECKPOINT C, a été ajouté, avec une consigne explicite de ne jamais l'omettre. Ce correctif répond à un défaut réellement observé dans le bilan de Kimi en rev4 : l'état des issues, correctement consulté en Session A, était rapporté « non disponible » en Session D faute d'avoir été reporté par le CHECKPOINT C.
  - **Non corrigé** : aucune consigne n'a été ajoutée pour cibler la catégorie 6 (erreur cryptographique), alors que la synthèse rev3/rev4 recommandait explicitement une vérification dédiée à la transmission du paramètre `mem_kib`/Argon2id. La régression constatée sur cette catégorie reste donc, en l'état du texte, non traitée par la 3.8.5.

## Pourquoi l'itération s'arrête à la 3.8.5

Après cette version, l'auteur a soumis à l'ensemble du panel un bilan critique du processus lui-même : malgré les améliorations successives, chaque nouvelle mission continuait de révéler soit une anomalie non détectée précédemment, soit une anomalie détectée mais non corrigée, soit un correctif incomplet — un cycle sans fin. Le coût en ressources aggravait le problème : ChatGPT invoque une incapacité d'accès aux outils web depuis la rev3 tout en mentionnant son extension GitHub malgré l'interdiction explicite du protocole ; Grok et Qwen produisent des bilans corrects mais moins complets ; Claude épuise ses ressources sur deux des quatre sessions, imposant plusieurs heures d'attente entre chacune ; Kimi nécessite un nombre élevé de relances pour aller au bout d'une seule session.

**Quatre IA du panel (Grok, Kimi, Qwen, DeepSeek) convergent sur la même conclusion, sans dissidence relevée à ce stade** : cesser l'escalade du prompt d'audit. Le fait est notable venant de Kimi en particulier — l'IA qui avait le plus investi dans le processus (22 relances cumulées sur les quatre sessions) ne défend pourtant pas la poursuite du travail qu'elle avait elle-même le plus alimenté.

Les diagnostics varient dans le détail :
- **Grok** — non-déterminisme entre architectures d'IA, « piège de la complétude » (pas de critère d'arrêt naturel une fois qu'on vise l'exhaustivité) ; recommande un critère d'arrêt par sévérité et des audits ciblés plutôt que complets.
- **Kimi** — qualifie le processus de « prompt engineering » plutôt que d'audit (un prompt de plus en plus formel épuise les ressources de l'IA sur le respect du format, pas sur le code) ; propose de basculer d'un audit « découverte » à un audit « vérification de propriétés » définies à l'avance, et de limiter chaque session à 500 lignes de code pour éviter la saturation.
- **Qwen** — pointe le « piège de l'auto-référence du prompt » (changer les règles change ce que l'IA voit, pas le code lui-même) ; propose de réduire le panel à deux IA et de fixer une définition stricte de fin d'audit (CodeQL sans alerte « Error », `cppcheck` sans avertissement, suite de tests propre sous AddressSanitizer).
- **DeepSeek** — insiste sur l'inadéquation d'un outil probabiliste pour une tâche qui exige du déterminisme ; propose de fusionner par union et dédoublonnage les bilans déjà obtenus de Kimi/Claude/Grok sur rev4 plutôt que de relancer un audit, et d'écarter ChatGPT de cette mission faute d'accès autonome au dépôt.

Point commun à trois des quatre avis (Kimi, Qwen, DeepSeek — pas Grok) : recommander des outils d'analyse statique déterministes (`cppcheck`, CodeQL, `clang-tidy`, AddressSanitizer/Valgrind) en complément de l'audit par IA.

*C'est cette convergence qui a motivé la suite du processus : l'auteur a soumis aux neuf IA une nouvelle demande, cette fois pour un plan de vérifications automatisées, selon la même méthode de synthèses croisées et de classement. La synthèse de Claude est arrivée en tête de ce classement (19 points, devant Kimi 15, DeepSeek 8, Grok 7, ChatGPT 5). C'est ce plan qui a directement mené à la mise en place de CodeQL et `cppcheck` sur le dépôt, puis à l'écriture de la suite de tests automatisés (`test_crypto_core.c`, `test_ui_integration.c`) — celle-là même qui a servi de point de départ à cette page.*

## Illustration : une exécution complète sur `v38.0.6`

Contrairement au travail sur `v38.0.3` (banc d'essai fixe pour comparer les IA entre elles), cette exécution visait à auditer réellement la version publiée, avec le protocole le plus récent. Grok — la plus rapide du panel — a mené les quatre sessions de bout en bout sur `v38.0.6` (SHA `088a68c9...`).

**Résultat** : zéro anomalie sur les six tours, clôture vérifiée (0 = 0 + 0). Le mécanisme de verrouillage de référence a fonctionné comme prévu sur la durée réelle de l'audit : les empreintes SHA-256 des huit fichiers inspectés, calculées en Session A, ont été recalculées et retrouvées identiques à chaque session suivante — alors même que `HEAD` de `main` avait, entre-temps, avancé de deux commits.

**La consultation des issues** a échoué dès la Session A (limite de débit de l'API GitHub) et est restée non résolue, sans nouvelle tentative, jusqu'à ce qu'une re-consultation en Session D aboutisse enfin (0 ouvertes, 8 fermées) — conformément à la règle qui interdit de réexécuter une vérification déjà tentée en dehors de ce qui est strictement nécessaire à la session en cours.

**La clause resserrée de l'Article 0** (demande explicite et nommée de fichiers en cas d'échec des outils) n'a, elle, jamais été sollicitée dans ce cas : à chaque blocage de l'API GitHub, Grok a basculé sur d'autres outils natifs déjà prévus par le protocole (`raw.githubusercontent.com`, pages HTML, requêtes directes) sans jamais avoir besoin de demander à l'utilisateur de coller un fichier.

*Un seul audit, une seule IA : ce résultat illustre le mécanisme, il ne constitue pas une certification de l'absence d'anomalie sur `v38.0.6`.*

## Audit structurel multi-IA — 2026-09-02

Une synthèse consolidée de trois rapports d’audit structurel du dépôt a été soumise à une validation croisée par huit modèles d’IA : **Grok, Qwen, ChatGPT, DeepSeek, Gemini, Perplexity, Copilot et Mistral**. Les huit ont unanimement retenu la synthèse de ChatGPT.

→ [[Voir le rapport complet : Audit structurel multi-IA — 2026-09-02](https://chatgpt.com/c/Audit-structurel-multi-IA-2026-09-02)](Audit-structurel-multi-IA-2026-09-02)