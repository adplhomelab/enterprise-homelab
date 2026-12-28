# HQ-V02 · Du réseau initial aux quatre zones de la PME

[Retour au projet](../../../README.md) · Cisco Packet Tracer · 28 décembre 2026

J’ai repris la maquette de la première mission pour y installer **28 postes de travail**. Les bureaux occupent deux niveaux, la salle de formation est sous les combles et l’atelier dispose de sa propre baie. L’objectif de cette étape est de pouvoir suivre une liaison depuis le bureau d’un utilisateur jusqu’au local technique.

| Zone | Postes | Serveurs | Équipements réseau |
| --- | ---: | ---: | --- |
| [Rez-de-chaussée](#rez-de-chaussée) | 10 | 0 | 1 commutateur |
| [Premier étage](#premier-étage) | 12 | 3 | 1 commutateur d’accès, 1 commutateur multicouche et 1 routeur |
| [Combles](#combles) | 3 | 1 | 2 commutateurs et 1 routeur |
| [Atelier](#atelier) | 3 | 1 | 1 commutateur et 1 routeur |

## Deux vérifications avant la mise en service

**Un poste change d’étage.** Le poste invité a rejoint la salle de réunion du rez-de-chaussée. Son ancien port était configuré dans le VLAN invité. Je dois retrouver son nouveau port sur le commutateur du rez-de-chaussée, lui affecter le bon VLAN puis tester les restrictions d’accès.

**Un câble est branché, mais le lien reste inactif.** Sur le commutateur historique, les ports Fa0/5 à Fa0/24 sont encore désactivés dans le VLAN de réserve. Plusieurs desservent désormais des postes et des serveurs. Je dois relever les extrémités, configurer chaque port selon sa fonction et laisser les ports libres désactivés.

Les captures montrent l’avancement du câblage physique. La validation des trunks, du DHCP et du filtrage inter-VLAN reste à faire.

## Rez-de-chaussée

Les équipes de direction, de vente et d’administration partagent un commutateur d’accès. Le câble violet permet de suivre le poste invité depuis la salle de réunion.

![Plan du rez-de-chaussée avec dix postes et le départ du câble invité vers la baie de direction](rdc.webp)

## Premier étage

La baie principale dessert le bureau d’études, le développement et le service informatique. J’ai regroupé les câbles par rangée de bureaux pour garder le plan lisible.

![Deux rangées de postes au bureau d’études et cheminements vers le local informatique](etage.webp)

## Combles

Trois postes et un serveur constituent le laboratoire de formation. Les deux commutateurs permettront de tester le transport de plusieurs VLAN entre eux.

![Trois postes de formation reliés à la baie située à droite des archives](combles.webp)

## Atelier

Trois postes couvrent l’assemblage, les essais et la maintenance. Une carte SBC est raccordée à deux voyants. Un microcontrôleur est relié aux deux moteurs, au ventilateur et à la sonde de température. Les essais de commande et de supervision restent à réaliser.

![Atelier avec les trois postes, les deux cartes programmables et les six composants raccordés](atelier.webp)
