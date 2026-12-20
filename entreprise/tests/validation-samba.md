# Validation du partage de fichiers

Tests réalisés le 20 décembre 2026.

| Test | Résultat observé |
|---|---|
| Communication entre Windows et Debian | Réussie |
| Accès SSH au serveur | Réussi |
| Accès TCP/445 via HQ-LAN | Réussi |
| Accès TCP/445 via NAT depuis le poste Windows | Non accessible |
| Connexion du collaborateur | Réussie |
| Création et lecture d'un fichier depuis Windows | Réussies |
| Vérification des permissions Linux | Conforme |
| Accès du visiteur depuis Windows | Refusé - erreur 5 |
| Accès du visiteur via smbclient | NT_STATUS_ACCESS_DENIED |

Protocole négocié : SMB 3.1.1.

## Améliorations à étudier

- Vérification de la persistance après redémarrage du serveur.
- Chiffrement SMB et vérification de la signature.
- Gestion centralisée des identités.
- Sauvegarde des données partagées.
