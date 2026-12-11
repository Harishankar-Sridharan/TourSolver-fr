# Démarrer les tournées depuis un dépôt avancé

Un **dépôt avancé** est un dépôt proche de la zone de livraison, où les marchandises attendent le chauffeur pour que la tournée démarre à côté du premier arrêt. Par exemple, un chauffeur qui livre en centre-ville ne part plus du dépôt principal pour charger : les marchandises sont apportées dans un dépôt avancé en ville, et la tournée démarre de là. Vous créez le dépôt avancé, choisissez les ressources qui peuvent l’utiliser, et le définissez comme point de départ des ressources, pour que l’optimisation planifie la tournée depuis le dépôt avancé. Les ressources peuvent aussi recharger au dépôt pendant la tournée.

## Avant de commencer

* Connectez-vous à **TourSolver** avec un profil utilisateur qui a accès à la page **Configuration** et à **Mes livreurs**.
* Configurez les ressources qui livrent la zone. Pour en savoir plus, consultez [Création d'une ressource](../resource-and-vehicle-management/creating-a-resource.md).
* Connaissez l’adresse du dépôt avancé et ses horaires d’ouverture.

## Aperçu des fonctionnalités

* **Dépôt avancé** : Un dépôt que vous ajoutez dans **Configuration** > **Véhicules et optimisation** > **Gérer les dépôts**, avec son adresse et ses horaires d’ouverture.
* **Affecter des ressources** : Les ressources qui peuvent utiliser le dépôt. Laissez vide pour que toutes les ressources puissent l’utiliser, ou sélectionnez les ressources de la zone, par exemple **Truck1**.
* **Disponibilité** : Réglez sur **Oui** pour rendre le dépôt disponible aux ressources qui lui sont affectées.
* **Durées de chargement** : **Durée de chargement/déchargement fixe**, **Durée de déchargement fixe** et **Durée de chargement/déchargement unitaire** ajoutent le temps passé au dépôt à la tournée planifiée.
* **Point de départ** : L’adresse où la ressource commence sa tournée. Indiquez l’adresse du dépôt avancé.
* **Première étape au dépôt** et **Dernière étape au dépôt** : Des réglages de la ressource qui la font charger au dépôt avant sa première visite, et revenir au dépôt après sa dernière visite.
* **Rechargement/Déchargement** et **Nombre maximum de rechargements/déchargements** : Des réglages de la ressource qui lui permettent de revenir à un dépôt pendant la tournée pour recharger, et limitent le nombre de rechargements par jour.

## Créer le dépôt avancé

1. Allez dans **Configuration**. Sous **Véhicules et optimisation**, cliquez sur **Gérer les dépôts**.
2. Cliquez sur **Actions**, puis sur **Ajouter**.

![Le menu Actions de la page Gérer les dépôts](../.gitbook/assets/TSForwardDepot_FR_001.jpg)

3. Dans l’onglet **Général**, saisissez le **Nom** du dépôt, par exemple **Washington forward depot**.
4. Dans **Adresse**, sélectionnez le pays, saisissez l’adresse du dépôt, puis sélectionnez-la dans la liste.
5. Dans **Affecter des ressources**, sélectionnez les ressources qui chargent à ce dépôt.
6. Réglez **Disponibilité** sur **Oui**.

![L’onglet Général d’un nouveau dépôt](../.gitbook/assets/TSForwardDepot_FR_002.jpg)

7. Faites défiler et saisissez le temps nécessaire pour charger le véhicule dans **Durée de chargement/déchargement fixe**, par exemple **00:20:00**. Vous pouvez aussi saisir une **Durée de déchargement fixe** et une **Durée de chargement/déchargement unitaire**.

![Les durées de chargement du dépôt](../.gitbook/assets/TSForwardDepot_FR_003.jpg)

8. Cliquez sur l’onglet **Planning**, et saisissez les jours et horaires d’ouverture du dépôt. Pour en savoir plus, consultez [Planifier les rechargements, le multi-dépôt et les tournées avec nuitées](plan-reloads-multi-depot-and-overnight-routes.md).
9. Cliquez sur **Ajouter**.

### Résultat

Le dépôt avancé est ajouté à la liste **Gérer les dépôts**, et son emplacement s’affiche sur la carte.

## Démarrer une ressource au dépôt avancé

1. Allez dans **Mes livreurs**, puis cliquez sur l’icône **Ouvrir** de l’équipe pour voir ses ressources.
2. Cliquez sur l’icône **Modifier** de la ressource.
3. Dans l’onglet **Général**, cliquez sur l’icône **Modifier** de **Point de départ**.
4. Sélectionnez le pays, saisissez l’adresse du dépôt avancé, puis sélectionnez-la dans la liste.

![Le Point de départ d’une ressource](../.gitbook/assets/TSForwardDepot_FR_004.jpg)

5. Cliquez sur l’onglet **Chargement Déchargement**.
6. Réglez **Première étape au dépôt** sur **Oui**, pour que la ressource charge au dépôt avant sa première visite.
7. Réglez **Dernière étape au dépôt** sur **Oui** si la ressource doit revenir au dépôt après sa dernière visite.
8. Pour permettre à la ressource de recharger au dépôt pendant la tournée, réglez **Rechargement/Déchargement** sur **Oui**, et saisissez le **Nombre maximum de rechargements/déchargements** par jour si nécessaire.

![L’onglet Chargement Déchargement d’une ressource](../.gitbook/assets/TSForwardDepot_FR_005.jpg)

9. Cliquez sur **Enregistrer**.

### Résultat

La ressource commence sa tournée au dépôt avancé. La liste des ressources de l’équipe affiche l’adresse du dépôt avancé, et la prochaine optimisation planifie la tournée depuis ce dépôt, avec le temps de chargement au dépôt avant la première visite.

## Conseils

{% hint style="info" %}
**Même adresse** : Utilisez exactement la même adresse pour le dépôt et pour le **Point de départ** des ressources, pour que la tournée démarre au dépôt.
{% endhint %}

{% hint style="warning" %}
**Rechargements et première et dernière étape** : Si **Première étape au dépôt** et **Dernière étape au dépôt** sont tous deux réglés sur **Oui**, la ressource ne recharge jamais pendant la tournée. Pour planifier des rechargements pendant la tournée, consultez [Planifier les rechargements, le multi-dépôt et les tournées avec nuitées](plan-reloads-multi-depot-and-overnight-routes.md).
{% endhint %}

{% hint style="warning" %}
**Dépôt non utilisé** : Si l’optimisation n’utilise pas le dépôt avancé, vérifiez que sa **Disponibilité** est **Oui**, que la ressource figure dans **Affecter des ressources**, et que le dépôt est ouvert le jour de la tournée.
{% endhint %}

## Rubriques connexes

* [Créer un dépôt](../import-and-data-setup/create-a-depot.md)
* [Planifier les rechargements, le multi-dépôt et les tournées avec nuitées](plan-reloads-multi-depot-and-overnight-routes.md)
* [Modifier une ressource et les contraintes associées](../resource-and-vehicle-management/modifying-a-resource-and-associated-constraints.md)
* [Configurer des vitesses variables](../resource-and-vehicle-management/configure-variable-speeds.md)
