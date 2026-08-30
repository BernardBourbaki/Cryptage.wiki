# Format du fichier `.crypt`

## Structure binaire

D'après les commentaires de `Cryptage.h`, un fichier `.crypt` s'organise en cinq blocs, dans cet ordre :

| Bloc | Taille | Contenu |
|---|---|---|
| AAD | 24 octets | Voir détail ci-dessous |
| Salt | 32 octets | Sel aléatoire pour la dérivation Argon2id |
| Nonce | 12 octets | Nonce aléatoire pour AES-256-GCM |
| Tag | 16 octets | Tag d'authentification GCM |
| Ciphertext | variable | Données chiffrées |

`MIN_ENCRYPTED_SIZE` (la somme des quatre premiers blocs, 84 octets) est la taille plancher d'un fichier `.crypt` valide, quel que soit le contenu chiffré.

## Détail de l'AAD (24 octets)

L'AAD (données authentifiées mais non chiffrées) est elle-même structurée en quatre champs :

| Offset | Taille | Champ |
|---|---|---|
| 0 | 4 octets | Version du format (little-endian) — `370` actuellement |
| 4 | 12 octets | Réservé, initialisé à zéro (extensibilité future) |
| 16 | 4 octets | Longueur du texte en clair (little-endian) |
| 20 | 4 octets | Paramètre mémoire Argon2id, `mem_kib` (little-endian) |

`CURRENT_VERSION` vaut `370` : ce numéro identifie le **format du fichier**, inchangé depuis la V37 — à ne pas confondre avec le numéro de version du programme (V38.0.7 au moment de la rédaction de cette page).

## Deux incohérences relevées en préparant cette page

En comparant les sources aux différentes descriptions existantes du format, deux écarts méritent d'être signalés plutôt que silencieusement corrigés :

1. **Dans `Cryptage.h` lui-même**, le commentaire court à côté de `#define AAD_LEN 24` dit `Version(4) + Reserved(16) + MemKiB(4)` — ce qui omet le champ « longueur du texte en clair » et grossit la zone réservée à 16 octets au lieu de 12. Le bloc de commentaire plus détaillé, situé un peu plus loin dans le même fichier, est cohérent avec les `#define ...OFFSET` réels (`Reserved(12) + PlaintextLen(4)`) et c'est celui-ci qui a servi de base à cette page. Le commentaire court semble simplement ne pas avoir été mis à jour quand le champ « longueur du texte en clair » a été ajouté à l'AAD.
2. **Une ancienne page README** (celle renvoyée par une recherche web sur le dépôt au moment de la rédaction, datée « V37.1 ») décrivait l'ordre des blocs comme AAD → Salt → Nonce → Ciphertext → Tag, à l'inverse de `Cryptage.h`. Vérification faite auprès de l'auteur : le README actuel (V38.0.7) suit bien l'ordre AAD → Salt → Nonce → **Tag → Ciphertext**, identique à `Cryptage.h`. Seule la copie périmée récupérée par recherche web différait — pas une vraie incohérence du projet.

*Si l'un de ces deux points s'avère être une vraie erreur plutôt qu'un simple oubli de mise à jour, ça vaut la peine de corriger la source elle-même, pas seulement cette page.*
