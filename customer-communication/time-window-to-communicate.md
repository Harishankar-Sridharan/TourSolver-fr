# Fenêtre temporelle à communiquer

Définissez la période communiquée à votre client pour une visite à venir, et gérez les e-mails et SMS sortants.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Configurez les services d’e-mails et de SMS sortants. Voir [Configuration générale](general-configuration.md).
* Cliquez sur **Fenêtre temporelle à communiquer**.

<figure><img src="../.gitbook/assets/msedge_69H3IgMN7N.png" alt=""><figcaption></figcaption></figure>

## Aperçu des fonctionnalités

Cette fonctionnalité vous permet de contrôler la manière dont l’information d’arrivée est calculée et transmise.

| Fonctionnalité | Description |
| -------------- | ----------- |
| **Lien ETA** | Un lien contenant l’heure d’arrivée estimée (ETA) est créé automatiquement et envoyé une fois la livraison terminée. |
| **Modification de l’objet de l’e-mail** | Vous permet de personnaliser l’**objet de l’e-mail**, afin que les clients connaissent immédiatement l’objet du message. |
| **Modification du corps du message** | Vous permet de **modifier le message** envoyé à vos clients, avec un langage personnalisé et des informations importantes. |
| **Balises de personnalisation ($)** | La saisie du **symbole dollar** ($) affiche des options que vous pouvez insérer et modifier dans le corps de l’e-mail. |
| **Fenêtre d’aperçu** | Affiche un **aperçu** du message exact avant l’enregistrement, afin qu’il soit professionnel et précis. |
| **Suivi de la localisation en direct** | Le lien permet au client de suivre la localisation en direct de la livraison (ou du livreur). |
| **E-mail sortant** | Option permettant d’envoyer le lien ETA par e-mail. |
| **SMS sortant** | Option permettant d’envoyer le lien ETA par SMS. |

## Configurer la fenêtre temporelle et les notifications

1. Cliquez sur **Fenêtre temporelle à communiquer**.
2. Sélectionnez la **méthode de fenêtre temporelle** utilisée pour calculer la fenêtre d’arrivée.

![](../.gitbook/assets/CustomerCommunication-TimeWindowtoCommunicate_timestamp_0_to_12–0_to_25.gif)

3. Saisissez la **durée** de la fenêtre temporelle communiquée.

![](../.gitbook/assets/CustomerCommunication-TimeWindowtoCommunicate_timestamp_0_to_25–0_to_37.gif)

{% hint style="info" %}
Saisir **120 minutes** donne une fenêtre de 2 heures communiquée au client, par exemple de 10 h à 12 h.
{% endhint %}

4. Sélectionnez l’**heure de référence**.

![](../.gitbook/assets/CustomerCommunication-TimeWindowtoCommunicate_timestamp_0_to_37–1_to_03.gif)

5. Localisez le champ **Date et heure de la visite prévue** et saisissez les détails de la visite prévue.

![](../.gitbook/assets/CustomerCommunication-TimeWindowtoCommunicate_timestamp_1_to_03–1_to_26.gif)

6. Vérifiez la fenêtre temporelle calculée. Le système affiche la **fenêtre temporelle communiquée au client**. Par exemple, avec une durée de 2 heures, la fenêtre peut être de 10 h à 12 h.
7. Activez l’option **E-mails sortants**.
   * Vérifiez le message envoyé au client, sous cette section.
   * Facultatif : pour inclure des informations dynamiques, comme le nom du client ou des détails précis du rendez-vous, saisissez le **symbole dollar** ($). Les options que vous pouvez utiliser pour modifier le corps de l’e-mail s’affichent.

![](../.gitbook/assets/CustomerCommunication-TimeWindowtoCommunicate_timestamp_1_to_42–2_to_02.gif)

8. Facultatif : activez l’option **SMS sortants**.
   * Facultatif : pour inclure des informations dynamiques, saisissez le **symbole dollar** ($). Les options que vous pouvez utiliser pour modifier le corps du message s’affichent.

![](../.gitbook/assets/CustomerCommunication-TimeWindowtoCommunicate_timestamp_2_to_02–2_to_22.gif)

9. Enregistrez vos paramètres.

![](../.gitbook/assets/CustomerCommunication-TimeWindowtoCommunicate_timestamp_2_to_22–2_to_30.gif)

### Résultat

Le client reçoit l’e-mail suivant.

<figure><img src="../.gitbook/assets/msedge_DOehv7c2pR.png" alt=""><figcaption></figcaption></figure>

## Conseils

{% hint style="info" %}
**Utilisez les balises de personnalisation** : les balises rendent le message plus direct et plus professionnel.
{% endhint %}

{% hint style="info" %}
**Utilisez l’aperçu** : utilisez l’**aperçu** du message pour les e-mails sortants comme pour les SMS sortants. Il vous permet de confirmer ce que le client verra avant d’enregistrer vos paramètres.
{% endhint %}

{% hint style="info" %}
**Choisissez des durées claires** : pour la **Durée de la fenêtre temporelle communiquée**, choisissez des incréments courants, comme 60 ou 120 minutes, faciles à comprendre pour les clients. Une fenêtre claire et définie évite la confusion.
{% endhint %}

## Rubriques connexes

* [Configuration générale](general-configuration.md)
* [Prochaine arrivée](upcoming-arrival.md)
* [Prochaines visites](next-visits.md)
