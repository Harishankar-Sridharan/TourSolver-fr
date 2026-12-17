# Planifier les équipes de nuit avec une heure de début d’optimisation

Démarrez votre optimisation à une heure de la journée, par exemple 18:00, pour que les équipes de nuit qui commencent avant minuit et finissent après soient planifiées correctement, et que les équipes de jour déjà rentrées passent automatiquement au jour suivant.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Définissez les horaires de travail de vos ressources, y compris les équipes de nuit, par exemple **22:00 – 06:00**. Voir [Modifier une ressource et les contraintes associées](../resource-and-vehicle-management/modifying-a-resource-and-associated-constraints.md).
* Ouvrez la fenêtre d’optimisation. Dans une simulation, sélectionnez les livraisons et cliquez sur **Optimiser**. La fenêtre affiche la période dans **Du** et **Au**, ainsi que l’**Heure de début** et l’**Heure de fin** de chaque livreur. Voir [Optimiser les livraisons](../simulation/simulation-deliveries-optimize.md).

<figure><img src="../.gitbook/assets/TSNightShift_Optimize_FR_001.jpg" alt="La fenêtre Optimisation avec les jours Du et Au et l’Heure de début et l’Heure de fin de chaque livreur"><figcaption></figcaption></figure>

## Aperçu des fonctionnalités

* **At time** : un nouveau champ à côté de la date de début du périmètre d’optimisation (**Starting on**). Il définit l’heure de la journée à laquelle le plan commence, par exemple **6:00 PM** pour la planification de ce soir.
* **Valeur par défaut 12:00 AM** : la valeur par défaut est **12:00 AM** (minuit). Avec cette valeur, vos plans existants fonctionnent exactement comme aujourd’hui.
* **Colonne Start day** : la liste des ressources affiche **D** (le premier jour du plan) ou **D+1** (le jour suivant) pour chaque ressource, pour que vous voyiez où chaque équipe est planifiée avant d’optimiser.
* **Passage automatique à D+1** : les ressources dont les horaires du jour 1 se terminent au plus tard à l’heure de début passent automatiquement à **D+1**. Vous n’avez plus à déplacer chaque équipe de jour au lendemain à la main.
* **Postes raccourcis** : un poste qui chevauche l’heure de début reste sur le jour 1 et est raccourci pour commencer à l’heure de début. Il affiche une étiquette **trimmed**.
* **Postes de nuit** : un poste qui se termine plus tôt qu’il ne commence, par exemple **22:00 – 06:00**, se termine le jour suivant. L’heure de fin affiche **(D+1)**.
* **Explication du jour de début** : survolez un badge **D** ou **D+1** pour voir la plage planifiée de la ressource et la raison de son jour de début.

<figure><img src="../.gitbook/assets/TSNightShift_001.jpg" alt="Les ressources du plan de ce soir avec des équipes de jour, une équipe du soir et des équipes de nuit, et l’étiquette Optimization from 6:00 PM"><figcaption></figcaption></figure>

## Définir l’heure de début de l’optimisation

1. Ouvrez le périmètre d’optimisation.
2. Dans **Starting on**, vérifiez le premier jour du plan, par exemple **Mon 12 Jan**.
3. À côté de **Starting on**, vérifiez le champ **At time**. Sa valeur par défaut est **12:00 AM**.

<figure><img src="../.gitbook/assets/TSNightShift_002.jpg" alt="La fenêtre Optimization scope avec Starting on Mon 12 Jan et le nouveau champ At time à sa valeur par défaut, 12:00 AM"><figcaption></figcaption></figure>

4. Dans **At time**, saisissez l’heure à laquelle la planification commence, par exemple **6:00 PM**.

### Résultat

La colonne **Start day** se met à jour instantanément :

* **Day van 04** (8:00 AM – 5:00 PM) et **Depot shuttle** (10:00 AM – 6:00 PM) se terminent au plus tard à 6:00 PM : ils passent à **D+1**.
* **Evening crew 2** (2:00 PM – 10:00 PM) chevauche 6:00 PM : elle reste sur **D**, raccourcie à **6:00 PM – 10:00 PM**.
* **Night crew A** (10:00 PM – 6:00 AM) et **Night crew B** (8:00 PM – 4:00 AM) commencent après 6:00 PM : elles restent sur **D**, et leur heure de fin affiche **(D+1)**.

<figure><img src="../.gitbook/assets/TSNightShift_003.jpg" alt="Le périmètre d’optimisation avec At time 6:00 PM et la liste Resources avec la colonne Start day : D+1 pour les équipes de jour, D avec l’étiquette trimmed pour l’équipe du soir, et D avec une fin (D+1) pour les équipes de nuit"><figcaption></figcaption></figure>

## Vérifier le jour de début de chaque ressource

1. Consultez la colonne **Start day** de la liste des ressources.
2. Vérifiez les postes raccourcis, par exemple **Evening crew 2**, qui commence à l’heure de début.

<figure><img src="../.gitbook/assets/TSNightShift_004.jpg" alt="La ligne Evening crew 2 mise en évidence, raccourcie à 6:00 PM – 10:00 PM et conservée sur le jour D"><figcaption></figcaption></figure>

3. Vérifiez les postes de nuit. La fin d’un poste comme **10:00 PM – 6:00 AM** se lit comme le jour suivant.

<figure><img src="../.gitbook/assets/TSNightShift_005.jpg" alt="La frise de Night crew A, qui commence à 10:00 PM le jour D et se termine à 6:00 AM le jour D+1"><figcaption></figcaption></figure>

### Résultat

Chaque ressource affiche **D** ou **D+1** dans la colonne **Start day**.

<figure><img src="../.gitbook/assets/TSNightShift_006.jpg" alt="La colonne Start day mise en évidence, avec D+1 ou D pour chaque ressource"><figcaption></figcaption></figure>

## Voir pourquoi une ressource commence le jour D ou D+1

1. Dans la liste des ressources, survolez le badge **D** ou **D+1** d’une ressource.

### Résultat

Une infobulle affiche la **Planned window** (plage planifiée) de la ressource et la raison de son jour de début. Par exemple :

* **Day van 04** : planifiée le **Tue 13 Jan · 8:00 AM – 5:00 PM**, car ses horaires du jour 1 se terminent à 5:00 PM, au plus tard au seuil de 6:00 PM.

<figure><img src="../.gitbook/assets/TSNightShift_007.jpg" alt="L’infobulle du badge D+1 de Day van 04 avec la plage planifiée Tue 13 Jan 8:00 AM – 5:00 PM et la raison"><figcaption></figcaption></figure>

* **Night crew A** : planifiée le **Mon 12 Jan · 10:00 PM – 6:00 AM (D+1)**, car elle commence après le seuil de 6:00 PM : elle reste sur le jour 1.

<figure><img src="../.gitbook/assets/TSNightShift_008.jpg" alt="L’infobulle du badge D de Night crew A avec la plage planifiée Mon 12 Jan 10:00 PM – 6:00 AM (D+1) et la raison"><figcaption></figcaption></figure>

## Revenir à l’heure de début par défaut

1. Dans **At time**, saisissez **12:00 AM**.

### Résultat

Toutes les ressources sont de nouveau sur le jour 1, et le plan fonctionne comme sans heure de début.

## Conseils

{% hint style="info" %}
**Rien ne change par défaut** : laissez **At time** à **12:00 AM** pour vos plans de jour. Définissez une heure de début uniquement pour les plans qui commencent le soir.
{% endhint %}

{% hint style="info" %}
**Vérifiez avant d’optimiser** : modifiez l’heure de début et consultez la colonne **Start day**. Elle se met à jour instantanément : vous voyez où chaque équipe est planifiée avant de cliquer sur **Optimize**.
{% endhint %}

{% hint style="info" %}
**Laissez chaque affectation s’expliquer** : survolez les badges de jour de début au lieu de vérifier à la main les horaires de chaque équipe.
{% endhint %}

## Rubriques connexes

* [Optimiser vos livraisons](optimize-your-deliveries.md)
* [Optimiser les livraisons](../simulation/simulation-deliveries-optimize.md)
* [Modifier une ressource et les contraintes associées](../resource-and-vehicle-management/modifying-a-resource-and-associated-constraints.md)
* [Version d’hiver 2027](../latest-updates/winter-release-2027.md)
