# Montage et initialisation du disque de données

## Ajout du disque dans VMware

Depuis VMware, j’ajoute un disque virtuel à la VM Windows Server de `DC01`. Dans **Virtual Machine Settings → Hardware**, je clique sur **Add…** et je sélectionne **Hard Disk**.

![Sélection de Hard Disk dans l’assistant d’ajout de matériel de VMware](images/serveur-fichiers-ajout-disque-vmware.png)

## Initialisation avec DiskPart

Sur `DC01`, j’initialise le disque que je viens d’ajouter avec **DiskPart**. Je peux aussi le faire dans **Gestion des disques** (`diskmgmt.msc`). Je sélectionne le disque 1, je l’initialise en **GPT**, puis je crée une partition principale.

```text
select disk 1
convert gpt
create partition primary
```

![Conversion du disque 1 en GPT et création d’une partition principale dans DiskPart](images/serveur-fichiers-diskpart-gpt-partition.png)

Je formate la partition en **NTFS**, un système de fichiers couramment utilisé sous Windows.

```text
format fs=ntfs quick
```

![Formatage rapide de la partition en NTFS](images/serveur-fichiers-diskpart-ntfs.png)

J’attribue ensuite au volume la lettre **`Z:`** pour le retrouver facilement.

```text
assign letter=Z
```

![Attribution de la lettre Z au volume](images/serveur-fichiers-diskpart-lettre-z.png)

[Suite dans la configuration du serveur de fichiers](11-configuration-serveur-de-fichiers.md)

[Documentation DiskPart — Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/diskpart)
