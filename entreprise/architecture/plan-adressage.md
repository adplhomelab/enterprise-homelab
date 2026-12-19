# Plan d'adressage

| VLAN | Usage | Reseau | Passerelle |
|---|---|---|---|
| 10 | Collaborateurs | 10.10.10.0/24 | 10.10.10.254 |
| 20 | Serveurs | 10.10.20.0/24 | 10.10.20.254 |
| 30 | Visiteurs | 10.10.30.0/24 | 10.10.30.254 |
| 51 | Ports inutilises | Aucun | Aucune |

Le serveur SRV-01 utilise l'adresse 10.10.20.10.

Convention retenue : derniere adresse utilisable comme passerelle.
