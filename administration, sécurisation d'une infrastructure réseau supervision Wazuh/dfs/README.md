# 09 – DFS Namespace & Replication

## DFS Namespace

Objectif : fournir un chemin logique indépendant du serveur physique.

Exemple conceptuel :

```text
\\fotsi.com\DATA
```

L'utilisateur n'a pas besoin de connaître le serveur hébergeant réellement les données.

## DFS Replication

DC01 et DC02 peuvent synchroniser les données configurées dans le groupe de réplication.

## Vérifications

```powershell
Get-DfsReplicationGroup
Get-DfsReplicatedFolder
Get-DfsrBacklog
```

> Les commandes exactes dépendent de la configuration du namespace et du groupe de réplication.
