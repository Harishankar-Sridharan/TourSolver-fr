# Pourquoi ai-je du temps d'attente dans mon plan de tournée ?

Comprenez pourquoi l’algorithme d’optimisation ajoute du temps d’attente, et comment le réduire.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Ouvrez un plan de tournée qui affiche du temps d’attente.

## Aperçu des fonctionnalités

L’algorithme d’optimisation peut introduire du temps d’attente pour ces raisons :

1. Le livreur arrive à l’emplacement du client **avant les heures d’ouverture**.
2. Le livreur rejoint le dépôt **avant qu’il ne devienne opérationnel**.

Les heures d’ouverture des clients et du dépôt sont des contraintes strictes à haute priorité : l’algorithme doit donc les respecter.

## Réduire le temps d’attente

1. Utilisez la contrainte **Heure de départ automatique**.
2. Elle ajuste l’heure de départ, afin que le livreur parte plus tard et arrive chez le client ou au dépôt au bon moment.

## Conseils

{% hint style="info" %}
**Utilisez l’Heure de départ automatique** : elle minimise les périodes d’inactivité à des emplacements inconnus et réduit le temps d’attente inutile.
{% endhint %}

## Rubriques connexes

* [Création d'une ressource](../resource-and-vehicle-management/creating-a-resource.md)
* [Créer un dépôt](../import-and-data-setup/create-a-depot.md)
