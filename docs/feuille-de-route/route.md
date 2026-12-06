# Feuille de route

Quelques idées, en suivant les cours de Microsoft Learn (Préparation de l'AZ 802, voir AZ-104 dans un second temps) et autres ressources :

## 1. Revoir et approfondir Windows Server

- [x] Découper mon réseau
- [ ] Migrer la partie réseau sur GNS3 et implémenter des VLAN
- [x] Faire un plan d'adressage
- [x] Installer une VM pfSense en guise de routeur
- [x] Configurer chaque sous-réseau à l'aide de pfSense et des VMnets
- [x] Installer Windows Server
- [x] Promouvoir mon serveur en contrôleur de domaine en comprenant le fonctionnement d'une forêt, d'une ou plusieurs arborescences et d'un annuaire Active Directory
- [x] Utiliser mon serveur comme DNS pour mes futures machines
- [x] Mettre en place un DHCP pour les postes
- [x] Mettre en place un DHCP relay pour le sous réseau poste
- [x] Réserver certaines adresses IP 
- [x] Créer mon premier client avec lequel je vais tenter de joindre le domaine
- [ ] Utiliser la méthode recommandée par Microsoft pour organiser ses groupes, OU et users (AGDLP)
- [ ] Créer quelques GPO
- [ ] Déployer une application par GPO
- [ ] Installer outils RSAT
- [ ] Test Utilisation RSOP
- [ ] Partage SMB / permission NTFS (serveur de fichiers)
- [ ] Ajouter un client Linux
- [ ] IIS
- [ ] Sauvegarde
- [ ] Supervision / simulation de panne
- [ ] Rôles FSMO
- [ ] SCCM
- [ ] Workflow pour créer les users
- [ ] Supervision Réseau ?


Notions supplémentaires (AZ-802) : 

riorité	Notion à ajouter	Exercice pratique
1	Délégation de contrôle AD	Créer un groupe Helpdesk pouvant réinitialiser les mots de passe dans une OU, sans être Domain Admin
2	FGPP (Fine-Grained Password Policy)	Appliquer une stratégie de mots de passe différente aux administrateurs et aux utilisateurs standards
3	Bulk Management PowerShell	Créer plusieurs utilisateurs depuis un CSV et automatiser leur gestion
4	RSoP et dépannage GPO	Créer des GPO contradictoires, tester l'héritage et les filtres de sécurité, puis diagnostiquer avec gpresult
5	AD Recycle Bin + sauvegarde System State	Supprimer volontairement un objet AD, puis tester sa restauration
6	gMSA (Group Managed Service Account)	Configurer un service Windows utilisant un compte de service géré
7	Redirection de dossiers	Rediriger le dossier Documents des utilisateurs vers un partage SMB

## 2. Découverte de Microsoft Azure

### Notes

