# Exercices PowerShell — Active Directory

Domaine : `lab.dom`  
Date : 22 décembre 2026  
Révision sans les notes, le lendemain des premières séries d'exercices.

## Exercice 1 — Recherche et filtrage

**Énoncé :** afficher uniquement les enfants directs de l'OU LOGISTIQUE, puis les groupes dont le nom se termine par `_RW`, en affichant uniquement Name et SamAccountName.

### Recherche dans LOGISTIQUE

```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase "OU=LOGISTIQUE,OU=LAB,DC=lab,DC=dom" -SearchScope OneLevel | Select-Object Name
```

**Résultat :** LOG_computers et LOG_users sont affichées.

![Recherche des OU enfants de LOGISTIQUE](images/exercice-01-recherche-ou.webp)

La recherche est limitée aux OU grâce à Get-ADOrganizationalUnit. Pour afficher les enfants directs de tous types, on peut utiliser Get-ADObject avec les mêmes paramètres de recherche.

### Filtrage des groupes

```powershell
Get-ADGroup -Filter 'Name -like "*_RW"' | Select-Object Name,SamAccountName
```

**Résultat :** les cinq groupes correspondant au suffixe demandé sont affichés, avec leurs deux propriétés. La commande a été réussie au premier essai.

| Name | SamAccountName |
| --- | --- |
| DL_RH_RW | DL_RH_RW |
| DL_IT_RW | DL_IT_RW |
| DL_MKT_RW | DL_MKT_RW |
| DL_FIN_RW | DL_FIN_RW |
| DL_log_RW | DL_LOG_RW |

![Filtrage des groupes par suffixe](images/exercice-01-filtrage-groupes.png)

## Exercice 2 — Création et imbrication des groupes (AGDLP)

**Énoncé :** créer GG_ACH et DL_ACH_RW dans l'OU GROUPS, avec les étendues appropriées, les imbriquer selon AGDLP, puis vérifier l'imbrication.

### Vérification avant création

```powershell
Get-ADGroup -Filter * -SearchBase "DC=lab,DC=dom" | Select-Object Name
```

Je liste les groupes du domaine avant la création pour vérifier que les groupes recherchés n'existent pas déjà. La capture montre le début de la liste.

![Vérification préalable des groupes du domaine](images/exercice-02-verification-initiale.webp)

### Création des groupes

```powershell
New-ADGroup -Name "GG_ACH" -GroupCategory Security -GroupScope Global -Path "OU=GROUPS,DC=lab,DC=dom"
Get-ADGroup -Filter * -SearchBase "DC=lab,DC=dom" | Select-Object Name
```

![Création du groupe global et commande de vérification](images/exercice-02-creation-gg-ach.webp)

```powershell
New-ADGroup -Name "DL_ACH" -GroupCategory Security -GroupScope DomainLocal -Path "OU=GROUPS,DC=lab,DC=dom"
Get-ADGroup -Filter * -SearchBase "DC=lab,DC=dom" | Select-Object Name
```

![Création du groupe local de domaine et commande de vérification](images/exercice-02-creation-dl-ach.webp)

**Résultat :** les deux commandes de création s'exécutent sans erreur visible. Les étendues sont correctes. Le nom DL_ACH a été utilisé à la place de DL_ACH_RW. Les sorties de liste sont tronquées sur les captures, mais l'imbrication ci-dessous confirme l'existence des deux groupes.

Pour vérifier un groupe précis, on peut utiliser directement `Get-ADGroup -Identity "GG_ACH"`.

### Imbrication et vérification

```powershell
Add-ADGroupMember -Identity "DL_ACH" -Members "GG_ACH"
Get-ADGroupMember -Identity "DL_ACH"
```

**Résultat :** GG_ACH est bien membre de DL_ACH. L'imbrication des groupes est conforme à AGDLP.

![Ajout de GG_ACH à DL_ACH et vérification](images/exercice-02-imbrication-verification.webp)

```text
GG_ACH → DL_ACH
```

### Correction du nom — à effectuer

Le groupe local doit être renommé en DL_ACH_RW dans son nom d'objet et son sAMAccountName. La procédure a été revue, mais aucune capture ne confirme son exécution.

Commandes proposées :

```powershell
Rename-ADObject -Identity "CN=DL_ACH,OU=GROUPS,DC=lab,DC=dom" -NewName "DL_ACH_RW"
Set-ADGroup -Identity "DL_ACH" -SamAccountName "DL_ACH_RW"
```

## Exercice 3 — Administration des utilisateurs

**Énoncé :** afficher les groupes auxquels appartient Alice Anderson, désactiver son compte, réinitialiser son mot de passe sans saisir l'ancien, puis réactiver son compte.

```powershell
Get-ADPrincipalGroupMembership -Identity "alice.anderson" | Select-Object Name
Set-ADUser -Identity "alice.anderson" -Enabled $false
Set-ADAccountPassword -Identity "alice.anderson" -Reset -NewPassword (Read-Host "Password" -AsSecureString)
Set-ADUser -Identity "alice.anderson" -Enabled $true
```

**Résultat :** Alice appartient à Domain Users et GG_FIN. Les commandes de désactivation, de réinitialisation et de réactivation s'exécutent sans erreur visible. Aucun test de connexion ni contrôle distinct de l'état final n'a été réalisé sur la capture.

![Vérification des groupes et administration du compte Alice Anderson](images/exercice-03-administration-alice.webp)

## Bilan

- [x] Recherche dans une OU et filtrage des groupes.
- [x] Création de groupes de sécurité et imbrication selon AGDLP.
- [x] Vérification de l'appartenance aux groupes.
- [x] Désactivation, réinitialisation du mot de passe et réactivation d'un utilisateur.
- [ ] Consolider le renommage d'un groupe et de son sAMAccountName.

Les principales commandes travaillées la veille ont été retrouvées. Le renommage reste à consolider.
