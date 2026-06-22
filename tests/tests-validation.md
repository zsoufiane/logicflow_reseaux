# Tests de validation — LogicFlow Solutions Réseau RIPv2

> 10 tests à exécuter dans l'ordre après déploiement complet.  
> Objectif : valider la chaîne complète DHCP → LAN → WAN → RIPv2 → inter-sites.

---

## Tests sur R1-Pantin

### Test 01 — État des interfaces R1

```
R1-Pantin# show ip interface brief
```

Résultat attendu :
```
Interface          IP-Address      OK? Method  Status   Protocol
FastEthernet0/0    192.168.10.1    YES manual  up       up
Serial0/0          192.168.10.97   YES manual  up       up
```

---

### Test 02 — Table de routage R1 (routes RIP apprises)

```
R1-Pantin# show ip route
```

Résultat attendu :
```
C    192.168.10.0/26  is directly connected, FastEthernet0/0
C    192.168.10.96/30 is directly connected, Serial0/0
R    192.168.10.64/27 [120/1] via 192.168.10.98, 00:00:xx, Serial0/0
```

> `R` = appris via RIP | `120` = distance administrative RIP | `1` = 1 saut

---

### Test 03 — Ping WAN R1 → R2

```
R1-Pantin# ping 192.168.10.98
```

Résultat attendu :
```
!!!!!
Success rate is 100 percent (5/5)
```

---

### Test 04 — Base de données RIP

```
R1-Pantin# show ip rip database
```

Résultat attendu : les 3 réseaux listés (192.168.10.0/26 / .64/27 / .96/30)

---

### Test 05 — Baux DHCP actifs

```
R1-Pantin# show ip dhcp binding
```

Résultat attendu : liste des IPs attribuées aux PC du LAN Pantin (plage .11 à .62)

---

## Tests sur R2-Paris

### Test 06 — État des interfaces R2

```
R2-Paris# show ip interface brief
```

Résultat attendu :
```
FastEthernet0/0    192.168.10.65   YES manual  up       up
Serial0/0          192.168.10.98   YES manual  up       up
```

---

### Test 07 — Table de routage R2 (routes RIP apprises)

```
R2-Paris# show ip route
```

Résultat attendu :
```
R    192.168.10.0/26  [120/1] via 192.168.10.97, 00:00:xx, Serial0/0
C    192.168.10.64/27 is directly connected, FastEthernet0/0
C    192.168.10.96/30 is directly connected, Serial0/0
```

---

## Tests depuis les postes clients

### Test 08 — Attribution DHCP PC5 (Pantin)

Dans Packet Tracer : PC5 > Desktop > IP Configuration > DHCP

Résultat attendu :
```
IP Address   : 192.168.10.11 → .62
Subnet Mask  : 255.255.255.192
Gateway      : 192.168.10.1
DNS          : 8.8.8.8
```

---

### Test 09 — Attribution DHCP PC6 (Paris)

Résultat attendu :
```
IP Address   : 192.168.10.71 → .94
Subnet Mask  : 255.255.255.224
Gateway      : 192.168.10.65
DNS          : 8.8.8.8
```

---

### Test 10 — Ping inter-sites PC5 → PC6 ⭐

```
PC5> ping [IP de PC6]
```

Résultat attendu :
```
Reply from 192.168.10.7x: bytes=32 time<1ms TTL=126
Reply from 192.168.10.7x: bytes=32 time<1ms TTL=126
Reply from 192.168.10.7x: bytes=32 time<1ms TTL=126
Reply from 192.168.10.7x: bytes=32 time<1ms TTL=126

Ping statistics: Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

> TTL=126 confirme le chemin : PC5 → R1 → R2 → PC6 (valeur initiale 128 − 2 sauts)

---

## Récapitulatif

| N° | Test | Commande | Statut |
|----|------|----------|--------|
| 01 | Interfaces R1 actives | `show ip interface brief` (R1) | ☐ |
| 02 | Route RIP apprise sur R1 | `show ip route` (R1) | ☐ |
| 03 | Ping WAN R1→R2 | `ping 192.168.10.98` (R1) | ☐ |
| 04 | Base de données RIP R1 | `show ip rip database` (R1) | ☐ |
| 05 | Baux DHCP Pantin | `show ip dhcp binding` (R1) | ☐ |
| 06 | Interfaces R2 actives | `show ip interface brief` (R2) | ☐ |
| 07 | Route RIP apprise sur R2 | `show ip route` (R2) | ☐ |
| 08 | DHCP PC5 Pantin | `ipconfig` (PC5) | ☐ |
| 09 | DHCP PC6 Paris | `ipconfig` (PC6) | ☐ |
| 10 | Ping inter-sites PC5↔PC6 | `ping [IP PC6]` (PC5) | ☐ |
