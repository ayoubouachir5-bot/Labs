# Installation et configuration initiale du rôle DHCP

## 1. Installer le rôle DHCP via Server Manager

L'installation du rôle DHCP se fait depuis l'assistant d'ajout de rôles et de fonctionnalités.

1. Ouvrir **Server Manager**.
2. Cliquer sur **Manage (Gérer) > Add Roles and Features (Ajouter des rôles et fonctionnalités)**.
3. Suivre l'assistant jusqu'à la page **Server Roles (Rôles serveur)**.
4. Cocher **DHCP Server (Serveur DHCP)**.
5. Ajouter les fonctionnalités requises si elles sont proposées.
6. Cliquer sur **Next (Suivant)**, puis sur **Install (Installer)**.

## 2. Terminer la configuration post-installation DHCP

Après l'installation, l'assistant de configuration post-installation permet notamment de créer les groupes de sécurité DHCP.

1. Dans la fenêtre de résultats de l'installation, cliquer sur **Complete DHCP configuration (Terminer la configuration DHCP)**.
2. Dans l'assistant **DHCP Post-Install Configuration Wizard**, cliquer sur **Next (Suivant)**.
3. L'assistant crée les groupes de sécurité :
   - `DHCP Administrators`
   - `DHCP Users`
4. Si le serveur appartient à un domaine Active Directory, suivre l'assistant pour autoriser le serveur DHCP dans Active Directory.
5. Terminer l'assistant.

Si la fenêtre de résultats a été fermée, retourner dans **Server Manager** et utiliser la notification de configuration post-déploiement pour relancer l'assistant.

## 3. Autoriser le serveur DHCP dans Active Directory (en environnement de domaine)

L'autorisation est nécessaire lorsque le serveur DHCP fonctionne dans un domaine Active Directory. Elle permet d'éviter l'utilisation de serveurs DHCP non autorisés.

1. Ouvrir la console DHCP avec `dhcpmgmt.msc`.
2. Dans l'arborescence, faire un clic droit sur le nom du serveur DHCP.
3. Sélectionner **Authorize (Autoriser)**.
4. Actualiser la console.
5. Vérifier que le serveur apparaît comme autorisé.

**Remarque :** dans un environnement en groupe de travail (workgroup), sans domaine Active Directory, cette étape n'est pas nécessaire.

## 4. Vérifier l'installation et les groupes

Ouvrir PowerShell en tant qu'administrateur et exécuter les commandes suivantes :

```powershell
Get-WindowsFeature DHCP
Get-LocalGroup -Name "*DHCP*"
```

Vérifier que le rôle DHCP est installé et que les groupes `DHCP Administrators` et `DHCP Users` existent.

## 5. Vérifier la console DHCP

1. Ouvrir la console DHCP avec `dhcpmgmt.msc`.
2. Développer le serveur `srv-fsbm01`.
3. Développer **IPv4**.

À cette étape du lab, la console IPv4 doit être vide : aucune étendue DHCP ne doit encore être créée.

## 6. Captures d'écran à fournir

Enregistrer les deux captures suivantes dans le dossier prévu pour les preuves du lab :

- `add-roles-dhcp.png` : page de l'assistant où la case **DHCP Server (Serveur DHCP)** est cochée.
- `dhcp-console-empty.png` : console DHCP affichant `srv-fsbm01 > IPv4`, sans étendue configurée.

## 7. Checklist de cette phase

- [ ] Installer le rôle DHCP via Server Manager ou PowerShell.
- [ ] Terminer l'assistant de configuration post-installation.
- [ ] Vérifier la présence des groupes `DHCP Administrators` et `DHCP Users`.
- [ ] Autoriser le serveur dans Active Directory si le lab est en domaine.
- [ ] Vérifier l'installation avec `Get-WindowsFeature DHCP`.
- [ ] Vérifier les groupes avec `Get-LocalGroup -Name "*DHCP*"`.
- [ ] Ouvrir `dhcpmgmt.msc` et confirmer que `srv-fsbm01 > IPv4` ne contient aucune étendue.
- [ ] Ajouter les deux captures d'écran demandées.
