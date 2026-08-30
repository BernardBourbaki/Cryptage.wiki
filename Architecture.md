# Architecture

## Vue d'ensemble des fichiers

| Fichier | Rôle |
|---|---|
| `Cryptage.h` | En-tête central : includes système/OpenSSL, constantes cryptographiques, description du format `.crypt`, déclarations de toutes les fonctions publiques des trois fichiers `.c`, structures du registre de mémoire sécurisée. |
| `Cryptage_State.h` | Structures d'état (`SharedState`, `AppContext`, `CryptoOperation`) et macros utilitaires (`RESET_SHARED_STATE`, `IS_OPERATION_BUSY`...). |
| `Cryptage_Main.c` | Point d'entrée (`WinMain`) : initialisation OpenSSL, protection anti-débogueur en mode Release, initialisation de la mémoire sécurisée, création de la fenêtre, boucle de messages Windows, nettoyage final. |
| `Cryptage_Core.c` | Cryptographie et bas niveau : gestion mémoire sécurisée, conversions hexadécimales, dérivation Argon2id, `encrypt_data`/`decrypt_data` (AES-256-GCM), lecture/écriture de fichiers. |
| `Cryptage_UI_Common.c` | Fonctions transverses de l'interface : messages d'erreur/succès, dialogues de fichiers, détection de type de fichier, sauvegarde, gestion des polices. |
| `Cryptage_UI.c` | Fenêtre principale, création des contrôles, handlers des boutons, threads de chiffrement/déchiffrement, `MainWndProc`. |

## Une dépendance qui casse la séparation Core/UI

`Cryptage_Core.c` ne dépend d'aucune fonction d'interface pour son travail cryptographique proprement dit — mais il appelle `show_error`, `show_success` et `display_openssl_error` pour signaler ses erreurs, trois fonctions déclarées dans `Cryptage.h` mais **implémentées dans `Cryptage_UI_Common.c`**. À l'édition de liens, "Core" dépend donc réellement de "UI_Common".

C'est précisément ce qui explique pourquoi le harnais de tests `test_crypto_core.c` a besoin de son propre `test_stubs.c` (voir la suite de tests) : sans ces trois substituts silencieux, tester le noyau cryptographique isolément obligerait à lier `Cryptage_UI_Common.c` tout entier — et un test automatisé resterait bloqué sur une vraie `MessageBoxA` en attente d'un clic humain.

## Modèle de threads

- Le thread principal exécute la boucle de messages Windows (`WinMain`) et `MainWndProc`.
- Chaque chiffrement ou déchiffrement s'exécute dans un thread dédié (`encrypt_thread` / `decrypt_thread`), créé par `CreateThread` depuis `handle_encrypt`/`handle_decrypt`.
- Le thread de travail communique avec l'interface exclusivement par messages Windows personnalisés : `WM_USER_PROGRESS` (progression simulée de 0 à 100 %, par paliers de 10 % toutes les 30 ms) puis `WM_USER_COMPLETE` (résultat final, traité par `handle_operation_complete`).
- Pendant toute la durée de l'opération, `ctx->state.operation_in_progress` désactive tous les boutons (`update_buttons`) et bloque `WM_CLOSE` — fermer l'application en cours d'opération est explicitement empêché plutôt qu'ignoré silencieusement.

## État partagé

- **`SharedState`** — l'état « métier » de la session en cours : fichier importé (type, taille), indicateurs `encrypted`/`decrypted`, type de contenu déchiffré, données brutes chargées, extension d'origine (pour reconstituer une image), paramètre mémoire Argon2id, et l'indicateur `operation_in_progress`.
- **`AppContext`** — les handles Win32 (fenêtre, contrôles, polices) plus le `SharedState` et la visibilité du mot de passe.
- **`CryptoOperation`** — structure éphémère transmise au thread de travail : une copie du texte et du mot de passe, le paramètre mémoire, puis l'espace pour le résultat. Libérée par `cleanup_crypto_operation`, qui efface les champs sensibles avant de les libérer plutôt que de simplement les libérer.

## `MainWndProc` : ce qu'elle gère

- `WM_CREATE` — construit les contrôles de l'interface.
- `WM_DRAWITEM` — dessine chaque bouton dans sa couleur propre (owner-draw), avec un état grisé distinct si désactivé.
- `WM_COMMAND` — un aiguillage par identifiant de contrôle vers chaque handler (`handle_import`, `handle_encrypt`...), plus un cas particulier : `EN_CHANGE` sur la zone Entrée invalide l'indicateur `encrypted` si le contenu change et que le fichier n'est ni une image ni un `.crypt`.
- `WM_CLOSE` — refuse de fermer si une opération est en cours ; sinon nettoie l'état puis détruit la fenêtre.
- `WM_DESTROY` — libère polices et données chargées, nettoie le registre de mémoire sécurisée, `PostQuitMessage`.

## Format du fichier `.crypt`

Documenté en détail dans le README (section « Structure du fichier .crypt ») : 24 octets d'AAD (version, réservé, longueur du texte en clair, paramètre mémoire Argon2id), puis sel (32 octets), nonce (12 octets), tag d'authentification (16 octets), et enfin le texte chiffré. `CURRENT_VERSION` (370) identifie ce format — inchangé depuis la V37, à ne pas confondre avec le numéro de version du programme lui-même (V38.x).

## Fonctions définies mais jamais appelées

En lisant le code, quatre fonctions de `Cryptage_Core.c` — `is_text_file`, `is_image_file`, `validate_image_format`, `validate_decrypted_image_data` — ainsi que `get_extension_code` et `extract_file_extension`, ne sont déclarées dans aucun en-tête et ne sont appelées nulle part ailleurs dans les six fichiers. La détection de type et la validation de format image sont faites autrement : par des vérifications de signature binaire répétées directement dans `detect_file_type` (`Cryptage_UI_Common.c`) et dans `handle_export_image` (`Cryptage_UI.c`), plutôt que par ces fonctions.

*Ce constat, établi ici par lecture directe du code, correspond exactement à ce que l'audit de Kimi sur rev4 avait déjà signalé comme code mort (voir Protocole audit multi-IA).*
