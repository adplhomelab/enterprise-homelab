# Enterprise HomeLab

Laboratoire personnel de systemes, reseaux et cybersecurite,
realise en parallele de ma formation TRSVC a l'ENI.

## Le projet

Simulation de l'evolution du systeme d'information d'une PME
fictive de 30 collaborateurs, completee par des explorations
techniques personnelles.

## Mission 001 - Restructuration du reseau local

Maquette Cisco Packet Tracer.

```mermaid
flowchart TD
    R[Routeur Cisco 2911] ---|Trunk 802.1Q| S[Switch Cisco 2960]
    S --> U[VLAN 10 - Collaborateurs]
    S --> V[VLAN 20 - Serveurs]
    S --> G[VLAN 30 - Visiteurs]
    S -.-> X[VLAN 51 - Ports inutilises]
```

### Fonctionnalites mises en oeuvre

- Segmentation par VLAN
- Routage inter-VLAN
- Attribution dynamique des adresses IP
- Filtrage des acces par ACL
- Desactivation et isolation des ports inutilises

### Documentation

- [Fiche de mission](entreprise/missions/001-segmentation.md)
- [Plan d'adressage](entreprise/architecture/plan-adressage.md)
- [Configurations Cisco](entreprise/configurations/)
- [Tests de validation](entreprise/tests/validation.md)
- [Maquette Packet Tracer](entreprise/packet-tracer/)

### Limites actuelles

Infrastructure simulee, sans connexion Internet ni validation
de charge en environnement reel.

## Explorations personnelles

- Git et gestion des versions
- Ansible
- Collaboration Windows/Linux
- Wi-Fi, BYOD et objets connectes
- Integration des agents IA en entreprise

## Demarche

Concevoir, implementer, tester, depanner et documenter.
Assistance IA utilisee pour certaines configurations et
la documentation, avec une progression vers l'autonomie.
