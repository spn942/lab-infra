Je vais suivre ce cheminement : 

- [x] Créer une nouvelle VM sous Windows 11 Pro
- [x] Pinger le routeur
- [x] Pinger le DC
- [x] Ajouter le DC en tant que serveur DNS pour résoudre le [domaine `lab.dom`](02-installation-active-directory.md#configuration-dactive-directory)
- [x] Ajouter le port du routeur comme [passerelle](../reseau/01-plan-adressage.md#passerelles) 
- [x] Joindre le domaine


- [x] Vérifier que `PC01` apparaît dans Active Directory
- [x] Vérifier la résolution DNS du domaine avec nslookup
- [x] Se connecter à `PC01` avec un compte du domaine
- [x] Créer un utilisateur Active Directory et tester sa connexion
- [x] Vérifier le contrôleur de domaine utilisé avec echo %LOGONSERVER%
- [x] Vérifier la communication entre `PC01` et `DC01`
- [ ] [Créer une OU](05-creation-groupes-et-ous.md#organisation-du-lab) et [y déplacer `PC01`](06-configuration-gpo.md#test-sur-un-poste-du-service-marketing)
- [x] Créer une première GPO et [vérifier son application avec `gpresult /r`](06-configuration-gpo.md#vérification-sur-le-poste-client)

## Captures

### Ping du routeur depuis le client

Le client joint sa passerelle `10.0.0.1`.

![Ping réussi du client vers le routeur](../problemes-rencontres/images/ping-dc/test-client-lan.png)

### Communication entre DC01 et le client

Depuis DC01 (`10.0.1.10`), les pings vers la passerelle `10.0.1.1` et le client `10.0.0.10` réussissent.

![Pings réussis depuis DC01 vers la passerelle et le client](../problemes-rencontres/images/ping-dc/pings-reussis.png)

Le [diagnostic du problème de ping depuis DC01](../problemes-rencontres/ping-dc.md) retrace les tests qui ont permis de rétablir cette communication.

### Création d'un utilisateur de test dans Active Directory

L'utilisateur « test user » apparaît dans Active Directory.

![Utilisateur de test présent dans Active Directory](images/Ajout_utilisateur_de_test.png)

### Connexion avec le compte du domaine et contrôleur utilisé

Dans la session du client, `whoami` renvoie `lab\test.user` et `echo %LOGONSERVER%` affiche `\\DC01` : la session utilise le compte du domaine et DC01 comme serveur de connexion.

![Session lab\test.user et serveur de connexion DC01](images/connexion_compte_test_ad.png)

La suite montre le [passage de `PC01` en DHCP](04-installation-configuration-dhcp.md#vérification-du-dhcp-sur-le-client).
