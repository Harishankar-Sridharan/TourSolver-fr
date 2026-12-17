# Modifier les plages d’ouverture

Définissez les horaires d’ouverture, les plages de service et les horaires récurrents de vos véhicules, ressources et dépôts dans un éditeur plus clair et plus cohérent.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Ouvrez l’élément dont vous voulez modifier les horaires, par exemple un dépôt : accédez à **Configuration** > **Gérer les dépôts**, cliquez sur l’icône de modification du dépôt et ouvrez l’onglet **Planning**. Aujourd’hui, l’onglet liste les **Jours d’ouverture** et les **Horaires d’ouverture Début** et **Fin** sous forme de champs numérotés. Voir [Créer un dépôt](../import-and-data-setup/create-a-depot.md).

<figure><img src="../.gitbook/assets/TSOpeningWindow_Real_FR_001.jpg" alt="L’onglet Planning d’un dépôt avec les champs Jours d’ouverture 1, Horaires d’ouverture 1 Début et Horaires d’ouverture 1 Fin, et l’interrupteur Avancé"><figcaption></figcaption></figure>

## Aperçu des fonctionnalités

* **Un seul éditeur partout** : le même éditeur **Opening window** est utilisé pour les véhicules, les ressources et les dépôts.
* **Onglets** : **Opening hours** pour les horaires quotidiens, **Shift windows** pour les plages de service et **Recurring** pour les horaires qui se répètent.
* **Vue semaine** : chaque jour de **Mon** à **Sun** affiche sa plage d’ouverture sous forme de barre sur une échelle de temps, par exemple **08:00 – 18:00**. Un jour sans plage affiche **Closed**.
* **Horaires récurrents** : l’étiquette **Repeats every week** indique que les horaires s’appliquent chaque semaine.

<figure><img src="../.gitbook/assets/TSOpeningWindow_001.jpg" alt="L’éditeur Opening window de Depot North avec les onglets Opening hours, Shift windows et Recurring et une semaine vide du lundi au dimanche, avec le dimanche Closed"><figcaption></figcaption></figure>

## Définir les horaires d’ouverture

1. Ouvrez l’éditeur **Opening window** du véhicule, de la ressource ou du dépôt, par exemple **Depot North**.
2. Dans l’onglet **Opening hours**, définissez la plage de chaque jour, par exemple **08:00 – 18:00** du lundi au jeudi.
3. Définissez les jours aux horaires différents, par exemple **08:00 – 20:00** le vendredi et **09:00 – 13:00** le samedi.
4. Laissez les jours sans plage sur **Closed**, par exemple le dimanche.

### Résultat

Chaque jour affiche sa plage sous forme de barre sur l’échelle de temps, et les horaires affichent **Repeats every week**.

<figure><img src="../.gitbook/assets/TSOpeningWindow_002.jpg" alt="Les plages d’ouverture de Depot North avec 08:00 – 18:00 du lundi au jeudi, 08:00 – 20:00 le vendredi, 09:00 – 13:00 le samedi, le dimanche Closed et l’étiquette Repeats every week"><figcaption></figcaption></figure>

## Définir les plages de service et les horaires récurrents

1. Ouvrez l’onglet **Shift windows** pour définir les plages de service de l’élément.
2. Ouvrez l’onglet **Recurring** pour définir des horaires qui se répètent.

### Résultat

L’éditeur affiche les plages de service et les horaires récurrents dans la même vue semaine que les horaires d’ouverture.

## Conseils

{% hint style="info" %}
**Vérifiez toute la semaine d’un coup** : la vue semaine affiche chaque jour sur la même échelle de temps, ce qui vous permet de repérer immédiatement les trous et les journées tardives.
{% endhint %}

{% hint style="info" %}
**Les mêmes étapes pour chaque élément** : l’éditeur fonctionne de la même façon pour les véhicules, les ressources et les dépôts, ce qui vous permet de définir tous les horaires de la même manière.
{% endhint %}

## Rubriques connexes

* [Créer un dépôt](../import-and-data-setup/create-a-depot.md)
* [Création d'une ressource](creating-a-resource.md)
* [Modifier une ressource et les contraintes associées](modifying-a-resource-and-associated-constraints.md)
* [Version d’hiver 2027](../latest-updates/winter-release-2027.md)
