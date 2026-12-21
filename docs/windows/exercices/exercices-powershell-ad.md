# Exercices PowerShell — Active Directory

Domaine : `lab.dom`

## Partie 1 — Avec les notes

### Exercice 1 — Création d'unités d'organisation (OU)

**Énoncé :** créer une OU `LOGISTIQUE` dans `LAB`, puis deux OU enfants : `LOG_users` et `LOG_computers`.

**Résultat :** l'OU LOGISTIQUE a été créée et ses deux OU enfants ont été ajoutées en PowerShell.

Commande de création de LOGISTIQUE (reconstituée à partir de son DN, la capture montre la vérification de sa présence) :

```powershell
New-ADOrganizationalUnit -Name "LOGISTIQUE" -Path "OU=LAB,DC=lab,DC=dom"
```

Vérification et création des OU enfants :

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object DistinguishedName
New-ADOrganizationalUnit -Name "LOG_users" -Path "OU=LOGISTIQUE,OU=LAB,DC=lab,DC=dom"
New-ADOrganizationalUnit -Name "LOG_comptuers" -Path "OU=LOGISTIQUE,OU=LAB,DC=lab,DC=dom"
```

Le nom de l'OU des ordinateurs a ensuite été corrigé (voir Corrections).

Arborescence finale, après correction du nom de l'OU des ordinateurs :

```text
LAB
└── LOGISTIQUE
    ├── LOG_users
    └── LOG_computers
```

### Exercice 2 — Création et imbrication des groupes (AGDLP)

**Énoncé :** créer un groupe de sécurité global `GG_LOG` et un groupe de sécurité local de domaine `DL_LOG_RW` dans l'OU `GROUPS`, puis imbriquer les groupes selon AGDLP.

```powershell
New-ADGroup -Name "GG_LOG" -GroupCategory Security -GroupScope Global -Path "OU=GROUPS,DC=lab,DC=dom"
New-ADGroup -Name "DL_LOG" -GroupCategory Security -GroupScope DomainLocal -Path "OU=GROUPS,DC=lab,DC=dom"
Add-ADGroupMember -Identity "DL_LOG" -Members "GG_LOG"
```

**Résultat :** les deux groupes ont été créés dans GROUPS et GG_LOG a été ajouté comme membre du groupe local de domaine. Le groupe DL_LOG a ensuite été renommé (voir Corrections).

![Exercices 1 et 2 : création des OU enfants, des groupes et imbrication AGDLP](images/powershell-exercices-01-02-ou-groupes-agdlp.png)

### Exercice 3 — Création d'un compte utilisateur

**Énoncé :** créer Charlie Clark dans `LOG_users`, définir son sAMAccountName et son UPN, activer son compte, puis l'ajouter au groupe global `GG_LOG`.

```powershell
New-ADUser -Name "Charlie Clark" -GivenName "Charlie" -Surname "Clark" -SamAccountName "charlie.clark" -UserPrincipalName "charlie.clark@lab.dom" -Path "OU=LOG_users,OU=LOGISTIQUE,OU=LAB,DC=lab,DC=dom" -AccountPassword (Read-Host "Password" -AsSecureString) -Enabled $true
```

![Création du compte Charlie Clark avec saisie sécurisée du mot de passe](images/powershell-exercice-03-creation-charlie.webp)

```powershell
Add-ADGroupMember -Identity "GG_LOG" -Members "charlie.clark"
Get-ADGroupMember -Identity "GG_LOG"
```

**Résultat :** Charlie Clark a été créé dans LOG_users avec le sAMAccountName `charlie.clark` et l'UPN `charlie.clark@lab.dom`. Son compte a été créé avec le paramètre d'activation et son appartenance à GG_LOG a été vérifiée par la commande Get-ADGroupMember. La capture de vérification est présentée dans la section Corrections, avec le renommage du groupe DL.

Imbrication finale :

```text
Charlie Clark → GG_LOG → DL_LOG_RW
```

Les permissions sur une ressource ne font pas partie de cet exercice.

### Exercice 4 — Recherche et filtrage des objets AD

**Énoncé :** afficher tous les descendants de LOGISTIQUE, puis les groupes dont le nom commence par `DL_`.

#### Recherche dans l'OU LOGISTIQUE

```powershell
Get-ADObject -Filter * -SearchBase "OU=LOGISTIQUE,OU=LAB,DC=lab,DC=dom"
```

**Résultat :** la recherche affiche l'OU LOGISTIQUE, ses deux OU enfants et Charlie Clark. Sans le paramètre -SearchScope, la recherche utilise Subtree par défaut.

![Résultat de la recherche dans l'OU LOGISTIQUE](images/powershell-exercice-04-recherche-logistique.png)

#### Filtrage par nom

```powershell
Get-ADObject -Filter 'Name -like "DL_*"'
```

**Résultat :** les cinq groupes DL du lab sont affichés : DL_FIN_RW, DL_IT_RW, DL_LOG, DL_MKT_RW et DL_RH_RW. La capture a été réalisée avant le renommage de DL_LOG.

![Résultat du filtrage des objets dont le nom commence par DL_](images/powershell-exercice-04-filtrage-groupes-dl.png)

Get-ADObject recherche tous les types d'objets. Pour limiter la recherche aux groupes, on peut utiliser :

```powershell
Get-ADGroup -Filter 'Name -like "DL_*"'
```

## Corrections

### Renommage du groupe DL_LOG

Le renommage du groupe a été effectué en deux étapes : modification du nom de l'objet (CN), puis du sAMAccountName.

```powershell
Rename-ADObject -Identity "CN=DL_LOG,OU=GROUPS,DC=lab,DC=dom" -NewName "DL_log_RW"
Set-ADGroup -Identity "DL_LOG" -SamAccountName "DL_LOG_RW"
```

**Résultat :** le nom de l'objet et son identifiant sAMAccountName ont été modifiés sans erreur lors des commandes corrigées. Le premier renommage ne modifie pas automatiquement le sAMAccountName : il faut encore utiliser l'ancien identifiant dans Set-ADGroup. La première erreur de syntaxe concernait aussi une faute de frappe dans -Identity.

La capture comporte également le résultat de la vérification d'appartenance de Charlie Clark à GG_LOG (exercice 3).

![Vérification de l'appartenance à GG_LOG et corrections du renommage du groupe DL_LOG](images/powershell-ajout-charlie-renommage-groupe.png)

### Renommage de l'OU des ordinateurs

L'OU avait été nommée `LOG_comptuers` lors de sa création. La première tentative de renommage échoue, car le DN commence par `CN=` alors que l'objet est une OU.

![Erreur de renommage : CN utilisé à la place de OU](images/powershell-renommage-ou-erreur-cn.png)

Correction :

```powershell
Rename-ADObject -Identity "OU=LOG_comptuers,OU=LOGISTIQUE,OU=LAB,DC=lab,DC=dom" -NewName "LOG_computers"
```

![Renommage de l'OU avec le Distinguished Name correct](images/powershell-renommage-ou-correction.webp)

**Résultat :** la commande de renommage s'exécute sans erreur.

## Bilan

Les quatre exercices de la partie avec les notes sont terminés :

- [x] Création des OU
- [x] Création et imbrication des groupes de sécurité selon AGDLP
- [x] Création de Charlie Clark et vérification de son appartenance à GG_LOG
- [x] Recherche et filtrage des objets Active Directory
- [x] Correction des noms du groupe DL et de l'OU des ordinateurs
