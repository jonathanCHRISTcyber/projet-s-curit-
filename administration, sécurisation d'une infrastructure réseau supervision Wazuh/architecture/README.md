# 01 – Architecture

## Objectif

Construire une infrastructure PME virtualisée permettant de pratiquer l'administration système, réseau et sécurité.

## Composants

- pfSense : routage, firewall, NAT et segmentation
- DC01 : AD DS, DNS, DHCP, fichiers, DFS, sauvegarde
- DC02 : contrôleur de domaine secondaire, DNS et Global Catalog
- Windows 10 : poste client principal
- Windows 7 : poste legacy de laboratoire
- Ubuntu-SOC : futur serveur de supervision Wazuh
- Kali : machine de test de sécurité

## Flux logique

```text
WAN
 |
pfSense
 |
LAN
 +-- DC01
 +-- DC02
 +-- Windows 10
 +-- Windows 7
 +-- Ubuntu-SOC
 +-- Kali (selon les besoins de test)
```

## Objectifs de sécurité

- séparation WAN/LAN
- filtrage par firewall
- principe du moindre privilège
- comptes et groupes AD
- audit des accès
- sauvegardes
- supervision centralisée
