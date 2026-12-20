# Configuration du serveur de fichiers

Pour que les utilisateurs puissent travailler sur des fichiers partagés, on mettra en place un lecteur réseau sur leurs postes. Ce lecteur pointera vers un partage SMB hébergé sur `DC01`. Les fichiers seront stockés sur le volume `Z:`.

Pour attribuer les permissions sur les dossiers partagés, on s’appuiera sur les [groupes de sécurité organisés avec AGDLP](05-creation-groupes-et-ous.md#imbrication-des-groupes-avec-agdlp).

[Montage et initialisation du disque de données](10-montage-initialisation-disque.md)

## Création du dossier PARTAGE

on créer le dossier partage, qui lui sera partagé, et non pas le disque dur tout entier.

![Création du dossier PARTAGE à la racine du disque Z](images/serveur-fichiers-creation-dossier-partage.png)

## Création des sous-dossiers par service

Puis je crée dans `PARTAGE` un sous-répertoire pour chaque service de l’entreprise fictive (`MARKETING`, `IT`, `FINANCE` et `RH`).

![Création des sous-dossiers MARKETING, IT, FINANCE et RH](images/serveur-fichiers-creation-sous-dossiers-services.png)

## Gestion des permissions SMB et NTFS

J’ai appris que les permissions SMB s’ajoutent quand on se connecte **à distance**, via le réseau, au serveur de fichiers. Les permissions NTFS s’appliquent aux dossiers et aux fichiers, en accès local comme en accès réseau. Depuis un poste utilisateur, les deux doivent autoriser une action pour qu’elle soit possible via le partage.

Pour `\\DC01\PARTAGE`, je choisis un périmètre d’utilisateurs assez large en accordant **Lecture (Read)** et **Modification (Change)** au groupe **Utilisateurs authentifiés (Authenticated Users)**.

![Permissions SMB de lecture et de modification accordées aux utilisateurs authentifiés sur PARTAGE](images/serveur-fichiers-permissions-smb-partage.png)

Je règle les droits NTFS des dossiers depuis l’onglet **Sécurité (Security)**.

![Onglet Sécurité dans les propriétés du dossier PARTAGE](images/serveur-fichiers-onglet-securite-ntfs.png)

### Accès à la racine de PARTAGE

Je veux que les utilisateurs authentifiés puissent voir les sous-dossiers de `PARTAGE`, comme dans ma précédente entreprise. Pour ne pas me perdre dans l’héritage, je règle la portée de l’autorisation NTFS des **Authenticated Users** sur **Ce dossier uniquement (This folder only)**. J’autorise la lecture et l’affichage du contenu sur `PARTAGE`. Chaque sous-dossier a ses propres permissions d’accès.

![Autorisation NTFS des utilisateurs authentifiés limitée au dossier PARTAGE](images/serveur-fichiers-ntfs-partage-ce-dossier-uniquement.png)

Les paramètres avancés affichent la liste des autorisations **NTFS** de `PARTAGE` et leur portée. Sur cette capture, l’héritage est désactivé à la racine de `PARTAGE`.

![Liste des entrées NTFS du dossier PARTAGE et portée de chaque autorisation](images/serveur-fichiers-ntfs-entrees-partage.png)

### Permissions NTFS par service

Dans chaque dossier enfant, j’ajoute le groupe local de domaine `DL_…_RW` du service correspondant pour gérer les droits de lecture et d’écriture. Cela me permet de respecter [AGDLP](05-creation-groupes-et-ous.md#imbrication-des-groupes-avec-agdlp) et de rester organisé.

Sur `FINANCE`, la capture montre **Lecture et exécution (Read & execute)** pour `DL_FIN_RW`, avec une portée qui couvre le dossier, ses sous-dossiers et ses fichiers. Le droit d’écriture reste à vérifier.

![Entrée NTFS Lecture et exécution du groupe DL_FIN_RW sur le dossier FINANCE](images/serveur-fichiers-ntfs-groupe-finance.png)

## Accès au partage depuis PC01

Depuis `PC01`, j’ouvre **Exécuter** et je saisis `\\dc01\partage`.

![Chemin réseau du partage saisi dans Exécuter sur PC01](images/serveur-fichiers-acces-partage-executer-pc01.png)

Le serveur de fichiers est bien accessible. Le dossier `partage` s’ouvre dans l’Explorateur et affiche les sous-dossiers `FINANCE`, `IT`, `MARKETING` et `RH`.

![Partage SMB de DC01 ouvert dans l’Explorateur sur PC01](images/serveur-fichiers-acces-partage-explorateur-pc01.png)

### Test avec le compte marketing

Depuis `PC01`, je teste le partage avec `LAB\edouard.caille`. Il voit les quatre dossiers de service et peut ouvrir `MARKETING`. L’accès aux dossiers `FINANCE`, `IT` et `RH` lui est refusé.

L’onglet **Member Of** du compte d’Édouard confirme qu’il est membre du [groupe global `GG_MKT`](05-creation-groupes-et-ous.md#organisation-du-lab).

![Édouard Caille est membre du groupe global GG_MKT](images/serveur-fichiers-edouard-membre-gg-mkt.png)

[Voir le test des permissions NTFS](videos/test-permissions-ntfs.mp4)

## Mappage d’un lecteur réseau sur PC01

Je connecte le partage `\\dc01\partage` comme lecteur réseau dans l’Explorateur.

[Voir le mappage du lecteur réseau](videos/mappage-lecteur-reseau.mp4)

## Ajout d’un emplacement réseau sur PC01

J’ajoute le partage comme emplacement réseau dans l’Explorateur.

[Voir l’ajout de l’emplacement réseau](videos/ajout-emplacement-reseau.mp4)
