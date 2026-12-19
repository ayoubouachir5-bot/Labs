# Partie 2 – Préparation du serveur

##  Objectif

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

![Configuration IP LAN-ADMIN](screenshots/IP%20address%20Lan%20Admin.png)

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

