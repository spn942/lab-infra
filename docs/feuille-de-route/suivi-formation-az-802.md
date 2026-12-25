# Suivi de la formation AZ-802

Progression en suivant les parcours Microsoft Learn pour préparer l'AZ-802, puis l'AZ-104 dans un second temps.

L'ordre des cinq premiers parcours et de leurs modules on-premise reprend `Parcours_on_premise.pdf`. Les exercices sont rattachés aux modules correspondants. Les parcours AZ-802 de sécurité et de dépannage sont ajoutés à la suite.

**Priorité actuelle :** terminer le déploiement d'une application par GPO, faire un court exercice de création d'utilisateurs depuis un CSV, puis reprendre les cours. Les autres manipulations sont à réaliser progressivement, sans bloquer la progression vers Azure.

**Travaux préparatoires réalisés (hors parcours)**

- [x] [Découper mon réseau](../reseau/02-raisonnement-plan-adressage.md#réseau)
- [x] [Faire un plan d’adressage](../reseau/01-plan-adressage.md)
- [x] [Installer une VM pfSense en guise de routeur](../reseau/04-configuration-pfsense.md)
- [x] Configurer chaque sous-réseau à l’aide de pfSense et des [VMnet](../reseau/03-configuration-vmware.md#réseaux-virtuels)
- [x] [Installer Windows Server](../windows/01-installation-dc01.md)

## 1. [Déployer et gérer des services de domaine Active Directory](https://learn.microsoft.com/fr-fr/training/paths/deploy-manage-active-directory-domain-services/)

### [Déployer et gérer des contrôleurs de domaine AD DS](https://learn.microsoft.com/fr-fr/training/modules/deploy-manage-active-directory-domain-services-domain-controllers/)

- [x] [Promouvoir mon serveur en contrôleur de domaine](../windows/02-installation-active-directory.md) et comprendre l'organisation d'Active Directory (forêt, arborescence, domaine)
- [x] Créer mon premier client et [joindre le domaine](../windows/03-joindre-le-domaine.md)
- [ ] Déployer un second contrôleur de domaine

### [Gérer les contrôleurs de domaine AD DS et les rôles FSMO](https://learn.microsoft.com/fr-fr/training/modules/manage-active-directory-domain-services-flexible-single-master-operation-roles/)

- [ ] Identifier les détenteurs des [rôles FSMO](../windows/09-prise-de-notes-active-directory.md#gérer-les-maîtres-dopérations-ad-ds-fsmo) et tester le transfert d'un rôle entre les deux DC
- [ ] Effectuer une sauvegarde System State du contrôleur de domaine

### [Créer et gérer des objets Active Directory](https://learn.microsoft.com/fr-fr/training/modules/create-manage-active-directory-objects/)

- [x] Organiser les OU, utilisateurs et groupes, puis appliquer la méthode [AGDLP](../windows/05-creation-groupes-et-ous.md#imbrication-des-groupes-avec-agdlp) pour gérer les permissions
- [x] Administrer les OU, utilisateurs et groupes en PowerShell ([avec les notes](../windows/exercices/exercices-powershell-ad.md) et [sans les notes](../windows/exercices/exercices-powershell-ad-sans-notes.md))
- [ ] Création d'utilisateurs en masse depuis un CSV et affectation aux groupes correspondants
- [ ] Activer la corbeille Active Directory et tester la restauration d'un objet de test

### [Créer et configurer des objets de stratégie de groupe dans Active Directory](https://learn.microsoft.com/fr-fr/training/modules/create-configure-group-policy-objects-active-directory/)

- [x] [Créer quelques GPO](../windows/06-configuration-gpo.md)
- [ ] Configurer une FGPP pour un groupe d'administrateurs

### [Implémenter des objets de stratégie de groupe](https://learn.microsoft.com/fr-fr/training/modules/implement-group-policy-objects/)

- [x] Tester RSoP (`rsop.msc`) et [vérifier les GPO avec `gpresult`](../windows/06-configuration-gpo.md#vérification-côté-ordinateur)
- [ ] Déployer une application MSI par GPO
- [x] [Mapper automatiquement un lecteur réseau par GPO (Group Policy Preferences)](../windows/06-2-mappage-lecteur-reseau-gpo.md)
- [ ] Tester et diagnostiquer un conflit de GPO (héritage et filtrage de sécurité)
- [ ] Tester la redirection de dossiers vers un partage SMB ([configuration de la GPO](../windows/06-3-redirection-dossier-gpo.md))

### [Gérer les fonctionnalités avancées d'AD DS](https://learn.microsoft.com/fr-fr/training/modules/manage-advanced-features-of-ad-ds/)

- [ ] Vérifier la réplication entre les contrôleurs de domaine avec `repadmin` et `dcdiag`

## 2. [Gérer Windows Server instances et charges de travail dans un environnement hybride](https://learn.microsoft.com/fr-fr/training/paths/manage-windows-server-instances-workloads-hybrid-environment/)

### [Décrire les outils d'administration de Windows Server](https://learn.microsoft.com/fr-fr/training/modules/describe-windows-server-administration-tools/)

- [x] [Installer les outils RSAT](../windows/07-installation-rsat-pc01.md)
- [ ] Découvrir Windows Admin Center
- [ ] Tester l'administration à distance à l'aide de PowerShell et WinRM

### [Just Enough Administration sous Windows Server (JEA)](https://learn.microsoft.com/fr-fr/training/modules/just-enough-administration-windows-server/)

- [ ] Tester une session PowerShell distante limitée à quelques commandes autorisées (facultatif)

### [Effectuer une administration sécurisée de Windows Server](https://learn.microsoft.com/fr-fr/training/modules/perform-windows-server-secure-administration/)

- [ ] Créer un groupe Helpdesk et lui déléguer la réinitialisation des mots de passe dans une OU, sans droits Domain Admin
- [ ] Séparer les comptes d'administration des comptes utilisateurs habituels

### [Utiliser les techniques avancées d'administration à distance de Windows PowerShell](https://learn.microsoft.com/fr-fr/training/modules/use-advanced-windows-powershell-remoting-techniques/)

Étudier les techniques avancées et le problème du double saut. Pratique facultative.

### [Gérer un ou plusieurs ordinateurs à l’aide de la communication à distance Windows PowerShell](https://learn.microsoft.com/fr-fr/training/modules/manage-single-multiple-computers-use-windows-powershell-remoting/)

- [ ] Exécuter des commandes d'inventaire ou d'administration sur plusieurs machines à distance

## 3. [Gestion des machines virtuelles](https://learn.microsoft.com/fr-fr/training/paths/manage-virtual-machines/)

Conserver VMware pour le lab actuel. Tester Hyper-V dans un environnement adapté si les ressources le permettent, sans migrer l'infrastructure existante.

### [Configurer et gérer des machines virtuelles Hyper-V](https://learn.microsoft.com/fr-fr/training/modules/configure-manage-hyper-v-virtual-machines/)

- [ ] Créer une VM et manipuler ses paramètres et points de contrôle (après installation d'Hyper-V, si possible)

### [Configurer et gérer Hyper-V](https://learn.microsoft.com/fr-fr/training/modules/configure-manage-hyper-v/)

- [ ] Installer le rôle Hyper-V et configurer un commutateur virtuel (si possible)

### [Sécuriser les charges de travail Hyper-V](https://learn.microsoft.com/fr-fr/training/modules/secure-hyper-v-workloads/)

Cours uniquement dans un premier temps.

### [Implémenter une haute disponibilité des machines virtuelles Windows Server](https://learn.microsoft.com/fr-fr/training/modules/implement-high-availability-of-windows-server-vms/)

Cours uniquement dans un premier temps ; pratique ultérieure si plusieurs hôtes sont disponibles.

### [Exécuter des conteneurs sur Windows Server](https://learn.microsoft.com/fr-fr/training/modules/run-containers-windows-server/)

Cours uniquement dans un premier temps ; pratique facultative.

## 4. [Implémenter et gérer une infrastructure réseau locale et hybride](https://learn.microsoft.com/fr-fr/training/paths/implement-manage-premises-hybrid-networking-infrastructure/)

### [Implémenter Windows Server DNS](https://learn.microsoft.com/fr-fr/training/modules/implement-windows-server-dns/)

- [x] Utiliser mon serveur comme DNS pour mes futures machines
- [ ] Approfondir les zones de recherche directe et inverse, les enregistrements et les redirecteurs DNS

### [Sécuriser le DNS de Windows Server](https://learn.microsoft.com/fr-fr/training/modules/secure-windows-server-domain-name-system/)

- [ ] Examiner la configuration de sécurité DNS (mises à jour dynamiques sécurisées et transferts de zone)

### [Déployer et gérer le protocole DHCP](https://learn.microsoft.com/fr-fr/training/modules/deploy-manage-dynamic-host-configuration-protocol/)

- [x] [Mettre en place un DHCP pour les postes](../windows/04-installation-configuration-dhcp.md)
- [x] [Mettre en place un relais DHCP pour le réseau des postes](../windows/04-installation-configuration-dhcp.md#configuration-du-relais-dhcp-sur-pfsense)
- [x] Réserver certaines adresses IP
- [ ] Tester le basculement DHCP si un second serveur est disponible

### [Implémenter la gestion des adresses IP (IPAM)](https://learn.microsoft.com/fr-fr/training/modules/implement-ip-address-management/)

Cours dans un premier temps ; mise en place facultative sur un serveur membre.

## 5. [Gérer les services de stockage et de fichiers](https://learn.microsoft.com/fr-fr/training/paths/manage-storage-file-services/)

### [Gérer les serveurs de fichiers Windows Server](https://learn.microsoft.com/fr-fr/training/modules/manage-windows-server-file-servers/)

- [x] [Partage SMB et permissions NTFS](../windows/11-configuration-serveur-de-fichiers.md)
- [ ] Configurer FSRM : quotas et filtrage des fichiers
- [ ] Tester les clichés instantanés (VSS)

Complément du parcours : [DFS Namespaces](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/dfs-overview) et, si deux serveurs de fichiers sont disponibles, [réplication DFS](https://learn.microsoft.com/fr-fr/windows-server/storage/dfs-replication/install-dfs-replication). Pas de module DFS dédié parmi les cinq modules on-premise du PDF.

### [Implémenter des espaces de stockage et des espaces de stockage direct](https://learn.microsoft.com/fr-fr/training/modules/implement-storage-spaces-storage-spaces-direct/)

- [ ] Tester un pool de stockage et un disque virtuel avec plusieurs disques de test (facultatif)

### [Implémenter la déduplication des données Windows Server](https://learn.microsoft.com/fr-fr/training/modules/implement-windows-server-data-deduplication/)

Cours ; test facultatif sur un volume de données.

### [Implémenter Windows Server iSCSI](https://learn.microsoft.com/fr-fr/training/modules/implement-windows-server-iscsi/)

Cours ; pratique facultative si les ressources le permettent.

### [Implémenter Storage Replica sur Windows Server](https://learn.microsoft.com/fr-fr/training/modules/implement-windows-server-storage-replica/)

Cours ; pratique facultative si les prérequis matériels et logiciels sont réunis.

Les deux parcours suivants font également partie du programme AZ-802, mais ne figurent pas dans le PDF on-premise initial.

## 6. [Sécuriser l’infrastructure de Windows Server](https://learn.microsoft.com/fr-fr/training/paths/secure-windows-server-infrastructure/)

### [Renforcer la sécurité de Windows Server](https://learn.microsoft.com/fr-fr/training/modules/harden-windows-server/)

- [ ] Configurer Windows LAPS et vérifier la gestion du mot de passe administrateur local d'un poste

### [Comprendre les comptes de service Windows Server](https://learn.microsoft.com/fr-fr/training/modules/understand-windows-service-accounts/)

- [ ] Configurer un gMSA pour un service compatible (lorsqu'un service approprié est disponible ; notion aussi abordée dans le module de création des objets AD)

## 7. [Monitorer et résoudre les problèmes relatifs aux environnements Windows Server](https://learn.microsoft.com/fr-fr/training/paths/monitor-troubleshoot-windows-server-environments/)

### [Superviser les performances de Windows Server](https://learn.microsoft.com/fr-fr/training/modules/monitor-windows-server-performance/)

- [ ] Utiliser Performance Monitor et Resource Monitor pour mesurer les ressources du serveur

### [Gérer et surveiller les journaux des événements Windows Server](https://learn.microsoft.com/fr-fr/training/modules/manage-monitor-event-logs/)

- [ ] Consulter les journaux et créer des vues personnalisées dans Event Viewer

### [Implémenter l'audit et les diagnostics de Windows Server](https://learn.microsoft.com/fr-fr/training/modules/implement-windows-server-auditing-diagnostics/)

- [ ] Activer une stratégie d'audit et vérifier les événements générés

### [Résoudre les problèmes de réseau local et hybride](https://learn.microsoft.com/fr-fr/training/modules/troubleshoot-premises-hybrid-networking/)

- [ ] Simuler et diagnostiquer une panne DNS ou DHCP, puis rétablir le service

### [Résoudre les problèmes Active Directory](https://learn.microsoft.com/fr-fr/training/modules/troubleshoot-active-directory/)

- [ ] Simuler une panne de réplication ou de disponibilité du DC dans le lab et diagnostiquer sa cause
- [ ] Tester une restauration AD DS depuis une sauvegarde System State en DSRM, dans un environnement de test isolé

## Voir Microsoft Azure

Ne pas attendre que tous les exercices on-premise soient réalisés. Reprendre les modules hybrides et Azure des mêmes parcours au moment où ils sont abordés (contrôleurs de domaine dans Azure, identité hybride, Azure Arc, machines virtuelles, réseau, stockage et supervision).

- [ ] Découvrir les fondamentaux Azure et pratiquer les modules Azure/IaaS de l'AZ-802
- [ ] Configurer une identité hybride AD DS / Entra ID
- [ ] Découvrir Azure Arc
- [ ] Préparer l'AZ-104 dans un second temps

**Autres projets et approfondissements :** [voir le fichier dédié](approfondissements.md).
