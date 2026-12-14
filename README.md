---
title: "Le routage dynamique OSPF"
description: "Découvre le fonctionnement du protocole de routage dynamique OSPF et configure OSPFv2 et OSPFv3 sur des routeurs Cisco avec Packet Tracer."
show_toc: true
---

## 😎 Introduction

Le protocole OSPF (Open Shortest Path First) est l'un des protocoles de routage dynamique les plus utilisés dans les infrastructures réseau modernes.  
Grâce à son approche basée sur l'état des liens, il permet une convergence rapide et une gestion efficace des routes dans des environnements complexes.

Cette ressource te guidera à travers les concepts fondamentaux d'OSPF, ses avantages, son fonctionnement, ainsi que sa mise en œuvre dans une maquette pratique utilisant le logiciel Packet Tracer.

L'objectif principal est de t'aider à comprendre les bases de ce protocole et de te donner les compétences nécessaires pour déployer ce protocole dans ton infrastructure d'entreprise.

![](images/ospf-illustration.webp)

## 🎯 Objectifs

- ✅ Expliquer le fonctionnement du protocole OSPF et son rôle dans le routage dynamique
- ✅ Configurer OSPF dans un réseau IPv4 et IPv6 sur des routeurs Cisco
- ✅ Identifier les étapes de convergence dans un environnement OSPF et vérifier la connectivité à l'aide des commandes appropriées
- ✅ Appliquer les bonnes pratiques pour optimiser le routage et minimiser les risques de surcharge ou de points de défaillance uniques

## 👉 Pré-requis

Avant de réaliser cette ressource, assure-toi que tu maîtrises les principes fondamentaux du routage, en ayant validé la ressource suivante :

[Voir la ressource "Le routage - Concepts fondamentaux et routage statique"](https://simplonco.github.io/infra-le-routage-concepts-fondamentaux-et-routage-statique/)

Tu as aussi besoin d'un ordinateur sous Windows, macOS ou Linux sur lequel est installé Packet Tracer.  
À l'aide de Packet Tracer, tu pourras mettre en œuvre les configurations abordées dans cette ressource.

---

## 📢 Le routage dynamique

Dans la ressource [Le routage - Concepts fondamentaux et routage statique](https://simplonco.github.io/infra-le-routage-concepts-fondamentaux-et-routage-statique/), nous avons posé les bases du routage et mis en place du routage statique en indiquant manuellement dans la table de routage des routeurs, comment joindre tel ou tel réseau.

Nous avons vu les avantages et les inconvénients de déployer ce type de routage et appris qu'il existe un moyen d'automatiser le peuplement de ces tables de routage à l'aide d'un protocole de routage dynamique.

## ❓ C'est quoi un protocole de routage ?

Un **protocole de routage** est un ensemble de **processus**, **d'algorithmes** et de **messages** qui sont utilisés pour échanger des informations de routage et **construire la table de routage** en y indiquant les **meilleurs chemins** choisis par le protocole.

Les protocoles de routages permettent de simplifier :

- La découverte des réseaux distants
- L'actualisation des informations de routage en cas de modification de topologie
- Le choix du meilleur chemin vers les réseaux de destination
- La capacité de s'adapter et à trouver un nouveau meilleur chemin si le chemin actuel n'est plus disponible

Les protocoles de routage permettent aux routeurs de partager de manière dynamique des informations sur les réseaux distants et d'ajouter automatiquement ces informations à leurs propres tables de routage.

Par rapport au routage statique, les protocoles de routage dynamique requièrent une charge administrative moindre. Toutefois, l'utilisation de protocoles de routage dynamique implique qu'une partie des ressources d'un routeur est dédiée au fonctionnement du protocole (processeur, bande passante du lien réseau...).

### Temps de convergence

Donc les routeurs qui participent à ce routage dynamique s'envoient des informations les uns avec les autres, mais doivent calculer chacun de leur côté l'impact des modifications de la topologie sur leurs propres routes.  
Selon le protocole de routage et le nombre de routeurs participants, ces informations peuvent mettre un certain temps à atteindre tous ces routeurs, à calculer les meilleurs chemins, puis à mettre à jour leurs tables de routage.

On appelle ce processus **la convergence**.

Le réseau a convergé lorsque tous les routeurs disposent d'informations complètes et précises sur le réseau entier.

Un réseau n'est pas complètement opérationnel tant qu'il n'a pas convergé. Par conséquent, le temps de convergence doit être bref pour s'adapter aux changements de topologies.

Imagine un protocole de routage qui fonctionne en envoyant ces informations toutes les 10 minutes. Lors d'un changement de topologie, le réseau ne pourra pas converger avant ces 10 minutes, ce qui pose un sérieux problème de disponibilité.  
C'est pourquoi les protocoles de routage s'échangent très régulièrement ces informations, ce qui amène à de la consommation de ressources de bande passante, temps processeur, RAM...

## 📚 Classification des protocoles de routage

### IGP/EGP

Les protocoles de routage dynamique se divisent en 2 grandes familles :

- Les **IGP - Interior Gateway Protocols** : protocoles de routage interne à une entreprise ou un fournisseur d'accès
- Les **EGP - Exterior Gateway Protocols** : protocoles de routage externe, utilisés entre les opérateurs par exemple

Attardons-nous sur ces 2 grandes familles de protocoles de routage interne et externe.

Prenons le cas du réseau Internet.

***De quoi est-il constitué ?***

Il est le résultat de **l'interconnexion de millions de réseaux** clients et opérateurs qui réalisent ainsi une toile mondiale.

Chaque administrateur réseau gère le routage et les configurations dans son entité administrative.  
Le nombre de réseaux IP dans cette entité a une influence directe sur la taille des tables de routage des routeurs. S'il faut une entrée dans chaque table de routage pour chaque réseau IP de destination de la planète, les tables de routages seraient gigantesques !!!

Ces constats amènent donc à rechercher une solution de routage :

- **qui permettent de créer dans un réseau, des zones "privées"**, regroupant un ensemble de réseaux IP et routeurs d’interconnexion associés dont la responsabilité d’exploitation est assurée par une seule et même entité administrative.
- **qui permettent la mise en place d’un macro-routage interzone** au-dessus du routage interne à chaque zone afin de diminuer le nombre de réseaux déclarés et les coûts de routes.
- **qui permettent à une zone de ne déclarer qu’une partie des réseaux la constituant**. Ainsi seuls les réseaux déclarés sont atteignables depuis d’autres zones.

La notion de routage interne et externe permet de répondre à ces objectifs.

Le principe est simple :

- On divise un grand réseau en différentes zones, les **AS** : **A**utonomous **S**ystem. Un AS est constitué de réseaux IP, de réseaux physiques (_LAN ou WAN_) et de routeurs. Il existe des routeurs de bordure qui permettent d’entrer et sortir de l’AS et des routeurs internes à l’AS. **L’ensemble de ces réseaux et routeurs est administré par une même entité** (_un même opérateur, un même client, etc._)
- Au sein de chaque AS on implémente des protocoles de routage qui permettent aux routeurs internes à l’AS et aux routeurs de bordure de l’AS de construire leurs tables de routage. Ces tables, bien sûr, ne connaissent que les réseaux IP internes à l’AS. Ces protocoles sont appelés des **IGP** : **I**nterior **G**ateway **P**rotocol.
- Les routeurs de bordures des différentes AS sont interconnectés entre eux et échangent des informations sur le contenu des AS grâce à un protocole de routage. Ce protocole permet de contrôler parfaitement les informations transmises. Un AS n’aura donc pas forcément connaissance de tous les réseaux existants dans un AS voisin. Ces protocoles de routage sont appelés des **EGP** : **E**xterior **G**ateway **P**rotocol.

![](images/igp-egp-systemes-autonomes.png)

### Les IGP

Comme on peut le voir dans l'image ci-dessous, la famille des IGP se compose de plusieurs types de protocoles de routage dynamique :

![](images/classification-protocoles-igp.png)

#### Protocoles à vecteur de distance

Ce type de protocole se base sur le **nombre de sauts à traverser** (donc de routeurs ou de nœuds) pour atteindre un réseau. Le meilleur chemin sera celui avec le nombre de sauts le plus petit.

Les protocoles [RIP](https://fr.wikipedia.org/wiki/Routing_Information_Protocol) et [EIGRP](https://fr.wikipedia.org/wiki/Enhanced_Interior_Gateway_Routing_Protocol) se basent sur ce processus (_même si EIGRP se base aussi sur d'autres métriques, il est considéré comme un protocole à vecteur de distance_).

#### Protocoles à état de liens

Les protocoles à état de liens permettent à chaque routeur d'avoir **connaissance de la topologie du réseau**, là où les protocoles à vecteur de distance ne connaissent que les prochains sauts pour rejoindre un réseau distant.

Les protocoles à état de liens permettent aussi de prendre en compte la **qualité de la bande passante** pour établir la meilleure route.

Les routeurs collectent l’ensemble des coûts des liens et construisent de leur point de vue l’arbre de tous les chemins possibles. Les meilleures routes sont alors intégrées à la table de routage.

Les protocoles comme [OSPF](https://fr.wikipedia.org/wiki/Open_Shortest_Path_First) et [IS-IS](https://fr.wikipedia.org/wiki/IS-IS) sont des protocoles à état de liens.

#### Avantages/Inconvénients

|               | Protocoles de routage à vecteur de distance      | Protocoles de routage à état de liens                       |
| ------------- | ------------------------------------------------ | ----------------------------------------------------------- |
| Avantages     | Peu gourmand en ressources                       | Connaissance de la topologie du réseau. Convergence rapide. |
| Inconvénients | Pas de connaissance du réseau. Convergence lente | Gourmand en ressources                                      |

> - RIP (v1 et v2) n'est plus utilisé de nos jours.
> - EIGRP est un protocole propriétaire CISCO.
>
> Dans cette ressource, nous allons apprendre à déployer OSPF, qui est le plus utilisé comme protocole de routage IGP.

## 🏆 OSPF

Le protocole **OSPF (Open Shortest Path First)** est un protocole de routage à état de liens.

Il a été développé par [**l’IETF - Internet Engineering Task Force**](https://fr.wikipedia.org/wiki/Internet_Engineering_Task_Force) pour répondre au besoin d’un protocole de routage intérieur (IGP, “Internal Gateway Protocol”) dans la pile des protocoles TCP/IP, non-propriétaire et hautement fonctionnel.

La version actuelle d’OSPFv2 est décrite dans le [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328.html) (1998). Une version 3 est définie dans le [RFC 5340](https://datatracker.ietf.org/doc/html/rfc5340) qui permet l’utilisation de OSPF dans un réseau IPv6 (2008) et même d’embarquer des routes IPv4.

Il utilise le **concept de zone** pour son évolutivité. Sa distance administrative est par défaut de **110**.

Au lieu d’envoyer des mises à jour entières lors d’un changement topologique, OSPF envoie des mises à jour incrémentielles afin d'optimiser la bande passante lors des échanges entre les routeurs OSPF.

### Fonctionnement

Les routeurs OSPF comptent différentes étapes pour identifier leurs voisins, mettre à jour les informations de routage à état de lien et ainsi atteindre un état de convergence.

Le fonctionnement simplifié de OSPF peut se décrire ainsi :

#### ETAPE 1 : Paquets Hello

**Établissement des contiguïtés de voisinage** : les routeurs compatibles OSPF doivent se reconnaître mutuellement sur le réseau avant de pouvoir partager des informations.

Un routeur compatible OSPF envoie des **paquets Hello** à partir des interfaces compatibles OSPF pour déterminer si des voisins (des routeurs OSPF) se trouvent sur ces liens.

Si un voisin est présent, le routeur compatible OSPF tente d'établir une contiguïté de voisinage avec celui-ci.

Les paquets Hello sont transmis à l’adresse de multidiffusion `224.0.0.5` pour IPv4 et `FF02::5` pour IPv6, et sont envoyés toutes les 10 secondes par défaut (convergence rapide).

#### ETAPE 2 : Paquets LSA

Une fois que les contiguïtés ont été établies, les routeurs échangent ensuite des **paquets LSA (Link-State Advertisement)**.

Les LSA contiennent **l'état et le coût de chaque lien connecté directement**.  
Les routeurs transmettent leurs LSA aux voisins contigus.  
Les voisins contigus recevant des LSA les diffusent immédiatement aux autres voisins connectés directement, jusqu'à ce que tous les routeurs de la zone aient tous les LSA de tous les routeurs de la zone OSPF.

#### ETAPE 3 : Table topologique LSDB

Une fois les paquets LSA reçus, les routeurs compatibles OSPF créent la table topologique (LSDB) sur base des paquets LSA reçus. Cette base de données se retrouve alors à stocker toutes les informations relatives à la topologie du réseau.

#### ETAPE 4 : Algorithme SPF

Les routeurs exécutent ensuite l'algorithme SPF. L'algorithme SPF crée l'arborescence SPF.

#### ETAPE 5 : Meilleurs chemins

Les meilleurs chemins sont insérés dans la table de routage de chaque routeur à partir de l'arborescence SPF.

Les décisions de routage sont prises en fonction des entrées de la table de routage.

### Concept de zones

Pour une efficacité et une évolutivité supérieures, le protocole OSPF prend en charge le **routage hiérarchique à l'aide de zones**.

Une zone OSPF est un groupe de routeurs qui partagent les mêmes informations d'état de liens dans leurs **LSDB**.

On peut mettre en œuvre OSPF de deux manières différentes :

- **OSPF à zone unique** : tous les routeurs sont situés dans une zone appelée zone fédératrice (zone 0 dans l'exemple).
- **OSPF multizone** : le protocole OSPF est mis en œuvre à l'aide de plusieurs zones (zone 0, 1 et 2), de façon hiérarchique. Toutes les zones doivent se connecter à la zone de réseau fédérateur (zone 0).

![](images/ospf-zone-unique-et-multizone.png)

Les routeurs reliant les zones sont appelés **routeurs ABR (Area Border Router)**.

Avec le protocole OSPF multizone, OSPF peut **diviser un grand système autonome (AS) en zones plus petites**, pour prendre en charge le **routage hiérarchique**.

Avec le routage hiérarchique, le routage s'effectue toujours entre les zones (routage interzone), alors que la plupart des opérations de routage exigeant beaucoup de temps du processeur, comme le recalcul de la base de données LSDB, sont conservées dans une zone.

### Concept d'élection

Lorsque le protocole OSPF est activé sur une interface de routeur, le routeur doit déterminer s'il existe un autre voisin OSPF sur le lien.

Pour ce faire, le routeur transmet un paquet Hello qui contient son **ID de routeur** à partir de toutes les interfaces compatibles OSPF.  
L'ID de routeur OSPF est utilisé par le processus OSPF pour **identifier de façon unique chaque routeur de la zone OSPF**.  
Un ID de routeur se présente sous la forme d'une **adresse IPv4 (32 bits, même si on utilise OSPFv3 pour IPv6, il s'agit avant tout d'un identifiant)**, et permet d'identifier un routeur spécifique parmi ses homologues OSPF.

Lorsqu'un routeur voisin compatible OSPF reçoit un paquet Hello avec un ID de routeur qui ne figure pas dans sa liste de voisins, le routeur destinataire tente d'établir une **contiguïté** avec le routeur initiateur.

Imagine maintenant une zone contenant une multitude de routeurs, ces routeurs diffusent leurs paquets LSA chaque fois que le protocole OSPF est initialisé, ou lorsqu'une modification topologique se produit.

Cette diffusion peut devenir excessive et entraîner une surcharge.

![](images/contiguites-ospf-surcharge.png)

Le nombre de contiguïtés peut vite devenir exponentiel.
{:.alert-info}

Le calcul est le suivant : `Nombre de contiguïtés = n (n-1)/2`

`n` = nombre de routeurs

Exemple pour 5 routeurs : `5 X (5-1) / 2` = **10 contiguïtés**

La solution à cette surcharge est l’organisation de l’élection d’un **routeur désigné (_designated router_, DR)**.

Ce routeur devient adjacent à tous les autres routeurs dans un segment de Broadcast.  
Tous les autres routeurs sur le même segment envoient leurs informations d’état de lien au DR. **Le DR agit comme porte-parole pour le segment**.

Le DR se chargera de renvoyer les informations d’état de lien à tous les autres routeurs du segment avec l’adresse Multicast `224.0.0.5` ou `FF02::5`.

Malgré tout le bénéfice en efficacité de cette procédure d’élection, il y a un désavantage : le DR sera un point unique de rupture (SPOF).

Un second routeur est aussi élu comme routeur désigné de sauvegarde (_backup designated router_, **BDR**).

Pour être sûr que les DR et BDR voient l’état de lien de tous les routeurs sur le segment, l’adresse Multicast `224.0.0.6` ou `FF02::6` est utilisée pour **TOUS les routeurs désignés (DR et BDR)**.

Les autres routeurs qui ne sont **ni DR ni BDR sont appelés DROther (DRO)**.

![](images/election-dr-bdr-drother.png)

---

## 🔧 Mise en place du protocole OSPFv2

### Mise en place de la maquette

Maintenant que nous comprenons (presque) toute la théorie sur le fonctionnement du protocole OSPF, nous allons le mettre en place sur un ensemble de routeurs à travers la maquette ci-dessous :

![](images/maquette-ospf-packet-tracer.png)

Utilise le logiciel Packet Tracer pour mettre en œuvre, toi aussi, cette partie pratique.

Pour cette maquette, utilise des modèles de routeur **Router-PT-Empty**, et insère 3 cartes réseau de type `PT-ROUTER-NM-1CGE` (2) dans les emplacements vides (3).  
Bien entendu, tu prendras soin d'éteindre le routeur avant manipulation (1) et de le rallumer après manipulation (4).
{:.alert-info}

![](images/router-pt-empty-cartes-reseau.png)

Si tu veux que ta maquette soit fonctionnelle à la fin de la configuration, n'oublie pas de configurer les cartes réseau des différents PC, avec leur adresse de passerelle !! 😛
{:.alert-warning}

### C'est parti

✨ Après avoir configuré l'adressage IPv4 des différentes cartes des routeurs et les avoir allumées administrativement (avec la commande `no shutdown`), active OSPF sur R1 :

```text
R1(config)# router ospf 10
R1(config-router)#
```

OSPFv2 est activé au moyen de la commande de mode de configuration globale `router ospf <process-id>`.

La valeur `process-id` est un nombre compris entre `1` et `65 535` choisi par l'administrateur réseau.

Le `process-id` est le **numéro du processus OSPF** qui est lancé sur le routeur, il lui est propre et n'a rien à voir avec la configuration du routage à proprement parler.

On prendra l’habitude de lancer un seul processus OSPF par protocole (OSPFv2 et OSPFv3).

Il est certainement judicieux de s’entendre sur cette valeur : la valeur `10` par exemple, et de formaliser cela dans ta procédure.

✨ Déclare l'ID de routeur :

```text
R1(config-router)# router-id 1.1.1.1
```

Chaque routeur doit disposer d'un **ID de routeur** pour pouvoir participer à un domaine OSPF.

La valeur `router-id` sert à l'**identification d'un routeur dans la zone OSPF** (il doit donc être unique au sein de la zone), ainsi qu'à la sélection du ***routeur désigné (DR)*** (***le routeur disposant de la plus grande valeur de router-id est élu designated router (DR), le routeur disposant de la seconde valeur la plus grande sera désigné backup designated router (BDR)***).

L'ID de routeur peut être **défini par un administrateur ou attribué automatiquement par le routeur**.

***Mais comment le routeur détermine-t-il l'ID du routeur ?***

Les routeurs Cisco créent l'ID de routeur en fonction de l'un des trois critères ci-dessous, dans l'ordre préférentiel suivant :

- L'ID de routeur est configuré de façon explicite au moyen de la commande du mode de configuration de routeur OSPF `router-id <rid>`. La valeur `<rid>` correspond à toute valeur 32 bits exprimée sous forme d'adresse IPv4. C'est la méthode recommandée pour attribuer un ID de routeur.
- Si l'ID de routeur n'est pas configuré de façon explicite, le routeur choisit l'adresse IPv4 la plus élevée parmi celles des interfaces de bouclage (loopback) configurées. C'est la meilleure solution hormis l'attribution d'un ID de routeur.
- Si aucune interface de bouclage n'est configurée, le routeur choisit l'adresse IPv4 active la plus élevée parmi ses interfaces physiques. C'est la méthode qui est la moins recommandée car il est alors plus difficile pour les administrateurs de distinguer des routeurs spécifiques.

Pour une plus grande maîtrise de l'élection du routeur DR et du routeur BDR, l'administrateur choisit les ID à attribuer aux différents routeurs.
{:.alert-info}

✨ La prochaine commande de configuration du protocole OSPFv2 s'applique en mode de configuration d'interface. Tu vas activer le protocole OSPF sur l'interface, ce qui permet de chercher des Neighbors sur ce réseau et diffusera ce réseau dans la zone OSPF.

D’ailleurs, en parlant de zone, c'est à ce moment-là que nous la spécifions.

Le numéro de zone est simplement un numéro choisi préalablement par l'administrateur.  
Ce numéro de zone **sera identique sur chaque routeur faisant partie de la même zone OSPF**.

Bien qu'il soit possible d'utiliser n'importe quel ID de zone, le fait d'utiliser **0** dans un **protocole OSPF à zone unique constitue une pratique saine**.

Cette convention simplifie les choses si le réseau est modifié par la suite pour prendre en charge le protocole OSPF multizone. On déclarera alors une seconde zone avec l'ID **1** par exemple.

```text
R1(config)# interface g0/0
R1(config-if)# ip ospf 10 area 0
R1(config-if)# exit
R1(config)# interface g1/0
R1(config-if)# ip ospf 10 area 0
R1(config-if)# exit
R1(config)# interface g2/0
R1(config-if)# ip ospf 10 area 0
R1(config-if)# exit
```

✨ Par défaut, les messages OSPF sont acheminés à partir de toutes les interfaces compatibles OSPF. Cependant, ces messages ne doivent réellement être envoyés qu'à partir des **interfaces connectées aux autres routeurs compatibles OSPF**.

Dans notre maquette, l'interface `G2/0` de **R1** est connectée à un switch dans le réseau local, donc il n'y a aucune raison que cette interface envoie des messages Hello afin d'établir une contiguïté OSPF à partir de cette interface.

L'envoi de messages inutiles sur un réseau local a trois effets néfastes sur le réseau :

- **Utilisation inefficace de la bande passante** : la bande passante disponible est monopolisée par le transport de messages inutiles. Les messages sont à diffusion multiple ; par conséquent, les commutateurs acheminent également les messages à partir de tous les ports.
- **Utilisation inefficace des ressources** : tous les périphériques du réseau local doivent traiter le message, voire éventuellement le supprimer.
- **Risques de sécurité accrus** : l'annonce de mises à jour sur un réseau de diffusion constitue un risque de sécurité. Les messages OSPF peuvent être interceptés par un logiciel d'analyse de paquets. Les mises à jour de routage peuvent être modifiées et retournées au routeur avec des métriques fausses qui altèrent la table de routage et provoquent l'acheminement incorrect du trafic.

Il est donc nécessaire d’empêcher la transmission de messages de routage sur les interfaces qui ne sont pas reliées à d’autres routeurs de la même zone OSPF :

```text
R1(config)# router ospf 10
R1(config-router)# passive-interface G2/0
```

Ton routage OSPF est opérationnel sur R1 !

Cette partie de configuration peut te sembler complexe, mais c'est en réalité très simple, une fois que tu as compris ce que fait chaque commande.

Pour résumer cette configuration du routage OSPFv2 sur R1, voici les commandes que tu as effectuées :

```text
R1(config)# router ospf 10
R1(config-router)# router-id 1.1.1.1
R1(config-router)# passive-interface G2/0
R1(config-router)# exit
R1(config)# interface g0/0
R1(config-if)# ip ospf 10 area 0
R1(config-if)# exit
R1(config)# interface g1/0
R1(config-if)# ip ospf 10 area 0
R1(config-if)# exit
R1(config)# interface g2/0
R1(config-if)# ip ospf 10 area 0
R1(config-if)# exit
```

✨ Il s'agit maintenant de réaliser la même chose sur `R2` et `R3` :

```text
R2(config)# router ospf 10
R2(config-router)# router-id 2.2.2.2
R2(config-router)# passive-interface G2/0
R2(config-router)# exit
R2(config)# interface G0/0
R2(config-if)# ip ospf 10 area 0
R2(config-if)# exit
R2(config)# interface G1/0
R2(config-if)# ip ospf 10 area 0
R2(config-if)# exit
R2(config)# interface G2/0
R2(config-if)# ip ospf 10 area 0
R2(config-if)# exit
```

```text
R3(config)# router ospf 10
R3(config-router)# router-id 3.3.3.3
R3(config-router)# passive-interface G2/0
R3(config-router)# exit
R3(config)# interface G0/0
R3(config-if)# ip ospf 10 area 0
R3(config-if)# exit
R3(config)# interface G1/0
R3(config-if)# ip ospf 10 area 0
R3(config-if)# exit
R3(config)# interface G2/0
R3(config-if)# ip ospf 10 area 0
R3(config-if)# exit
```

### Vérification

✨ Pour vérifier que les différents réseaux communiquent entre eux, tu peux tout simplement échanger des requêtes ICMP entre les PC des différents réseaux :

PC1 => PC2 :

```text
C:\> ping 192.168.2.1
Pinging 192.168.2.1 with 32 bytes of data:

Request timed out.
Reply from 192.168.2.1: bytes=32 time<1ms TTL=126
Reply from 192.168.2.1: bytes=32 time<1ms TTL=126
Reply from 192.168.2.1: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.2.1:
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

PC1 => PC3 :

```text
C:\> ping 192.168.3.1
Pinging 192.168.3.1 with 32 bytes of data:

Request timed out.
Reply from 192.168.3.1: bytes=32 time<1ms TTL=126
Reply from 192.168.3.1: bytes=32 time<1ms TTL=126
Reply from 192.168.3.1: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.3.1:
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

PC2 => PC3 :

```text
C:\>ping 192.168.3.1
Pinging 192.168.3.1 with 32 bytes of data:

Reply from 192.168.3.1: bytes=32 time<1ms TTL=126
Reply from 192.168.3.1: bytes=32 time<1ms TTL=126
Reply from 192.168.3.1: bytes=32 time<1ms TTL=126
Reply from 192.168.3.1: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.3.1:
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

✨ Tu peux vérifier ta configuration OSPFv2 avec la commande `show run`, ou encore ajouter un **pipe** à cette commande pour n'afficher que la section qui concerne OSPF, car elle commence par le mot "router" :

```text
R1# sh run | section router
router ospf 10
router-id 1.1.1.1
log-adjacency-changes
passive-interface GigabitEthernet2/0
```

✨ Tu peux aussi vérifier la contiguïté OSPF avec cette commande :

```text
R1# show ip ospf neighbor

Neighbor ID  Pri   State      Dead Time   Address Interface
3.3.3.3         1   FULL/DR   00:00:38    172.16.0.2 GigabitEthernet0/0
2.2.2.2         1   FULL/BDR  00:00:35    172.16.0.10 GigabitEthernet1/0
```

✨ Vérifie les données de configuration OSPF importantes avec la commande :

```text
R1# show ip protocols

Routing Protocol is "ospf 10"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 1.1.1.1
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
  Passive Interface(s):
    GigabitEthernet2/0
  Routing Information Sources:
    Gateway        Distance     Last Update
    1.1.1.1        110          00:06:31
    2.2.2.2        110          00:03:20
    3.3.3.3        110          00:03:20
    Distance: (default is 110)
```

✨ Vérifie la table de routage :

```text
R1# show ip route
...

Gateway of last resort is not set

  172.16.0.0/30 is subnetted, 3 subnets
C   172.16.0.0 is directly connected, GigabitEthernet0/0
O   172.16.0.4 [110/2] via 172.16.0.10, 00:13:12, GigabitEthernet1/0
               [110/2] via 172.16.0.2, 00:13:12, GigabitEthernet0/0

C   172.16.0.8 is directly connected, GigabitEthernet1/0
C 192.168.1.0/24 is directly connected, GigabitEthernet2/0
O 192.168.2.0/24 [110/2] via 172.16.0.2, 00:13:12, GigabitEthernet0/0
O 192.168.3.0/24 [110/2] via 172.16.0.10, 00:13:12, GigabitEthernet1/0
```

✨ Vérifie la BDD OSPF :

```text
R1#show ip ospf database
          OSPF Router with ID (1.1.1.1) (Process ID 10)

            Router Link States (Area 0)

Link ID     ADV Router   Age Seq#       Checksum Link count
1.1.1.1     1.1.1.1      922 0x80000008 0x0010a1 3
2.2.2.2     2.2.2.2      923 0x80000008 0x00f8b6 3
3.3.3.3     3.3.3.3      923 0x80000007 0x00890d 3

            Net Link States (Area 0)
Link ID     ADV Router   Age Seq#       Checksum
172.16.0.2  2.2.2.2      926 0x80000002 0x00befb
172.16.0.6  3.3.3.3      923 0x80000003 0x001947
172.16.0.10  3.3.3.3     923 0x80000004 0x00dc82
```

🎁 **BONUS :**

Si l’IOS du routeur ne le fait pas automatiquement, on peut redistribuer la route statique qui mène vers Internet dans les états de liens OSPF.

Il s'agit alors d'effectuer cette commande sur le routeur qui détient cette information (celui qui est connecté à Internet) :

```text
R1(config)# router ospf 10
R1(config-router)# default-information originate
```

## 🔨 Mise en place du protocole OSPFv3

Les commandes sont très proches en OSPFv2 et OSPFv3.

✨ Après avoir configuré l'adressage IPv6 sur les interfaces des routeurs, puis activé le routage IPv6 à l'aide de la commande `ipv6 unicast-routing`, on peut passer à la configuration d'OSPFv3 :

```text
R1(config)# ipv6 router ospf 10
R1(config-router)# router-id 1.1.1.1
R1(config-router)# passive-interface g2/0
R1(config-router)# default-information originate
R1(config-router)# exit
R1(config)# interface g0/0
R1(config-if)# ipv6 ospf 10 area 0
R1(config-if)# exit
R1(config)# interface g1/0
R1(config-if)# ipv6 ospf 10 area 0
R1(config-if)# exit
R1(config)# interface g2/0
R1(config-if)# ipv6 ospf 10 area 0
R1(config-if)# exit
```

✨ Les commandes de vérification sont elles aussi très similaires à OSPFv2 :

```text
show ipv6 route
show ipv6 ospf
show ipv6 ospf neighbor
show ipv6 ospf database
```

## 🔄 Réinitialisation du processus OSPF

Tu peux être amené à vouloir réinitialiser le processus OSPF.

La commande `clear ip ospf process` avec OSPFv2 et `clear ipv6 ospf process` en OSPFv3 permet de le faire.

Tous les voisins OSPF adjacents (neighbors) seront réinitialisés, ce qui entraîne une **nouvelle convergence du réseau**. Elle efface aussi la base de données OSPF (LSDB) et **redémarre l'échange des LSA entre les routeurs**.

Tu peux utiliser cette commande dans les cas suivants :

- **Modifications de configuration** : après avoir modifié une configuration OSPF, cette commande peut être utilisée pour s'assurer que les modifications sont appliquées immédiatement.
- **Problèmes de voisinage** : si un voisin OSPF ne se connecte pas correctement, une réinitialisation du processus peut résoudre certains problèmes.
- **Dépannage** : pour vérifier si le problème est lié à la convergence ou à des erreurs dans la base de données OSPF.

**Attention** toutefois à l'utilisation de cette commande en production :  
pendant que le processus OSPF redémarre, les routes informées via OSPF seront temporairement retirées de la table de routage, ce qui peut entraîner une interruption de connectivité ;  
sur un réseau étendu, cette commande peut provoquer une charge importante sur les routeurs et les liens pendant la convergence, car de nombreuses mises à jour LSA seront échangées.
{:.alert-warning}

✨ Pour utiliser cette commande :

```text
clear ip ospf process
```

✨ Lors de l'exécution, une confirmation est demandée :

```text
Reset ALL OSPF processes? [no]: yes
```

---

## ☝️ Résumé

Dans cette ressource, tu as exploré les bases du protocole OSPF.

Tu as appris :

- **Les fondamentaux du protocole OSPF :**
  - Sa classification comme protocole à état de liens.
  - Les concepts tels que les zones, les routeurs ABR et l'algorithme SPF.
- **La mise en œuvre pratique :**
  - La configuration d'OSPFv2 dans un réseau IPv4.
  - La configuration d'OSPFv3 dans un réseau IPv6.
- **La vérification et le dépannage :**
  - L'utilisation des commandes de diagnostic telles que `show ip ospf neighbor` et `show ip route`.
  - L'observation des relations de voisinage et des mises à jour des tables de routage.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Qu'est-ce qu'un protocole de routage dynamique comme OSPF permet de faire ?", "options": ["Configurer manuellement chaque itinéraire", "Échanger automatiquement des informations de routage entre routeurs", "Activer le DHCP", "Réduire la taille des paquets IP"], "correct": 1}, {"question": "Quelle commande active OSPF sur un routeur Cisco ?", "options": ["`ip route enable ospf`", "`router ospf <process-id>`", "`ospf enable`", "`interface ospf`"], "correct": 1}, {"question": "Quel type de message OSPF est utilisé pour établir des relations de voisinage ?", "options": ["LSA", "Accusé de réception TCP", "Paquets Hello", "Écho ICMP"], "correct": 2}, {"question": "Qu'est-ce qu'un routeur ABR dans OSPF ?", "options": ["Un routeur qui connecte différentes zones", "Un routeur configuré avec un ID statique", "Un routeur qui ne participe pas à OSPF"], "correct": 0}, {"question": "Quelle est la principale différence entre OSPFv2 et OSPFv3 ?", "options": ["OSPFv3 est propriétaire de Cisco", "OSPFv3 prend en charge IPv6", "OSPFv3 n'utilise pas d'algorithme SPF", "OSPFv3 ne nécessite pas de zones"], "correct": 1}, {"question": "Quel type de réseau OSPF est considéré comme le plus efficace pour limiter les surcharges dans les grands systèmes autonomes ?", "options": ["Réseau à zone unique", "Réseau multizone", "Réseau point à point", "Réseau sans zones"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

**Contexte :** normalement, tu dois avoir configuré ta maquette comme indiqué dans la ressource. Tu vas la modifier un peu, afin d'incorporer la propagation d'une route statique par défaut.

**Objectif :** déclarer une route par défaut sur R2, puis configurer OSPF pour relayer cette route par défaut aux autres routeurs OSPF.

![](images/challenge-maquette-route-par-defaut.png)

**Étapes :**

- Ajoute une carte réseau à R2
- Déploie un serveur
- Relie le serveur à R2
- Configure l'adressage IPv4 du serveur (n'oublie pas d'indiquer sa passerelle par défaut)
- Configure l'adressage IPv4 de R2 sur la nouvelle interface
- Déclare ce nouveau réseau comme la route statique par défaut sur R2
- Configure OSPFv2 sur R2 pour relayer cette information aux autres routeurs de la zone
- Après convergence, vérifie la connectivité entre les PC et le serveur.

### 🧐 Critères d'acceptation

- La connectivité entre les PC et le serveur est opérationnelle.

---

[Voir la solution](solution){:.alert-info}
