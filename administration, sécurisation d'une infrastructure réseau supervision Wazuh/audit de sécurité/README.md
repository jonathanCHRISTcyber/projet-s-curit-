# 12 – Audit Windows

## Objectif

Tracer les accès aux données sensibles.

## Événements observés

- 4656 : demande d'accès à un objet
- 4663 : accès à un objet
- 4660 : suppression d'un objet
- 5140 : accès à un partage réseau
- 4690 : duplication d'un handle

## Exemple observé

Le journal Sécurité contenait plusieurs milliers d'événements, dont des événements 4663.

Cela confirme que l'audit du système de fichiers fonctionne.

## Utilité sécurité

Ces événements permettent de répondre à :

- Qui a accédé au fichier ?
- Quelle opération a été réalisée ?
- Quand ?
- Sur quelle ressource ?

## Prochaine étape

Centraliser ces événements dans Wazuh pour créer des alertes et tableaux de bord.
