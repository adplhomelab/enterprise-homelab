# Mission 002 - Partage de fichiers

## Besoin

Mettre à disposition des collaborateurs un espace de stockage partagé
sur le réseau de l'entreprise.

## Solution mise en place

- Serveur Samba sur Debian 13.
- Accès depuis un poste Windows 11 Pro.
- Partage authentifié avec gestion des droits par groupe.
- Lecture et écriture réservées aux collaborateurs.
- Accès refusé aux visiteurs.
- Service SMB limité au réseau interne et à la boucle locale.

## État actuel

Le service est fonctionnel et les tests d'accès sont concluants.

Ce socle initial a été préparé avec une assistance IA.
Il constitue un environnement de pratique pour approfondir
l'administration Linux, Windows et les services réseau.

[Résultats des tests](../tests/validation-samba.md)
