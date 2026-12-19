# Partie 3 — Installation du rôle DHCP

## 1. Installation du rôle DHCP via Server Manager

L'installation du rôle DHCP se fait depuis l'assistant d'ajout de rôles et de fonctionnalités.

1. Ouvrir **Server Manager**.
2. Cliquer sur **Manage (Gérer) > Add Roles and Features (Ajouter des rôles et fonctionnalités)**.
3. Suivre l'assistant jusqu'à la page **Server Roles (Rôles serveur)**.
4. Cocher **DHCP Server (Serveur DHCP)**.
5. Ajouter les fonctionnalités requises si elles sont proposées.
6. Cliquer sur **Next (Suivant)**, puis sur **Install (Installer)**.

### Capture — Sélection du rôle DHCP

![Serveur DHCP sélectionné dans l'assistant Add Roles and Features](screenshots/add-roles-dhcp.png)

## 2. Configuration post-installation et groupes de sécurité

À la fin de l'installation, dans la fenêtre de résultats, cliquer sur **Complete DHCP configuration (Terminer la configuration DHCP)**.

Dans l'assistant **DHCP Post-Install Configuration Wizard** :

1. Cliquer sur **Next (Suivant)**.
2. Laisser l'assistant créer les groupes de sécurité :
   - `DHCP Administrators`
   - `DHCP Users`
3. Si le serveur appartient à un domaine Active Directory, suivre l'assistant pour autoriser le serveur DHCP.
4. Terminer l'assistant.

Si la fenêtre de résultats a été fermée, relancer la configuration depuis la notification post-déploiement dans **Server Manager**.

## 3. Autorisation dans Active Directory

Cette étape concerne uniquement un environnement de domaine Active Directory.

1. Ouvrir la console DHCP avec `dhcpmgmt.msc`.
2. Faire un clic droit sur le nom du serveur DHCP.
3. Sélectionner **Authorize (Autoriser)**.
4. Actualiser la console et vérifier l'état du serveur.

**Remarque :** dans un lab en groupe de travail (workgroup), sans domaine Active Directory, l'autorisation n'est pas nécessaire.

## 4. Vérifications

Dans PowerShell lancé en tant qu'administrateur, exécuter :

```powershell
Get-WindowsFeature DHCP
Get-LocalGroup -Name "*DHCP*"
```

Vérifier que le rôle DHCP est installé et que les groupes `DHCP Administrators` et `DHCP Users` existent.

## 5. Vérification de la console DHCP

1. Ouvrir `dhcpmgmt.msc`.
2. Développer le serveur `srv-fsbm01`.
3. Ouvrir **IPv4**.

À ce stade, aucune étendue DHCP ne doit être créée.

### Capture — Console DHCP sans étendue configurée

![Console DHCP du serveur srv-fsbm01 sans étendue configurée](screenshots/dhcp-console-empty.png)

## 6. Checklist de cette phase

- [ ] Installer le rôle DHCP.
- [ ] Terminer l'assistant de configuration post-installation.
- [ ] Vérifier les groupes `DHCP Administrators` et `DHCP Users`.
- [ ] Autoriser le serveur dans Active Directory si le lab est en domaine.
- [ ] Vérifier le rôle avec `Get-WindowsFeature DHCP`.
- [ ] Vérifier les groupes avec `Get-LocalGroup -Name "*DHCP*"`.
- [ ] Confirmer qu'aucune étendue n'est présente sous IPv4.
- [ ] Ajouter les deux captures dans `screenshots/`.


