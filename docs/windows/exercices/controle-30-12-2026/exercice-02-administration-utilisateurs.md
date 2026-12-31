# Exercice 2 — Administration des utilisateurs Active Directory

Domaine : `lab.dom`  
Date : 30 décembre 2026  
Utilisateur : `frank.foster`

## 1. Afficher le Distinguished Name et vérifier l'état du compte

```powershell
Get-ADUser frank.foster | Select-Object DistinguishedName
```

![Distinguished Name de Frank Foster](images/01-distinguished-name.png)

**Résultat :** `CN=Frank Foster,OU=RH_users,OU=RH,OU=LAB,DC=lab,DC=dom`.

L'utilisateur se trouve dans l'OU RH_users, sous RH et LAB.

Pour afficher également son état, il suffit de sélectionner la propriété `Enabled` :

```powershell
Get-ADUser frank.foster | Select-Object DistinguishedName, Enabled
```

Cette variante n'a pas été exécutée sur la capture. L'état du compte est vérifié à la question 3.

## 2. Afficher les groupes d'appartenance

```powershell
Get-ADPrincipalGroupMembership -Identity frank.foster | Select-Object Name
```

![Groupes d'appartenance](images/02-groupes-appartenance.webp)

**Résultat :** seul le groupe Domain Users apparaît. Question validée.

## 3. Désactiver le compte, vérifier son état puis le réactiver

### Désactivation

```powershell
Set-ADUser -Identity frank.foster -Enabled $false
```

![Commande de désactivation](images/03-desactivation.webp)

### Vérification

```powershell
Get-ADUser frank.foster
```

![Compte désactivé](images/04-compte-desactive.webp)

**Résultat :** Enabled = False.

### Réactivation

```powershell
Set-ADUser frank.foster -Enabled $true
Get-ADUser frank.foster
```

![Compte réactivé](images/05-compte-reactive.png)

**Résultat :** Enabled = True. Le compte a bien été réactivé. Question validée.

### Afficher uniquement l'état du compte

J'ai ensuite essayé d'utiliser `-Enabled` avec `Get-ADUser`.

![Erreur de paramètre Enabled](images/06-erreur-enabled.png)

`-Enabled` est un paramètre de `Set-ADUser`, mais pas de `Get-ADUser`. Dans le résultat de cette dernière, `Enabled` est une propriété.

**Correction proposée :**

```powershell
Get-ADUser frank.foster | Select-Object Enabled
```

Pour afficher uniquement la valeur True ou False :

```powershell
(Get-ADUser frank.foster).Enabled
```

Ces deux variantes ne sont pas vérifiées sur les captures.

## Bilan

- [x] Afficher le Distinguished Name d'un utilisateur.
- [x] Afficher ses groupes d'appartenance.
- [x] Désactiver et réactiver un compte, puis vérifier son état.

À consolider : distinguer les paramètres d'une cmdlet des propriétés des objets retournés. L'état initial n'a pas été capturé séparément, mais la désactivation et la réactivation sont vérifiées.
