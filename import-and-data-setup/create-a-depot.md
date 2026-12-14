# Créer un dépôt

## 1. Création et gestion des dépôts

Un dépôt est essentiellement un emplacement — un entrepôt, un centre de service ou un hub — que vous devez gérer pour la planification et l'allocation des ressources. En suivant ce guide, vous apprendrez exactement comment créer ces emplacements importants de manière efficace et précise.

## 2. Configuration initiale

Pour commencer à gérer ou créer un dépôt, suivez ces étapes :

1. Accédez au **TourSolver application web**. Cliquez sur **Configuration**

<figure><img src="../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

2. Depuis la **menu Actions**, cliquez sur **Gérer les dépôts**

<figure><img src="../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

## 3. Comprendre les détails du dépôt

Lorsque vous créez un nouveau dépôt, vous remplissez des informations réparties sur trois sections principales : Général, Planification et Quantité. Chaque section contrôle un aspect différent du fonctionnement du dépôt au sein de votre planification et gestion des ressources.

**Dépôts consécutifs maximum** : Le nombre de dépôts qu’une ressource peut visiter l’un après l’autre dans la même tournée, réglé dans **Configuration** > **Véhicules et optimisation** > **Options de calcul**. Pour référence, consultez la contrainte [Dépôts consécutifs maximum](https://nomadia-docs.gitbook.io/products/solver-constraints/fr/my-depots/max-consecutive-depots).

### A. Section Général

Cette section gère l'identification de base et les règles principales pour votre dépôt.

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top">Champ/Contrainte</td><td valign="top">Objectif/Avantage</td></tr><tr><td valign="top">Nom</td><td valign="top">Étiquette d'identification pour le dépôt.</td></tr><tr><td valign="top">Adresse</td><td valign="top">Emplacement physique du dépôt.</td></tr><tr><td valign="top">Contraintes</td><td valign="top">Règles qui gouvernent le fonctionnement du dépôt, telles que Affecter des ressources, Explorer les ressources ou Disponibilité.</td></tr></tbody></table>

### B. Section Planification

Cette section définit quand le dépôt est opérationnel.

* Vous pouvez spécifier les jours d'ouverture.
* Vous pouvez définir l'heure d'ouverture.
* Vous pouvez définir l'heure de début et de fin spécifiques.
* Vous avez la possibilité de modifier plusieurs jours d'ouverture depuis cet emplacement.

### C. Section Quantité

Cette section définit la capacité et l'inventaire disponibles à l'emplacement.

* Vous modifierez la quantité initiale.
* Vous pouvez définir l'espace disponible.

## 4. Création d'un nouveau dépôt

La tâche la plus courante consiste à ajouter un tout nouveau dépôt. Cela nécessite de passer par les trois sections détaillées décrites ci-dessus.

### Ajout d'un nouveau dépôt

1. Depuis la **menu Actions**, cliquez sur **Ajouter**.

<figure><img src="../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

**Dans la section Général, saisissez les informations de base requises.**

2. Saisissez le **Nom** et **Adresse**.

<figure><img src="../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

**Modifiez les détails de planification.**

3. Cliquez sur **Planification**
4. Ajustez le **jours d'ouverture** et **heure d'ouverture**.
5. Définissez le **début** et **fin** heure

**Conseil**  : Vous pouvez également modifier plusieurs jours d'ouverture depuis cet écran pour gagner du temps lors de la configuration d'horaires complexes.

<figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

6. Pour ajouter ou modifier les détails de quantité, cliquez sur le **symbole plus** situé en bas à droite.

**Mettez à jour les détails d'inventaire.**

7. Modifiez la **quantité initiale**.

<figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

8. Cliquez sur **Ajouter**
9. Le dépôt a été créé avec succès

<figure><img src="../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

## 5. Conseils de productivité

Pour gérer vos dépôts efficacement, surtout si vous avez un grand nombre d'emplacements à configurer, utilisez les outils d'action en masse.

## 6. Import ou exportation en masse des dépôts

Vous pouvez facilement gérer plusieurs entrées de dépôt à la fois en utilisant les fonctions d'importation et d'exportation.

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
2. Cliquez sur **Importer**, puis sélectionnez Parcourir Excel pour choisir un fichier et l'importer, ou faites simplement glisser et déposer votre fichier dans la zone de téléchargement.

<figure><img src="../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>


## Rubriques connexes

* [Dépôts consécutifs maximum (Contraintes)](https://nomadia-docs.gitbook.io/products/solver-constraints/fr/my-depots/max-consecutive-depots)