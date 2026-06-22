# 🌐 LogicFlow Solutions — Interconnexion Multi-sites RIPv2 + DHCP

> **BTS SIO — Option SISR | Session 2026 | Épreuve E5**  
> Réalisation Professionnelle n°2 — Interconnexion de sites distants et routage dynamique RIPv2  
> Outil de simulation : Cisco Packet Tracer

---

## 📋 Présentation du projet

Déploiement d'une infrastructure réseau **multi-sites** interconnectant les sites de **Pantin (Site A)** et **Paris (Site B)** pour LogicFlow Solutions via un routage dynamique **RIPv2** avec **DHCP centralisé** sur chaque routeur Cisco 2621XM.

---

## 🏗️ Architecture

```
SITE A — PANTIN (SR1: 192.168.10.0/26)          SITE B — PARIS (SR2: 192.168.10.64/27)
┌────────────────────────────┐                   ┌────────────────────────────┐
│  PC1 ─┐                   │                   │                  ┌─ PC6   │
│  PC2 ─┤                   │   WAN /30          │                  ├─ PC7   │
│  PC3 ─┼─ SW-A ─── R1 ─────┼── 192.168.10.96 ──┼─── R2 ──── SW-B ─┤        │
│  PC4 ─┤        Fa0/0 Se0/0│                   │Se0/0 Fa0/0       └─ ...  │
│  PC5 ─┘     .1      .97   │                   │  .98     .65             │
└────────────────────────────┘                   └────────────────────────────┘
           (DCE — clock rate 64000)                          (DTE)
```

---

## 📡 Plan d'adressage VLSM

| Segment | Réseau | Masque | CIDR | Hôtes max |
|---------|--------|--------|------|-----------|
| SR1 — LAN Pantin | 192.168.10.0 | 255.255.255.192 | /26 | 62 |
| SR2 — LAN Paris | 192.168.10.64 | 255.255.255.224 | /27 | 30 |
| SR3 — Lien WAN | 192.168.10.96 | 255.255.255.252 | /30 | 2 |

### Interfaces par équipement

| Équipement | Interface | Adresse IP | Rôle |
|------------|-----------|------------|------|
| R1-Pantin | Fa0/0 | 192.168.10.1/26 | Gateway LAN Pantin |
| R1-Pantin | Se0/0 | 192.168.10.97/30 | WAN (DCE — horloge) |
| R2-Paris | Fa0/0 | 192.168.10.65/27 | Gateway LAN Paris |
| R2-Paris | Se0/0 | 192.168.10.98/30 | WAN (DTE) |
| SW-A | VLAN 1 | 192.168.10.5/26 | Gestion switch Pantin |
| SW-B | VLAN 1 | 192.168.10.68/27 | Gestion switch Paris |
| PC5 | NIC | DHCP (.11→.62) | Poste client Pantin |
| PC6 | NIC | DHCP (.71→.94) | Poste client Paris |

---

## 🗂️ Structure du dépôt

```
logicflow-network-infra/
├── README.md
├── cisco/
│   ├── router1-pantin/
│   │   ├── 01-interfaces.ios
│   │   ├── 02-dhcp.ios
│   │   ├── 03-ripv2.ios
│   │   └── full-config.ios
│   ├── router2-paris/
│   │   ├── 01-interfaces.ios
│   │   ├── 02-dhcp.ios
│   │   ├── 03-ripv2.ios
│   │   └── full-config.ios
│   └── switches/
│       ├── sw-a-pantin.ios
│       └── sw-b-paris.ios
├── configs/
│   ├── plan-adressage-vlsm.md
│   ├── checklist-deploiement.md
│   └── troubleshooting.md
├── tests/
│   └── tests-validation.md
└── docs/
    └── commandes-reference.md
```

---

## 🚀 Ordre de déploiement

```
1. Créer la topologie Packet Tracer (R1, R2, SW-A, SW-B, PCs)
2. Câbler (droit PC↔SW↔R | série DCE/DTE R1↔R2)
3. cisco/router1-pantin/full-config.ios  → R1-Pantin
4. cisco/router2-paris/full-config.ios   → R2-Paris
5. cisco/switches/sw-a-pantin.ios        → SW-A
6. cisco/switches/sw-b-paris.ios         → SW-B
7. Configurer PC5 et PC6 en DHCP
8. Exécuter les tests (tests/tests-validation.md)
```

---

## 🔄 DHCP — Récapitulatif

| Pool | Réseau | Plage distribuée | Exclusions | Passerelle |
|------|--------|-----------------|------------|------------|
| LAN_Pantin | 192.168.10.0/26 | .11 → .62 | .1 → .10 | 192.168.10.1 |
| LAN_Paris | 192.168.10.64/27 | .71 → .94 | .65 → .70 | 192.168.10.65 |

---

## ✅ Résultats des tests

| Test | Commande | Résultat | Statut |
|------|----------|----------|--------|
| Interfaces R1 actives | `show ip interface brief` | Fa0/0 up/up \| Se0/0 up/up | ✅ OK |
| Interfaces R2 actives | `show ip interface brief` | Fa0/0 up/up \| Se0/0 up/up | ✅ OK |
| Connectivité WAN | `ping 192.168.10.98` (R1) | `!!!!!` (5/5) | ✅ OK |
| Route RIP sur R1 | `show ip route` | R 192.168.10.64/27 [120/1] | ✅ OK |
| Route RIP sur R2 | `show ip route` | R 192.168.10.0/26 [120/1] | ✅ OK |
| DHCP PC5 Pantin | `ipconfig` | IP .11–.62, GW .1 | ✅ OK |
| DHCP PC6 Paris | `ipconfig` | IP .71–.94, GW .65 | ✅ OK |
| Ping PC5 → passerelle | `ping 192.168.10.1` | Réponse reçue | ✅ OK |
| Ping PC5 → PC6 (inter-sites) | `ping [IP PC6]` | `!!!!!` TTL=126 | ✅ OK |
| Ping PC6 → PC5 (retour) | `ping [IP PC5]` | `!!!!!` TTL=126 | ✅ OK |

**10/10 tests réussis ✅** — TTL=126 confirme le chemin : PC5 → R1 → R2 → PC6 (2 sauts)

---

## 📚 Compétences BTS SIO SISR mobilisées

| Bloc | Compétence |
|------|-----------|
| B2 | Concevoir une solution d'infrastructure réseau (VLSM, RIPv2) |
| B2 | Installer, tester et déployer une solution réseau (IOS CLI, Packet Tracer) |
| B2 | Exploiter et superviser une infrastructure (show ip route, debug ip rip) |

---

## 👤 Auteur

**Soufiane ZOUGAGH** — N° candidat `2541525519`  
BTS SIO SISR — INGETIS Paris — Session 2026  
Entreprise support : LogicFlow Solutions (fictif)
