# 02 – VMware

## Machines virtuelles

| VM | Rôle | Réseau |
|---|---|---|
| pfSense | Firewall / routeur | WAN + LAN |
| DC01 | Contrôleur principal | LAN |
| DC02 | Contrôleur secondaire | LAN |
| Windows 10 | Client | LAN |
| Windows 7 | Client legacy | LAN |
| Ubuntu-SOC | Supervision | LAN |
| Kali | Tests sécurité | selon scénario |

## Bonnes pratiques

- snapshots avant les changements importants
- nommage cohérent des VM
- ressources adaptées au rôle
- réseau NAT uniquement lorsque nécessaire
- réseau LAN/segment pour les serveurs internes
