# Partie 2 – Préparation du serveur

## 🎯 Objectif

Préparer le serveur Windows Server 2019 avant l'installation du rôle DHCP.

Les objectifs sont :
- Identifier et renommer les deux cartes réseau.
- Configurer une adresse IP statique pour chaque carte.
- Configurer le serveur DNS.
- Autoriser les requêtes Ping (ICMPv4).
- Vérifier la configuration réseau.

## 🛠️ Étapes réalisées

### 1. Identification des cartes réseau

Commande utilisée :

```powershell
Get-NetAdapter | Select Name, InterfaceDescription, MacAddress, Status
```

Cette commande permet d'identifier les cartes réseau, leurs adresses MAC et leur état de connexion.

**Résultat :**
- Ethernet0 : première carte réseau.
- Ethernet1 : deuxième carte réseau.
- Les deux cartes réseau sont actives (Up).

![Identification des cartes réseau](screenshots/Identify_the_adaptater.png)

### 3. Renommage des cartes réseau

Commandes utilisées :

```powershell
Rename-NetAdapter -Name "Ethernet0" -NewName "LAN-ADMIN"

Rename-NetAdapter -Name "Ethernet1" -NewName "LAN-ETUD"
```

Les deux cartes réseau ont été renommées pour faciliter leur identification et leur gestion.

![Renommage des cartes réseau](screenshots/RENAME_LAN_ETHERNET_0,1.png)

### 4. Configuration des adresses IP statiques

Chaque carte réseau reçoit une adresse IP statique appartenant à son propre sous-réseau.

**LAN-ADMIN :**

```powershell
New-NetIPAddress -InterfaceAlias "LAN-ADMIN" -IPAddress 192.168.10.1 -PrefixLength 24
```

Configuration :
- Adresse IP : `192.168.10.1`
- Masque : `255.255.255.0`
- Préfixe : `/24`

![Configuration IP LAN-ADMIN](screenshots/IP%20address%20Lan%20Ad.png)

**LAN-ETUD :**

```powershell
New-NetIPAddress -InterfaceAlias "LAN-ETUD" -IPAddress 192.168.20.1 -PrefixLength 24
```

Configuration :
- Adresse IP : `192.168.20.1`
- Masque : `255.255.255.0`
- Préfixe : `/24`

![Configuration IP LAN-ETUD](screenshots/IP%20address%20Lan%20Etud.png)

### 5. Configuration du serveur DNS

Commande utilisée :

```powershell
Set-DnsClientServerAddress -InterfaceAlias "LAN-ADMIN" -ServerAddresses 127.0.0.1
```

Le serveur DNS configuré est `127.0.0.1`, qui correspond à l'adresse de bouclage locale (Loopback).

![Configuration DNS](screenshots/IP%20address%20DNSCLIENTADDRESS.png)

### 6. Autorisation des requêtes Ping

Commande utilisée :

```powershell
Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In
```

Cette commande autorise les requêtes Ping entrantes utilisant le protocole ICMPv4 à travers le pare-feu Windows.

![Autorisation du Ping](screenshots/Autoriser_ping.png)

### 7. Vérification de la configuration réseau

Commande utilisée :

```powershell
Get-NetIPConfiguration
```

Résultats attendus :

| Interface | Adresse IP   | Masque |
|-----------|--------------|--------|
| LAN-ADMIN | 192.168.10.1 |   /24  |
| LAN-ETUD  | 192.168.20.1 |   /24  |

Le serveur possède maintenant deux interfaces réseau configurées avec des adresses IP statiques.

![Vérification de la configuration](screenshots/VERIFIER-CONFIGURATION.png)

## 🧠 Ce que j'ai compris

- Un serveur DHCP doit disposer d'adresses IP statiques sur les interfaces réseau utilisées pour distribuer les adresses IP.
- Chaque carte réseau est connectée à un réseau virtuel différent.
- Le renommage des interfaces facilite leur identification et leur administration.
- L'adresse MAC permet d'identifier chaque carte réseau et peut être utilisée pour créer des réservations DHCP.
- L'adresse `127.0.0.1` représente l'adresse locale du serveur (Loopback).
- Le protocole ICMPv4 permet de tester la connectivité réseau avec la commande Ping.

## ✅ Conclusion

La préparation du serveur est effectuée. Les deux interfaces réseau sont configurées avec leurs adresses IP statiques respectives.

Le serveur est prêt pour la prochaine étape : l'installation et la configuration du rôle DHCP.
