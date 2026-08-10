# 03 – pfSense

## Rôle

pfSense constitue la passerelle de sécurité du laboratoire.

## Fonctions prévues

- WAN en NAT
- LAN interne
- routage
- règles firewall
- NAT
- DNS Resolver
- alias
- VPN
- IDS/IPS Suricata

## Architecture

```text
Internet / VMware NAT
        |
       WAN
    [ pfSense ]
       LAN
        |
      réseau PME
```

## Principe

Les serveurs internes ne doivent pas être exposés directement à Internet. Les flux sont contrôlés par les règles pfSense.
