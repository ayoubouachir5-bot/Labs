# Partie 1 – Préparation de l'environnement VMware

## 🎯 Objectif

Créer 2 réseaux virtuels isolés (Host-only) sans DHCP VMware, et affecter les cartes réseau aux bonnes machines virtuelles (VM).

## 🛠️ Étapes

### 1. Création des réseaux VMnet2 et VMnet3

Dans **Virtual Network Editor** :

- Ajouter VMnet2 en mode Host-only.
- Configurer le sous-réseau : `192.168.10.0/24`.
- Décocher **Use local DHCP service to distribute IP address to VMs**.
- Ajouter VMnet3 en mode Host-only.
- Configurer le sous-réseau : `192.168.20.0/24`.
- Décocher également le DHCP VMware.

![Virtual Network Editor](screenshots/virtual-network-editor.png)

*VMnet2 et VMnet3 en Host-only, DHCP VMware désactivé.*

### 2. Configuration des cartes réseau

| VM         | Adapter 1 | Adapter 2 |
|------------|-----------|-----------|
| SRV-FSBM01 |  VMnet2   |   VMnet3  |
| FSBMPC001  |  VMnet2   |     —     |
![VM Settings Adapters](screenshots/01-vmnet2-initail.png)
![VM Settings Adapters](screenshots/02-vmnet3-initail.png)
![VM Settings Adapters](screenshots/03-client-adapeter.png)

### 3. Adresses MAC relevées

Noter les adresses MAC des trois cartes réseau depuis les paramètres avancés (**Advanced...**) de VMware.

| VM         | Carte | MAC          |
|------------|-------|-------------------|
| SRV-FSBM01 | NIC1  | 00:0C:29:51:06:2D |
| SRV-FSBM01 | NIC2  | 00:50:56:22:99:8A |
| FSBMPC001  | Eth0  | 00:0C:29:29:AC:39 |

 ![]`screenshots/Les MAC 3 cartes.png`.

## 🧠 Ce que j'ai compris

- Le DHCP intégré de VMware doit être **désactivé**, sinon il répond à la place de notre serveur Windows.
- Host-only = réseau isolé, sans NAT vers Internet : parfait pour un laboratoire.
- Les adresses MAC servent à identifier les cartes réseau et pourront être utilisées plus tard pour créer des réservations DHCP.

## 📸 Captures d'écran obligatoires

Les captures suivantes sont nécessaires (Figure 2 du PDF) :

1. `screenshots/06-vmnet2-dhcp-disabled.png` and `screenshots/07-vmnet3-dhcp-disabled.png`  : montre VMnet2 et VMnet3 en Host-only avec DHCP VMware désactivé.
2. `screenshots/04-server-adapter-vmnet2.png` and  `screenshots/05-server-adapter-vmnet3.png` : montre les deux cartes réseau de SRV-FSBM01.
3. `screenshots/Les MAC 3 cartes.png` : montre les adresses MAC relevées.
