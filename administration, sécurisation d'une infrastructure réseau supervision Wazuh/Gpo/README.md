# 08 – GPO

## GPO réalisées

Une GPO de lecteurs réseau permet de présenter automatiquement les ressources correspondant au service de l'utilisateur.

## Vérification

Sur le poste client :

```cmd
gpupdate /force
gpresult /r
```

Exemple de résultat observé pendant le projet :

```text
GPO - Lecteurs Réseau
```

Le mappage peut être conditionné par le groupe ou par le ciblage au niveau de l'élément.

## Dépannage

```cmd
gpresult /h C:\Temp\gpresult.html
```

Puis ouvrir le rapport dans un navigateur.
