# GPO — Partie 2 : mapper automatiquement un lecteur réseau

## Choix de l’utilisateur de test

On prendra **Frank Foster** comme utilisateur de test. Ce dernier fait bien partie de l’OU `RH_users`, à laquelle on va lier notre GPO permettant de mapper le lecteur réseau **PARTAGE**.

![Frank Foster dans l’OU RH_users, vérifié avec PowerShell](images/gpo-lecteur-reseau-frank-foster-rh-users.png)

## Création et liaison de la GPO

Je me rends ensuite dans `gpmc.msc` pour créer la GPO `lecteur_reseau_RH_users` et la lier à mon OU.

Dans **Configuration utilisateur → Préférences → Paramètres Windows → Mappages de lecteurs** (*User Configuration → Preferences → Windows Settings → Drive Maps*), j’indique le chemin de mon lecteur réseau comme suit. Le chemin est `\\DC01\PARTAGE`, la lettre est `P:` et l’action est **Mettre à jour** (*Update*).

![Lecteur P: configuré dans Drive Maps avec le chemin du partage et l’action Update](images/gpo-lecteur-reseau-configuration-drive-maps.png)

## Vérification sur la session de Frank

Après redémarrage, le lecteur réseau **PARTAGE (P:)** apparaît bien dans l’Explorateur de fichiers, sur la session de Frank.

![Lecteur PARTAGE (P:) visible dans l’Explorateur de fichiers](images/gpo-lecteur-reseau-partage-explorateur.png)

La GPO apparaît bien dans les stratégies de groupe appliquées à l’utilisateur, même si le mappage se trouve dans l’onglet **Préférences**. Je le vérifie avec la commande suivante.

```cmd
gpresult /r /scope user
```

![Rapport gpresult de Frank Foster avec la GPO lecteur_reseau_RH_users appliquée](images/gpo-lecteur-reseau-gpresult-utilisateur.png)

[Suite — Partie 3 : redirection du dossier Documents](06-3-redirection-dossier-gpo.md)
