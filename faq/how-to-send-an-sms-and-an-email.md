# Comment envoyer un SMS et un email?

Configurez et envoyez des notifications par SMS et par e-mail à vos clients.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Assurez-vous que les coordonnées du client sont disponibles :
  * Pour les e-mails, le client doit disposer d’une **adresse e-mail**.
  * Pour les SMS, le client doit fournir un **numéro de téléphone mobile** valide. Pour de meilleurs résultats, saisissez le numéro au **format international**, avec l’indicatif du pays. Cela améliore la compatibilité et permet au système de joindre le client quelle que soit sa localisation.

## Aperçu des fonctionnalités

* **Modèles d’e-mail** : personnalisez l’adresse e-mail de l’expéditeur, l’objet, le contenu du message et les liens.
* **Modèles de SMS** : personnalisez le nom de l’expéditeur, l’objet, le contenu du message et les liens.
* **Pages d’expérience client** : configurez les URL utilisées dans les modèles d’e-mail ou de SMS.
* **Bouton de notification** : envoie le SMS ou l’e-mail configuré lorsque des tournées sont publiées ou qu’un événement spécifique se produit.
* **Listes des messages envoyés** : vérifiez le statut de livraison des e-mails et des SMS.

## Configurer les modèles d’e-mail

1. Accédez à **Configuration** > **E-mails sortants**.
2. Personnalisez :
   * **Adresse e-mail de l’expéditeur**
   * **Objet**
   * **Contenu du message** (texte statique et champs dynamiques) pour **Fenêtre temporelle de communication**, **Prochaines visites**, **Arrivée imminente**, **Fin de visite** et **Annulation de visite**
   * **Liens** (lien ETA, lien de retour d’expérience, etc.)

## Configurer les modèles de SMS

1. Accédez à **Configuration** > **SMS sortants**.
2. Personnalisez :
   * **Nom de l’expéditeur**
   * **Objet**
   * **Contenu du message** (texte statique et champs dynamiques) pour **Fenêtre temporelle de communication**, **Prochaines visites**, **Arrivée imminente**, **Fin de visite** et **Annulation de visite**
   * **Liens** (lien ETA, lien de retour d’expérience, etc.)

## Configurer les modèles de notification

1. Accédez à **Configuration** > **Pages d’expérience client**.
2. Configurez les URL utilisées dans les modèles d’e-mail ou de SMS. Les liens sont :

| Lien | Rôle |
| ---- | ---- |
| **Lien de la fenêtre horaire de livraison** | Fournit au client la **fenêtre horaire de livraison prévue**. Le client peut voir les heures de début et de fin prévues pour sa tranche de livraison. |
| **Lien de suivi de livraison (ETA)** | Permet au client de **suivre la livraison en temps réel**. Il affiche le **temps d’arrivée estimé (ETA)** et se met à jour au fur et à mesure de l’avancement de la tournée. |
| **Lien de fin de livraison** | Confirme que la livraison a été **réalisée avec succès**. Le client peut consulter les détails finaux de la livraison, tels que l’heure d’achèvement et le statut. |
| **Lien de reprogrammation** | Permet au client de **reprogrammer sa livraison**, en sélectionnant une nouvelle fenêtre horaire ou une nouvelle date. |

## Envoyer les notifications

1. Lorsque des tournées sont publiées, ou lorsqu’un événement spécifique se produit, tel que la **communication de la fenêtre horaire, les notifications d’arrivée ou les mises à jour de fin de visite**, activez le **bouton de notification**.
2. TourSolver envoie le SMS ou l’e-mail configuré au client, afin qu’il reçoive en temps utile des mises à jour sur l’état de sa livraison ou de sa visite.

## Vérifier le statut de livraison

1. Utilisez la **Liste des e-mails envoyés** pour afficher le statut de livraison des e-mails.
2. Utilisez la **Liste des SMS envoyés** pour vérifier la livraison et la consommation des SMS.

## Conseils

{% hint style="warning" %}
**Bouton de notification** : TourSolver n’envoie rien tant que le bouton de notification n’est pas activé.
{% endhint %}

{% hint style="info" %}
**Format international** : saisissez les numéros de téléphone avec l’indicatif du pays, afin que le système puisse joindre le client.
{% endhint %}

## Rubriques connexes

* [Configuration générale](../customer-communication/general-configuration.md)
* [Qu'est-ce que la liste d'emails envoyés ?](what-is-the-sent-email-list.md)
* [Qu'est-ce que la liste SMS envoyés ?](what-is-the-sent-sms-list.md)
* [Pourquoi mes SMS ou e-mails clients ne sont-ils pas envoyés ?](why-are-my-customer-sms-or-emails-not-sent.md)
