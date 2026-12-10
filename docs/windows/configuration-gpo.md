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

### Vérification sur le poste client

Sur le poste client, j’ouvre **Exécuter** et je lance `control` pour vérifier l’accès au Panneau de configuration.

![Commande control saisie dans la boîte de dialogue Exécuter](images/gpo-verification-commande-control.png)

Windows affiche un message de restriction et le Panneau de configuration ne s’ouvre pas. Le blocage attendu est confirmé sur cette session.

![Message de restriction à l’ouverture du Panneau de configuration](images/gpo-verification-acces-panneau-refuse.png)

## Verrouillage après inactivité

Dans la GPO `verrouillage_express`, j’ai réglé **Interactive logon: Machine inactivity limit** sur **120 secondes** pour verrouiller la session après deux minutes d’inactivité. Le réglage se trouve dans **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**.

![Délai de verrouillage après inactivité réglé sur 120 secondes](images/gpo-verrouillage-inactivite-120-secondes.png)
