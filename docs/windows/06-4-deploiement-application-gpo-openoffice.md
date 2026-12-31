# GPO — Partie 4 : déploiement d’OpenOffice

Je suis la [procédure de Microsoft pour attribuer un package](https://learn.microsoft.com/fr-fr/troubleshoot/windows-server/group-policy/use-group-policy-to-install-software#assign-a-package).

## Décompression des fichiers d’installation

Je décompresse les fichiers d’installation d’OpenOffice. Le fichier `.msi` apparaît bien.

![Fichier openoffice4117.msi après décompression](images/gpo-deploiement-openoffice-msi-extrait.png)

## Transfert du MSI sur le dossier partagé

Je crée le dossier `Z:\Application` et j’active le partage SMB pour les utilisateurs authentifiés. Les VMware Tools étant installés, je peux transférer mon `.msi` vers ma VM, puis le placer dans le dossier partagé. [Transfert de fichiers avec VMware Workstation](https://www.informatiweb-pro.net/virtualisation/vmware/vmware-workstation-15-transferer-fichiers-entre-pc-hote-et-vm.html)

![MSI OpenOffice dans le dossier partagé Application](images/gpo-deploiement-openoffice-msi-partage.png)

## Création de la GPO

Je crée la GPO `Installation_Open_Office`. Dans **Configuration ordinateur → Stratégies → Paramètres du logiciel → Installation de logiciel**, je sélectionne **Nouveau → Package**. Je choisis mon fichier `\\DC01\Application\openoffice4117.msi` et je l’attribue.

![Package OpenOffice attribué dans la GPO Installation_Open_Office](images/gpo-deploiement-openoffice-package.png)

## Test après redémarrage

Je redémarre le poste pour tester. La GPO apparaît dans `gpresult /r /scope computer`.

![GPO Installation_Open_Office dans les stratégies appliquées sur PC01](images/gpo-deploiement-openoffice-gpresult.png)

## Problème rencontré

Malgré cela, j’ai retrouvé les trois mêmes événements (101, 103 et 108) dans le journal **Système**. [Guide de dépannage](https://std.rocks/fr/windows_grouppolicy_deploy_application.html)

![Événements 101, 103 et 108 dans le journal Système](images/gpo-deploiement-openoffice-evenements.png)

J’active le paramètre **Always wait for the network at computer startup and logon**.

![Attente du réseau au démarrage et à l’ouverture de session activée](images/gpo-deploiement-attente-reseau.png)

Je lance `gpupdate /force /boot` et je redémarre l’ordinateur.

![Commande gpupdate /force /boot](images/gpo-deploiement-gpupdate-boot.png)

Une modification du fichier `.msi` est nécessaire pour l’installation d’OpenOffice par GPO avec ce package. [Forum OpenOffice — Installation .msi via GPO](https://forum.openoffice.org/fr/forum/viewtopic.php?t=68622)

Ayant déjà passé plus d’une heure sur cette GPO, j’ai choisi d’installer Mozilla Firefox en sachant que seul le fichier MSI fourni par Mozilla était nécessaire.

[Suite — Déploiement de Firefox et vérification de l’installation](06-5-deploiement-application-gpo-firefox.md)
