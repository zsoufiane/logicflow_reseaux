# Plan d'adressage VLSM — LogicFlow Solutions

> Espace d'adressage : `192.168.10.0/24`  
> Méthode : VLSM (Variable Length Subnet Masking) — allocation par besoin réel

---

## Sous-réseaux

| Segment | Réseau | Masque décimal | CIDR | Hôtes utilisables |
|---------|--------|----------------|------|-------------------|
| SR1 — LAN Pantin (Site A) | 192.168.10.0 | 255.255.255.192 | /26 | 62 hôtes max |
| SR2 — LAN Paris (Site B) | 192.168.10.64 | 255.255.255.224 | /27 | 30 hôtes max |
| SR3 — Lien WAN série | 192.168.10.96 | 255.255.255.252 | /30 | 2 hôtes max |

---

## Détail SR1 — LAN Pantin (/26)

```
Réseau    : 192.168.10.0
Masque    : 255.255.255.192  (/26)
Plage     : 192.168.10.1  → 192.168.10.62
Broadcast : 192.168.10.63

Adresses réservées :
  .1       → Gateway R1-Pantin (Fa0/0)
  .2–.10   → Réservé équipements réseau (exclusion DHCP)
  .5       → IP gestion SW-A

Plage DHCP distribuée :
  .11 → .62 (52 adresses disponibles)
```

---

## Détail SR2 — LAN Paris (/27)

```
Réseau    : 192.168.10.64
Masque    : 255.255.255.224  (/27)
Plage     : 192.168.10.65 → 192.168.10.94
Broadcast : 192.168.10.95

Adresses réservées :
  .65      → Gateway R2-Paris (Fa0/0)
  .66–.70  → Réservé équipements réseau (exclusion DHCP)
  .68      → IP gestion SW-B

Plage DHCP distribuée :
  .71 → .94 (24 adresses disponibles)
```

---

## Détail SR3 — Lien WAN (/30)

```
Réseau    : 192.168.10.96
Masque    : 255.255.255.252  (/30)
Plage     : 192.168.10.97 → 192.168.10.98
Broadcast : 192.168.10.99

  .97  → R1-Pantin Se0/0  (DCE — clock rate 64000)
  .98  → R2-Paris  Se0/0  (DTE)
```

---

## Tableau complet des adresses

| Équipement | Interface | Adresse IP | Masque | Attribution |
|------------|-----------|------------|--------|-------------|
| R1-Pantin | Fa0/0 | 192.168.10.1 | /26 | Fixe |
| R1-Pantin | Se0/0 | 192.168.10.97 | /30 | Fixe |
| R2-Paris | Fa0/0 | 192.168.10.65 | /27 | Fixe |
| R2-Paris | Se0/0 | 192.168.10.98 | /30 | Fixe |
| SW-A Pantin | VLAN 1 | 192.168.10.5 | /26 | Fixe |
| SW-B Paris | VLAN 1 | 192.168.10.68 | /27 | Fixe |
| PC5 (Pantin) | NIC | .11 → .62 | /26 | DHCP |
| PC6 (Paris) | NIC | .71 → .94 | /27 | DHCP |

---

## Justification du VLSM

| Site | Hôtes réels | Sous-réseau choisi | Capacité | Gaspillage |
|------|------------|-------------------|----------|------------|
| Pantin | ~30 postes | /26 | 62 hôtes | Marge pour croissance |
| Paris | ~6 postes | /27 | 30 hôtes | Marge pour développeurs |
| WAN | 2 routeurs | /30 | 2 hôtes | Optimal |

Sans VLSM (tous en /24) : 3 × 254 = 762 adresses allouées  
Avec VLSM : 62 + 30 + 2 = **94 adresses allouées** — économie de 87%
