# Audit structurel multi-IA — 2 septembre 2026

## Validation croisée

La synthèse consolidée de trois rapports d’audit structurel du dépôt `BernardBourbaki/Cryptage` a été soumise, le 2 septembre 2026, à huit modèles d’IA : **Grok, Qwen, ChatGPT, DeepSeek, Gemini, Perplexity, Copilot et Mistral**.

**Les huit modèles ont unanimement retenu la synthèse de ChatGPT comme meilleure synthèse des trois rapports.**

**Claude et Kimi n’ont pas participé à cette validation**, leurs ressources étant épuisées au moment de la consultation.

## Périmètre

Le présent document constitue un **rapport de synthèse et de validation croisée** portant exclusivement sur la présence, l’accessibilité, la structure et la cohérence documentaire et configurationnelle des ressources publiées du dépôt.

Il ne constitue **ni un audit du code source, ni une analyse cryptographique, ni une certification de sécurité**.

## Synthèse retenue

Le rapport ci-dessous est la synthèse de ChatGPT retenue à l’unanimité par les huit modèles consultés.

# RAPPORT CONSOLIDÉ DE VÉRIFICATION
## Dépôt GitHub `BernardBourbaki/Cryptage`

**Date du contrôle : 2 septembre 2026**  
**Branche de référence : `main`**  
**Dernière release annoncée : V38.0.7**  
**Périmètre : intégrité et cohérence structurelles, présence et accessibilité des ressources GitHub**  

### Périmètre d'exclusion

Le présent contrôle **n'analyse pas le code source**, ne recherche pas de vulnérabilité dans le programme et ne procède à **aucune analyse cryptographique**.

L'objectif est exclusivement de vérifier la présence, l'accessibilité et la cohérence des principaux éléments publiés du dépôt : arborescence, documentation, configuration GitHub, GitHub Actions, Dependabot, Wiki et releases.

---

# 1. PREUVE D'ACCÈS AUX RESSOURCES RÉELLES

Les vérifications portent sur les ressources publiques effectivement présentes sur GitHub, et non sur une description théorique du dépôt.

## 1.1 Racine du dépôt

Les éléments suivants sont présents à la racine :

- `.github/`
- `tests/`
- `.gitignore`
- `CONTRIBUTING.md`
- `Cryptage.h`
- `Cryptage_Core.c`
- `Cryptage_Main.c`
- `Cryptage_State.h`
- `Cryptage_UI.c`
- `Cryptage_UI_Common.c`
- `LICENSE`
- `README.md`
- `README.en.md`
- `SECURITY.md`
- `checksums.txt`

**Résultat : [VÉRIFIÉ]**

Le rapport de Grok ne mentionnait pas `CONTRIBUTING.md`; les vérifications plus complètes de Qwen et surtout de ChatGPT le donnent présent. La synthèse retient donc `CONTRIBUTING.md` dans l'inventaire.

---

# 2. RÉPERTOIRE `.github`

Le répertoire `.github/` contient :

- `dependabot.yml`
- `workflows/`

**Résultat : [VÉRIFIÉ]**

## 2.1 Dependabot

Le fichier :

`.github/dependabot.yml`

est bien présent.

Il configure Dependabot pour l'écosystème :

`github-actions`

avec une fréquence :

`weekly`

Autrement dit, Dependabot surveille les dépendances utilisées par les GitHub Actions et recherche leurs mises à jour sur une base hebdomadaire.

**Résultat : [VÉRIFIÉ]**

Cette vérification corrige explicitement l'incertitude présente dans le premier rapport de Qwen : `dependabot.yml` n'est pas à la racine du dépôt ; il se trouve correctement dans `.github/`.

---

# 3. GITHUB ACTIONS

Le répertoire :

`.github/workflows/`

contient réellement :

- `cppcheck.yml`
- `tests.yml`

**Résultat : [VÉRIFIÉ]**

Il n'existe pas de fichier `codeql.yml` dans ce répertoire.

Cela **ne constitue pas une anomalie**.

---

# 4. CODEQL

CodeQL apparaît dans l'environnement GitHub Actions du dépôt.

Le point essentiel est que CodeQL fonctionne en **Default Setup**.

Cette configuration est gérée par GitHub et ne nécessite donc pas la présence d'un fichier `codeql.yml` dans `.github/workflows/`.

La documentation du Wiki « CI et outils statiques » est cohérente avec cette organisation.

### Verdict

- CodeQL actif : **[VÉRIFIÉ]**
- Mode Default Setup : **[VÉRIFIÉ]**
- Absence de `codeql.yml` : **normale dans cette configuration**
- Anomalie liée à l'absence de `codeql.yml` : **[AUCUNE]**

Il faut donc absolument éviter de présenter « absence de `codeql.yml` » comme un fichier manquant.

---

# 5. WORKFLOW `cppcheck.yml`

Le fichier `.github/workflows/cppcheck.yml` est présent.

Il est configuré pour être déclenché notamment lors des :

- `push` sur `main` ;
- `pull_request` vers `main` ;
- déclenchements manuels (`workflow_dispatch`).

Il utilise l'environnement Ubuntu et exécute cppcheck, avec production d'un rapport.

Le paramètre `--error-exitcode=0` signifie que cppcheck est utilisé ici comme **outil de rapport**, et non comme porte bloquante du workflow.

Cette distinction est également documentée dans le Wiki « CI et outils statiques ».

### Verdict

**[VÉRIFIÉ]** Présence du workflow.  
**[VÉRIFIÉ]** Configuration générale cohérente.  
**[VÉRIFIÉ]** cppcheck est non bloquant dans cette configuration.

Aucune erreur manifeste de structure n'a été relevée dans le périmètre de ce contrôle.

---

# 6. WORKFLOW `tests.yml`

Le fichier `.github/workflows/tests.yml` est présent.

Il utilise `windows-latest` et met en œuvre l'environnement nécessaire aux tests, notamment MSYS2/MinGW/OpenSSL.

Le workflow comprend les tests automatisés du projet, y compris les tests d'intégration UI mentionnés dans la documentation récente du dépôt.

Il est déclenché notamment sur :

- `push` vers `main` ;
- `pull_request` vers `main`.

### Verdict

**[VÉRIFIÉ]** Présence du workflow.  
**[VÉRIFIÉ]** Organisation générale cohérente avec la documentation.  
**[AUCUNE ERREUR MANIFESTE]** détectée dans le périmètre structurel examiné.

---

# 7. DEPENDABOT UPDATES

Il faut distinguer deux éléments :

1. le fichier de configuration `.github/dependabot.yml` ;
2. l'activité « Dependabot Updates » visible dans GitHub Actions.

Les vérifications effectuées indiquent que les deux sont présents.

Le fichier configure les mises à jour hebdomadaires des GitHub Actions.

L'activité Dependabot est également observable dans GitHub, notamment au travers de mises à jour de dépendances d'Actions telles que `actions/checkout` ou `actions/upload-artifact`.

### Verdict

**[VÉRIFIÉ]** Configuration Dependabot présente.  
**[VÉRIFIÉ]** Écosystème `github-actions`.  
**[VÉRIFIÉ]** Fréquence hebdomadaire.  
**[VÉRIFIÉ]** Activité Dependabot observable.

Il s'agit donc bien d'un élément fonctionnel de l'écosystème GitHub du dépôt, et non d'un simple fichier oublié.

---

# 8. README ET README.EN

Les deux fichiers sont présents à la racine :

- `README.md`
- `README.en.md`

Ils font tous deux référence à **V38.0.7** et à l'exécutable :

`Cryptage_V38.0.7.exe`

Ils renvoient également vers les Releases et les informations relatives aux checksums.

Les deux documents présentent une structure et des informations générales cohérentes concernant la version actuellement publiée.

### Verdict

**[VÉRIFIÉ]** `README.md` présent.  
**[VÉRIFIÉ]** `README.en.md` présent.  
**[VÉRIFIÉ]** Version V38.0.7 cohérente avec la release actuelle.  
**[VÉRIFIÉ]** Référence à `Cryptage_V38.0.7.exe`.  
**[VÉRIFIÉ]** Cohérence générale FR/EN.

Cette conclusion porte sur la cohérence documentaire générale ; elle ne prétend pas constituer une comparaison linguistique caractère par caractère.

---

# 9. WIKI — INVENTAIRE COMPLET

La page d'accueil du Wiki indique **6 pages** :

1. **Home / Cryptage**
2. **Architecture**
3. **Changelog**
4. **CI et outils statiques**
5. **Format du fichier crypt**
6. **Protocole audit multi IA**

Les pages demandées ont été directement ouvertes et sont accessibles :

- **Architecture** — [VÉRIFIÉ]
- **CI et outils statiques** — [VÉRIFIÉ]
- **Format du fichier crypt** — [VÉRIFIÉ]
- **Protocole audit multi IA** — [VÉRIFIÉ]
- **Changelog** — [VÉRIFIÉ]
- **Home** — [VÉRIFIÉ]

### Cohérence interne

**Architecture**

La page documente l'organisation générale du projet et les principaux fichiers, en cohérence avec l'arborescence observée.

**CI et outils statiques**

La page documente :

- les tests ;
- cppcheck ;
- CodeQL.

Elle distingue notamment le caractère bloquant des tests et le caractère informatif de cppcheck, et décrit CodeQL en Default Setup.

**Format du fichier crypt**

La page est accessible et constitue la documentation du format `.crypt`.

Aucune conclusion cryptographique n'est tirée de cette page dans le présent rapport.

**Protocole audit multi IA**

La page est accessible et documente le protocole d'audit multi-IA actuellement publié.

**Changelog**

La page est accessible et commence par la version :

`[38.0.7] - 2026-08-28`

Elle couvre donc la dernière version publiée.

### Verdict Wiki

**[VÉRIFIÉ]** 6 pages présentes.  
**[VÉRIFIÉ]** 6 pages accessibles.  
**[VÉRIFIÉ]** Changelog présent et mis à jour jusqu'à V38.0.7.  
**[VÉRIFIÉ]** Cohérence générale entre Wiki et organisation du dépôt.

---

# 10. RELEASE V38.0.7

La page Releases présente :

**Cryptage V38.0.7 - Version Portable**

avec le statut :

**Latest**

La release est associée au tag :

`v38.0.7`

et est datée du **28 août 2026**.

Les rapports convergent également sur la présence d'assets associés à cette release.

### Point de prudence

L'interface GitHub chargée lors de la vérification ne permettait pas toujours d'exposer individuellement tous les noms des assets en raison du chargement dynamique de cette partie de la page.

Par conséquent, la formulation rigoureuse est :

- Release V38.0.7 : **[VÉRIFIÉE]**
- Statut Latest : **[VÉRIFIÉ]**
- Tag `v38.0.7` : **[VÉRIFIÉ]**
- Présence d'assets : **[VÉRIFIÉE]**
- Référence documentaire à `Cryptage_V38.0.7.exe` : **[VÉRIFIÉE]**
- Vérification indépendante du nom exact de chaque asset depuis l'interface dynamique : **[NON VÉRIFIABLE dans cette consultation]**

Cette prudence est préférable aux affirmations excessives du type « les quatre assets ont tous été individuellement vérifiés ».

---

# 11. COHÉRENCE GLOBALE

Les éléments suivants sont mutuellement cohérents :

`README.md`  
→ annonce V38.0.7

`README.en.md`  
→ annonce V38.0.7

Wiki / Changelog  
→ documente V38.0.7

Releases  
→ V38.0.7 est la release Latest

`.github/workflows/`  
→ contient `cppcheck.yml` et `tests.yml`

CodeQL  
→ actif en Default Setup

`.github/dependabot.yml`  
→ configure les mises à jour GitHub Actions

Wiki / CI et outils statiques  
→ décrit cette organisation

Arborescence  
→ contient les fichiers et répertoires correspondant à cette organisation.

### Verdict

**[VÉRIFIÉ] Aucune incohérence structurelle manifeste n'a été détectée dans le périmètre contrôlé.**

Cela ne signifie évidemment pas qu'il est mathématiquement prouvé qu'aucun élément historiquement attendu ne manque ; cela signifie qu'aucun manque ou conflit manifeste n'a été identifié lors de la vérification des ressources actuellement publiées.

---

# 12. TABLEAU RÉCAPITULATIF

| Élément | Résultat |
|---|---|
| Dépôt public accessible | ✅ [VÉRIFIÉ] |
| Racine du dépôt | ✅ [VÉRIFIÉE] |
| `.github/` | ✅ [VÉRIFIÉ] |
| `.github/dependabot.yml` | ✅ [VÉRIFIÉ] |
| Dependabot Updates | ✅ [VÉRIFIÉ] |
| `.github/workflows/cppcheck.yml` | ✅ [VÉRIFIÉ] |
| `.github/workflows/tests.yml` | ✅ [VÉRIFIÉ] |
| CodeQL | ✅ [VÉRIFIÉ] |
| CodeQL Default Setup | ✅ [VÉRIFIÉ] |
| Absence de `codeql.yml` | ✅ Normale |
| `README.md` | ✅ [VÉRIFIÉ] |
| `README.en.md` | ✅ [VÉRIFIÉ] |
| Cohérence README FR/EN | ✅ [VÉRIFIÉE] |
| Wiki | ✅ 6 pages |
| Architecture | ✅ Accessible |
| CI et outils statiques | ✅ Accessible |
| Format du fichier crypt | ✅ Accessible |
| Protocole audit multi IA | ✅ Accessible |
| Changelog | ✅ Accessible et à jour |
| Release V38.0.7 | ✅ [VÉRIFIÉE] |
| V38.0.7 = Latest | ✅ [VÉRIFIÉ] |
| `Cryptage_V38.0.7.exe` | ✅ Référencé et cohérent avec la release |
| Cohérence globale | ✅ Aucune anomalie manifeste détectée |
| Analyse du code source | **NON EFFECTUÉE** |
| Analyse cryptographique | **NON EFFECTUÉE** |

---

# 13. CONCLUSION

Sur la base des vérifications directes rapportées par les trois audits, et après rapprochement des divergences entre leurs résultats :

**[VÉRIFIÉ]** Le dépôt public `BernardBourbaki/Cryptage` est accessible et présente une structure cohérente.

**[VÉRIFIÉ]** La racine contient les fichiers de documentation, de configuration et les fichiers du projet attendus dans l'organisation actuellement publiée.

**[VÉRIFIÉ]** `.github/dependabot.yml` existe bien au niveau de `.github/`, parallèlement au répertoire `workflows/`.

**[VÉRIFIÉ]** Dependabot est configuré pour les GitHub Actions avec une fréquence hebdomadaire et son activité est observable.

**[VÉRIFIÉ]** `cppcheck.yml` et `tests.yml` sont présents dans `.github/workflows/`.

**[VÉRIFIÉ]** CodeQL fonctionne en **Default Setup**. L'absence d'un fichier `codeql.yml` dans le dépôt est donc normale et ne constitue pas un élément manquant.

**[VÉRIFIÉ]** `README.md` et `README.en.md` sont présents et cohérents avec la version V38.0.7.

**[VÉRIFIÉ]** Le Wiki comporte six pages, toutes accessibles, dont Architecture, CI et outils statiques, Format du fichier crypt, Protocole audit multi IA et Changelog.

**[VÉRIFIÉ]** Le Changelog est à jour jusqu'à V38.0.7.

**[VÉRIFIÉ]** La release V38.0.7 est publiée, porte le tag `v38.0.7` et est actuellement marquée **Latest**.

**[VÉRIFIÉ]** Aucune incohérence structurelle manifeste n'a été identifiée entre l'arborescence, la documentation, le Wiki, la configuration GitHub, les Actions et les releases.

### Réserve méthodologique

Les résultats concernant l'interface dynamique des assets de la release doivent être formulés avec prudence : la release et ses assets sont établis, mais le nom individuel de chaque asset n'a pas nécessairement pu être extrait directement de l'interface chargée lors de toutes les consultations.

De même, l'existence des workflows et leur configuration observable ne doit pas être confondue avec une certification de la réussite de **tous** les runs historiques.

**Conclusion générale :**

### ✅ INTÉGRITÉ STRUCTURELLE ET COHÉRENCE GLOBALE : AUCUNE ANOMALIE MANIFESTE DÉTECTÉE

Le dépôt apparaît, dans le périmètre strictement défini, **structurellement cohérent et correctement organisé autour de sa documentation, de ses mécanismes CI, de Dependabot, de son Wiki et de ses releases**.

Ce constat est limité à la présence, l'accessibilité et la cohérence des ressources publiées. Il ne constitue ni un audit du code source, ni un audit cryptographique, ni une certification de sécurité.

← Retour au [[Protocole d'audit multi-IA]]
