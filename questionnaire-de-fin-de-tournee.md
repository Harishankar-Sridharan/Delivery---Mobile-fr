# Questionnaire de fin de tournée

Le **questionnaire de fin de tournée** est un questionnaire que le chauffeur remplit dans l’application mobile **Nomadia Delivery** lorsqu’il termine sa tournée et revient à l’agence. Il enregistre l’état du véhicule après la tournée, par exemple le relevé du compteur kilométrique, le niveau de carburant et les nouveaux dommages éventuels, et il peut demander des photos du véhicule. Avec le questionnaire rempli au départ de la tournée, il donne aux planificateurs une vue avant-après de chaque véhicule : par exemple, un relevé de 100 km au départ et de 150 km à la fin indique que le chauffeur a parcouru 50 km. Les réponses et les photos sont envoyées au back-office, où elles sont disponibles dans la tournée.

## Avant de commencer

* Disposez d’un compte actif sur l’application mobile **Nomadia Delivery**, avec une tournée publiée pour vous.
* Assurez-vous que votre administrateur a créé dans le back-office un questionnaire actif de type **Fin de tournée**, avec **Stocker toutes les réponses** activé, et l’a défini comme **questionnaire après la tournée** de votre agence. Pour plus d’informations, consultez [Configurer le questionnaire de fin de tournée dans le back-office](#configurer-le-questionnaire-de-fin-de-tournee-dans-le-back-office).

## Présentation de la fonctionnalité

* **Questionnaires de départ et de fin de tournée** : le back-office propose deux questionnaires véhicule pour les tournées. Le questionnaire de type **Début de tournée**, par exemple une **Vehicle Check-In Survey**, est rempli avant le départ de la tournée. Le questionnaire de type **Fin de tournée**, par exemple une **Vehicle Check-Out Survey**, est le questionnaire de fin de tournée.
* **Questionnaire avant et après la tournée** : les paramètres de l’agence dans le back-office définissent le questionnaire affiché au départ et à la fin de la tournée.
* **Questions** : l’administrateur conçoit les questions dans le back-office, par exemple le nom ou l’identifiant du chauffeur, le type de véhicule, l’immatriculation, une note de l’état du véhicule, le relevé du compteur kilométrique, le niveau de carburant et les nouveaux dommages éventuels. Les questions marquées d’un astérisque rouge (**\***) sont obligatoires.
* **Questions conditionnelles** : une question peut s’afficher seulement pour certaines réponses, par exemple **Describe the damage** uniquement lorsque le chauffeur répond **Yes** à **Is there any new damage to the vehicle?**.
* **Deux étapes** : dans l’application, le questionnaire comporte deux étapes : **1 Questionnaire** et, si le questionnaire demande des photos du véhicule, **2 Photos**.
* **Résultats et photos** : dans le back-office, les réponses s’affichent dans l’onglet **Résultats de l’enquête** de la tournée, et les photos du véhicule dans l’onglet **Photos**, sous **Fin de tournée**.

## Configurer le questionnaire de fin de tournée dans le back-office

L’administrateur configure le questionnaire une seule fois. Le chauffeur n’a rien à faire dans le back-office.

1. Dans le back-office, accédez à **Configuration**, puis cliquez sur **Configurer les questionnaires**. La colonne **Type** indique le type de chaque questionnaire.

<figure><img src=".gitbook/assets/EndOfTour_001.jpg" alt="Page Configurer les questionnaires avec la colonne Type"><figcaption><p>La page Configurer les questionnaires, avec le type de chaque questionnaire</p></figcaption></figure>

2. Cliquez sur **Actions** > **Créer**, saisissez un **Identifiant** et un **Nom**, puis dans **Type**, sélectionnez **Fin de tournée**.

<figure><img src=".gitbook/assets/EndOfTour_002.jpg" alt="Fin de tournée dans la liste Type d’un nouveau questionnaire"><figcaption><p>Sélectionnez Fin de tournée comme type de questionnaire</p></figcaption></figure>

3. Définissez le **Statut** sur **Actif**, et activez **Stocker toutes les réponses** pour que les réponses soient enregistrées. Pour demander des photos du véhicule après le questionnaire, activez **Prise de photos du véhicule**, puis saisissez le **Nombre de photos**.

<figure><img src=".gitbook/assets/EndOfTour_003.jpg" alt="Questionnaire de fin de tournée avec le statut, Stocker toutes les réponses et Prise de photos du véhicule"><figcaption><p>Les paramètres d’un questionnaire de fin de tournée</p></figcaption></figure>

4. Dans l’**Éditeur de sondage**, ajoutez les questions du questionnaire, puis cliquez sur **Enregistrer**.
5. Accédez à **Configuration** > **Gérer les agences**, puis cliquez sur l’icône **Modifier** de l’agence.
6. Dans **Configuration**, dans **Questionnaire après la tournée**, sélectionnez le questionnaire, puis cliquez sur **Enregistrer**. Le champ **Questionnaire après la tournée** s’affiche dès qu’un questionnaire de type **Fin de tournée** existe.

<figure><img src=".gitbook/assets/EndOfTour_004.jpg" alt="Questionnaire avant et après la tournée d’une agence"><figcaption><p>Le questionnaire avant la tournée et le questionnaire après la tournée d’une agence</p></figcaption></figure>

### Résultat

Le questionnaire de fin de tournée s’affiche pour les chauffeurs de l’agence lorsqu’ils terminent leur tournée.

## Remplir le questionnaire de fin de tournée

1. Lorsque tous les arrêts de votre tournée sont terminés, ouvrez la tournée et appuyez sur **Terminer ma tournée**.

<figure><img src=".gitbook/assets/OfflineMode_Mobile_006.jpg" alt="Bouton Terminer ma tournée" width="300"><figcaption><p>Le bouton Terminer ma tournée</p></figcaption></figure>

2. Dans **Terminer la tournée**, appuyez sur **Terminer**.

<figure><img src=".gitbook/assets/OfflineMode_Mobile_005.jpg" alt="Confirmation de fin de tournée" width="300"><figcaption><p>Confirmez que vous voulez terminer la tournée</p></figcaption></figure>

3. Le questionnaire s’ouvre immédiatement. L’en-tête indique **Fin de tournée** et le nom du questionnaire, par exemple **Vehicle Check-Out Survey**, avec les étapes **1 Questionnaire** et **2 Photos**.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_001.jpg" alt="Questionnaire de fin de tournée ouvert après la fin de la tournée" width="300"><figcaption><p>Le questionnaire de fin de tournée s’ouvre après la fin de la tournée</p></figcaption></figure>

4. Répondez aux questions, par exemple **Odometer reading (km)**, **Fuel level** et **Is there any new damage to the vehicle?**. Si vous répondez **Yes**, décrivez le dommage dans le champ qui s’affiche. Répondez à toutes les questions marquées d’un astérisque rouge (**\***).
5. Appuyez sur **Complete**.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_002.jpg" alt="Questionnaire rempli avec la description du dommage et le bouton Complete" width="300"><figcaption><p>Répondez aux questions, puis appuyez sur Complete</p></figcaption></figure>

6. Si le questionnaire demande des photos du véhicule, l’étape **Photos du véhicule** s’ouvre. Elle indique le nombre de photos à prendre, par exemple **0 / 1 photos**. Appuyez sur **Prendre une photo**.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_003.jpg" alt="Étape Photos du véhicule avec le bouton Prendre une photo" width="300"><figcaption><p>L’étape Photos du véhicule</p></figcaption></figure>

7. Prenez la photo du véhicule, puis appuyez sur la **coche** pour la conserver. Appuyez sur **X** pour la reprendre.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_004.jpg" alt="Appareil photo avec la coche pour conserver la photo" width="300"><figcaption><p>Conservez la photo avec la coche</p></figcaption></figure>

8. Lorsque toutes les photos sont prises, par exemple **1 / 1 photos**, appuyez sur **Suivant**. Pour supprimer une photo, appuyez sur le **X** de sa miniature.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_005.jpg" alt="Étape Photos du véhicule avec une photo et le bouton Suivant" width="300"><figcaption><p>La photo est ajoutée, et Suivant est disponible</p></figcaption></figure>

### Résultat

Votre tournée est terminée, et l’application revient au **Tableau de bord**. Vos réponses et vos photos sont envoyées au back-office, et la barre de synchronisation indique **Synchronisé à l’instant**.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_006.jpg" alt="Tableau de bord après le questionnaire de fin de tournée" width="300"><figcaption><p>Le tableau de bord après l’envoi du questionnaire</p></figcaption></figure>

## Consulter les réponses et les photos dans le back-office

1. Dans le back-office, accédez à la page **Missions**, puis ouvrez la tournée en cliquant sur son icône **Modifier**.
2. Cliquez sur l’onglet **Résultats de l’enquête**.
3. Dans **Enquêtes**, sélectionnez le questionnaire de fin de tournée, par exemple **Vehicle Check-Out Survey**, puis cliquez sur **Charger**. Les réponses du chauffeur s’affichent.

<figure><img src=".gitbook/assets/EndOfTour_005.jpg" alt="Onglet Résultats de l’enquête avec les réponses de la Vehicle Check-Out Survey"><figcaption><p>Les réponses du questionnaire de fin de tournée dans l’onglet Résultats de l’enquête</p></figcaption></figure>

4. Cliquez sur l’onglet **Photos**. Les photos du véhicule sont listées sous **Fin de tournée**, avec leur date et leur heure. Pour les enregistrer, cliquez sur **Télécharger**.

<figure><img src=".gitbook/assets/EndOfTour_006.jpg" alt="Onglet Photos avec la photo de fin de tournée"><figcaption><p>La photo du véhicule sous Fin de tournée dans l’onglet Photos</p></figcaption></figure>

### Résultat

Vous voyez l’état du véhicule à la fin de la tournée. Comparez les réponses avec celles du questionnaire de départ pour vérifier l’état du véhicule et la distance parcourue pendant la tournée.

## Conseils

{% hint style="info" %}
**Les photos viennent après la validation** : l’étape **Photos** ne s’ouvre qu’après avoir appuyé sur **Complete** dans le questionnaire. Appuyer sur **Photos** en haut de l’écran avant cela n’a aucun effet.
{% endhint %}

{% hint style="info" %}
**Aucun questionnaire défini** : si l’agence n’a pas de **questionnaire après la tournée**, aucun questionnaire ne s’affiche : lorsque le chauffeur appuie sur **Terminer**, l’application revient directement au **Tableau de bord**.
{% endhint %}

{% hint style="info" %}
**Comparez le départ et la fin** : posez les mêmes questions dans les questionnaires de départ et de fin de tournée, comme le relevé du compteur kilométrique et le niveau de carburant, pour que les planificateurs puissent comparer le véhicule avant et après la tournée.
{% endhint %}

{% hint style="warning" %}
**Stocker toutes les réponses** : si **Stocker toutes les réponses** est désactivé pour le questionnaire, les réponses ne sont pas enregistrées et l’onglet **Résultats de l’enquête** de la tournée reste vide.
{% endhint %}

{% hint style="info" %}
**Restez bref** : ne demandez que les questions et les photos nécessaires, pour que les chauffeurs puissent terminer leur journée rapidement.
{% endhint %}

## Rubriques connexes

* [Exécution - Mon itinéraire](execution-mon-itineraire.md)
* [Mode hors ligne](actions-principales/mode-hors-ligne.md)
* [Configuration de sondages personnalisés](https://nomadia-docs.gitbook.io/delivery/home/fr/guide-de-ladministrateur/configuring-customized-surveys)
* [Photos de l’état du véhicule](https://nomadia-docs.gitbook.io/delivery/home/fr/guide-de-ladministrateur/configuring-customized-surveys/vehicle-condition-photos)
