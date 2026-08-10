# 05 – DNS & DHCP

## DNS

Active Directory dépend fortement de DNS.

Objectifs :

- résolution des noms internes
- localisation des services AD
- résolution du domaine
- fonctionnement correct des clients du domaine

## DHCP

Le DHCP Windows fournit les paramètres réseau aux clients.

À documenter dans le lab :

- étendue
- plage d'adresses
- passerelle
- DNS = DC01/DC02
- réservations éventuelles
- durée des baux

## Tests

```powershell
ipconfig /all
nslookup dc01.fotsi.com
ipconfig /release
ipconfig /renew
```
