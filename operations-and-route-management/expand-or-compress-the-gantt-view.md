# Agrandir ou réduire la vue Gantt

Donnez plus de place à la frise chronologique de votre tableau des tournées en un clic, pour lire l’horaire de chaque arrêt sans redimensionner les panneaux.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Ouvrez un tableau des tournées dans la vue Gantt : le panneau **Tournées** d’une simulation (icône Gantt), ou l’onglet **Planning** de la page **Réalisation**. Voir [Optimiser vos livraisons](optimize-your-deliveries.md).

<figure><img src="../.gitbook/assets/TSGanttExpand_Routes_FR_001.jpg" alt="Le panneau Tournées d’une simulation dans la vue Gantt, avec les colonnes Date et Nom à côté de la frise chronologique"><figcaption></figcaption></figure>

## Aperçu des fonctionnalités

* **Bouton Agrandir/Réduire** : un bouton icône dans l’en-tête du tableau des tournées, à côté du menu des actions sur les tournées. Il n’a pas de libellé : il affiche une double flèche (**↔**) pour agrandir la vue Gantt, et deux flèches qui pointent l’une vers l’autre (**→|←**) pour la réduire à nouveau.
* **Mode réduit** : le mode par défaut. Les colonnes **Date** et **Livreur** partagent la largeur du tableau avec la frise chronologique, si bien que les arrêts d’une tournée peuvent paraître serrés.
* **Mode agrandi** : les colonnes **Date** et **Livreur** sont masquées et l’axe du temps occupe la largeur libérée. Le nom de la tournée, les cases à cocher et les icônes de statut restent visibles. La disposition des panneaux ne change pas.
* **Infobulle de la tournée** : survolez l’icône d’information d’une tournée pour afficher son nom, son livreur, sa date, son statut et ses alertes, même lorsque les colonnes **Date** et **Livreur** sont masquées.
* **Choix enregistré** : TourSolver mémorise le mode pour chaque utilisateur et pour chaque page. À votre retour, la vue Gantt s’ouvre telle que vous l’avez laissée.
* **Disponible sur** : l’onglet **Planning** de la page **Réalisation** et le panneau **Tournées** d’une simulation.

<figure><img src="../.gitbook/assets/TSGanttExpand_001.jpg" alt="Le tableau des tournées en mode réduit, avec les colonnes Date et Livreur mises en évidence à côté d’une frise chronologique étroite"><figcaption></figcaption></figure>

## Agrandir la vue Gantt

1. Ouvrez le tableau des tournées dans la vue Gantt.
2. Dans l’en-tête du tableau des tournées, cliquez sur le bouton d’agrandissement (**↔**) à côté du menu des actions sur les tournées.

<figure><img src="../.gitbook/assets/TSGanttExpand_002.jpg" alt="Le bouton d’agrandissement avec une double flèche dans l’en-tête du tableau des tournées, à côté du menu des actions sur les tournées"><figcaption></figcaption></figure>

### Résultat

Les colonnes **Date** et **Livreur** sont masquées et l’axe du temps utilise la largeur libérée. Les arrêts numérotés de chaque tournée sont plus espacés, ce qui vous permet de lire l’horaire de chaque arrêt d’un coup d’œil.

<figure><img src="../.gitbook/assets/TSGanttExpand_003.jpg" alt="Le tableau des tournées en mode agrandi, avec un axe du temps plus large de 07:00 à 17:00 et des arrêts numérotés"><figcaption></figcaption></figure>

## Consulter les détails d’une tournée en mode agrandi

1. Survolez l’icône d’information à côté du nom de la tournée.

### Résultat

Une infobulle affiche le nom de la tournée, le livreur, la date, le statut et les alertes de la tournée, par exemple **Planifiée, avec alerte** et **Arrivée tardive à l’arrêt 7**.

<figure><img src="../.gitbook/assets/TSGanttExpand_004.jpg" alt="L’infobulle de la tournée R02 Riverside avec son livreur, sa date, son statut et son alerte"><figcaption></figcaption></figure>

## Réduire la vue Gantt

1. Cliquez sur le bouton de réduction (**→|←**), au même endroit dans l’en-tête du tableau des tournées.

### Résultat

Les colonnes **Date** et **Livreur** s’affichent de nouveau à côté de la frise chronologique.

## Utiliser le bouton dans une simulation

1. Ouvrez une simulation et accédez au panneau **Tournées** dans la vue Gantt.
2. Cliquez sur le bouton d’agrandissement (**↔**) à côté du menu **Tournées**.

### Résultat

Le bouton fonctionne de la même façon que dans l’onglet **Planning** de la page **Réalisation**, et TourSolver enregistre aussi votre choix pour la page de simulation.

<figure><img src="../.gitbook/assets/TSGanttExpand_005.jpg" alt="Le tableau des tournées de la simulation en mode agrandi"><figcaption></figcaption></figure>

## Conseils

{% hint style="info" %}
**Rien à reconfigurer** : le mode est enregistré pour chaque utilisateur et pour chaque page. Fermez TourSolver et revenez le lendemain : la vue Gantt s’ouvre exactement telle que vous l’avez laissée.
{% endhint %}

{% hint style="info" %}
**Gardez les informations clés à portée de main** : en mode agrandi, survolez l’icône d’information d’une tournée au lieu de revenir au mode réduit pour lire le livreur ou la date.
{% endhint %}

{% hint style="info" %}
**Vérifiez les horaires avant de partager** : agrandissez la vue Gantt pour vérifier l’horaire de chaque arrêt de vos tournées avant de les partager avec l’application mobile.
{% endhint %}

## Rubriques connexes

* [Optimiser vos livraisons](optimize-your-deliveries.md)
* [Modifier les tournées manuellement : réordonner, verrouiller et annuler](edit-routes-manually-reorder-lock-and-undo.md)
* [Gérer les tournées](../simulation/simulation-routes.md)
* [Partager une tournée avec l'application mobile](share-a-tour-with-the-mobile-app.md)
* [Version d’hiver 2027](../latest-updates/winter-release-2027.md)
