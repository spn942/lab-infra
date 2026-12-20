# Configuration réseau VMware

## Objectif

VMware Workstation est utilisé pour héberger les machines virtuelles du lab.

Les réseaux virtuels permettent de séparer les différents sous-réseaux
de l'infrastructure avant leur interconnexion par pfSense.

## Réseaux virtuels

Les [sous-réseaux du plan d’adressage](01-plan-adressage.md#sous-réseaux) sont matérialisés par des réseaux virtuels VMnet. Chaque réseau VMnet représente un switch. Des VLAN ainsi qu'un switch seront peut être utilisés plus tard pour rendre le tout plus clair.

| VMnet | Usage | Réseau | Masque | DHCP VMware |
|---|---|---|---|---|
| VMnet2 | Postes | 10.0.0.0/24 | 255.255.255.0 | Désactivé |
| VMnet3 | Serveurs | 10.0.1.0/24 | 255.255.255.0 | Désactivé |
| VMnet4 | Administration | 10.0.2.0/24 | 255.255.255.0 | Désactivé |
| VMnet5 | DMZ | 10.0.3.0/24 | 255.255.255.0 | Désactivé |

Les réseaux internes sont configurés en Host-only.

L'adaptateur virtuel de l'hôte est désactivé afin que la machine
physique ne soit pas directement connectée aux réseaux internes du lab.

Le service DHCP de VMware est désactivé afin que les adresses IP soient attribuées par le [serveur DHCP Windows](../windows/04-installation-configuration-dhcp.md).

## Accès WAN

L'interface WAN de pfSense utilise le réseau NAT de VMware (VMnet8).

Cela permet à pfSense d'accéder à Internet sans exposer directement
la machine virtuelle sur le réseau physique.

## Configuration pfSense dans VMware

La machine virtuelle pfSense possède plusieurs interfaces réseau :

| Interface VMware | Réseau | Rôle |
|---|---|---|
| Network Adapter 1 | VMnet8 (NAT) | WAN |
| Network Adapter 2 | VMnet2 | Postes |
| Network Adapter 3 | VMnet3 | Serveurs |
| Network Adapter 4 | VMnet4 | Administration |
| Network Adapter 5 | VMnet5 | DMZ |

## Captures

### Configuration des réseaux virtuels

![Configuration des VMnet](images/vmware/configuration-vmware-sous-reseaux-vmnet.png)

### Interfaces réseau de pfSense

![Interfaces VMware de pfSense](images/pfsense/pfsense-network-adapters.png)

La suite se trouve dans [Installation et configuration de pfSense](04-configuration-pfsense.md).
