# Commandes PowerShell

## Sites et sous-réseaux

- `New-ADReplicationSite` — Créer un site AD.
- `New-ADReplicationSubnet` — Créer un sous-réseau AD et l'associer à un site.
- `Move-ADDirectoryServer` — Affecter un contrôleur de domaine à un autre site AD.

Voir la [configuration des sites et sous-réseaux AD dans les révisions](../revisions/az-802/01-deploiement-et-gestion-ad-ds.md#1-sites-et-sous-réseaux).

## Forêt, domaine et rôles FSMO

- `Get-ADForest` — Afficher les informations de la forêt, dont les détenteurs des rôles FSMO de forêt.
- `Get-ADDomain` — Afficher les informations du domaine, dont les détenteurs des rôles FSMO de domaine.

Voir les [notes sur les rôles FSMO](09-prise-de-notes-active-directory.md#gérer-les-maîtres-dopérations-ad-ds-fsmo).

## Utilisateurs, OU et groupes Active Directory

### Unités d’organisation (Organizational Units, OU)

```powershell
# Créer
New-ADOrganizationalUnit -Name "RH" -Path "OU=LAB,DC=lab,DC=dom"

# Déplacer
Move-ADObject -Identity "OU=RH,DC=lab,DC=dom" -TargetPath "OU=LAB,DC=lab,DC=dom"

# Désactiver la protection contre la suppression
Set-ADOrganizationalUnit -Identity "OU=RH,OU=LAB,DC=lab,DC=dom" -ProtectedFromAccidentalDeletion $false

# Supprimer
Remove-ADOrganizationalUnit -Identity "OU=RH,OU=LAB,DC=lab,DC=dom"
```

### Groupes (Groups)

```powershell
# Créer
New-ADGroup -Name "GG_RH" -GroupScope Global -GroupCategory Security -Path "OU=GROUPS,DC=lab,DC=dom"

# Déplacer
Move-ADObject -Identity "CN=GG_RH,OU=GROUPS,DC=lab,DC=dom" -TargetPath "OU=LAB,DC=lab,DC=dom"

# Renommer
Rename-ADObject -Identity "CN=DL_RH,OU=GROUPS,DC=lab,DC=dom" -NewName "DL_RH_RW"

# Modifier le sAMAccountName
Set-ADGroup -Identity "DL_RH" -SamAccountName "DL_RH_RW"

# Supprimer
Remove-ADGroup -Identity "GG_RH"
```

### Utilisateurs (Users)

```powershell
# Créer
New-ADUser -Name "Jean Dupont" -GivenName "Jean" -Surname "Dupont" -SamAccountName "jdupont" -UserPrincipalName "jdupont@lab.dom" -Path "OU=RH,OU=LAB,DC=lab,DC=dom" -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true

# Désactiver
Disable-ADAccount -Identity "jdupont"

# Activer
Enable-ADAccount -Identity "jdupont"

# Réinitialiser le mot de passe
Set-ADAccountPassword -Identity "jdupont" -Reset -NewPassword (Read-Host -AsSecureString "Password")

# Supprimer
Remove-ADUser -Identity "jdupont"
```

### Imbrication des groupes et vérification (AGDLP)

```powershell
# Ajouter un utilisateur à un groupe global (GG)
Add-ADGroupMember -Identity "GG_RH" -Members "jdupont"

# Ajouter un groupe global (GG) à un groupe local de domaine (DL)
Add-ADGroupMember -Identity "DL_RH_RW" -Members "GG_RH"

# Retirer un membre
Remove-ADGroupMember -Identity "GG_RH" -Members "jdupont"

# Afficher les membres d’un groupe
Get-ADGroupMember -Identity "GG_RH"

# Afficher les groupes d’un compte AD
Get-ADPrincipalGroupMembership -Identity "bob.brown" | Select-Object Name
```

Afficher les groupes de la session en cours.

```cmd
whoami /groups
```

### Lister et rechercher des objets

#### Lister par type d’objet

```powershell
# Toutes les OU
Get-ADOrganizationalUnit -Filter *

# Tous les groupes
Get-ADGroup -Filter *

# Tous les utilisateurs
Get-ADUser -Filter *

# Tous les ordinateurs
Get-ADComputer -Filter *

# Tous les conteneurs de classe container
Get-ADObject -Filter 'ObjectClass -eq "container"'
```

#### Filtrer par nom

```powershell
Get-ADGroup -Filter 'Name -like "GG_*"'
```

- `-Filter` définit le filtre. Avec `-Filter *`, la commande liste tous les objets du type demandé.
- `-eq` signifie « égal à ».
- `-like` compare le nom à un motif. Ici, `GG_*` correspond aux noms commençant par `GG_`.

#### Lister le contenu d’une OU ou d’un conteneur

```powershell
# Enfants directs de l’OU LAB
Get-ADObject -Filter * -SearchBase "OU=LAB,DC=lab,DC=dom" -SearchScope OneLevel

# Enfants directs du conteneur Users
Get-ADObject -Filter * -SearchBase "CN=Users,DC=lab,DC=dom" -SearchScope OneLevel
```

| Paramètre | Fonction |
| --- | --- |
| `-SearchBase` | Point de départ de la recherche (Distinguished Name). |
| `-SearchScope Base` | Uniquement l’objet de départ. |
| `-SearchScope OneLevel` | Uniquement les enfants directs. |
| `-SearchScope Subtree` | L’objet de départ et tous ses descendants. |

#### Choisir les propriétés à afficher

```powershell
Get-ADUser -Filter * | Select-Object Name, SamAccountName
```

- Le pipeline `|` transmet les résultats à la commande suivante.
- `Select-Object` sélectionne les propriétés souhaitées.
