# Import des livraisons

Téléversez une liste d'adresses et d'informations client, associez les colonnes de votre feuille de calcul aux champs de TourSolver, vérifiez les résultats du géocodage sur la carte et commencez à optimiser vos itinéraires.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Préparez un fichier Excel contenant vos livraisons. Si vous ne savez pas comment le formater, téléchargez le fichier d'exemple. Voir [Télécharger les données d'exemple](#télécharger-les-données-dexemple).

## Aperçu des fonctionnalités

| Fonctionnalité                   | Contexte et avantage                                                                                                                                                                                                                            |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mappage des données**          | Associe les en-têtes de colonne de votre feuille de calcul (comme "Cust ID" ou "Client Name") aux champs utilisés par le serveur. Cet appariement précis est crucial pour un routage exact.                                                     |
| **Couleurs de géocodage**        | Après l'importation, le système tente de trouver l'emplacement précis (géocoder) de chaque adresse de livraison. Les couleurs indiquent le succès ou l'échec, vous permettant de repérer et de corriger rapidement les erreurs.                  |
| **Optimisation des itinéraires** | Calcule l'ordre et le trajet les plus efficaces pour vos livraisons importées.                                                                                                                                                                  |

## Accéder à Mes livraisons

1. Depuis le menu principal, cliquez sur **Mes livraisons**.
2. Vous êtes maintenant prêt à importer vos données.

## Télécharger les données d'exemple

Le fichier d'exemple montre le format attendu et garantit que votre fichier est prêt à être importé immédiatement.

1. Cliquez sur **Télécharger**.
2. Le fichier Excel contenant les données d'exemple est téléchargé.
3. Notez que les données téléchargées utilisent l'adresse localisée de l'agence que vous avez renseignée lors du processus d'onboarding.

<figure><img src="../.gitbook/assets/fr-import-page.png" alt=""><figcaption></figcaption></figure>

## Importer des données et mapper les champs

Indiquez au système quelles colonnes de votre feuille de calcul correspondent aux champs du système, comme l'ID client ou le nom.

1. Cliquez sur **Importer** pour commencer l'importation de vos données de livraison sur le serveur.

<figure><img src="../.gitbook/assets/fr-import-button.png" alt=""><figcaption></figcaption></figure>

2. TourSolver vérifie d'abord vos adresses automatiquement. La fenêtre de mappage s'ouvre ensuite. Faites correspondre vos champs Excel avec les champs requis par le serveur.
3. Si un champ est déjà correctement mappé, comme c'est le cas si vous utilisez le modèle, ignorez le mappage pour ce champ.

Pour réinitialiser ou ajuster un mappage de champ, par exemple **ID client** et **Nom** :

4. Si un champ est mappé, vous pouvez choisir de l'ignorer.
5. Cliquez sur _ignoré_ pour mapper le champ à une contrainte différente de TourSolver.

<figure><img src="../.gitbook/assets/fr-mapping-ignored.png" alt=""><figcaption></figcaption></figure>

6. Cliquez sur **afficher tout** pour voir toutes les options de champs possibles. Pour trouver facilement une contrainte, utilisez le champ de recherche **Trouver votre contrainte** : il propose l'autocomplétion pendant la saisie.

<figure><img src="../.gitbook/assets/fr-mapping-search.png" alt=""><figcaption></figcaption></figure>

7. Cliquez sur l'option **ID client** pour la mapper.

<figure><img src="../.gitbook/assets/fr-mapping-customer-id.png" alt=""><figcaption></figcaption></figure>

8. Pour modifier le champ **Nom**, cliquez sur **ignorer** sous le mappage de nom actuel.

<figure><img src="../.gitbook/assets/fr-mapping-name-ignored.png" alt=""><figcaption></figcaption></figure>

9. Cliquez sur **Nom** pour compléter le mappage du champ de nom.

<figure><img src="../.gitbook/assets/fr-mapping-name.png" alt=""><figcaption></figcaption></figure>

## Vérifier les résultats du géocodage et optimiser les itinéraires

1. Cliquez sur **Suivant** une fois le mappage terminé.

<figure><img src="../.gitbook/assets/fr-mapping-next.png" alt=""><figcaption></figcaption></figure>

2. La page **Affiner les adresses** apparaît. Elle liste vos livraisons avec leurs couleurs de géocodage et les affiche sur la carte.

<figure><img src="../.gitbook/assets/ts-import-refine-addresses.png" alt=""><figcaption></figcaption></figure>

3. Passez en revue les **emplacements** et leurs **couleurs**.
4. Si vous voyez des emplacements gris, ces adresses n'ont pas été trouvées par le système. Vérifiez et corrigez-les dans vos données d'origine avant d'optimiser les itinéraires.

<figure><img src="../.gitbook/assets/ts-import-gray-geocoding.png" alt=""><figcaption></figcaption></figure>

5. Cliquez sur **Créer le plan de tournées** pour commencer le calcul de l'itinéraire.

<figure><img src="../.gitbook/assets/ts-import-create-tour-plan.png" alt=""><figcaption></figcaption></figure>

6. Dans la fenêtre **Définir le périmètre de l'optimisation**, vérifiez la période et les ressources. Cliquez ensuite sur **Démarrer l'optimisation** pour démarrer le calcul, ou sur **Ouvrir le plan sans optimisation** pour ouvrir le plan sans calculer les itinéraires.

<figure><img src="../.gitbook/assets/ts-import-optimization-scope.png" alt=""><figcaption></figcaption></figure>

## Comprendre le statut du géocodage

Sur la vue carte, les couleurs vous indiquent si vos adresses ont été localisées (géocodées) avec succès :

* **Jaune** indique que l'emplacement a été géocodé au niveau de la rue.

<figure><img src="../.gitbook/assets/ts-import-refine-addresses.png" alt=""><figcaption></figcaption></figure>

* **Vert** indique que l'emplacement a été géocodé au niveau du bâtiment.

<figure><img src="../.gitbook/assets/fr-green-geocoding.png" alt=""><figcaption></figcaption></figure>

* **Rouge** indique que l'emplacement a été géocodé uniquement au niveau de la ville ou du code postal.

<figure><img src="../.gitbook/assets/ts-import-red-geocoding.png" alt=""><figcaption></figcaption></figure>

* **Gris** indique que l'emplacement n'a pas été géocodé.

<figure><img src="../.gitbook/assets/ts-import-gray-geocoding.png" alt=""><figcaption></figcaption></figure>

## Conseils

{% hint style="info" %}
**Utilisez les données d'exemple** : si vous êtes nouveau dans la structure du système, utilisez les données d'exemple fournies. Cela réduit souvent les erreurs de mappage par la suite.
{% endhint %}

{% hint style="info" %}
**Donnez la priorité au jaune** : les emplacements jaunes sont fiables, car ils sont géocodés au niveau de la rue. Concentrez votre attention sur les emplacements marqués en **gris**.
{% endhint %}

{% hint style="info" %}
**Vérifiez le mappage automatique** : si votre fichier n'utilise pas le modèle d'exemple, TourSolver associe automatiquement vos colonnes (mappage automatique par IA). Un bandeau indique combien de champs ont été associés automatiquement et quels champs sont à vérifier. Vérifiez ces champs avant de cliquer sur **Suivant**.
{% endhint %}

{% hint style="info" %}
**Changez un mappage rapidement** : choisissez d'**ignorer** le mappage actuel, puis sélectionnez immédiatement le bon nom de champ. C'est plus rapide que de corriger les données dans votre feuille de calcul en dehors du système.
{% endhint %}

## Rubriques connexes

* [Modifier l'adresse d'une livraison](modify-address-of-a-delivery.md)
* [Optimiser vos livraisons](../operations-and-route-management/optimize-your-deliveries.md)
* [Comment optimiser le géocodage dans TourSolver ?](../faq/how-do-i-optimize-geocoding-in-toursolver.md)
