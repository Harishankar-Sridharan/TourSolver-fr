# Créer un dépôt

Créez, importez et exportez les dépôts (entrepôts, centres de service ou hubs) que vous utilisez pour la planification et l'allocation des ressources.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Ouvrez **Configuration** et sélectionnez **Gérer les dépôts** dans le **menu Actions**.

## Aperçu des fonctionnalités

* **Section Général** : définit le nom, l'adresse et les contraintes du dépôt.
* **Section Planification** : définit les jours d'ouverture, l'heure d'ouverture, ainsi que les heures de début et de fin du dépôt.
* **Section Quantité** : définit la quantité initiale et l'espace disponible.
* **Import et export** : gère plusieurs dépôts à la fois.
* **Dépôts consécutifs maximum** : le nombre de dépôts qu'une ressource peut visiter l'un après l'autre dans la même tournée, réglé dans **Configuration** > **Véhicules et optimisation** > **Options de calcul**. Pour référence, consultez la contrainte [Dépôts consécutifs maximum](https://nomadia-docs.gitbook.io/products/solver-constraints/fr/my-depots/max-consecutive-depots).

### Détails du dépôt

| Section | Champ ou paramètre | Objectif |
| ------- | ------------------ | -------- |
| Général | **Nom** | Étiquette d'identification pour le dépôt. |
| Général | **Adresse** | Emplacement physique du dépôt. |
| Général | **Contraintes** | Règles qui gouvernent le fonctionnement du dépôt, telles que Affecter des ressources, Explorer les ressources ou Disponibilité. |
| Planification | Jours d'ouverture, heure d'ouverture, heure de début, heure de fin | Définit quand le dépôt est opérationnel. Vous pouvez aussi modifier plusieurs jours d'ouverture depuis cette section. |
| Quantité | Quantité initiale, espace disponible | Définit la capacité et l'inventaire disponibles à l'emplacement. |

## Ouvrir la page des dépôts

1. Accédez à l'application web **TourSolver**.
2. Cliquez sur **Configuration**.

<figure><img src="../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

3. Depuis le **menu Actions**, cliquez sur **Gérer les dépôts**.

<figure><img src="../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

## Ajouter un dépôt

1. Depuis le **menu Actions**, cliquez sur **Ajouter**.

<figure><img src="../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

2. Dans la section **Général**, saisissez le **Nom** et l'**Adresse**.

<figure><img src="../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

3. Cliquez sur **Planification**.
4. Ajustez les **jours d'ouverture** et l'**heure d'ouverture**.
5. Définissez l'heure de **début** et de **fin**.

<figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

6. Pour ajouter ou modifier les détails de quantité, cliquez sur le **symbole plus** situé en bas à droite.
7. Modifiez la **quantité initiale**.

<figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

8. Cliquez sur **Ajouter**.

### Résultat

Le dépôt a été créé avec succès.

<figure><img src="../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

## Exporter et importer des dépôts

Utilisez les fonctions d'importation et d'exportation pour gérer plusieurs dépôts à la fois, surtout si vous avez un grand nombre d'emplacements à configurer.

### Exporter des dépôts

1. Sur l'écran principal de gestion des dépôts, sélectionnez le dépôt à exporter. Pour en sélectionner plusieurs, cochez la case au début de chaque ligne. Pour tout sélectionner, cochez la case de l'en-tête du tableau. Le compteur en bas à gauche indique le nombre de dépôts sélectionnés, par exemple **Sélection : 1 - Total : 2**.
2. Cliquez sur le **menu Actions**.
3. Cliquez sur **Exporter** pour télécharger le fichier.

<figure><img src="../.gitbook/assets/ts-depot-select-before-export.png" alt="Liste Gérer les dépôts avec un dépôt sélectionné et le menu Actions ouvert"><figcaption></figcaption></figure>

{% hint style="warning" %}
**Sélectionnez avant d'exporter** : l'export contient uniquement les dépôts sélectionnés. Si vous ne sélectionnez aucun dépôt, l'export contient tous vos dépôts.
{% endhint %}

### Importer des dépôts

1. Cliquez sur le **menu Actions**.
2. Cliquez sur **Importer**.
3. Sélectionnez **Parcourir Excel** pour choisir un fichier, ou faites glisser et déposez votre fichier dans la zone de téléchargement.

<figure><img src="../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

## Conseils

{% hint style="info" %}
**Modifiez plusieurs jours à la fois** : vous pouvez modifier plusieurs jours d'ouverture depuis la section **Planification** pour gagner du temps lors de la configuration d'horaires complexes.
{% endhint %}

{% hint style="info" %}
**Utilisez l'export comme modèle** : exportez d'abord vos dépôts pour obtenir un modèle au bon format. Utilisez-le ensuite pour importer de nouveaux dépôts en masse.
{% endhint %}

## Rubriques connexes

* [Création d'une ressource](../resource-and-vehicle-management/creating-a-resource.md)
* [Import des livraisons](import-of-deliveries.md)
* [Dépôts consécutifs maximum (Contraintes)](https://nomadia-docs.gitbook.io/products/solver-constraints/fr/my-depots/max-consecutive-depots)
