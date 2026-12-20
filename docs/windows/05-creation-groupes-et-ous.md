# Création des OU et des groupes Active Directory

Dans `lab.dom`, j’ai créé la majorité des unités d’organisation (OU) et des groupes de sécurité en PowerShell. Pour mon essai, j’ai créé l’OU `exemple` à la racine du domaine, puis le groupe de sécurité local de domaine `test_agdlp` dans cette OU.

```powershell
New-ADOrganizationalUnit -Name 'exemple' -Path 'DC=lab,DC=dom'
New-ADGroup -Name 'test_agdlp' -GroupCategory Security -GroupScope DomainLocal -Path 'OU=exemple,DC=lab,DC=dom'
```

![Création de l’OU exemple et du groupe test_agdlp en PowerShell](images/exemple-creation-ou-groupe-powershell.png)

## Organisation du lab

Dans l’OU `LAB`, j’ai séparé les comptes utilisateurs et ordinateurs de chaque service. Les groupes de sécurité sont dans l’OU `GROUPS`, à la racine du domaine.

| OU du service | OU utilisateurs | OU ordinateurs | Groupe global | Groupe local de domaine |
| --- | --- | --- | --- | --- |
| `FINANCE` | `FIN_users` | `FIN_computers` | `GG_FIN` | `DL_FIN_RW` |
| `IT` | `IT_users` | `IT_computers` | `GG_IT` | `DL_IT_RW` |
| `MARKETING` | `MKT_users` | `MKT_computers` | `GG_MKT` | `DL_MKT_RW` |
| `RH` | `RH_users` | `RH_computers` | `GG_RH` | `DL_RH_RW` |

![Arborescence des OU sous LAB et groupes de sécurité dans l’OU GROUPS](images/ou-et-groupes-lab-dom.png)

Les OU du marketing servent ensuite à [tester les GPO utilisateur et ordinateur](06-configuration-gpo.md#accès-au-panneau-de-configuration).

## Imbrication des groupes avec AGDLP

J’ai ajouté `GG_RH` comme membre de `DL_RH_RW`. C’est l’imbrication prévue par **AGDLP** (*Accounts → Global groups → Domain Local groups → Permissions*). Les comptes RH ont vocation à rejoindre `GG_RH`, et les droits de lecture et d’écriture (*Read/Write*) seront attribués à `DL_RH_RW` sur la ressource concernée.

![Onglet Member Of de GG_RH montrant son appartenance à DL_RH_RW](images/agdlp-imbrication-gg-rh.png)

## Microsoft Learn

- [Créer et gérer des objets Active Directory](https://learn.microsoft.com/fr-fr/training/modules/create-manage-active-directory-objects/)
- [Gérer AD DS avec les cmdlets PowerShell](https://learn.microsoft.com/fr-fr/training/modules/manage-active-directory-domain-services-use-powershell-cmdlets/)
- [Étendues des groupes de sécurité Active Directory](https://learn.microsoft.com/fr-fr/windows-server/identity/ad-ds/manage/understand-security-groups#group-scope)
