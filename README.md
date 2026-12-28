# Enterprise HomeLab

Laboratoire personnel de systèmes, réseaux et cybersécurité, réalisé en parallèle de ma formation TRSVC à l'ENI.

## Le réseau de la PME · HQ-V02

J’ai installé les 28 postes d’une PME fictive sur quatre zones dans Cisco Packet Tracer. Le local informatique du premier étage regroupe les trois serveurs du siège et le commutateur qui relie les bureaux, la salle de formation et l’atelier.

[![Schéma HQ-V02. Le commutateur multicouche du R+1 dessert les deux étages de bureaux, le laboratoire des combles et l’atelier industriel.](entreprise/architecture/hq-v02/architecture.svg)](entreprise/architecture/hq-v02/architecture.svg)

**[Ouvrir les quatre plans de câblage](entreprise/architecture/hq-v02/README.md)** · **[Télécharger HQ-V02.pkt](entreprise/packet-tracer/HQ-V02.pkt?raw=true)** · [Version initiale HQ-V01.pkt](entreprise/packet-tracer/HQ-V01.pkt)

**État de la maquette.** Les équipements sont placés et les câbles tracés. Les ports indiqués sur le schéma suivent le plan prévu. Je dois encore vérifier les liaisons, mettre en service les nouveaux ports et tester l’isolement du poste invité après son déplacement au rez-de-chaussée.

## Mission 001 - Restructuration du réseau local

La première version du réseau s’appuyait sur un routeur et un commutateur. J’y ai mis en place la segmentation qui sert de point de départ à l’extension du siège.

<details>
<summary>Réseau initial · HQ-V01 et ses quatre VLAN</summary>

```mermaid
flowchart TD
    R[Routeur Cisco 2911] ---|Trunk 802.1Q| S[Switch Cisco 2960]
    S --> U[VLAN 10 - Collaborateurs]
    S --> V[VLAN 20 - Serveurs]
    S --> G[VLAN 30 - Visiteurs]
    S -.-> X[VLAN 51 - Ports inutilisés]
```

</details>

### Fonctionnalités mises en œuvre

- Segmentation par VLAN
- Routage inter-VLAN
- Attribution dynamique des adresses IP
- Filtrage des accès par ACL
- Désactivation et isolation des ports inutilisés

### Documentation

- [Fiche de mission](entreprise/missions/001-segmentation.md)
- [Plan d'adressage](entreprise/architecture/plan-adressage.md)
- [Configurations Cisco](entreprise/configurations/)
- [Tests de validation](entreprise/tests/validation.md)
- [Maquette initiale HQ-V01](entreprise/packet-tracer/HQ-V01.pkt)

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
