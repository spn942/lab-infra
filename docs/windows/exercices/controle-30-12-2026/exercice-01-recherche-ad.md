# Exercice 1 — Recherche d'objets Active Directory

Domaine : `lab.dom`  
Date : 30 décembre 2026  
Révision sans notes, avec quelques indices.

## 1. Afficher tous les utilisateurs de LAB et de ses sous-OU

Première tentative :

```powershell
Get-ADObject -Filter * -SearchBase "OU=LAB,DC=lab,DC=dom" | Select-Object Name
```

Tous les objets sont retournés, pas uniquement les utilisateurs.

![Première tentative : liste de tous les objets](images/01-liste-tous-objets.webp)

J'ai ensuite essayé de placer la condition dans `Select-Object`. Cette commande sélectionne des propriétés et ne filtre pas les objets.

![Tentative de filtrage avec Select-Object](images/02-erreur-select-object.webp)

J'ai placé la condition dans `-Filter` :

```powershell
Get-ADObject -Filter 'ObjectClass -eq "user"' -SearchBase "OU=LAB,DC=lab,DC=dom"
```

PC01 apparaît également dans les résultats, car la classe `computer` hérite de la classe `user` dans le schéma AD DS.

![Filtrage par ObjectClass : PC01 est aussi retourné](images/03-filtre-classe-user.png)

**Solution retenue :**

```powershell
Get-ADUser -Filter * -SearchBase "OU=LAB,DC=lab,DC=dom" | Select-Object Name
```

![Résultat : uniquement les sept utilisateurs](images/04-get-aduser.webp)

**Résultat :** sept utilisateurs affichés, sans PC01. Question validée après correction.

## 2. Afficher les OU directement présentes dans LAB

```powershell
Get-ADObject -Filter * -SearchBase "OU=LAB,DC=lab,DC=dom" -SearchScope OneLevel
```

![Enfants directs de LAB](images/05-ou-directes.png)

**Résultat :** les sept objets retournés sont des OU. Question validée.

Autre méthode (non exécutée sur la capture) pour cibler spécifiquement les OU :

```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase "OU=LAB,DC=lab,DC=dom" -SearchScope OneLevel
```

## 3. Afficher les groupes dont le nom commence par GG_

Première tentative : erreur de syntaxe, oubli du tiret devant `like`.

![Erreur de syntaxe du filtre](images/06-erreur-like.png)

**Commande corrigée :**

```powershell
Get-ADGroup -Filter 'Name -like "GG_*"' | Select-Object Name, SamAccountName
```

![Groupes GG_ et propriétés demandées](images/07-groupes-gg.webp)

**Résultat :** les sept groupes correspondant au préfixe sont affichés, avec les deux propriétés demandées. Question validée après correction.

## Bilan

- [x] Rechercher les utilisateurs dans une OU et ses sous-OU.
- [x] Limiter la recherche aux enfants directs.
- [x] Filtrer les groupes par préfixe et sélectionner les propriétés demandées.

À consolider : le rôle de `-Filter` par rapport à `Select-Object` et le choix d'une cmdlet spécifique plutôt que `Get-ADObject` lorsque le type d'objet est connu.
