# Introduction

**TourSolver** est une solution d’optimisation de tournées dans le cloud. Vous importez les visites de vos équipes terrain, comme des livraisons, des collectes ou des interventions techniques, et TourSolver construit les meilleures tournées pour vos ressources, en respectant leurs horaires de travail, la capacité des véhicules, les créneaux des clients et les autres contraintes de votre activité. Vous ajustez ensuite les tournées, les partagez avec l’application TourSolver Mobile et tenez vos clients informés par SMS et par email.

Aucune installation n’est nécessaire : TourSolver fonctionne dans votre navigateur et est hébergé sur Microsoft Azure.

## Avant de commencer

* Utilisez un navigateur compatible. Consultez [4. Quels navigateurs et systèmes sont compatibles avec TourSolver ?](faq/which-browsers-and-systems-are-compatible-with-toursolver.md).
* Disposez d’un compte TourSolver. Pour essayer la plateforme, créez un compte d’essai. Consultez [Processus d'inscription](getting-started/signup-process.md).
* Préparez la liste de vos visites, par exemple sous forme de fichier Excel.

## Présentation de la fonctionnalité

* **Configuration des données** : dépôts, utilisateurs, agences, livraisons, adresses et zones de transit interdit.
* **Ressources et véhicules** : chauffeurs ou techniciens, leurs véhicules, quantités, contraintes et vitesses variables.
* **Optimisation et tournées** : optimisez, évaluez, modifiez, exportez et partagez vos tournées, planifiez sur plusieurs semaines et affectez des secteurs.
* **Simulation** : vérifiez le résultat d’une optimisation sur la carte et dans les listes, et ajustez livraisons et tournées.
* **Communication client** : prévenez vos clients des prochaines arrivées, des prochaines visites, de la fin d’une visite ou d’une annulation.

## Dans l’application web

* Les planificateurs importent les visites, configurent les ressources et lancent l’optimisation.
* Ils vérifient la simulation, ajustent les tournées, puis les partagent avec l’application mobile ou les exportent.

## Dans l’application mobile

* Les chauffeurs et techniciens reçoivent leurs tournées dans l’application TourSolver Mobile et effectuent les visites.
* Leur avancement et leur position sont renvoyés à l’application web en temps réel.

## À qui s’adresse ce guide

| Lecteur | Ce que vous trouverez | Commencez ici |
| ------- | --------------------- | ------------- |
| **Planificateurs et répartiteurs** | Comment importer les visites, optimiser et ajuster les tournées, les partager avec l’application mobile et prévenir les clients. | [Guide des opérations](#guide-des-operations) |
| **Administrateurs** | Comment configurer les dépôts, les utilisateurs, les agences, les ressources et les véhicules. | [Guide de l’administrateur](#guide-de-ladministrateur) |
| **Tous les utilisateurs** | Les réponses aux questions fréquentes sur les données, les limites, les imports, les optimisations et les exports. | [Aide et FAQ](#aide-et-faq) |

## Contenu du guide

### Prise en main

| Section | Ce que vous trouverez |
| ------- | --------------------- |
| [Premiers pas](getting-started/README.md) | Créez votre compte TourSolver et découvrez ce que vous pouvez faire avec la plateforme. |
| [Dernières mises à jour](latest-updates/README.md) | Les nouvelles fonctionnalités de chaque version de TourSolver, comme la version d’hiver 2027. |

### Guide de l’administrateur

| Section | Ce que vous trouverez |
| ------- | --------------------- |
| [Import et configuration des données](import-and-data-setup/README.md) | Utilisez les pages de cette section pour configurer vos dépôts et vos utilisateurs, et pour importer vos livraisons dans TourSolver. |
| [Gestion des ressources et des véhicules](resource-and-vehicle-management/README.md) | Utilisez les pages de cette section pour créer et gérer les ressources et les véhicules qui effectuent vos tournées. |

### Guide des opérations

| Section | Ce que vous trouverez |
| ------- | --------------------- |
| [Opérations et gestion des tournées](operations-and-route-management/README.md) | Utilisez les pages de cette section pour optimiser vos livraisons, partager vos tournées et suivre vos livreurs. |
| [Simulation](simulation/simulation.md) | Le module Simulation affiche le résultat d’une optimisation de tournées afin que vous puissiez examiner et ajuster les tournées avant que vos livreurs ne les utilisent. |
| [Communication client](customer-communication/README.md) | Utilisez les pages de cette section pour configurer les e-mails et les SMS que vous envoyez à vos clients. |

### Aide et FAQ

| Section | Ce que vous trouverez |
| ------- | --------------------- |
| [FAQ](faq/README.md) | Trouvez des réponses rapides aux questions fréquentes sur TourSolver. |

### Référence

| Page | Ce que vous trouverez |
| ---- | --------------------- |
| [Trouver une rubrique (A–Z)](reference/find-a-topic.md) | Toutes les rubriques du guide par ordre alphabétique. |
| [Glossaire](reference/glossary.md) | La signification des termes utilisés dans ce guide. |

## Je veux...

| Je veux... | Accéder à |
| ---------- | --------- |
| Créer mon compte | [Processus d'inscription](getting-started/signup-process.md) |
| Importer mes livraisons | [Import des livraisons](import-and-data-setup/import-of-deliveries.md) |
| Corriger les adresses introuvables sur la carte | [Corriger les adresses non géocodées](import-and-data-setup/fix-addresses-that-are-not-geocoded.md) |
| Créer un dépôt | [Créer un dépôt](import-and-data-setup/create-a-depot.md) |
| Démarrer les tournées depuis un dépôt avancé proche de la zone de livraison | [Démarrer les tournées depuis un dépôt avancé](operations-and-route-management/start-routes-from-a-forward-depot.md) |
| Créer une ressource | [Création d'une ressource](resource-and-vehicle-management/creating-a-resource.md) |
| Optimiser mes livraisons | [Optimiser vos livraisons](operations-and-route-management/optimize-your-deliveries.md) |
| Modifier les tournées à la main | [Modifier les tournées manuellement : réordonner, verrouiller et annuler](operations-and-route-management/edit-routes-manually-reorder-lock-and-undo.md) |
| Donner plus de place à la frise Gantt | [Agrandir ou réduire la vue Gantt](operations-and-route-management/expand-or-compress-the-gantt-view.md) |
| Enregistrer et changer mes dispositions de panneaux | [Dispositions d’espace de travail personnalisées](operations-and-route-management/custom-workspace-layouts.md) |
| Tester des changements de véhicule sans toucher aux paramètres permanents | [Modifier les véhicules depuis une simulation](operations-and-route-management/edit-vehicles-from-a-simulation.md) |
| Planifier des équipes de nuit qui travaillent après minuit | [Planifier les équipes de nuit avec une heure de début d’optimisation](operations-and-route-management/plan-night-shifts-with-an-optimization-start-time.md) |
| Suivre une tournée sur plusieurs jours | [Identifier les tournées sur plusieurs jours dans Réalisation](operations-and-route-management/identify-multi-day-routes-on-fulfillment.md) |
| Renommer une tournée d’un scénario | [Renommer une tournée dans une simulation](operations-and-route-management/rename-a-route-in-a-simulation.md) |
| Trouver les identifiants de mes équipes et véhicules | [Afficher les identifiants des équipes et des véhicules](resource-and-vehicle-management/show-team-and-vehicle-identifiers.md) |
| Définir des horaires d’ouverture et des horaires récurrents | [Modifier les plages d’ouverture](resource-and-vehicle-management/edit-opening-windows.md) |
| Choisir les onglets du bandeau que voient mes utilisateurs | [Configurer l’ordre et la visibilité des onglets du bandeau](import-and-data-setup/configure-the-header-tab-order-and-visibility.md) |
| Découvrir les nouveautés de TourSolver | [Version d’hiver 2027](latest-updates/winter-release-2027.md) |
| Comprendre pourquoi des visites ne sont pas planifiées | [Diagnostiquer les visites non planifiées et les tournées incohérentes](operations-and-route-management/diagnose-unplanned-visits-and-inconsistent-routes.md) et [23. Pourquoi aucune visite n’est-elle planifiée après l’optimisation ?](faq/why-are-no-visits-planned-after-the-optimization.md) |
| Envoyer les tournées sur le téléphone de mes chauffeurs | [Partager une tournée avec l'application mobile](operations-and-route-management/share-a-tour-with-the-mobile-app.md) |
| Exporter mes tournées | [Exporter mes itinéraires](operations-and-route-management/export-my-routes.md) |
| Prévenir mes clients | [Communication client](customer-communication/README.md) |
| Trouver une rubrique par son nom | [Trouver une rubrique (A–Z)](reference/find-a-topic.md) |
| Comprendre un terme | [Glossaire](reference/glossary.md) |

## Conseils

{% hint style="info" %}
**Commencez avec les données d’exemple** : pendant la prise en main, TourSolver crée cinq ressources et propose des livraisons d’exemple à importer pour découvrir la plateforme.
{% endhint %}

## Rubriques connexes

* [Premiers pas](getting-started/README.md)
* [Import des livraisons](import-and-data-setup/import-of-deliveries.md)
* [Optimiser vos livraisons](operations-and-route-management/optimize-your-deliveries.md)
* [FAQ](faq/README.md)
* [Trouver une rubrique (A–Z)](reference/find-a-topic.md)
* [Glossaire](reference/glossary.md)
* [Guide TourSolver Mobile](https://nomadia-docs.gitbook.io/products/toursolver-mobile/fr)
