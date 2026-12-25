# Premiers réglages de stratégie de groupe (GPO)

## Longueur et complexité des mots de passe

Dans **Default Domain Controllers Policy → Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy**, j’ai réglé **Minimum password length** sur **12 caractères**.

![Longueur minimale du mot de passe réglée sur 12 caractères](images/gpo-longueur-minimale-mot-de-passe.png)

Le réglage **Password must meet complexity requirements** est sur **Enabled**.

![Exigences de complexité du mot de passe activées](images/gpo-complexite-mot-de-passe.png)

La stratégie de mot de passe par défaut des comptes de `lab.dom` se définit dans une GPO liée à la racine du domaine, comme **Default Domain Policy**. [Microsoft Learn — Stratégies de compte](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/account-policies)

## Accès au Panneau de configuration

Dans **User Configuration → Policies → Administrative Templates → Control Panel**, j’ai activé **Prohibit access to Control Panel and PC settings** pour bloquer l’accès au Panneau de configuration et à l’application Paramètres pour les utilisateurs ciblés.

![Interdiction d’accès au Panneau de configuration et aux Paramètres activée](images/gpo-blocage-panneau-configuration.png)

Dans **Gestion des stratégies de groupe (Group Policy Management)**, je lie `MKT_interdiction_CPL` à l’OU [`LAB → MARKETING → MKT_users`](05-creation-groupes-et-ous.md#organisation-du-lab) pour cibler les comptes utilisateurs du service marketing.

![Lien de la GPO MKT_interdiction_CPL activé sur MKT_users](images/gpo-interdiction-cpl-lien-mkt-users.png)

### Vérification sur le poste client

Sur le poste client, j’ouvre **Exécuter** et je lance `control` pour vérifier l’accès au Panneau de configuration.

![Commande control saisie dans la boîte de dialogue Exécuter](images/gpo-verification-commande-control.png)

Windows affiche un message de restriction et le Panneau de configuration ne s’ouvre pas. Le blocage attendu est confirmé sur cette session.

![Message de restriction à l’ouverture du Panneau de configuration](images/gpo-verification-acces-panneau-refuse.png)

Le rapport `gpresult` confirme que le compte de test est dans `MKT_users` et que `MKT_interdiction_CPL` figure dans **Objets de stratégie de groupe appliqués** pour sa session sur `PC01`.

![Rapport gpresult montrant que la GPO MKT_interdiction_CPL est appliquée](images/gpo-verification-gpresult-mkt-interdiction-cpl.png)

## Verrouillage après inactivité

Dans la GPO `verrouillage_express`, j’ai réglé **Interactive logon: Machine inactivity limit** sur **120 secondes** pour verrouiller la session après deux minutes d’inactivité. Le réglage se trouve dans **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**.

![Délai de verrouillage après inactivité réglé sur 120 secondes](images/gpo-verrouillage-inactivite-120-secondes.png)

### Test sur un poste du service marketing

Pour le test, je déplace le compte ordinateur `PC01` dans `LAB → MARKETING → MKT_computers`, comme si le poste était utilisé par une personne du service marketing.

![Compte ordinateur PC01 dans l’OU MKT_computers](images/gpo-pc01-ou-mkt-computers.png)

`verrouillage_express` contient un réglage de **Configuration ordinateur**. Je la lie donc à l’OU `MKT_computers`, qui contient `PC01`. Dans la console, le lien apparaît comme activé (**Link Enabled**).

![Lien de la GPO verrouillage_express activé sur MKT_computers](images/gpo-verrouillage-express-lien-mkt-computers.png)

### Vérification côté ordinateur

Sur `PC01`, `gpresult /scope computer /r` confirme que le compte ordinateur se trouve dans `MKT_computers` et que `verrouillage_express` figure dans **Objets de stratégie de groupe appliqués**, avec **Default Domain Policy**.

![Rapport gpresult confirmant que la GPO verrouillage_express est appliquée à PC01](images/gpo-verification-gpresult-verrouillage-express.png)

Le diagnostic et la correction sont détaillés dans la [note sur la GPO de verrouillage](../problemes-rencontres/gpo-verrouillage-express.md).

[Suite — Partie 2 : mapper automatiquement un lecteur réseau par GPO](06-2-mappage-lecteur-reseau-gpo.md)
