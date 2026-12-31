# Exercice 3 — Gestion des groupes Active Directory

Domaine : `lab.dom`  
Date : 30 décembre 2026  
Groupe : `GG_RH`  
Utilisateur : `frank.foster`

## 1. Afficher les membres du groupe GG_RH

J'ai testé plusieurs syntaxes, avec le Distinguished Name, puis le nom du groupe et le paramètre positionnel.

```powershell
Get-ADGroupMember -Identity "CN=GG_RH,OU=groups,DC=lab,DC=dom"
Get-ADGroupMember -Identity GG_RH
Get-ADGroupMember GG_RH
Get-ADGroupMember "GG_RH"
```

![Vérification des membres du groupe GG_RH](images/01-groupe-vide.webp)

**Résultat :** aucune erreur et aucun membre affiché. Le groupe est vide. Question validée.

## 2. Ajouter Frank Foster au groupe et vérifier son appartenance

J'ai d'abord lancé `Add-ADGroupMember` sans paramètre. PowerShell m'a demandé de renseigner le paramètre obligatoire `Identity`.

```powershell
Add-ADGroupMember -Identity GG_RH -Members frank.foster
Get-ADGroupMember GG_RH
Get-ADGroupMember GG_RH | Select-Object Name
```

![Ajout et vérification de Frank Foster](images/02-ajout-membre.png)

**Résultat :** Frank Foster apparaît dans la liste des membres du groupe. Question validée.

## 3. Retirer Frank Foster du groupe et vérifier le résultat

```powershell
Remove-ADGroupMember -Identity GG_RH -Members frank.foster
```

J'ai confirmé le retrait avec `y`, puis vérifié les membres restants.

```powershell
Get-ADGroupMember GG_RH | Select-Object Name
```

![Retrait de Frank Foster et vérification du groupe](images/03-retrait-membre.png)

**Résultat :** aucun membre affiché. Frank Foster a bien été retiré et le groupe est de nouveau vide. Question validée.

## Bilan

- [x] Afficher les membres d'un groupe.
- [x] Ajouter un utilisateur et vérifier son appartenance.
- [x] Retirer un utilisateur et vérifier le résultat.

Exercice entièrement validé. Aucune erreur de syntaxe observée.
