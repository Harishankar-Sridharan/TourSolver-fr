# Déplacer une visite vers une autre tournée

Cette page explique comment déplacer une visite d’une tournée vers une autre avec **Affecter des livraisons**. Vous choisissez la tournée d’un autre livreur ou d’un autre jour, et vous y placez la visite.

## Avant de commencer

* Ouvrez une simulation. Voir [Simulation](simulation.md).
* Vérifiez que le livreur et le jour souhaités ont déjà une tournée dans le panneau **Tournées**. Vous ne pouvez affecter une visite qu’à une tournée qui existe.

## Étapes

1. Accédez à **Simulation** > **Livraisons**.
2. Cochez la case de la visite que vous souhaitez déplacer.
3. Cliquez sur la flèche déroulante **Livraisons**, puis sur **Affecter des livraisons**.

![Le menu Livraisons avec Affecter des livraisons, une visite étant sélectionnée](../.gitbook/assets/ts-move-visit-deliveries-menu.png)

4. Sur la page **Affecter une livraison à une tournée**, sélectionnez le livreur de la tournée qui doit réaliser la visite, par exemple **Truck13**, et le jour dans le champ de date. La carte affiche la tournée que vous choisissez.
5. Repérez votre visite sur la première ligne du tableau. Elle est mise en évidence, son **État** est **À placer**, et le badge en haut à droite affiche **1 à placer**.
6. Faites glisser la ligne mise en évidence sous la ligne **Départ**, à la position où vous souhaitez la visite dans la tournée. Le tableau liste les arrêts de la tournée avec leur **Départ**, leur **Durée réelle de visite**, leur **Durée de conduite** et leur **Quantité**.
7. Cliquez sur **Affecter** en bas de la page. Pour quitter la page sans modification, cliquez sur **Annuler**.

![La page Affecter une livraison à une tournée avec la visite à placer au-dessus de la ligne Départ de Truck13](../.gitbook/assets/ts-move-visit-assign-page.png)

## Résultat

La visite se trouve dans la tournée que vous avez choisie. Vérifiez-le dans les colonnes **Affecté à**, **Jour planifié** et **Heure planifiée** du panneau **Livraisons**, et dans le panneau **Tournées**.

## Conseils

{% hint style="warning" %}
**Lignes au-dessus du départ** : les visites que vous laissez au-dessus de la ligne **Départ** ne sont pas affectées. Elles restent non planifiées.
{% endhint %}

{% hint style="info" %}
**Un livreur sans tournée** : si le livreur ou le jour n’a pas de tournée dans le panneau **Tournées**, vous ne pouvez pas lui affecter la visite. Voir [Modifier les tournées manuellement : réordonner, verrouiller et annuler](../operations-and-route-management/edit-routes-manually-reorder-lock-and-undo.md).
{% endhint %}

## Rubriques connexes

* [Affecter des livraisons à une tournée](simulation-deliveries-assign.md)
* [Désaffecter des livraisons](simulation-deliveries-unassign.md)
* [Gérer les tournées](simulation-routes.md)
* [Afficher une tournée](simulation-routes-view-route.md)
