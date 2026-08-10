# 11 – DC02 & haute disponibilité

## Objectif

Éviter qu'une panne de DC01 rende tout le domaine indisponible.

## DC02

Configuration réalisée :

- ajout au domaine
- promotion en contrôleur de domaine
- DNS
- Global Catalog
- réplication Active Directory

## Important

La réplication AD concerne l'annuaire et certains services associés. Elle ne transforme pas automatiquement DC02 en copie complète du serveur de fichiers.

Les données de fichiers nécessitent DFS Replication ou une autre solution de réplication/sauvegarde.
