# Changelog

Historique des versions de Cryptage. Format inspiré de [[Keep a Changelog](https://keepachangelog.com/fr/1.1.0/)](https://keepachangelog.com/fr/1.1.0/).

## [38.0.8] - 2026-09-12

### Corrigé

* **Interface** : dernier ajustement cosmétique — harmonisation des marges (bandes blanches à droite et en bas). L’interface Windows est maintenant parfaitement équilibrée.

### Compatibilité

* Format .crypt inchangé : compatibilité totale V38.0.7 ↔ V38.0.8.
* Compilation : MSVC / MinGW-w64 avec OpenSSL 3.2+.

## [38.0.7] - 2026-08-28

### Corrigé
- **Allocation mémoire de taille nulle** : `secure_malloc()` échouait sur une allocation de 0 octet (`VirtualAlloc` rejette cette taille), empêchant le déchiffrement d'un texte chiffré vide. Corrigé en allouant au moins 1 octet dans ce cas. Défaut inatteignable via l'interface (les chemins texte et image bloquent déjà une entrée vide en amont) — trouvé et vérifié via un nouveau harnais de tests unitaires du noyau cryptographique.

### Compatibilité
- Format `.crypt` inchangé : compatibilité totale V38.0.6 ↔ V38.0.7.
- Compilation : MSVC / MinGW-w64 avec OpenSSL 3.2+.

## [38.0.6] - 2026-08-21

### Corrigé
- **Vérification NULL sur `original_extension`** : `dup_extension()` (utilisée par `detect_file_type()` pour JPEG/PNG/BMP) peut échouer en cas d'échec d'allocation mémoire critique. Le message de succès d'import (`handle_import`) déréférençait ce pointeur sans contrôle via un `%s` de `snprintf`, comportement indéfini pouvant provoquer un crash. La longueur associée (`original_extension_len`) n'est désormais renseignée que si l'allocation a réussi.

### Compatibilité
- Format `.crypt` inchangé : compatibilité totale V38.0.5 ↔ V38.0.6.
- Compilation : MSVC / MinGW-w64 avec OpenSSL 3.2+.

## [38.0.5] - 2026-08-21

### Corrigé
- **Gestion correcte de l'échec de `bin_to_hex()` dans `handle_operation_complete`** : si l'allocation mémoire échoue lors de la conversion du résultat en hexadécimal, l'interface ne passe plus dans un état incohérent. L'état `encrypted`/`decrypted` reste à `FALSE`, la zone « Sortie » est vidée, un message d'erreur explicite est affiché, et les boutons d'export/sauvegarde ne s'activent pas.

### Compatibilité
- Format `.crypt` inchangé : compatibilité totale V38.0.4 ↔ V38.0.5.
- Compilation : MSVC / MinGW-w64 avec OpenSSL 3.2+.

## [38.0.4] - 2026-08-19

### Corrigé
- Vérification NULL dans `bin_to_hex` : ajout d'un test de retour après `secure_malloc` pour éviter un crash en cas d'échec d'allocation.
- Plafond `MAX_CRYPT_SIZE` effectif : correction de l'accolade mal placée dans `handle_decrypt` ; la limite sur l'hexadécimal collé est désormais opérationnelle.
- Réactivation de l'UI après échec de `CreateThread` : `update_buttons()` est désormais appelé pour débloquer l'interface en cas d'échec de création de thread.
- Invalidation de l'état `encrypted` sur `EN_CHANGE` : la modification de la zone « Entrée » après chiffrement remet correctement `encrypted` à `FALSE`, évitant une sauvegarde incohérente.

### Compatibilité
- Format `.crypt` inchangé : compatibilité totale V38.0.3 ↔ V38.0.4.
- Compilation : MSVC / MinGW-w64 avec OpenSSL 3.2+.

## [38.0.3] - 2026-08-15

### Corrigé
- **Verrouillage mémoire des buffers hexadécimaux** : `bin_to_hex` et `hex_to_bin` utilisent désormais un paramètre `force_lock` explicite choisi selon la sensibilité des données. Les buffers de clair (image importée, image déchiffrée) sont verrouillés (`TRUE`) ; les buffers de chiffré (`FALSE`) conservent le comportement existant avec effacement via `secure_free()`.
- **Augmentation du working set** : `SetProcessWorkingSetSize(48 Mo, 96 Mo)` au démarrage améliore le taux de succès de `VirtualLock` sur les buffers de conversion. Échec silencieux accepté si le privilège utilisateur est insuffisant.
- **Nettoyage du paramètre `zero_on_free`** : suppression dans `secure_malloc` et `SecureMemEntry`. Le comportement réel (effacement inconditionnel `OPENSSL_cleanse` + `VirtualLock` optionnel) est désormais explicite.
- **Désactivation visuelle des boutons pendant opération** : `update_buttons()` tient compte de `operation_in_progress` pour griser l'ensemble des 7 boutons pendant le chiffrement/déchiffrement (Argon2id compris).
- **Protection contre le double-free à la fermeture** : remise à `NULL` de `loaded_data`, `loaded_len`, `original_extension` et `original_extension_len` dans `WM_DESTROY` après `secure_free()`, rendant le nettoyage ultérieur dans `WinMain` idempotent.
- **Limite de taille sur hexadécimal collé** : le déchiffrement depuis la zone « Entrée » applique désormais `MAX_CRYPT_SIZE` (10 Mo + 84 octets d'en-tête), identique au chemin fichier `.crypt`.

### Compatibilité
- **Format `.crypt` inchangé** : compatibilité totale V37.3.1 ↔ V38.0.3.
- Compilation : MSVC / MinGW-w64 avec OpenSSL 3.2+.

## [38.0.1] - 2026-08-14

*(V38.0.2, même date, n'a pas de notes propres dans le README source — regroupée ici avec V38.0.1.)*

### Corrigé
- **Exportation de texte déchiffré en UTF-8** : `save_decrypted_text_file_secure` utilise désormais `secure_get_edit_text` (API Unicode + conversion UTF-8) au lieu de `GetWindowTextLengthA`/`GetWindowTextA`. Élimine la corruption silencieuse des caractères non-ANSI (cyrillique, japonais, symboles mathématiques, etc.).
- **Fuite mémoire sur import successif** : l'ancien buffer `loaded_data` est désormais libéré (`secure_free`) avant chaque nouvel import.
- **Vérification de `fclose` dans les sauvegardes** : `save_binary_file_secure`, `save_decrypted_text_file_secure` et `save_image_file_secure` propagent désormais l'échec de `fclose` à l'appelant, au lieu de signaler un succès erroné.
- **Verrouillage mémoire des buffers de conversion UI** : les buffers temporaires de `secure_set_edit_text` sont désormais alloués avec `force_lock = TRUE`.

### Documentation
- **Limitation UTF-8 du validateur de mot de passe** : `is_password_strong` analyse les octets individuellement via des fonctions C standard qui ne reconnaissent correctement que l'ASCII. Les mots de passe UTF-8 multi-octets peuvent être faussement rejetés. L'usage de gestionnaires de mots de passe générant de l'ASCII (KeePass, Bitwarden, etc.) reste recommandé.

## [38.0.0] - 2026-08-13

### Ajouté
- **Zone « Entrée » éditable** : le texte peut être saisi, modifié ou collé directement dans la zone « Entrée » sans passer par un fichier.
- **Chiffrement depuis la zone « Entrée »** : pour le texte, c'est le contenu **actuel** de la zone qui est chiffré, pas le fichier d'origine.
- **Déchiffrement depuis l'hexadécimal** : un texte hexadécimal collé dans « Entrée » peut être déchiffré directement, sans fichier `.crypt` intermédiaire.
- **Flux mail/messagerie** : chiffrez un texte, copiez l'hexadécimal de « Sortie », collez-le dans un email — le destinataire peut le déchiffrer directement.

### Corrigé
- Amélioration de la gestion du jeu de caractères de la police (`DEFAULT_CHARSET` au lieu de `ANSI_CHARSET`).
- Correction post-release (déployée sans changement de numéro de version) : régression où les boutons EXPORTER restaient inactifs après un déchiffrement réussi depuis un hexadécimal collé (flux mail/messagerie).

### Compatibilité
- **Format `.crypt` inchangé** : les fichiers `.crypt` V38 restent compatibles avec V37.3.1 et vice-versa.
- **Aucun nouveau fichier source** : les 6 fichiers existants suffisent.

## [37.3.1] - 2026-08-12

### Corrigé
- Rétablissement de la réinitialisation de l'extension d'origine (`original_extension`) lors de l'import d'un fichier.

## [37.3] - 2026-08-12

### Corrigé
- Correction d'une incohérence entre la limite du texte en clair (10 Mo) et celle du fichier `.crypt` correspondant.

### Ajouté
- Prise en charge complète des chemins de fichiers Unicode.

## [37.2.1] - 2026-08-09

### Corrigé
- Réinitialisation propre de l'extension d'origine entre imports successifs.

## [37.2] - 2026-08-09

### Corrigé
- Corrections de sécurité mémoire et de robustesse.

## [37.1] - 2025-12-17

### Ajouté
- Améliorations de l'interface.

## [37]

### Ajouté
- Interface unique simplifiée, limite portée à 10 Mo.