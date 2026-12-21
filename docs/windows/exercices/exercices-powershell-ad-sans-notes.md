# Exercices PowerShell — Active Directory

Domaine : `lab.dom`

## Partie 2 — Sans les notes

### Exercice 5 — Création d'OU et recherche d'objets

**Énoncé :** créer une OU `ACHATS` dans `LAB`, avec deux OU enfants : `ACH_users` et `ACH_computers`. Afficher uniquement les enfants directs d'ACHATS, puis lister les utilisateurs et les groupes du domaine.

#### Création des OU

Commandes reconstituées à partir de l'arborescence obtenue :

```powershell
New-ADOrganizationalUnit -Name "ACHATS" -Path "OU=LAB,DC=lab,DC=dom"
New-ADOrganizationalUnit -Name "ACH_users" -Path "OU=ACHATS,OU=LAB,DC=lab,DC=dom"
New-ADOrganizationalUnit -Name "ACH_computers" -Path "OU=ACHATS,OU=LAB,DC=lab,DC=dom"
```

**Résultat :** l'OU ACHATS et ses deux OU enfants sont présentes.

```text
LAB
└── ACHATS
    ├── ACH_users
    └── ACH_computers
```

#### Recherche des enfants directs

```powershell
Get-ADObject -Filter * -SearchBase "OU=ACHATS,OU=LAB,DC=lab,DC=dom" -SearchScope OneLevel
```

**Résultat :** seuls ACH_computers et ACH_users sont affichés. La vérification a été refaite après des rappels sur les paramètres de recherche.

- `-SearchBase` : point de départ de la recherche.
- `-SearchScope OneLevel` : enfants directs uniquement.
- `-Filter *` : tous les objets du périmètre, sans filtre supplémentaire.

#### Liste des utilisateurs et des groupes

```powershell
Get-ADUser -Filter * | Select-Object Name
Get-ADGroup -Filter * | Select-Object Name
```

**Résultat :** les utilisateurs et les groupes du domaine sont listés par nom, sans afficher leurs autres propriétés.

Les captures propres à cet exercice n'ont pas pu être récupérées sous forme de fichiers. L'arborescence ACHATS est également visible sur la capture de l'exercice 8.

### Exercice 6 — Vérification des appartenances aux groupes (AGDLP)

**Énoncé :** afficher les groupes auxquels appartient Alice Anderson, puis afficher les membres du groupe global `GG_FIN`.

#### Vérification des groupes d'Alice

```powershell
Get-ADPrincipalGroupMembership -Identity "alice.anderson"
```

**Résultat :** Alice est initialement membre de Domain Users uniquement. Elle est stockée dans l'OU FIN_users, mais cela ne lui donne pas automatiquement l'appartenance à GG_FIN.

![Vérification initiale des groupes d'Alice Anderson](images/powershell-exercice-06-groupes-alice-avant.png)

#### Ajout au groupe global et nouvelle vérification

```powershell
Add-ADGroupMember -Identity "GG_FIN" -Members "alice.anderson"
Get-ADPrincipalGroupMembership -Identity "alice.anderson" | Select-Object Name
```

**Résultat :** Alice appartient désormais à Domain Users et GG_FIN.

![Ajout d'Alice à GG_FIN et vérification de ses appartenances](images/powershell-exercice-06-ajout-alice-gg-fin.png)

#### Affichage des membres du groupe global

```powershell
Get-ADGroupMember -Identity "GG_FIN" | Select-Object Name
```

**Résultat :** Alice Anderson apparaît parmi les membres de GG_FIN. Son appartenance directe au groupe global est vérifiée.

![Affichage des membres de GG_FIN](images/powershell-exercice-06-membres-gg-fin.png)

### Exercice 7 — Administration des comptes utilisateurs

**Énoncé :** désactiver le compte de Charlie Clark, réinitialiser son mot de passe, puis réactiver son compte.

#### Désactivation du compte

Après plusieurs essais, j'ai utilisé une méthode alternative à Disable-ADAccount :

```powershell
Set-ADUser -Identity "charlie.clark" -Enabled $false
```

![Essais et correction de la commande de désactivation](images/powershell-exercice-07-desactivation-charlie.png)

**Résultat :** la commande corrigée s'exécute sans erreur.

Les erreurs de la capture montrent les étapes de correction : une cmdlet inexistante, l'absence du tiret devant Enabled et l'absence de l'identité du compte.

#### Réinitialisation du mot de passe

Une première tentative sans le paramètre Reset correspondait à un changement de mot de passe nécessitant l'ancien mot de passe. Le nouveau mot de passe a été refusé par la stratégie de mot de passe applicable ; le motif précis n'est pas établi par le message d'erreur.

La réinitialisation administrative a ensuite été réalisée avec :

```powershell
Set-ADAccountPassword -Identity "charlie.clark" -Reset -NewPassword (Read-Host "Password" -AsSecureString)
```

- `-Reset` : réinitialisation sans saisir l'ancien mot de passe.
- `-AsSecureString` : saisie masquée du nouveau mot de passe, au format attendu par la cmdlet.

#### Réactivation du compte

```powershell
Set-ADUser -Identity "charlie.clark" -Enabled $true
```

![Réinitialisation du mot de passe et réactivation de Charlie Clark](images/powershell-exercice-07-reset-reactivation-charlie.webp)

**Résultat :** les commandes de réinitialisation et de réactivation s'exécutent sans erreur sur la capture. L'état final du compte et la connexion avec le nouveau mot de passe n'ont pas été vérifiés par une commande ou un test distinct.

### Exercice 8 — Recherche et filtrage avancés

**Énoncé :** afficher tous les descendants de LAB, afficher le contenu du conteneur Users avec les propriétés Name et ObjectClass, puis afficher les groupes dont le nom se termine par _RW avec les propriétés Name et SamAccountName.

#### Recherche dans l'OU LAB

```powershell
Get-ADObject -Filter * -SearchBase "OU=LAB,DC=lab,DC=dom" -SearchScope Subtree | Select-Object Name
```

**Résultat :** LAB et ses descendants sont affichés, y compris les OU, les comptes utilisateurs et le poste PC01.

![Affichage de l'arborescence de LAB](images/powershell-exercice-08-recherche-lab.webp)

Subtree inclut l'objet de départ et tous ses descendants. Il s'agit également de la portée de recherche par défaut.

#### Recherche dans le conteneur Users

```powershell
Get-ADObject -Filter * -SearchBase "CN=Users,DC=lab,DC=dom" -SearchScope OneLevel | Select-Object Name,ObjectClass
```

**Résultat :** les objets directement présents dans Users sont affichés avec leur nom et leur classe (user ou group).

![Affichage des noms et des classes d'objets du conteneur Users](images/powershell-exercice-08-conteneur-users.webp)

#### Filtrage des groupes par suffixe

Commande exécutée après correction du placement de l'astérisque et du nom de la propriété SamAccountName :

```powershell
Get-ADGroup -Filter 'Name -like "*rw"' | Select-Object Name,SamAccountName
```

**Résultat :** les cinq groupes locaux de domaine recherchés sont affichés, avec leur nom et leur sAMAccountName.

| Name | SamAccountName |
| --- | --- |
| DL_RH_RW | DL_RH_RW |
| DL_IT_RW | DL_IT_RW |
| DL_MKT_RW | DL_MKT_RW |
| DL_FIN_RW | DL_FIN_RW |
| DL_log_RW | DL_LOG_RW |

![Résultat du filtrage des groupes se terminant par RW](images/powershell-exercice-08-filtrage-groupes-rw.png)

Pour respecter exactement le suffixe demandé, le filtre peut être précisé ainsi (variante proposée, non exécutée sur la capture) :

```powershell
Get-ADGroup -Filter 'Name -like "*_RW"' | Select-Object Name,SamAccountName
```

L'astérisque placé avant le suffixe correspond à n'importe quelle suite de caractères. Le filtre sur le nom est appliqué directement lors de la recherche AD.

## Bilan

- [x] Création des OU ACHATS et recherche de leurs enfants directs.
- [x] Affichage des utilisateurs et des groupes du domaine.
- [x] Vérification et correction de l'appartenance d'Alice Anderson à GG_FIN.
- [x] Désactivation, réinitialisation du mot de passe et réactivation de Charlie Clark.
- [x] Recherche dans les OU et les conteneurs, filtrage par suffixe et sélection des propriétés.

Les exercices ont été réalisés sans consultation systématique des notes, avec quelques indices et rappels ponctuels lors des difficultés de syntaxe.
