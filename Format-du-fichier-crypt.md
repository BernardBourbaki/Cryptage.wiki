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

## Note

Le commentaire court à côté de `#define AAD_LEN 24` dans `Cryptage.h` (`Version(4) + Reserved(16) + MemKiB(4)`) est obsolète — il omet le champ « longueur du texte en clair » et grossit la zone réservée en conséquence. Les offsets réels (`Reserved(12) + PlaintextLen(4)`), utilisés ci-dessus, font foi.
