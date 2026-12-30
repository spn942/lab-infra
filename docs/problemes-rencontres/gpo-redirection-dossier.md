# Dépannage de la GPO de redirection de dossier

Malgré le redémarrage, la redirection de dossier ne fonctionnait pas. En premier lieu, j’ai vérifié que la GPO était bien appliquée avec `gpresult /r /scope user`, ce qui était bien le cas comme le montre l’image ci-dessous.

![GPO appliquée avec gpresult](images/gpo-redirection-gpresult.png)

![GPO Redirection_dossier](images/gpo-redirection-ordre.png)

Dans un second temps, après avoir lu un [guide sur le dépannage de GPO](https://learn.microsoft.com/fr-fr/troubleshoot/windows-client/networking/cannot-redirect-folder-use-drive-map-letter), je me suis rendu dans le journal d’événements et j’ai trouvé l’erreur suivante.

![Erreur 502 dans le journal d’événements](images/gpo-redirection-evenement-502.png)

Je pensais qu’il s’agissait d’un problème de droits SMB ou NTFS sur les dossiers parents de `frank.foster`, ce qui n’était pas le cas après vérification.

J’ai alors essayé une autre méthode, sans utiliser l’IA, en tapant « ID 502 erreur 0x1211 » sur mon navigateur Internet, ce qui m’a permis de trouver ce [guide de troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/redirect-users-documents-folder-to-their-home-directory-fail).

En suivant les instructions pour créer une cohérence dans les paramètres de la GPO, la redirection de dossier a fini par fonctionner.

> 1. Enable both "Grant the user exclusive rights to Documents" and "Also apply redirection policy to Windows 2000, Windows 2000 Server, Windows XP, and Windows Server 2003 operating systems". When both are enabled, then the Synchronization Partnership is successfully created and documents are synchronized between the local profile and the home directory.
>
> -- OR --
>
> 2. Disable both "Grant the user exclusive rights to Documents" and "Also apply redirection policy to Windows 2000, Windows 2000 Server, Windows XP, and Windows Server 2003 operating systems". When both are disabled, then the Synchronization Partnership is successfully created and documents are synchronized between the local profile and the home directory.

![Les deux options décochées dans les paramètres de redirection](images/gpo-redirection-options-desactivees.png)

*J’ai suivi le point 2 du guide en décochant les deux cases.*

[Test de création](../windows/06-3-redirection-dossier-gpo.md#test-de-création)
