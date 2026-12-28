# Enterprise HomeLab

Laboratoire personnel de systèmes, réseaux et cybersécurité, réalisé en parallèle de ma formation TRSVC à l'ENI.

## Le projet

Ma petite PME fictive d'une trentaine de personnes ! Un espace d'application, de pratique et d'expérimentations en tout genre.

**[HQ-V02 · Les quatre plans de câblage](entreprise/architecture/hq-v02/README.md)** — La maquette compte désormais 28 postes, un laboratoire de formation et un atelier industriel simulé.

## Mission 001 - Restructuration du réseau local

Maquette Cisco Packet Tracer.

```mermaid
flowchart TD
    R[Routeur Cisco 2911] ---|Trunk 802.1Q| S[Switch Cisco 2960]
    S --> U[VLAN 10 - Collaborateurs]
    S --> V[VLAN 20 - Serveurs]
    S --> G[VLAN 30 - Visiteurs]
    S -.-> X[VLAN 51 - Ports inutilises]
```

### Fonctionnalités mises en œuvre

- Segmentation par VLAN
- Routage inter-VLAN
- Attribution dynamique des adresses IP
- Filtrage des accès par ACL
- Désactivation et isolation des ports inutilises

### Documentation

- [Fiche de mission](entreprise/missions/001-segmentation.md)
- [Plan d'adressage](entreprise/architecture/plan-adressage.md)
- [Configurations Cisco](entreprise/configurations/)
- [Tests de validation](entreprise/tests/validation.md)
- [Maquette Packet Tracer](entreprise/packet-tracer/)

### Accès à la maquette

Les accès de démonstration sont réservés à la simulation dans Packet Tracer.

### Limites actuelles

Infrastructure simulée, sans connexion Internet ni validation
de charge en environnement réel.

## Mission 002 - Infrastructure virtualisée

Mise en place d'un serveur de fichiers Debian et d'un premier poste Windows 11 Pro sur un réseau privé VMware.

- Partage de fichiers authentifié.
- Gestion des permissions et contrôle des accès.
- Tests de connexion, de lecture, d'écriture et de refus d'accès.

### Documentation

- [Fiche de mission](entreprise/missions/002-partage-fichiers.md)
- [Architecture virtualisée](entreprise/architecture/virtualisation.md)
- [Tests de validation](entreprise/tests/validation-samba.md)


## Explorations personnelles

Quelques projets d'expérimentation :

- Git et gestion des versions
- Ansible
- Collaboration Windows/Linux
- Wi-Fi, BYOD et objets connectés
- Intégration des agents IA en entreprise

## Ma démarche

Casser et remonter un maximum de VM. Gagner en pratique.

Assistance IA pour certaines configurations et la documentation, ainsi que pour générer des bugs et des scénarios de panne.
