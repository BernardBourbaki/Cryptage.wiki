# Format du fichier `.crypt`

Spécification du format binaire utilisé par Cryptage (AES-256-GCM + Argon2id).  
Le format est public : la sécurité repose uniquement sur le mot de passe (principe de Kerckhoffs).

## Structure binaire

Un fichier `.crypt` est une suite d’octets organisée en cinq blocs contigus :

```
Offset 0
┌─────────────────────────────────────┐
│ AAD          — 24 octets            │
├─────────────────────────────────────┤
│ Salt         — 32 octets            │
├─────────────────────────────────────┤
│ Nonce        — 12 octets            │
├─────────────────────────────────────┤
│ Tag GCM      — 16 octets            │
├─────────────────────────────────────┤
│ Ciphertext   — N octets             │
└─────────────────────────────────────┘
```

| Offset | Taille | Élément     | Description                                      |
|--------|--------|-------------|--------------------------------------------------|
| 0      | 24     | AAD         | Données authentifiées (voir détail ci-dessous)   |
| 24     | 32     | Salt        | Sel aléatoire pour Argon2id                      |
| 56     | 12     | Nonce       | Nonce aléatoire pour AES-256-GCM                 |
| 68     | 16     | Tag         | Tag d’authentification GCM                       |
| 84     | N      | Ciphertext  | Données chiffrées (même taille que le plaintext) |

`MIN_ENCRYPTED_SIZE` = 84 octets (somme des quatre premiers blocs).  
C’est la taille plancher d’un fichier `.crypt` valide, même pour un plaintext vide.

## Détail de l’AAD (24 octets)

L’AAD (Additional Authenticated Data) est fournie à AES-GCM comme données authentifiées mais **non chiffrées**. Elle reste lisible, mais toute modification provoque l’échec de l’authentification au déchiffrement.

Tous les entiers sont encodés en **little-endian**.

| Offset dans l’AAD | Taille | Type      | Signification                              |
|-------------------|--------|-----------|--------------------------------------------|
| 0                 | 4      | uint32 LE | Version du format = **370**                |
| 4                 | 12     | octets    | Réservé (actuellement tous à `0x00`)       |
| 16                | 4      | uint32 LE | Longueur du plaintext (en octets)          |
| 20                | 4      | uint32 LE | `mem_kib` — paramètre mémoire Argon2id     |

- **Version 370** : identifie le format de fichier (inchangé depuis la V37).  
  À ne pas confondre avec le numéro de version du programme (V38.0.7 au moment de la rédaction).
- **Zone réservée (offsets 4-15)** : place laissée pour de futures extensions. Actuellement initialisée à zéro et ignorée.
- **Longueur du plaintext** : utilisée pour allouer le buffer de sortie et vérifier la cohérence de taille.
- **mem_kib** : valeur réellement utilisée lors du chiffrement (calculée dynamiquement ou forcée). Le déchiffrement reprend exactement cette valeur.

## Salt, Nonce et Tag

| Élément | Taille | Génération          | Rôle                                      |
|---------|--------|---------------------|-------------------------------------------|
| Salt    | 32 o   | `RAND_bytes()`      | Sel unique (standard Argon2)              |
| Nonce   | 12 o   | `RAND_bytes()`      | Nonce unique (taille recommandée pour GCM)|
| Tag     | 16 o   | Produit par GCM     | Authentification de l’intégrité + AAD (taille maximale GCM) |

Salt et Nonce sont stockés **en clair** (c’est normal et requis).  
Le Tag est vérifié **avant** de rendre le plaintext (échec → rejet du fichier).

## Ciphertext et formule de taille

AES-GCM ne rajoute pas de padding. Le ciphertext a exactement la même longueur que le plaintext.

```
taille(.crypt) = 84 + taille(plaintext)
```

Limites du programme :
- Plaintext maximal : 10 Mio (`MAX_PLAINTEXT_SIZE`)
- Fichier `.crypt` maximal : 10 Mio + 84 octets (`MAX_CRYPT_SIZE`)

## Paramètres cryptographiques associés

Ces valeurs font partie intégrante du format (certaines sont fixes, d’autres stockées) :

| Paramètre                 | Valeur                          | Commentaire                          |
|---------------------------|---------------------------------|--------------------------------------|
| Algorithme de dérivation  | Argon2id                        | Via OpenSSL `EVP_KDF`                |
| Time cost (`t`)           | 3                               | Fixe                                 |
| Parallelism (`p`)         | 1                               | Fixe                                 |
| Memory cost (`m`)         | `mem_kib` (stocké dans l’AAD)   | 4 096 ≤ m ≤ 1 048 576 KiB            |
| Algorithme de chiffrement | AES-256-GCM                     | Clé 32 octets                        |
| Longueur de clé dérivée   | 32 octets                       |                                      |

Le logiciel calcule par défaut `mem_kib` = 25 % de la RAM disponible (borné entre 4 Mio et 1 Gio, défaut 16 Mio en cas d’échec).

## Justification des paramètres

Le couple (t=3, p=1) ne reprend pas telle quelle une configuration unique d'une norme ; il combine deux choix indépendants adaptés à un usage desktop mono-utilisateur :

- **t=3** reprend le nombre de passes de l'option « mémoire limitée » de la RFC 9106 (qui l'associe à p=4 et m=64 Mio), ici combiné à une mémoire dynamique nettement supérieure (jusqu'à 1 Gio) plutôt qu'à du parallélisme.
- **p=1** reprend le degré de parallélisme recommandé par l'OWASP Password Storage Cheat Sheet : une seule voie de calcul, cohérente avec un programme qui traite une opération à la fois sur la machine de l'utilisateur.
- Ce choix privilégie la mémoire sur le parallélisme : une mémoire élevée est coûteuse à paralléliser à bas coût pour un attaquant, contrairement au calcul pur qu'un matériel dédié (GPU/ASIC) accélère plus facilement.
- Le sel de 32 octets utilisé ici est le double des 16 octets recommandés par la RFC 9106 pour cet usage, à coût quasi nul.

## Validation lors du déchiffrement

Le programme effectue les contrôles suivants (dans l’ordre) :

1. Taille du fichier ≥ 84 octets
2. Version lue dans l’AAD == 370
3. `mem_kib` ∈ [4 096 ; 1 048 576]
4. Cohérence : `taille_fichier == 84 + longueur_annoncée_dans_l’AAD`
5. Authentification AES-GCM (vérification du Tag + AAD)

Tout échec entraîne le rejet du fichier (aucun plaintext partiel n’est retourné).

## Compatibilité

- Le numéro **370** est la version du **format**, pas celle du programme.
- Le format est resté stable de V37 à V38.0.7 inclus.
- Une version V38 peut lire et écrire les fichiers créés par V37 (et réciproquement).
- Les fichiers antérieurs à V37 nécessitent Cryptage V36.1.

## Ce qui n’est PAS stocké dans le format

- Le mot de passe
- La clé AES dérivée
- Le nom du fichier d’origine
- L’extension d’origine (JPG/PNG/BMP)

La détection du type d’image au déchiffrement se fait par signature binaire des données déchiffrées, pas par un champ du format.

> Note historique : des constantes `EXT_JPG`, `EXT_PNG`, `EXT_BMP` existent encore dans le header, mais le mécanisme d’extension dans la zone réservée de l’AAD a été retiré en V37.2. La zone est désormais purement réservée (zéros).

## Exemple (début de fichier)

```
Offset  Hexadécimal (extrait)                  Signification
------  ------------------------------------   ---------------------------
0000    72 01 00 00                            Version = 370 (little-endian)
0004    00 00 00 00 00 00 00 00 00 00 00 00   Zone réservée (12 octets à 0)
0010    xx xx xx xx                            Longueur plaintext
0014    yy yy yy yy                            mem_kib
0018    ... (32 octets)                        Salt
0038    ... (12 octets)                        Nonce
0044    ... (16 octets)                        Tag GCM
0054    ...                                    Ciphertext
```

## Référence code source

- Définition du format et constantes : [`Cryptage.h`](https://github.com/BernardBourbaki/Cryptage/blob/main/Cryptage.h) (`AAD_LEN`, `SALT_LEN`, `NONCE_LEN`, `TAG_LEN`, `CURRENT_VERSION`, `MIN_ENCRYPTED_SIZE`, etc.)
- Écriture / lecture : `encrypt_data()` et `decrypt_data()` dans `Cryptage_Core.c`
```