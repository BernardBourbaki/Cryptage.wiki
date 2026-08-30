# CI et outils statiques

Trois outils tournent automatiquement sur le dépôt, mais pas de la même façon ni avec le même effet sur le build.

## Vue d'ensemble

| Outil | Déclenchement | Bloque le build ? | Résultats visibles |
|---|---|---|---|
| Tests (« Tests Cryptage Core ») | push/pull request vers `main` | **Oui** — un test qui échoue fait échouer le workflow | Onglet Actions |
| `cppcheck` | push/pull request/dispatch manuel vers `main` | Non — codé pour ne jamais échouer | Rapport texte en artifact téléchargeable |
| CodeQL | chaque push vers `main`, plus des scans programmés | Non par défaut | Onglet Security → Code scanning |

## Tests automatisés

Le workflow « Tests Cryptage Core » tourne sur `windows-latest`, installe MSYS2/MinGW64 avec `gcc` et OpenSSL, puis exécute successivement les deux harnais de tests du dépôt :

1. Compilation et exécution de `test_crypto.exe` (noyau cryptographique, `test_crypto_core.c` + `test_stubs.c` + `Cryptage_Core.c`).
2. Compilation multi-étapes (fichiers objets séparés, puis édition de liens avec `--wrap` sur `show_error`/`show_success`/`display_openssl_error` et macro `-DCreateThread=Test_CreateThread`) et exécution de `test_ui.exe` (intégration UI).

Le détail de ce que chaque harnais couvre — et pourquoi il est construit ainsi — est documenté dans `tests/README.md`, à la racine du dossier `tests/`. C'est le seul des trois outils dont l'échec bloque réellement le merge : un test qui échoue fait échouer l'étape correspondante du workflow.

## `cppcheck`

Tourne avec `--enable=warning,style,unusedFunction --inconclusive --force` sur les quatre fichiers `.c` (pas les en-têtes), et publie sa sortie comme rapport texte téléchargeable (artifact `cppcheck-report`) plutôt que de l'afficher directement dans les logs.

Point notable : `--error-exitcode=0` force le job à toujours réussir, quel que soit ce que `cppcheck` trouve. Ce n'est donc pas une porte bloquante — c'est un rapport à consulter volontairement (via l'onglet Actions → artifacts), pas une alerte qui remonte automatiquement.

## CodeQL

Contrairement aux deux workflows précédents, CodeQL ne correspond à aucun fichier `.yml` dans `.github/workflows/` — et c'est normal. Il est configuré en **Default Setup** (Settings → Code security and analysis), le mode où GitHub gère lui-même la configuration sans qu'aucun fichier ne soit ajouté au dépôt. C'est le mode le plus simple à activer, disponible pour le C/C++ depuis 2023.

Activé le 26 août 2026 (visible dans l'onglet Actions sous un pseudo-workflow système nommé « CodeQL »), il se déclenche à la fois sur chaque push vers `main` et selon un calendrier automatique propre au default setup (au moins une exécution observée avec l'acteur `github-advanced-security` plutôt qu'un push manuel). Ses résultats n'apparaissent pas dans Actions comme des échecs de build, mais comme des alertes dans l'onglet **Security → Code scanning**.

## En résumé

Seule la suite de tests agit comme une vraie porte de qualité au sens CI classique. `cppcheck` et CodeQL sont tous deux informatifs : ils remontent des signaux, mais aucun des deux n'empêche par lui-même un commit cassé d'atterrir sur `main` — c'est toujours une vérification volontaire (artifact à ouvrir, alerte à consulter) plutôt qu'un blocage automatique.
