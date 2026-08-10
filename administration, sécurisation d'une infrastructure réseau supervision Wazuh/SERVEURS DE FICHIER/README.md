# 07 – Serveur de fichiers

## Objectif

Centraliser les données de l'entreprise avec des permissions contrôlées.

## Arborescence

```text
C:\Data
├── Comptabilite
├── Direction
├── Informatique
├── Public
└── RH
```

## SMB

Des partages cachés ont été utilisés, par exemple :

```text
\\DC01\RH$
```

## Vérification

```powershell
Get-SmbShare
```

## Permissions

Les droits sont attribués aux groupes DL et non directement aux utilisateurs.

## Tests

```cmd
whoami
net use
```

Puis tester l'accès avec plusieurs comptes afin de vérifier le moindre privilège.
