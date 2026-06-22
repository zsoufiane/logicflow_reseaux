# Checklist de déploiement — Interconnexion RIPv2 LogicFlow Solutions

> Cocher chaque étape avant de passer à la suivante.

## Topologie Packet Tracer

- [ ] Nouveau projet créé et sauvegardé : `LogicFlow_Reseaux_E5.pkt`
- [ ] R1 (Cisco 2621XM) placé côté Site A — Pantin
- [ ] R2 (Cisco 2621XM) placé côté Site B — Paris
- [ ] SW-A (Cisco 2960) placé côté Pantin
- [ ] SW-B (Cisco 2960) placé côté Paris
- [ ] 5 PCs côté Pantin (PC1 à PC5) + 1 PC côté Paris (PC6)

## Câblage

- [ ] PC1–PC5 → SW-A : câble **droit (Straight-Through)**
- [ ] SW-A → R1 Fa0/0 : câble **droit (Straight-Through)**
- [ ] R1 Se0/0 → R2 Se0/0 : câble **série DCE/DTE** (flèche d'horloge sur R1)
- [ ] R2 Fa0/0 → SW-B : câble **droit (Straight-Through)**
- [ ] PC6 → SW-B : câble **droit (Straight-Through)**

## Router R1-Pantin

- [ ] `hostname R1-Pantin` + `enable secret Cisco2026!`
- [ ] Fa0/0 : `192.168.10.1 255.255.255.192` + `no shutdown`
- [ ] Se0/0 : `192.168.10.97 255.255.255.252` + `clock rate 64000` + `no shutdown`
- [ ] DHCP : exclusions `.1→.10` + pool `LAN_Pantin` (réseau `.0/26`, GW `.1`)
- [ ] RIPv2 : `version 2` + `network 192.168.10.0` + `network 192.168.10.96` + `no auto-summary`
- [ ] `write memory`

  → Config : `cisco/router1-pantin/full-config.ios`

## Router R2-Paris

- [ ] `hostname R2-Paris` + `enable secret Cisco2026!`
- [ ] Fa0/0 : `192.168.10.65 255.255.255.224` + `no shutdown`
- [ ] Se0/0 : `192.168.10.98 255.255.255.252` + `no shutdown` (**PAS de clock rate**)
- [ ] DHCP : exclusions `.65→.70` + pool `LAN_Paris` (réseau `.64/27`, GW `.65`)
- [ ] RIPv2 : `version 2` + `network 192.168.10.64` + `network 192.168.10.96` + `no auto-summary`
- [ ] `write memory`

  → Config : `cisco/router2-paris/full-config.ios`

## Switches

- [ ] SW-A : `hostname SW-A-Pantin` + VLAN 1 `192.168.10.5/26` + GW `192.168.10.1`
- [ ] SW-B : `hostname SW-B-Paris` + VLAN 1 `192.168.10.68/27` + GW `192.168.10.65`
- [ ] `write memory` sur SW-A et SW-B

  → Configs : `cisco/switches/`

## Postes clients

- [ ] PC5 configuré en **DHCP** → obtient IP `.11→.62`, GW `.1`
- [ ] PC6 configuré en **DHCP** → obtient IP `.71→.94`, GW `.65`

## Validation finale

- [ ] `show ip route` R1 : route `R 192.168.10.64/27 [120/1]` présente
- [ ] `show ip route` R2 : route `R 192.168.10.0/26 [120/1]` présente
- [ ] Ping WAN R1 → R2 : `!!!!!`
- [ ] Ping PC5 → PC6 : `!!!!!` (TTL=126)
- [ ] Ping PC6 → PC5 : `!!!!!` (TTL=126)

  → Détail des tests : `tests/tests-validation.md`

---

## ✅ Déploiement validé

Si toutes les cases sont cochées et que le ping inter-sites affiche **0% loss** (TTL=126),  
l'infrastructure réseau multi-sites LogicFlow est opérationnelle et prête pour l'évaluation BTS SIO E5.
