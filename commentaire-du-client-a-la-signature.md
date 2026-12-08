# Commentaire du client à la signature

Le **commentaire du client à la signature** permet au client de laisser une remarque, appelée **réserve**, lorsqu’il reçoit une livraison et signe sur le téléphone du livreur. Le client l’utilise pour noter ses remarques sur la livraison, par exemple un carton abîmé, un article manquant ou un retard, avant de signer. La réserve est enregistrée avec la preuve de livraison, avec les signatures et les photos, pour que les planificateurs puissent en assurer le suivi dans le back-office.

## Avant de commencer

* Disposez d’un compte actif sur l’application mobile **Nomadia Delivery**, avec une tournée publiée pour vous.
* Vérifiez que votre administrateur a réglé la **Réserve** du sous-statut que vous utilisez pour livrer, par exemple **Dropped at the doorstep**, sur **Visible** ou **Obligatoire** dans le back-office. Lorsqu’elle est réglée sur **Masqué**, l’application ne demande pas de réserve. Pour plus d’informations, consultez [Configurer le commentaire du client dans le back-office](#configurer-le-commentaire-du-client-dans-le-back-office).

## Présentation de la fonctionnalité

* **Réserve** : la remarque du client sur la livraison, saisie sur le téléphone du livreur avant la signature.
* **Paramètres de la preuve de livraison** : dans le back-office, chaque sous-statut a une section **Preuve de livraison** qui définit ce que l’application demande lorsque le livreur utilise ce sous-statut : **Nom du réceptionnaire**, **Signature**, **Signature du livreur**, **Photo**, **Avis de passage**, **Réserve** et **Étage**.
* **Masqué, Visible ou Obligatoire** : chaque paramètre est **Masqué** (l’application ne l’affiche pas), **Visible** (l’application l’affiche) ou **Obligatoire** (la livraison ne peut pas être confirmée tant qu’il n’est pas renseigné).
* **Signature du client** : après la réserve, le client signe dans **Signature du destinataire**. Selon les paramètres du sous-statut, le livreur signe ensuite dans **Signature du livreur**.
* **Journaux** : dans le back-office, la réserve apparaît dans les **Journaux** de la mission, avec le sous-statut, les signatures et les photos de la livraison.

## Configurer le commentaire du client dans le back-office

L’administrateur configure le commentaire du client une seule fois pour chaque sous-statut. Le livreur n’a rien à faire dans le back-office.

1. Dans le back-office, allez dans **Configuration**, puis sous **Personnalisation**, cliquez sur **Sous-statuts**.
2. Cliquez sur l’icône **Modifier** du sous-statut que les livreurs utilisent pour livrer, par exemple **Dropped at the doorstep**.

<figure><img src=".gitbook/assets/ClientFeedback_001.jpg" alt="Page Sous-statuts avec l’icône Modifier d’un sous-statut"><figcaption><p>La page Sous-statuts</p></figcaption></figure>

3. Dans **Preuve de livraison**, réglez **Réserve** sur **Visible** ou **Obligatoire**.
4. Vérifiez les autres paramètres de la preuve de livraison, par exemple réglez **Signature** sur **Obligatoire** pour que le client signe après la réserve.

<figure><img src=".gitbook/assets/ClientFeedback_002.jpg" alt="Paramètres de la preuve de livraison d’un sous-statut avec le paramètre Réserve"><figcaption><p>Le paramètre Réserve dans la section Preuve de livraison du sous-statut</p></figcaption></figure>

5. Cliquez sur **Enregistrer**.

### Résultat

Lorsqu’un livreur livre avec ce sous-statut, l’application demande une réserve au client avant la signature.

## Saisir le commentaire du client lors de la livraison

1. Ouvrez l’arrêt et scannez le colis. Vous pouvez aussi appuyer sur l’icône **clavier** et saisir le code-barres du colis. Pour plus d’informations, consultez [Exécution - Mon itinéraire](execution-mon-itineraire.md).
2. Faites glisser **Livre maintenant** vers la droite.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_001.jpg" alt="Options Livre maintenant et Ne pas livrer après le scan d’un colis" width="300"><figcaption><p>Faites glisser Livre maintenant pour livrer le colis</p></figcaption></figure>

3. Sur l’écran **Motif**, faites glisser le sous-statut pour lequel la réserve est configurée, par exemple **Dropped at the doorstep**.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_002.jpg" alt="Écran Motif avec le sous-statut Dropped at the doorstep" width="300"><figcaption><p>L’écran Motif</p></figcaption></figure>

4. Si l’écran **Autres actions** s’ouvre, appuyez sur la **flèche droite**.
5. Prenez les photos de la livraison si elles sont demandées, puis appuyez sur **Suivant**.
6. Lorsque l’écran de la réserve s’ouvre, donnez le téléphone au client. Le client saisit sa remarque sur la livraison dans le champ de texte, par exemple **Carton légèrement abîmé sur un coin**.
7. Appuyez sur la **flèche droite** pour continuer.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_003.jpg" alt="Écran de la réserve avec la remarque du client et la flèche droite" width="300"><figcaption><p>L’écran de la réserve, où le client saisit son commentaire</p></figcaption></figure>

8. Sur l’écran **Signature du client**, le client signe dans **Signature du destinataire**, puis appuie sur la **flèche droite**.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_004.jpg" alt="Écran Signature du client avec la signature du destinataire" width="300"><figcaption><p>L’écran Signature du client</p></figcaption></figure>

9. Si la **Signature du livreur** est demandée, signez dans le cadre, puis appuyez sur la **coche**.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_005.jpg" alt="Écran Signature du livreur avec la coche" width="300"><figcaption><p>Le livreur signe après le client</p></figcaption></figure>

10. Appuyez sur **Confirmer** pour valider la livraison.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_006.jpg" alt="Confirmation Valider la livraison avec le bouton Confirmer" width="300"><figcaption><p>Confirmez la livraison</p></figcaption></figure>

### Résultat

La livraison est confirmée. La réserve du client est enregistrée avec la preuve de livraison, avec les signatures et les photos, et elle est envoyée au back-office.

## Consulter le commentaire du client dans le back-office

1. Dans le back-office, allez dans **Missions**, puis cliquez sur l’icône **Modifier** de la mission livrée.
2. Cliquez sur **Journaux**.
3. Dans l’événement **Livré**, cliquez sur **En savoir plus**.

<figure><img src=".gitbook/assets/ClientFeedback_003.jpg" alt="Journaux d’une mission livrée avec la réserve du client"><figcaption><p>La réserve dans les journaux de la mission</p></figcaption></figure>

### Résultat

La ligne **Réserve** affiche la remarque du client, avec le sous-statut, la signature du destinataire, la signature du livreur et les photos de la livraison.

## Conseils

{% hint style="info" %}
**Laissez le client écrire** : donnez le téléphone au client pour la réserve et la signature, pour que le commentaire soit rédigé avec ses propres mots.
{% endhint %}

{% hint style="info" %}
**Visible ou Obligatoire** : choisissez **Visible** pour laisser les clients faire une remarque quand ils le souhaitent, et **Obligatoire** uniquement pour les livraisons où vous avez toujours besoin d’une remarque du client.
{% endhint %}

{% hint style="info" %}
**Prenez des photos nettes** : l’application refuse les photos trop sombres et affiche **Qualité insuffisante**. Si nécessaire, allumez la lampe torche dans l’écran de l’appareil photo.
{% endhint %}

{% hint style="warning" %}
**La réserve se règle par sous-statut** : la réserve n’est demandée que pour les sous-statuts où elle est réglée sur **Visible** ou **Obligatoire**. Vérifiez chaque sous-statut que vos livreurs utilisent pour livrer.
{% endhint %}

## Rubriques connexes

* [Exécution - Mon itinéraire](execution-mon-itineraire.md)
* [Changement de statut](mode-sans-itineraire/changement-de-statut.md)
* [Ouvrir les applications de navigation](ouvrir-les-applications-de-navigation.md)
* [Questionnaire de fin de tournée](questionnaire-de-fin-de-tournee.md)
