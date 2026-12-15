# Annulation de visite

Marquez une visite comme annulée et invitez le client final à sélectionner une nouvelle date et heure.

## Avant de commencer

* Connectez-vous à **TourSolver**.
* Configurez les services d’e-mails et de SMS sortants. Voir [Configuration générale](general-configuration.md).
* Assurez-vous que les canaux de communication sont actifs, afin que le client reçoive le lien de replanification.

## Aperçu des fonctionnalités

Cette fonctionnalité simplifie la communication et la logistique lorsqu’une tentative de livraison échoue en raison de l’indisponibilité du client. Vous marquez la visite comme annulée, et le système invite le client à sélectionner une nouvelle date et heure.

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

## Configurer le message d’annulation

1. Cliquez sur **Annulation de visite**.
2. Activez les deux types de communication sortante :
   * **E-mails sortants**
   * **SMS sortants**
3. Saisissez l’**objet** que vous souhaitez que le client voie, pour les e-mails et les SMS.
4. Facultatif : pour inclure des informations dynamiques, comme le nom du client ou des détails précis du rendez-vous, saisissez le **symbole dollar** ($). Les options que vous pouvez utiliser pour modifier le corps de l’e-mail s’affichent.

![](../.gitbook/assets/CustomerCommunication-VisitCancellation_timestamp_0_to_34–0_to_41.gif)

{% hint style="info" %}
Le corps de l’e-mail inclut automatiquement le **motif de l’annulation** et la **date de replanification**.
{% endhint %}

## Trouver les visites à replanifier

Après l’annulation d’une visite, le livreur réintègre le rendez-vous dans le planning une fois qu’une nouvelle date est sélectionnée.

1. Accédez à l’onglet **Suivi**.
2. Cliquez sur **À reprogrammer**.
3. Examinez les données reprogrammées.

<figure><img src="../.gitbook/assets/image (13) (1).png" alt=""><figcaption></figcaption></figure>

## Réintégrer le rendez-vous dans le planning

1. Le livreur clique sur **Mes livraisons**.
2. Cliquez sur **Ajouter des rendez-vous à reprogrammer**.
3. Listez les données et cliquez sur **Ajouter**.

### Résultat

Les visites reprogrammées sont ajoutées avec succès à la prochaine simulation ou optimisation.

<figure><img src="../.gitbook/assets/Copilot_20251125_135646.png" alt=""><figcaption></figcaption></figure>

## Conseils

{% hint style="info" %}
**Activez les deux canaux** : activez les e-mails sortants et les SMS sortants lorsque vous configurez l’annulation. Les clients peuvent ainsi accéder au lien de replanification, même s’ils manquent l’un des deux messages.
{% endhint %}

{% hint style="info" %}
**Utilisez les balises de personnalisation** : les balises rendent le message plus direct et plus professionnel.
{% endhint %}

{% hint style="info" %}
**Utilisez l’aperçu** : avant de cliquer sur **Enregistrer**, utilisez l’option pour **voir l’aperçu de l’e-mail**. Elle confirme que le motif de l’annulation et le lien de replanification s’affichent correctement.
{% endhint %}

{% hint style="info" %}
**Suivez les éléments reprogrammés** : vérifiez régulièrement l’onglet **Suivi**, sous **À reprogrammer**, afin qu’aucune visite annulée ne soit oubliée.
{% endhint %}

## Rubriques connexes

* [Configuration générale](general-configuration.md)
* [Fin de la visite](end-of-visit.md)
* [Ajouter des rendez-vous à replanifier](../simulation/simulation-deliveries-add-appointments-to-reschedule.md)
