# Référence rapide — Commandes Cisco IOS

> Toutes les commandes utiles pour le déploiement et le diagnostic de l'infrastructure RIPv2 LogicFlow Solutions.

---

## Diagnostic général

```
show ip interface brief          ! État résumé de toutes les interfaces (IP / status)
show ip route                    ! Table de routage complète (C=connecté, R=RIP, S=statique)
show ip protocols                ! Protocoles de routage actifs + timers
show running-config              ! Configuration active en RAM
show startup-config              ! Configuration sauvegardée en NVRAM
show version                     ! Version IOS + uptime + mémoire
```

---

## Interfaces

```
interface FastEthernet0/0
 ip address [IP] [MASQUE]
 description [texte]
 no shutdown

interface Serial0/0
 ip address [IP] [MASQUE]
 clock rate 64000               ! DCE uniquement (R1-Pantin)
 no shutdown
```

---

## RIPv2

```
router rip
 version 2
 network [réseau_classful]      ! Ex: network 192.168.10.0
 no auto-summary                ! INDISPENSABLE pour VLSM
 passive-interface Fa0/0        ! Stoppe les updates RIP vers le LAN

show ip rip database             ! Base de données RIP
debug ip rip                     ! Mises à jour RIP en temps réel
no debug all                     ! Désactiver tous les debugs
```

---

## DHCP

```
ip dhcp excluded-address [début] [fin]    ! Réserver des adresses fixes

ip dhcp pool [NOM]
 network [réseau] [masque]
 default-router [IP_gateway]
 dns-server [IP1] [IP2]
 domain-name [domaine]
 lease [jours]

show ip dhcp binding             ! Baux actifs (IP ↔ MAC ↔ expiration)
show ip dhcp pool                ! Statistiques (attribué / disponible)
show ip dhcp conflict            ! Conflits détectés
clear ip dhcp binding *          ! Réinitialiser tous les baux
```

---

## Tests de connectivité

```
ping [adresse]                   ! Ping 5 paquets (!!!! = succès)
ping [adresse] repeat 10         ! Ping 10 paquets
ping [adresse] source [int]      ! Ping depuis une interface spécifique
traceroute [adresse]             ! Chemin hop par hop
```

---

## Sauvegarde

```
! Méthode 1 (recommandée)
write memory

! Méthode 2 (équivalente)
copy running-config startup-config
```

---

## Codes de la table de routage

| Code | Signification |
|------|---------------|
| `C` | Directly Connected (interface active) |
| `R` | RIP (route dynamique apprise via RIPv2) |
| `S` | Static (route statique configurée manuellement) |
| `S*` | Static default route (route de dernier recours) |
| `L` | Local (adresse IP propre de l'interface) |

**Exemple** : `R 192.168.10.64/27 [120/1] via 192.168.10.98`
- `120` = distance administrative RIP
- `1` = métrique (1 saut)
- `via 192.168.10.98` = prochain saut (next-hop)

---

## Valeurs de référence RIPv2

| Paramètre | Valeur |
|-----------|--------|
| Distance administrative | 120 |
| Timer de mise à jour | 30 secondes |
| Timer d'invalidation | 180 secondes |
| Timer de purge | 240 secondes |
| Métrique maximale | 15 sauts (16 = inaccessible) |
| Port UDP | 520 |
