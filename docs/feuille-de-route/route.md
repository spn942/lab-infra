# Feuille de route

Quelques idées, en suivant les cours de Microsoft Learn (Préparation de l'AZ 802, voir AZ-104 dans un second temps) et autres ressources :

## 1. Revoir et approfondir Windows Server

- [x] [Découper mon réseau](../reseau/02-raisonnement-plan-adressage.md#réseau)
- [ ] Migrer la partie réseau sur GNS3 et implémenter des VLAN
- [x] [Faire un plan d’adressage](../reseau/01-plan-adressage.md)
- [x] [Installer une VM pfSense en guise de routeur](../reseau/04-configuration-pfsense.md)
- [x] Configurer chaque sous-réseau à l’aide de pfSense et des [VMnet](../reseau/03-configuration-vmware.md#réseaux-virtuels)
- [x] [Installer Windows Server](../windows/01-installation-dc01.md)
- [x] [Promouvoir mon serveur en contrôleur de domaine](../windows/02-installation-active-directory.md) en comprenant le fonctionnement d'une forêt, d'une ou plusieurs arborescences et d'un annuaire Active Directory
- [x] Utiliser mon serveur comme DNS pour mes futures machines
- [x] [Mettre en place un DHCP pour les postes](../windows/04-installation-configuration-dhcp.md)
- [x] [Mettre en place un relais DHCP pour le réseau des postes](../windows/04-installation-configuration-dhcp.md#configuration-du-relais-dhcp-sur-pfsense)
- [x] Réserver certaines adresses IP 
- [x] Créer mon premier client et [joindre le domaine](../windows/03-joindre-le-domaine.md)
- [x] Utiliser la méthode recommandée par Microsoft pour organiser ses groupes, OU et users ([AGDLP](../windows/05-creation-groupes-et-ous.md#imbrication-des-groupes-avec-agdlp))
- [X] [Créer quelques GPO](../windows/06-configuration-gpo.md)
- [X] [Installer les outils RSAT](../windows/07-installation-rsat-pc01.md)
- [X] Tester RSoP (`rsop.msc`) et [vérifier les GPO avec `gpresult`](../windows/06-configuration-gpo.md#vérification-côté-ordinateur)
- [X] [Partage SMB et permissions NTFS](../windows/11-configuration-serveur-de-fichiers.md)
- [ ] Déployer une application et lecteur réseau par GPO
- [ ] Ajouter un client Linux
- [ ] IIS
- [ ] Sauvegarde
- [ ] Supervision / simulation de panne
- [ ] [Rôles FSMO](../windows/09-prise-de-notes-active-directory.md#gérer-les-maîtres-dopérations-ad-ds-fsmo)
- [ ] SCCM
- [ ] Workflow pour créer les users
- [ ] Supervision Réseau ?


Notions supplémentaires (AZ-802) : 

	Notion à ajouter	Exercice pratique
1	Délégation de contrôle AD	Créer un groupe Helpdesk pouvant réinitialiser les mots de passe dans une OU, sans être Domain Admin
2	FGPP (Fine-Grained Password Policy)	Appliquer une stratégie de mots de passe différente aux administrateurs et aux utilisateurs standards
3	Bulk Management PowerShell	Créer plusieurs utilisateurs depuis un CSV et automatiser leur gestion
4	RSoP et dépannage GPO	Créer des GPO contradictoires, tester l'héritage et les filtres de sécurité, puis diagnostiquer avec gpresult
5	AD Recycle Bin + sauvegarde System State	Supprimer volontairement un objet AD, puis tester sa restauration
6	gMSA (Group Managed Service Account)	Configurer un service Windows utilisant un compte de service géré
7	Redirection de dossiers	Rediriger le dossier Documents des utilisateurs vers un partage SMB

## 2. Découverte de Microsoft Azure

### Notes

