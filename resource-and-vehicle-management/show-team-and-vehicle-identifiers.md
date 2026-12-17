# Afficher les identifiants des équipes et des véhicules

Retrouvez l’identifiant interne de chaque équipe et de chaque véhicule dans l’interface et dans vos exports, pour connecter TourSolver à l’API et à vos systèmes externes de planification ou de RH.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Ouvrez la liste de vos équipes et véhicules. Sur la page **Mes livreurs**, la liste **Mes équipes** affiche chaque équipe avec son adresse de départ.

<figure><img src="../.gitbook/assets/TSResourceIDs_Real_FR_001.jpg" alt="La liste Mes équipes de la page Mes livreurs avec le nom et l’adresse de départ de chaque équipe"><figcaption></figcaption></figure>

## Aperçu des fonctionnalités

* **Colonne ID** : la liste des équipes et des véhicules affiche une colonne **ID** avec l’identifiant interne de chaque élément, par exemple **TM-0042** pour une équipe et **VH-1187** pour un véhicule.
* **Identifiants dans les exports** : le fichier d’export des ressources, par exemple **resources.csv**, commence par la colonne **id**, suivie du nom et du type.
* **Prêt pour l’API** : les identifiants de l’interface et des exports sont les mêmes que dans l’API, ce qui simplifie les intégrations.
* **Rapprochement des données** : utilisez les identifiants pour faire correspondre vos équipes et vos véhicules avec les enregistrements de vos systèmes externes de planification ou de RH.

<figure><img src="../.gitbook/assets/TSResourceIDs_001.jpg" alt="La liste des équipes et des véhicules avec les colonnes Type, Capacité et ID, avec des identifiants comme TM-0042 et VH-1187"><figcaption></figcaption></figure>

## Trouver l’identifiant d’une équipe ou d’un véhicule

1. Ouvrez la liste de vos équipes et véhicules.
2. Consultez la colonne **ID**.

### Résultat

Chaque équipe et chaque véhicule affiche son identifiant interne à côté de son type et de sa capacité.

## Exporter les identifiants

1. Exportez la liste des ressources.
2. Ouvrez le fichier d’export, par exemple **resources.csv**.

### Résultat

Le fichier contient l’**id**, le **name** et le **type** de chaque ressource, séparés par des points-virgules, par exemple **TM-0042;Team Alpha;Team**.

<figure><img src="../.gitbook/assets/TSResourceIDs_002.jpg" alt="L’export resources.csv marqué API ready, avec les lignes id;name;type, TM-0042;Team Alpha;Team et VH-1187;Van 12;Vehicle"><figcaption></figcaption></figure>

## Conseils

{% hint style="info" %}
**Utilisez l’identifiant, pas le nom** : les noms peuvent changer. Utilisez l’identifiant pour faire correspondre une équipe ou un véhicule avec vos autres systèmes.
{% endhint %}

{% hint style="info" %}
**Les mêmes identifiants partout** : l’identifiant affiché dans l’interface est celui des exports et de l’API, ce qui vous permet de vérifier une intégration directement dans TourSolver.
{% endhint %}

## Rubriques connexes

* [Création d'une ressource](creating-a-resource.md)
* [Où trouver ma clé API et la documentation de l’API ?](../faq/where-can-i-find-my-api-key-and-the-api-documentation.md)
* [Version d’hiver 2027](../latest-updates/winter-release-2027.md)
