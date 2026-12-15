# Comment optimiser le géocodage dans TourSolver ?

Améliorez la qualité du géocodage de vos adresses, afin que vos livraisons soient localisées avec précision.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Préparez les données d’adresse que vous importez. Voir [Import des livraisons](../import-and-data-setup/import-of-deliveries.md).

## Aperçu des fonctionnalités

* **Adresses complètes** : de meilleures données donnent de meilleurs résultats de géocodage.
* **Format d’adresse cohérent** : des colonnes structurées ou un champ combiné unique.
* **Colonne Quartier** : aide le système à localiser la bonne zone.
* **Coordonnées GPS** : évitent le géocodage des adresses pour une précision maximale.
* **Indicateurs de qualité de géocodage** : signalent les points à corriger.
* **Option de repositionnement dans l’application mobile** : corrige une localisation depuis le terrain.

## Fournir des adresses complètes et précises

Veillez à ce que chaque adresse comprenne le nom de la rue, le numéro, le code postal, la ville et le pays. Des données propres et cohérentes améliorent les résultats de géocodage.

## Utiliser un seul format pour les composants d’adresse

TourSolver prend en charge deux formats pour la saisie des informations d’adresse :

1. **Colonnes structurées** : rue, code postal, ville et pays saisis séparément.
2. **Champ combiné unique** : adresse complète saisie dans une seule colonne.

Choisissez un format et utilisez-le de manière cohérente.

## Vérifier les informations de quartier

Pour améliorer la précision du géocodage, spécifiez toujours le bon quartier lors de la saisie des données d’adresse. TourSolver inclut une **colonne Quartier**, qui aide le système à restreindre la recherche et à localiser la bonne zone plus efficacement.

L’utilisation cohérente du champ quartier garantit que les adresses sont associées à la bonne zone géographique et réduit les erreurs dans la planification des tournées.

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

## Utiliser les coordonnées GPS lorsqu’elles sont disponibles

Si vous disposez de valeurs de latitude et de longitude, incluez-les. TourSolver les utilise directement et évite le géocodage des adresses, ce qui augmente la précision.

## Vérifier la qualité du géocodage après l’importation

Utilisez les indicateurs de qualité de géocodage pour identifier les points incorrects ou de faible qualité, et corrigez-les dans les données.

## Utiliser l’option de repositionnement dans l’application mobile

TourSolver propose une **option de repositionnement** dans l’application mobile. Elle permet aux utilisateurs de mettre à jour ou d’ajuster la localisation directement depuis leur appareil mobile, afin que la position enregistrée soit précise et conforme au site réel.

L’utilisation de l’option de repositionnement aide à corriger les écarts mineurs et améliore la précision des adresses géocodées dans la planification des tournées.

## Conseils

{% hint style="warning" %}
**Soyez cohérent** : n’utilisez pas à la fois des colonnes structurées et un champ combiné dans le même jeu de données. Cela peut provoquer des erreurs ou des incohérences dans la reconnaissance des adresses.
{% endhint %}

{% hint style="info" %}
**Préférez les coordonnées GPS** : lorsque vous disposez de valeurs de latitude et de longitude, utilisez-les pour une précision maximale.
{% endhint %}

## Rubriques connexes

* [Import des livraisons](../import-and-data-setup/import-of-deliveries.md)
* [Modifier l'adresse d'une livraison](../import-and-data-setup/modify-address-of-a-delivery.md)
* [Corriger les adresses non géocodées](../import-and-data-setup/fix-addresses-that-are-not-geocoded.md)
