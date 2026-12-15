---
title: "Windows Server Backup"
description: "Installe et utilise Windows Server Backup pour sauvegarder un contrôleur de domaine Active Directory, le restaurer (serveur fonctionnel ou non) et récupérer des objets supprimés grâce à la corbeille AD."
show_toc: true
---

## 📢 Introduction

Les données étant le cœur de l’entreprise, il est essentiel de les protéger. Pour ce faire, tu dois mettre en œuvre un **plan de sauvegarde et de récupération**.  
La mise en place d'un plan de sauvegarde te prémunit de la perte accidentelle de données, l’endommagement des bases de données, les défaillances matérielles et même les catastrophes naturelles.

Nous allons voir à travers cette ressource, comment sauvegarder et restaurer les données d'un serveur Windows Active Directory à travers la fonctionnalité Windows Server Backup.

![](images/introduction-1.png)

## 🎯 Objectifs

- ✅ Installer et configurer Windows Server Backup
- ✅ Effectuer une sauvegarde complète d'un serveur, y compris de son état système
- ✅ Restaurer un serveur Windows
- ✅ Gérer des scénarios de récupération après incident sur un contrôleur de domaine

## 👉 Prérequis

Avant de réaliser cette ressource, assure-toi que tu maîtrises les principes de sauvegarde en ayant parcouru la ressource ci-dessous, et plus particulièrement les sections qui s'intitulent "***Maintien de l'activité et tolérance aux pannes***" et "***Les sauvegardes***", qui abordent les différents concepts de sauvegarde/restauration :

[Voir la ressource "Bareos - Gestion centralisée des sauvegardes"](https://simplonco.github.io/infra-bareos-gestion-centralisee-des-sauvegardes/)

Tu peux aussi visionner cette vidéo de Cookie connecté :

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=W8mzLqN6FlI)

## 🔎 Découverte de Windows Server Backup

Windows Server Backup est une fonctionnalité présente depuis plusieurs générations de Windows Server.

Comme tous les rôles Windows, elle consiste en une console MMC et un logiciel enfichable.  
La fonctionnalité peut également être gérée par le biais de la commande `wbadmin`.  
Pour les amoureux de PowerShell, il est possible d’utiliser les cmdlets pour la gestion quotidienne de la fonctionnalité de sauvegarde.

La fonctionnalité de backup permet de procéder à la sauvegarde de nombreux éléments.  
Il est tout d’abord possible de sauvegarder un volume ou l’ensemble du serveur. Pour ceux qui le souhaitent, ils ont également la possibilité de sauvegarder un ou plusieurs fichiers uniquement. Enfin, la fonctionnalité permet également la sauvegarde de l’état du système, d’une machine.

### Sauvegarde d'un contrôleur de domaine

Active Directory est un des rôles les plus importants dans un système d’information. Le test des procédures de sauvegarde et de restauration est donc très important.  
La sauvegarde avec Windows Server Backup permet de répondre aux besoins de restauration en cas de corruption de base de données, objets supprimés…

Il est intéressant de noter qu’il n’est pas possible de restaurer une sauvegarde de plus de 180 jours. En effet, lors de la suppression d’un objet AD, les informations sur cette suppression sont conservées 180 jours. Dans le cas contraire (sauvegarde de moins de 180 jours), la restauration peut être effectuée.

Tu peux visualiser la vidéo de IT Connect pour comprendre les bases de ce que nous allons mettre en place.  
Même si notre ami Florian utilise la fonctionnalité de programmation de sauvegarde, le concept reste globalement le même.

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=aJ1grh46gyY)

## 🔧 Configuration d'une sauvegarde simple

Dans cette partie pratique, nous allons configurer une sauvegarde simple à l'aide de la fonctionnalité Windows Server Backup.  
Une sauvegarde simple est une sauvegarde manuelle qui n’a pas été planifiée pour s’exécuter automatiquement à intervalles réguliers.

Pour réaliser cette sauvegarde, tu devras disposer de :
* Une machine virtuelle Windows Server avec les services d'annuaire installés et fonctionnant en tant que contrôleur de domaine
* Quelques utilisateurs déclarés dans l'AD
* Un second disque dur dans la VM, qui servira à accueillir les sauvegardes. **Un volume de 50 Go sera suffisant. Ce disque dur sera formaté en NTFS**
* Aucune mise à jour en cours sur le serveur, cela pourrait perturber le processus de sauvegarde

<div class="alert-warning" markdown="1">

Lors du processus de promotion du serveur en contrôleur de domaine (et donc de création du domaine), une étape importante est de configurer un mot de passe spécifiquement pour la restauration d'un annuaire (DSRM).

Pense à bien noter ce mot de passe.

![](images/configuration-d-une-sauvegarde-simple-1.png)

Pour en savoir plus sur DSRM : [Quel est le rôle du mot de passe DSRM ?](https://fr.eitca.org/cybersecurity/eitc-is-wsa-windows-server-administration/working-with-windows-server/adding-the-active-directory-domain-services-role-in-windows-server/examination-review-adding-the-active-directory-domain-services-role-in-windows-server/what-is-the-purpose-of-the-dsrm-password-in-the-active-directory-domain-services-role-installation/)

</div>

### Installation de la fonctionnalité

Pour installer la fonctionnalité Windows Server Backup sur un serveur Windows, effectue les étapes suivantes :

1. Lance la console **Gestionnaire de serveur**.
2. Clique sur **Ajouter des rôles et des fonctionnalités**.
3. Dans la fenêtre Avant de commencer, clique sur **Suivant**.
4. Coche le bouton radio **Installation basée sur un rôle ou une fonctionnalité** puis clique sur **Suivant**.
5. Dans la fenêtre du choix du serveur de destination, clique sur **Suivant** en laissant la sélection par défaut.
6. Dans la fenêtre Sélectionner des rôles de serveurs, ne sélectionne rien et appuie sur **Suivant**.
7. Coche **Sauvegarde Windows Server** dans la fenêtre de sélection des fonctionnalités à installer puis clique sur **Suivant**.
8. Clique sur **Installer**.

Une fois l’installation terminée, une nouvelle console est présente parmi les outils d’administration. Tu peux aussi ouvrir cette console MMC en renseignant `wbadmin.msc` dans une fenêtre **Exécuter**.

![](images/installation-de-la-fonctionnalite-1.png)

![](images/installation-de-la-fonctionnalite-2.png)

RSAT ne fournit pas de console MMC pour gérer les sauvegardes à distance.  
Dans un environnement d'entreprise, tu devras alors :
* Soit te connecter sur le serveur en bureau à distance
* Soit te connecter directement dessus
* Soit utiliser les outils en ligne de commande comme PowerShell

Pour effectuer des opérations de sauvegarde et de récupération, tu dois bénéficier de certaines autorisations et de droits utilisateurs.  
Les membres des groupes **Administrateurs** et **Opérateurs de sauvegarde** bénéficient de l’autorité totale sur la sauvegarde et la restauration de tous types de fichiers, quels que soient le propriétaire et les autorisations définies sur ces fichiers ou dossiers.

Avec Windows Server Backup, il est possible de sauvegarder ses données dans Azure.

Pour pouvoir sauvegarder ses données en ligne, il est nécessaire de télécharger l’agent Azure Backup et d’y inscrire son serveur.  
Bien entendu cette solution a un coût. Le site de Microsoft te permet de visualiser plusieurs vidéos qui expliquent son fonctionnement et les informations tarifaires.

Pour plus d'information, réfère-toi à la documentation officielle de Microsoft :  
[https://learn.microsoft.com/fr-fr/azure/backup/backup-windows-with-mars-agent](https://learn.microsoft.com/fr-fr/azure/backup/backup-windows-with-mars-agent)
{:.alert-info}

Nous n’allons pas utiliser Azure Backup dans cette ressource, mais plutôt un stockage DAS local (le second disque formaté en NTFS).

### Sauvegarde complète

**La première sauvegarde d’un serveur est toujours une sauvegarde complète.**

✨Pour pouvoir réaliser des sauvegardes, il faut cliquer sur le nœud **sauvegarde locale** dans la **console wbadmin** :

![](images/sauvegarde-complete-1.png)

✨Ensuite, sélectionne **Sauvegarde Unique** dans le bandeau **Actions** pour lancer l'**assistant de sauvegarde unique** :

![](images/sauvegarde-complete-2.png)

✨Dans la fenêtre Options de sauvegarde, clique sur **Suivant** :

![](images/sauvegarde-complete-3.png)

✨La sauvegarde peut être configurée pour sauvegarder l’ensemble du système ou une sélection faite par l’administrateur.  
Laisse coché **Serveur complet (recommandé)** puis clique sur **Suivant** (C’est l’intégralité du serveur qui va être sauvegardé, ainsi que les données d’application et l’état du système) :

![](images/sauvegarde-complete-4.png)

✨La sauvegarde est stockée sur les disques locaux. Clique sur **Suivant** dans la fenêtre de destination :

![](images/sauvegarde-complete-5.png)

✨Sélectionne la destination de la sauvegarde (le second disque formaté en NTFS) puis clique sur **Suivant** :

![](images/sauvegarde-complete-6.png)

✨Clique sur **OK** dans la fenêtre d’avertissement afin d’exclure la destination de la sauvegarde.

✨Clique sur **Sauvegarder** dans la fenêtre **Confirmation**  afin de lancer la sauvegarde :

![](images/sauvegarde-complete-7.png)

✨La sauvegarde est en cours…

![](images/sauvegarde-complete-8.png)

Sauvegarde réussie !!!

![](images/sauvegarde-complete-9.png)

Un dossier est créé dans la partition de destination :

![](images/sauvegarde-complete-10.png)

## 💽 Restauration

Nous avons réalisé une sauvegarde complète de notre serveur Active Directory.  
Avant de restaurer notre serveur à partir de cette sauvegarde, nous allons modifier le contenu de l'AD.

✨ **Supprime un utilisateur**.

L'utilisateur peut être supprimé sans problème si la protection des objets n'a pas été cochée pour cet utilisateur.  
De plus, la Corbeille Active Directory n'est pas activée par défaut, donc l'objet utilisateur a bel et bien été totalement supprimé.

Nous allons maintenant voir comment récupérer cet utilisateur en utilisant l’outil de restauration.

Contrairement à des outils tiers qui permettent de restaurer un objet particulier de l’AD, il n’est pas possible de le faire avec l’outil de sauvegarde par défaut.

Par ailleurs, la restauration de l’AD nécessite que les services de l’AD soient arrêtés. On ne peut donc pas procéder à une restauration en mode de fonctionnement normal.

Pour restaurer ton service Active Directory, plusieurs scénarios peuvent être testés :
* **Scénario 1** : ton serveur est fonctionnel
* **Scénario 2** : ton serveur n'est pas fonctionnel

### Cas de serveur fonctionnel

✨Ouvre l'utilitaire `msconfig` pour accéder à la configuration du système. Dans cette console, sélectionne l'onglet **Démarrer** puis coche **Démarrage sécurisé** et sélectionne **Réparer Active Directory**. Ensuite, clique sur **Appliquer** puis sur **OK**.

![](images/cas-de-serveur-fonctionnel-1.png)

Lors du prochain redémarrage, le système démarrera un peu à la manière du **mode sans échec**, et ne démarrera pas les services Active Directory, ce qui permettra de les restaurer.

C'est ce que nous allons faire.

✨ Redémarre ton serveur.

Lors de la connexion, tu ne pourras pas te connecter au serveur avec un compte Active Directory étant donné que les services sont arrêtés.

Si tu essaies, tu obtiendras l'erreur suivante :

![](images/cas-de-serveur-fonctionnel-2.png)

Tu dois utiliser le compte **Administrateur local** de ton serveur pour pouvoir ouvrir une session. Tu devras aussi utiliser le mot de passe de restauration d'annuaire créé lors de la configuration du serveur en tant que contrôleur de domaine :

![](images/cas-de-serveur-fonctionnel-3.png)

Le fait de renseigner `.\administrateur` dans le champ **Login** permet d'indiquer au système d'utiliser le compte **Administrateur local**, contenu dans sa base SAM.
{:.alert-info}

✨ Ouvre la console `wbadmin.msc` pour accéder à la console Windows Server Backup.  
Sélectionne **Sauvegarde locale** dans le bandeau de gauche :

![](images/cas-de-serveur-fonctionnel-4.png)

✨ Clique sur **Récupérer** dans le volet **Actions** :

![](images/cas-de-serveur-fonctionnel-5.png)

Un assistant s'ouvre.

✨ **Mise en route** : Sélectionne **Ce serveur** :

![](images/cas-de-serveur-fonctionnel-6.png)

✨ **Sélectionner une date** : Si tu n'as qu'une seule sauvegarde, tu n'as pas le choix sur sa sélection :

![](images/cas-de-serveur-fonctionnel-7.png)

✨ **Sélectionner le type de récupération** : Sélectionne **Etat du système** :

![](images/cas-de-serveur-fonctionnel-8.png)

✨ **Sélectionner l'emplacement ...** : Choisir **Emplacement d'origine** sans oublier de cocher **Effectuer une restauration faisant autorité des fichiers Active Directory** :

![](images/cas-de-serveur-fonctionnel-9.png)

✨Pour finir, il suffit de cliquer sur **Récupérer** pour lancer le processus de restauration :

![](images/cas-de-serveur-fonctionnel-10.png)

### Cas de serveur non fonctionnel

Dans le cas où ton serveur est non fonctionnel, ou que ta base **NTDS.dit** est corrompue, **il faut booter sur une image ISO Windows afin d'accéder aux fonctionnalités de réparation du serveur**.

Selon l'hyperviseur que tu utilises, la procédure peut changer, mais le principe est le même.

Dans VMware Workstation, cela se passe comme ceci :

1. Dans les réglages du serveur AD, insère une image ISO Windows dans le lecteur DVD, et n'oublie pas de cocher la case "Connect at power on" :

    ![](images/cas-de-serveur-non-fonctionnel-1.png)

2. Dans le menu **VM** de l'hyperviseur, sélectionne **Power** puis **Power on to Firmware** (Tu peux aussi appuyer rapidement sur la **touche F8 lors du boot**) :

    ![](images/cas-de-serveur-non-fonctionnel-2.png)

3. Dans l'écran de boot, sélectionne ton CDROM, puis appuie rapidement sur une touche pour booter sur l'image ISO :

    ![](images/cas-de-serveur-non-fonctionnel-3.png)

✨ À partir de là, la démarche est d'accéder aux options de réparation Windows :

![](images/cas-de-serveur-non-fonctionnel-4.png)

![](images/cas-de-serveur-non-fonctionnel-5.png)

✨Sélectionne **Dépannage** puis **Récupération de l'image du système**, et enfin **Windows Server** :

![](images/cas-de-serveur-non-fonctionnel-6.png)  
![](images/cas-de-serveur-non-fonctionnel-7.png)  
![](images/cas-de-serveur-non-fonctionnel-8.png)

✨ Dans l'assistant de restauration, il suffit de sélectionner l'image de sauvegarde, et d'aller jusqu'au bout de la procédure en laissant les options par défaut :

![](images/cas-de-serveur-non-fonctionnel-9.png)

![](images/cas-de-serveur-non-fonctionnel-10.png)

![](images/cas-de-serveur-non-fonctionnel-11.png)

![](images/cas-de-serveur-non-fonctionnel-12.png)

✨ La restauration est en cours. À la fin de la restauration, redémarre le serveur :

![](images/cas-de-serveur-non-fonctionnel-13.png)

✨ Après le long processus de restauration, le serveur redémarre et on s’aperçoit que l’utilisateur a bien été restauré :

![](images/cas-de-serveur-non-fonctionnel-14.png)

## 🚀 Pour aller plus loin

Le principal inconvénient de cette méthode est que cela nous oblige à arrêter le service pour restaurer un seul objet.  
De plus, c'est une stratégie quelque peu radicale lorsqu'il s'agit simplement de restaurer des objets supprimés.

Depuis Windows Server 2008, il existe la corbeille AD qui stocke tous les objets AD qui ont été supprimés.

Pour mettre en place la corbeille AD, rien de bien compliqué.

✨ Ouvre le "Centre d'Administration Active Directory" (ADAC) :

![](images/pour-aller-plus-loin-1.png)

✨ Sélectionne le domaine racine pour pouvoir activer la corbeille :

![](images/pour-aller-plus-loin-2.png)

Le fait d’activer la corbeille met à jour le schéma de l’Active Directory et de ce fait, il ne sera plus possible de la désactiver.
{:.alert-warning}

![](images/pour-aller-plus-loin-3.png)

À présent, quand un objet AD est supprimé, l’objet est placé dans un état appelé **suppression logique** et il est déplacé vers le conteneur **Deleted Objects**.

Un objet supprimé reste dans le conteneur **Deleted objects** pendant le laps de temps défini dans la valeur de durée de vie d’un objet supprimé, qui par défaut est de **180 jours**.

✨ Tu peux supprimer à nouveau un utilisateur et vérifier qu'il apparaît bien dans ce conteneur.

![](images/pour-aller-plus-loin-4.png)

✨ Pour le restaurer, il suffit d’aller dans ce conteneur et de demander la restauration (en effectuant un clic droit sur l'objet) :

![](images/pour-aller-plus-loin-5.png)

Tous les attributs de l’objet supprimé sont préservés ce qui permet de restaurer l’objet dans le même état où il était avant sa suppression.

L’utilisateur a bien été restauré, on gagne ainsi un temps considérable et il n’est plus nécessaire d’arrêter le serveur pour restaurer les objets supprimés.

Il est aussi possible de restaurer un objet de l’AD à l'aide de l’exécutable `ldp.exe` qui fonctionne en mode CLI et qui donne la possibilité de restaurer un objet AD.

D’ailleurs la corbeille AD est tout simplement l’interface graphique de ldp.

Enfin, il nous est possible de sécuriser un peu plus nos objets AD.

Nous le savons, chaque Unité Organisationnelle est par défaut **protégée contre les suppressions accidentelles**. Il est également possible d’activer cet état pour un objet utilisateur.

✨ Dans la **console ADAC**, va dans les propriétés de l'objet en effectuant un clic droit :

![](images/pour-aller-plus-loin-6.png)

✨ Puis coche **Protéger contre la suppression accidentelle** :

![](images/pour-aller-plus-loin-7.png)

✨ Maintenant, lorsque tu vas vouloir supprimer l'objet, un message d'erreur apparaîtra :

![](images/pour-aller-plus-loin-8.png)

Le type de sauvegarde que nous avons abordé dans cette ressource est une sauvegarde manuelle.

Pour des sauvegardes régulières et automatisées, tu dois configurer une sauvegarde planifiée dans l'utilitaire **wbadmin.msc** :

![](images/pour-aller-plus-loin-9.png)

## 👎 Contraintes de Windows Server Backup

L'utilisation de Windows Server Backup présente plusieurs contraintes que les administrateurs doivent connaître avant de l'adopter comme solution de sauvegarde principale.

🔥Tout d'abord, cet outil est limité aux environnements Windows. Il sera alors nécessaire de multiplier les solutions de sauvegarde dans les environnements plus complexes.

🔥De plus, il n'est pas possible d'effectuer des sauvegardes directement sur des supports de stockage amovibles comme les bandes ou les disques RDX, ce qui peut poser problème pour certaines entreprises qui nécessitent une externalisation des sauvegardes.

🔥Disposer d'un fichier de backup "WindowsImageBackup" ne garantit pas à lui seul que tu puisses restaurer ton serveur convenablement. En effet, même si la restauration ne pose généralement pas de souci majeur sur le même serveur qu'à l'origine, cela devient complexe lorsque l'on souhaite restaurer la sauvegarde sur un serveur de destination différent, en cas de panne matérielle majeure par exemple. Windows Server Backup gère très mal ce cas de figure.

🔥En ce qui concerne la destination des sauvegardes, tu peux utiliser un dossier partagé sur un serveur distant, comme par exemple un NAS. Attention toutefois au versioning des backups, chaque backup va écraser le précédent. Il ne sera pas possible d'utiliser Windows Server Backup pour gérer la rotation des sauvegardes sur cet espace de stockage distant.  
Il faudra alors passer par des scripts pour gérer cette rotation, par exemple en copiant le dossier **WindowsImagesBackup** généré dans un autre espace de stockage afin qu'il ne se fasse pas écraser lors de la prochaine sauvegarde…  
Complexe à réaliser lorsque l'on introduit dans notre plan de sauvegarde des sauvegardes autres que la sauvegarde complète, comme par exemple la sauvegarde incrémentielle.

> Pour les entreprises qui nécessitent des fonctionnalités plus avancées, telles que la sauvegarde de bases de données spécifiques ou une gestion plus fine des rétentions, ou disposant d'environnements complexes, il peut être nécessaire de se tourner vers des solutions tierces.
