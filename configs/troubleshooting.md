# Dépannage — Problèmes fréquents RIPv2 / DHCP / Cisco IOS

---

## Interface en `down/down`

**Symptôme** : `show ip interface brief` affiche `down/down` sur Fa0/0 ou Se0/0

**Causes et solutions** :
- Câble mal branché → vérifier le câblage dans Packet Tracer (triangles verts requis)
- Interface non activée → ajouter `no shutdown` sur l'interface concernée
- Câble série mal orienté → R1 doit avoir la flèche d'horloge (DCE), R2 est DTE

```
! Vérification rapide
show ip interface brief

! Correction
interface FastEthernet0/0
 no shutdown
```

---

## `clock rate` refusé sur R2

**Symptôme** : `% Invalid input detected` lors de la saisie de `clock rate` sur R2

**Cause** : R2 est côté DTE, pas DCE. `clock rate` s'applique **uniquement sur le DCE** (R1-Pantin).

**Solution** : supprimer la commande de R2, ne l'appliquer que sur R1.

---

## RIPv2 ne propage pas les routes VLSM

**Symptôme** : `show ip route` ne montre pas la route `R 192.168.10.64/27` sur R1

**Cause** : `no auto-summary` manquant → RIPv2 agrège les sous-réseaux en classe C

**Solution** :
```
router rip
 no auto-summary
```

**Vérification** :
```
show ip protocols
! Doit afficher : Automatic network summarization is not in effect
```

---

## PC ne reçoit pas d'adresse DHCP

**Symptôme** : PC5 ou PC6 reste avec `0.0.0.0` après sélection DHCP

**Causes et solutions** :

1. Interface routeur en `down` → `show ip interface brief`, corriger avec `no shutdown`
2. Pool DHCP mal configuré → vérifier `show ip dhcp pool`
3. Exclusion trop large → vérifier que la plage `.11→.62` (Pantin) ou `.71→.94` (Paris) est disponible
4. Câblage Switch→Router incorrect → utiliser un câble droit (Straight-Through), pas croisé

```
! Diagnostic DHCP
show ip dhcp pool
show ip dhcp binding
show ip dhcp conflict
```

---

## Ping inter-sites échoue malgré routes présentes

**Symptôme** : `show ip route` montre la route RIP mais le ping PC5 → PC6 échoue

**Causes et solutions** :

1. PC n'a pas de passerelle → vérifier que le DHCP envoie bien `default-router`
2. Route RIP pas encore convergée → attendre 30 secondes (timer RIP = 30s), relancer le ping
3. `passive-interface` mal placé → ne doit être que sur `FastEthernet0/0`, pas sur `Serial0/0`

```
! Vérifier la convergence RIP en temps réel
debug ip rip
! (désactiver après avec : no debug all)
```

---

## `show ip route` ne s'actualise pas

**Symptôme** : la route RIP n'apparaît pas immédiatement après configuration

**Cause** : RIPv2 envoie des mises à jour toutes les **30 secondes** (timer par défaut)

**Solution** : attendre la convergence (30–90 secondes) puis relancer `show ip route`

```
! Voir les timers RIP
show ip protocols
! Update: 30s | Invalid: 180s | Holddown: 180s | Flush: 240s
```

---

## Commandes de diagnostic rapide

```
! État général
show ip interface brief
show ip route
show ip protocols
show running-config

! RIP
show ip rip database
debug ip rip
no debug all

! DHCP
show ip dhcp binding
show ip dhcp pool
show ip dhcp conflict
clear ip dhcp binding *

! Connectivité
ping 192.168.10.98            ! WAN R1→R2
traceroute [adresse]          ! Chemin hop par hop
ping [adresse] repeat 10      ! Ping étendu 10 paquets
```
