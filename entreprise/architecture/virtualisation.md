# Infrastructure virtualisée

## Architecture actuelle

```mermaid
flowchart TD
    NAT[VMware NAT - Administration et Internet]
    SRV[HQ-SRV-01 - Debian 13]
    PC[HQ-PC-01 - Windows 11 Pro]
    LAN[HQ-LAN - 10.10.40.0/24]

    NAT --- SRV
    NAT --- PC
    SRV --- LAN
    PC --- LAN
```

| Machine | Système | Fonction | Adresse interne |
|---|---|---|---|
| HQ-SRV-01 | Debian 13 | Serveur de fichiers | 10.10.40.10/24 |
| HQ-PC-01 | Windows 11 Pro | Poste collaborateur | 10.10.40.20/24 |

Chaque VM dispose de deux interfaces réseau :
- Une interface NAT pour l'administration et les mises à jour.
- Une interface sur le segment privé HQ-LAN.

Le réseau interne utilise des adresses statiques, sans passerelle propre.

Cette infrastructure VMware est distincte de la maquette Cisco Packet Tracer.
Leur intégration dans une architecture commune constitue une piste d'évolution.
