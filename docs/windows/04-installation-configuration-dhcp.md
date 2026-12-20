# Installation et configuration du DHCP

Dans `lab.dom`, `DC01` attribue les adresses IPv4 aux postes du [réseau `10.0.0.0/24`](../reseau/01-plan-adressage.md#sous-réseaux). Comme le serveur est sur un autre sous-réseau, pfSense relaie les requêtes DHCP.

```mermaid
flowchart LR
    client["PC01 · Poste client"] -->|Requête DHCP| relay["pfSense · Relais DHCP"]
    relay -->|Requête relayée| server["DC01 · Serveur DHCP"]
```

## Installation du rôle DHCP

Sur `DC01`, j’installe le rôle **Serveur DHCP** depuis le **Gestionnaire de serveur (Server Manager)**.

![Assistant d’ajout du rôle Serveur DHCP sur DC01](images/installation-role-dhcp-dc01.png)

## Création d’une étendue IPv4

Dans la console **DHCP**, je développe `dc01.lab.dom`, puis je fais un clic droit sur **IPv4** et je sélectionne **Nouvelle étendue (New Scope)**.

![Assistant de création d’une étendue IPv4 sur DC01](images/creation-etendue-dhcp-ipv4-dc01.png)

### Plage d’adresses et exclusions

| Paramètre | Valeur |
| --- | --- |
| Plage IPv4 attribuable | `10.0.0.10` à `10.0.0.254` |
| Masque de sous-réseau | `255.255.255.0` (`/24`) |
| Exclusions | Aucune |

Je saisis la plage et le masque dans **IP Address Range**.

![Plage d’adresses IPv4 et masque de sous-réseau de l’étendue DHCP](images/plage-adresses-dhcp-ipv4-dc01.png)

À l’étape **Add Exclusions and Delay**, je laisse la liste des exclusions vide.

![Liste des exclusions DHCP vide](images/aucune-exclusion-dhcp-ipv4-dc01.png)

### Options transmises aux clients

Le serveur communique ces options aux clients lors de l’attribution du bail (échange DORA).

- Dans **Router (Default Gateway)**, je saisis `10.0.0.1` comme passerelle par défaut, puis je clique sur **Add**.

  ![Configuration de la passerelle par défaut 10.0.0.1 dans l’assistant DHCP](images/passerelle-par-defaut-dhcp-ipv4-dc01.png)

- Dans **Domain Name and DNS Servers**, je renseigne `lab.dom` comme domaine parent et je conserve `DC01` (`10.0.1.10`) comme serveur DNS.

  ![Domaine lab.dom et serveur DNS DC01 dans l’assistant DHCP](images/options-dns-dhcp-ipv4-dc01.png)

## Configuration du relais DHCP sur pfSense

Dans **Services → DHCP Relay** sur [pfSense](../reseau/04-configuration-pfsense.md#interfaces-et-adresses-dans-pfsense), j’active le relais DHCP (*IP helper*) avec **Enable DHCP Relay**.

| Champ pfSense | Valeur |
| --- | --- |
| **Downstream Interfaces** | `LAN`, l’interface des clients |
| **Upstream Servers** | `10.0.1.10`, l’adresse de `DC01` |

Je clique sur **Save** pour enregistrer la configuration.

![Relais DHCP pfSense sur l’interface LAN vers DC01](images/relais-dhcp-pfsense-lan.png)

## Vérification du DHCP sur le client

Une fois le relais configuré, je reviens dans les propriétés IPv4 de `PC01` et je sélectionne **Obtenir une adresse IP automatiquement**.

![Propriétés IPv4 du client avec l’adresse IP en automatique et le DNS encore configuré manuellement](images/activation-dhcp-ipv4-client.png)

Pour tester aussi le DNS fourni par DHCP, je sélectionne **Obtenir les adresses des serveurs DNS automatiquement** et je valide. Je vérifie ensuite l’adresse IPv4, le masque, la passerelle et le serveur DNS reçus avec cette commande.

```cmd
ipconfig /all
```

> **Résultat du test**
>
> `PC01.lab.dom` reçoit l’adresse `10.0.0.10` et les paramètres réseau attendus.

Sur `DC01`, je retrouve le bail dans la console DHCP, sous **IPv4 → Étendue → Baux d’adresses (Address Leases)**.

![Bail DHCP de PC01.lab.dom pour l’adresse 10.0.0.10 sur DC01](images/bail-dhcp-pc01-dc01.png)
