# GPO — Partie 3 : redirection du dossier Documents

En me basant sur l’AZ-802, j’ai décidé de configurer une GPO de redirection de dossier. Cela veut dire que, lorsqu’un utilisateur enregistrera un fichier dans un dossier que j’aurai spécifié, ce fichier sera en réalité enregistré à l’emplacement de mon choix.

Un mécanisme similaire était en place dans mon ancienne entreprise avec OneDrive. Cela permettait aux utilisateurs de ne pas avoir à sélectionner OneDrive pour enregistrer leurs fichiers. Ils pouvaient ainsi reprendre leur travail sur un autre poste en cas de problème.

## Configuration de la redirection

N’ayant pas d’abonnement Office 365, je configure ce mécanisme sur mon partage réseau.

Dans **Configuration utilisateur → Stratégies → Paramètres Windows → Redirection de dossiers**, je sélectionne le dossier **Documents**. Dans l’onglet **Cible**, je choisis le mode **De base** et l’option **Créer un dossier pour chaque utilisateur sous le chemin racine**. J’indique `\\DC01\PARTAGE\USERS` comme chemin racine. L’aperçu montre par exemple `\\DC01\PARTAGE\USERS\Clair\Documents`.

J’ai créé le dossier `USERS` à l’occasion de cette GPO, en configurant les droits NTFS pour que tous les utilisateurs authentifiés aient l’autorisation d’y créer leur dossier. La GPO crée automatiquement le dossier de chaque utilisateur.

![Redirection du dossier Documents vers un dossier par utilisateur sous PARTAGE/USERS](images/gpo-redirection-documents-cible.png)

## Liaison de la GPO

La GPO `Redirection_dossier` est liée à mon OU `LAB`, qui contient les OU enfants de mes services. Ceci permettra d’appliquer la GPO aux utilisateurs de cette arborescence.

![GPO Redirection_dossier liée à l’OU LAB](images/gpo-redirection-documents-lien-lab.png)

## Actualisation de la GPO

Je lance `gpupdate` sur la session de Frank. L’avertissement indique que la redirection sera traitée au prochain démarrage ou à la prochaine ouverture de session. Il restera à vérifier l’emplacement du dossier **Documents** après cette étape.

![Avertissement gpupdate sur la redirection au prochain démarrage ou à la prochaine connexion](images/gpo-redirection-documents-gpupdate.png)

## Test de création

Malgré le redémarrage, la redirection de dossier ne fonctionnait pas. [Dépannage de la GPO](../problemes-rencontres/gpo-redirection-dossier.md)

En suivant les instructions pour créer une cohérence dans les paramètres de la GPO, la redirection de dossier a fini par fonctionner, comme en atteste le test de création ci-dessous.

![Test de création dans l’Explorateur de fichiers](images/gpo-redirection-test-documents.png)

Ensuite, lorsque l’on vérifie sur le lecteur réseau, les fichiers se trouvent également à l’emplacement dédié à Frank Foster, comme ci-dessous.

![Fichiers à l’emplacement dédié à Frank Foster sur le lecteur réseau](images/gpo-redirection-fichiers-lecteur.png)

[Suite — Partie 4 : déploiement d’OpenOffice](06-4-deploiement-application-gpo-openoffice.md)

## Sources

- [Microsoft Learn — Configurer la redirection de dossiers avec une GPO](https://learn.microsoft.com/fr-fr/windows-server/storage/folder-redirection/folder-redirection-using-group-policy)
- [Microsoft Learn — Guide de troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/redirect-users-documents-folder-to-their-home-directory-fail)
- [RDR-IT — Redirection de dossier utilisateur par GPO](https://rdr-it.com/gpo-redirection-de-dossier-utilisateur/)
