# Modifier les véhicules depuis une simulation

Testez les contraintes de vos véhicules sans quitter votre simulation ni toucher à vos paramètres permanents, puis appliquez aux paramètres permanents des véhicules les changements qui fonctionnent.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Optimisez vos livraisons et ouvrez la simulation. Voir [Optimiser vos livraisons](optimize-your-deliveries.md).
* Pour vérifier les véhicules utilisés par l’optimisation, cliquez sur l’icône du camion (**Voir les véhicules utilisés et non utilisés dans l’optimisation**) dans la barre d’outils de la simulation. La fenêtre **Utilisation des véhicules** liste chaque véhicule avec son utilisateur, son statut (**Utilisé** ou **Non utilisé**) et son nombre de tournées.

<figure><img src="../.gitbook/assets/TSEditVehicles_Usage_FR_001.jpg" alt="La fenêtre Utilisation des véhicules avec le nom du véhicule, l’utilisateur, le statut et le nombre de tournées de chaque véhicule"><figcaption></figcaption></figure>

## Aperçu des fonctionnalités

* **Éditeur de véhicules dans la simulation** : le bouton **Edit vehicles** ouvre l’éditeur complet du véhicule par-dessus les résultats de votre simulation, pour que vous n’ayez pas à quitter la simulation pour modifier le véhicule.
* **Contraintes d’optimisation modifiables** : l’éditeur comporte les onglets **Time windows**, **Capacity**, **Skills**, **Breaks** et **Costs**. Vous pouvez modifier les horaires de travail, la capacité en kg et en m³, les compétences et les pauses de chaque véhicule.
* **Modifications limitées à la simulation** : le message **Changes stay in this simulation** vous rappelle que vos modifications s’appliquent uniquement à cette simulation. Les paramètres permanents du véhicule et vos autres simulations ne changent pas.
* **Réoptimiser** : relancez l’optimisation immédiatement et observez l’effet de chaque changement sur les visites servies, la distance totale et les visites en retard.
* **Badge Modified** : les véhicules que vous avez modifiés dans la simulation affichent un badge **Modified**, pour les distinguer des véhicules qui utilisent leurs paramètres permanents.
* **Appliquer aux paramètres permanents** : lorsqu’un scénario fonctionne, copiez les changements des véhicules sélectionnés dans leurs paramètres permanents, après confirmation.

<figure><img src="../.gitbook/assets/TSEditVehicles_001.jpg" alt="Une simulation avec les boutons Edit vehicles, Reoptimize et Export, la liste des véhicules et la carte"><figcaption></figcaption></figure>

## Ouvrir l’éditeur de véhicules

1. Dans la simulation, cliquez sur **Edit vehicles**.
2. Dans l’éditeur, sélectionnez le véhicule à modifier, par exemple **Van 3 · R. Martin**.

<figure><img src="../.gitbook/assets/TSEditVehicles_002.jpg" alt="Le panneau Edit vehicles avec le message Changes stay in this simulation, le véhicule Van 3 R. Martin et les onglets Time windows, Capacity, Skills, Breaks et Costs"><figcaption></figcaption></figure>

## Modifier les contraintes d’un véhicule

1. Dans **Working hours**, modifiez l’heure de début ou de fin, par exemple de **08:00** à **07:00**.
2. Dans **Capacity**, modifiez le poids ou le volume, par exemple de **1 200 kg** à **1 500 kg**.

<figure><img src="../.gitbook/assets/TSEditVehicles_003.jpg" alt="L’onglet Capacity avec les horaires de travail modifiés à 07:00 et la capacité en cours de modification"><figcaption></figcaption></figure>

3. Dans **Skills**, cliquez sur **+ Add skill** et sélectionnez une compétence, par exemple **Refrigerated**.
4. Dans **Breaks**, vérifiez ou modifiez les pauses, par exemple **Lunch 12:00 – 12:45**.
5. Cliquez sur **Apply to simulation**.

<figure><img src="../.gitbook/assets/TSEditVehicles_004.jpg" alt="L’onglet Skills avec les compétences Tail lift et Refrigerated et la pause déjeuner, les valeurs modifiées étant mises en évidence"><figcaption></figcaption></figure>

### Résultat

Les changements s’appliquent uniquement à cette simulation. Le véhicule est marqué **Modified** dans cette simulation, tandis que ses paramètres permanents et vos autres simulations restent **Unchanged**.

<figure><img src="../.gitbook/assets/TSEditVehicles_005.jpg" alt="La simulation affiche Van 3 comme Modified avec un début à 07:00, une capacité de 1 500 kg et les compétences Tail lift et Refrigerated, tandis que les paramètres permanents et les autres simulations sont Unchanged"><figcaption></figcaption></figure>

## Réoptimiser la simulation

1. Cliquez sur **Reoptimize**.

### Résultat

Les indicateurs montrent l’effet de vos changements, par exemple plus de visites servies, une distance totale plus courte et moins de visites en retard.

<figure><img src="../.gitbook/assets/TSEditVehicles_006.jpg" alt="La simulation réoptimisée avec 768 km, soit 44 km de moins, et 2 visites en retard, soit 7 de moins, et le badge Modified sur Van 3"><figcaption></figcaption></figure>

## Vérifier les véhicules modifiés

1. Consultez la liste des véhicules de la simulation.

### Résultat

Les véhicules que vous avez modifiés dans la simulation affichent un badge **Modified**. Les autres véhicules utilisent leurs paramètres permanents.

<figure><img src="../.gitbook/assets/TSEditVehicles_007.jpg" alt="La liste des véhicules avec un badge Modified sur Van 3 et Van 5"><figcaption></figcaption></figure>

## Appliquer les changements aux paramètres permanents

1. Cochez les cases des véhicules **Modified** dont vous voulez conserver les changements.
2. Cliquez sur **Push to permanent settings**.
3. Dans la fenêtre **Push to permanent settings?**, vérifiez le résumé des changements de chaque véhicule.
4. Cliquez sur **Confirm and push**.

<figure><img src="../.gitbook/assets/TSEditVehicles_008.jpg" alt="La fenêtre Push to permanent settings avec les changements de Van 3 et Van 5, et les boutons Cancel et Confirm and push"><figcaption></figcaption></figure>

### Résultat

Les changements de la simulation deviennent les paramètres permanents des véhicules sélectionnés.

{% hint style="warning" %}
**Changement permanent** : une fois appliqués, les nouveaux paramètres valent pour les prochaines simulations qui utilisent ces véhicules. Vérifiez le résumé avant de cliquer sur **Confirm and push**, ou cliquez sur **Cancel** pour conserver les paramètres permanents tels quels.
{% endhint %}

## Conseils

{% hint style="info" %}
**Planifiez librement** : utilisez l’éditeur pour tester des scénarios, par exemple un début plus tôt ou une capacité plus grande. Vos paramètres permanents restent intacts tant que vous ne les appliquez pas.
{% endhint %}

{% hint style="info" %}
**Comparez avant d’appliquer** : réoptimisez après chaque changement et comparez les visites servies, la distance totale et les visites en retard avant d’appliquer les changements.
{% endhint %}

{% hint style="info" %}
**N’appliquez que ce qui fonctionne** : sélectionnez uniquement les véhicules dont vous avez validé les changements. Les autres véhicules **Modified** conservent leurs changements dans cette simulation uniquement.
{% endhint %}

## Rubriques connexes

* [Modifier une ressource et les contraintes associées](../resource-and-vehicle-management/modifying-a-resource-and-associated-constraints.md)
* [Optimiser vos livraisons](optimize-your-deliveries.md)
* [Modifier les tournées manuellement : réordonner, verrouiller et annuler](edit-routes-manually-reorder-lock-and-undo.md)
* [Version d’hiver 2027](../latest-updates/winter-release-2027.md)
