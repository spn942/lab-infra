# GPO — Partie 5 : déploiement de Mozilla Firefox

## Transfert du MSI sur le dossier partagé

Je place le fichier MSI fourni par Mozilla dans le dossier partagé `\\DC01\Application`.

## Création de la GPO

Je crée la GPO `Installation_firefox`. Comme pour OpenOffice, je choisis mon fichier MSI dans **Configuration ordinateur → Stratégies → Paramètres du logiciel → Installation de logiciel**, puis je l’attribue. [Procédure Microsoft](https://learn.microsoft.com/fr-fr/troubleshoot/windows-server/group-policy/use-group-policy-to-install-software#assign-a-package)

![Création de la GPO Installation_firefox](images/gpo-deploiement-firefox-creation.png)

Je lie la GPO à l’OU `LAB`.

![Lien de la GPO Installation_firefox activé sur l’OU LAB](images/gpo-deploiement-firefox-lien-lab.png)

## Redémarrage et vérification

Je lance `gpupdate /force /boot` pour redémarrer le poste.

![Commande gpupdate /force /boot](images/gpo-deploiement-gpupdate-boot.png)

Après le redémarrage, la GPO apparaît dans `gpresult /r /scope computer`.

![GPO Installation_firefox dans les stratégies appliquées sur PC01](images/gpo-deploiement-firefox-gpresult.png)

Firefox apparaît dans **Programmes et fonctionnalités**.

![Mozilla Firefox dans Programmes et fonctionnalités](images/gpo-deploiement-firefox-programmes.png)

Sur la session de Frank Foster, je retrouve `Mozilla Firefox` dans `C:\Program Files`.

![Dossier Mozilla Firefox dans Program Files sur la session de Frank Foster](images/gpo-deploiement-firefox-program-files.png)

L’événement 302 du journal **Système** confirme que Firefox a bien été installé par la GPO `Installation_firefox`.

![Événement 302 confirmant l’installation de Firefox par la GPO](images/gpo-deploiement-firefox-evenement-302.png)
