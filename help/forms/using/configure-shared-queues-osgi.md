---
title: Configuration des files d’attente partagées
description: Découvrez comment utiliser les files d’attente partagées pour les processus orientés formulaire dans AEM Forms on OSGi.
topic-tags: process
products: SG_EXPERIENCEMANAGER/6.5/FORMS
docset: aem65
exl-id: 72cd0594-8b5e-4d14-bc6f-bca26bae50f2
solution: Experience Manager, Experience Manager Forms
feature: Adaptive Forms,AEM Forms on OSGi
role: Admin, User, Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: e8f6de9b-cf88-4405-8d10-15efa08c230e
    internal-label: Experience Manager Forms
feature_v2:
  - id: 8c4fb903-572c-5473-ad45-8ebb0d5d8134
    internal-label: AEM Forms on OSGi
  - id: e72c079d-d036-46d5-b43d-29b276a174c2
    internal-label: Authoring and publishing content
subfeature_v2:
  - id: a26f372d-6d7c-452b-81df-594dd4365ae1
    internal-label: Adaptive Forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 1880cdd6fa659c17e8efb3854b9b9441ff22c2b2
workflow-type: tm+mt
source-wordcount: '847'
ht-degree: 100%
---
# Partage et demande d’accès aux éléments de la boîte de réception d’un utilisateur {#share-and-request-access}

Une file d’attente est une liste d’éléments dans une boîte de réception AEM d’un utilisateur. Il peut s’agir d’éléments affectés à un utilisateur ou d’éléments partagés avec le groupe auquel un utilisateur appartient. Vous pouvez accéder à votre boîte de réception pour afficher un l’élément et exécuter une action dessus, par exemple le partager avec un autre utilisateur.

Vous pouvez également partager vos éléments de boîte de réception avec un autre utilisateur. Une fois qu’un autre utilisateur a accès à vos éléments de boîte de réception, il peut s’attribuer des éléments partagés et exécuter des actions dessus. De même, vous pouvez demander l’accès aux éléments de boîte de réception à d’autres utilisateurs.

## Prérequis {#pre-requisites}

L’utilisateur connecté doit être membre du groupe `workflow-users`. Il peut partager des éléments ou demander l’accès aux éléments uniquement des utilisateurs sur lesquels il dispose d’autorisations en lecture ou uniquement des utilisateurs ayant activé le profil public.

## Partage d’un ou de tous les éléments de votre boîte de réception avec un autre utilisateur

La boîte de réception AEM vous permet de partager un ou tous les éléments avec un autre utilisateur ou une autre utilisatrice.

### Partage de tous les éléments de la boîte de réception

Pour partager tous les éléments d’une boîte de réception avec un autre utilisateur, procédez comme suit :

1. Connectez-vous à l’instance AEM. Sélectionnez l’icône ![Boîte de réception](assets/bell.svg), puis **[!UICONTROL Afficher tout]**. La liste des éléments de votre boîte de réception s’affiche.
1. Sélectionnez l’icône ![Sélecteur de vue](assets/viewlist.svg) ou ![Sélecteur de vue](assets/calendar.svg) en regard du bouton **[!UICONTROL Créer]**, puis sélectionnez **[!UICONTROL Paramètres]**. La boîte de dialogue des paramètres apparaît.
1. Ouvrez l’onglet **[!UICONTROL Partager]** dans la boîte de dialogue des paramètres.
1. Entrez le nom d’un utilisateur ou d’une utilisatrice dans la zone de texte **[!UICONTROL Accorder l’accès à vos éléments de boîte de réception]** et sélectionnez **[!UICONTROL Accorder]**. Répétez l’étape pour ajouter d’autres utilisateurs. Tous les utilisateurs ayant accès à vos éléments apparaissent sous la section **Nom d’utilisateur**.
1. Sélectionnez **[!UICONTROL Enregistrer]**.

>[!NOTE]
>
>(Pour les éléments de processus orienté formulaire uniquement) Activez l’option **[Autoriser les personnes désignées à partager via la boîte de réception](aem-forms-workflow-step-reference.md)** de l’étape **Affecter une tâche** dans le processus. Seuls les éléments pour lesquels cette option est activée s’affichent pour les autres utilisateurs.

### Partage d’éléments individuels

Pour partager un élément de boîte de réception avec un autre utilisateur, procédez comme suit :

1. Connectez-vous à l’instance AEM. Sélectionnez l’icône ![Boîte de réception](assets/bell.svg), puis **[!UICONTROL Afficher tout]**. La liste des éléments de votre boîte de réception s’affiche.
1. Sélectionnez un élément et puis sélectionnez **[!UICONTROL Partager]**. Une boîte de dialogue s’affiche.
1. Saisissez le nom d’un utilisateur ou d’une utilisatrice dans la zone de texte Ajouter des utilisateurs ou des utilisatrices pour le partage de cet élément et sélectionnez **[!UICONTROL Ajouter]**. Répétez l’étape pour ajouter d’autres utilisateurs. Tous les utilisateurs ayant accès à vos éléments apparaissent sous la section **[!UICONTROL Nom d’utilisateur]**.
1. Sélectionnez **[!UICONTROL Enregistrer]**.


>[!NOTE]
>
>(Pour les éléments de processus orienté formulaire uniquement) Activez l’option **[Autoriser les personnes désignées à partager explicitement dans la boîte de réception](aem-forms-workflow-step-reference.md)** de l’étape **Affecter une tâche** dans le processus. Seuls les éléments pour lesquels cette option est activée s’affichent pour les autres utilisateurs.

## Demande d’accès aux éléments de la boîte de réception {#request-access}

Vous pouvez demander l’accès aux éléments de la boîte de réception d’un autre utilisateur. Une fois l’accès accordé, vous pouvez afficher, demander et exécuter des actions appropriées sur les éléments partagés. Pour demander l’accès aux éléments de la boîte de réception d’un autre utilisateur, procédez comme suit :

1. Connectez-vous à l’instance AEM. Sélectionnez l’icône ![Sélecteur de vue](assets/bell.svg), puis sélectionnez **[!UICONTROL Afficher tout]**.
1. Sélectionnez ![Sélecteur de vue](assets/viewlist.svg) ou l’icône ![Sélecteur de vue](assets/calendar.svg) à côté du bouton **[!UICONTROL Créer]**, puis sélectionnez **[!UICONTROL Paramètres]**. La boîte de dialogue des paramètres apparaît.
1. Saisissez le nom d’un utilisateur ou d’une utilisatrice dans la zone de texte **[!UICONTROL Demander l’accès aux éléments de la boîte de réception de l’utilisateur]** et sélectionnez **[!UICONTROL Demander]**. Une demande est envoyée à l’utilisateur et le statut de la demande est affiché à côté du nom de l’utilisateur. Répétez l’étape pour ajouter d’autres utilisateurs.
1. Sélectionnez **[!UICONTROL Enregistrer]**. La demande est envoyée en tant qu’élément de boîte de réception aux utilisateurs et utilisatrices. L’utilisateur ou l’utilisatrice peut sélectionner l’élément, puis Approuver ou Rejeter pour accorder ou refuser l’accès.


## S’attribuer des éléments partagés par d’autres utilisateurs {#claim-items}

Vous ne pouvez commencer à travailler sur un élément partagé qu’après vous l‘être attribué. Cela empêche plusieurs utilisateurs de travailler sur un seul et même élément. Pour vous attribuer un élément, procédez comme suit :

1. Connectez-vous à l’instance AEM. Sélectionnez l’icône ![Boîte de réception](assets/bell.svg), puis **[!UICONTROL Afficher tout]**.
1. Sélectionnez l’icône ![Contenu uniquement](assets/railleft.svg) pour ouvrir le sélecteur de filtres.
1. Sélectionnez la liste déroulante **[!UICONTROL Sélectionner la personne désignée]** pour afficher et sélectionner les utilisateurs et utilisatrices ayant partagé les éléments de leur boîte de réception avec vous.
1. Sélectionnez un élément, puis **[!UICONTROL S’attribuer]**. L’élément est ajouté à votre boîte de réception.

## Libération des éléments attribués {#release-items}

Vous ne pouvez travailler sur un élément partagé qu’après vous l’être attribué. Les autres utilisateurs ne peuvent pas afficher ni travailler sur un élément que vous vous êtes attribué. Si vous ne pouvez pas continuer à travailler sur un élément, vous pouvez le remettre dans le pool.   Une fois l’élément libéré, d’autres utilisateurs peuvent se l’attribuer et travailler dessus :

Pour libérer un élément, procédez comme suit :

1. Connectez-vous à l’instance AEM. Sélectionnez l’icône ![Boîte de réception](assets/bell.svg), puis **[!UICONTROL Afficher tout]**. La liste des éléments de votre boîte de réception s’affiche.
1. Sélectionnez l’élément à libérer, puis **[!UICONTROL Annuler l’attribution]**. L’élément est de nouveau ajouté au pool. D’autres personnes peuvent maintenant se l’attribuer.

## Limites {#limitations}

* Le partage d’éléments avec un groupe n’est pas pris en charge.
* Le partage de tâches de projet n’est pas pris en charge.
