---
title: "Le routage dynamique OSPF - Solution"
description: "Solution du challenge de propagation d'une route statique par défaut avec OSPFv2."
show_toc: true
parent: "Le routage dynamique OSPF"
---

⭐ Sur R2, il faut ajouter une carte réseau `GigabitEthernet`. Elle se nomme `G3/0`.

⭐ Ensuite, il faut configurer une adresse IPv4 et un masque, puis activer administrativement l'interface. J'ai choisi l'adresse `10.10.10.1/30`.

⭐ Déploiement d'une machine Server dans la maquette, configuration IPv4 statique en `10.10.10.2/30` et définition de la gateway `10.10.10.1`.

⭐ Je relie le Serveur et l'interface G3/0 du routeur à l'aide d'un câble croisé.

⭐ Puis je repasse à la configuration de R2 :

```text
R2(config)# ip route 0.0.0.0 0.0.0.0 g3/0
R2(config)# router ospf 10
R2(config-router)# default-information originate
```

⭐ Vérification de la table de routage de R2 :

```text
R2# sh ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
* - candidate default, U - per-user static route, o - ODR
P - periodic downloaded static route

Gateway of last resort is 0.0.0.0 to network 0.0.0.0

    10.0.0.0/30 is subnetted, 1 subnets
C     10.10.10.0 is directly connected, GigabitEthernet3/0
    172.16.0.0/30 is subnetted, 3 subnets
C     172.16.0.0 is directly connected, GigabitEthernet1/0
C     172.16.0.4 is directly connected, GigabitEthernet0/0
O     172.16.0.8 [110/2] via 172.16.0.6, 01:00:26, GigabitEthernet0/0
                 [110/2] via 172.16.0.1, 01:00:26, GigabitEthernet1/0
O   192.168.1.0/24 [110/2] via 172.16.0.1, 01:10:01, GigabitEthernet1/0
C   192.168.2.0/24 is directly connected, GigabitEthernet2/0
O   192.168.3.0/24 [110/2] via 172.16.0.6, 01:10:01, GigabitEthernet0/0
S*   0.0.0.0/0 is directly connected, GigabitEthernet3/0
```

⭐ Après convergence, vérification de la table de routage de R1 :

```text
R1# sh ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
* - candidate default, U - per-user static route, o - ODR
P - periodic downloaded static route

Gateway of last resort is 172.16.0.2 to network 0.0.0.0

      10.0.0.0/30 is subnetted, 1 subnets
O IA    10.10.10.0 [110/2] via 172.16.0.2, 01:00:19, GigabitEthernet0/0
      172.16.0.0/30 is subnetted, 3 subnets
C       172.16.0.0 is directly connected, GigabitEthernet0/0
O       172.16.0.4 [110/2] via 172.16.0.10, 01:03:50, GigabitEthernet1/0
                   [110/2] via 172.16.0.2, 01:03:50, GigabitEthernet0/0
C       172.16.0.8 is directly connected, GigabitEthernet1/0
C     192.168.1.0/24 is directly connected, GigabitEthernet2/0
O     192.168.2.0/24 [110/2] via 172.16.0.2, 01:13:35, GigabitEthernet0/0
O     192.168.3.0/24 [110/2] via 172.16.0.10, 03:57:46, GigabitEthernet1/0
O*E2  0.0.0.0/0 [110/1] via 172.16.0.2, 00:58:04, GigabitEthernet0/0
```

La table de routage de R1 contient bien une route statique par défaut, que R2 lui a transmise à l'aide du protocole OSPFv2.
{:.alert-info}

⭐ Vérification de la connectivité entre PC1 et le Serveur :

```text
C:\>ping 10.10.10.2

Pinging 10.10.10.2 with 32 bytes of data:

Reply from 10.10.10.2: bytes=32 time<1ms TTL=126
Reply from 10.10.10.2: bytes=32 time<1ms TTL=126
Reply from 10.10.10.2: bytes=32 time<1ms TTL=126
Reply from 10.10.10.2: bytes=32 time<1ms TTL=126

Ping statistics for 10.10.10.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

Tout est fonctionnel, le challenge est réussi ! 🎉
