# Cryptage

Programme de chiffrement de fichiers open source pour Windows, en AES-256-GCM avec dérivation de clé Argon2id.

## Pages du wiki

- [[Protocole audit multi-IA]] — méthodologie d'audit du code par un panel de plusieurs IA : son évolution, ses résultats connus, et pourquoi elle s'est arrêtée à la version 3.8.5.

- [[Architecture]] — organisation des fichiers sources, modèle de threads, état partagé.

- [[CI et outils statiques]] — tests automatisés, cppcheck et CodeQL : ce qui bloque le build et ce qui ne fait que remonter des alertes.

- [[Format du fichier crypt]] — structure binaire du `.crypt` (AAD, sel, nonce, tag, ciphertext), détail du contenu de l'AAD.

- [[Changelog]] — historique détaillé des versions, de la V37 à la V38.0.8.