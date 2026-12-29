# Historique des versions

<!-- ![img alt](/img/illus-update.webp) -->
<img src="../../img/illus-update.webp" alt="Historique des versions" width="400" style={{ borderRadius: '12px'}} />

## Version 0.3.51-beta

- **Modules et réglages**

    Activez vos modules depuis leurs cartes et voyez ceux qui fonctionnent ensemble. En savoir plus sur les **[paramètres](../parametres.md#vos-modules)**.

- **Colonnes affichées**

    Choisissez aussi les colonnes de vos articles, prestations, véhicules et pièces. En savoir plus sur les **[tableaux](../outils/tableaux.md#colonnes-affichées)**.

- **Dépenses**

    Détaillez un paiement partiel dans une fenêtre dédiée. La dépense et son paiement s'enregistrent ensemble. En savoir plus sur les **[dépenses](../depenses.md#détailler-le-paiement)**.

- **Proforma**

    Facturez en un clic la version choisie par votre client, même si elle n'est pas active. En savoir plus sur les **[versions](../facturation/proforma/liste-proforma.md#générer-la-facture)**.

- **Pack Restauration**

    Repérez les articles sans poste de préparation et agrandissez le texte des écrans Cuisine et Bar. En savoir plus sur les **[écrans](../pack-restauration/ecrans-cuisine-bar.md#régler-lécran)**.

- **Caisse**

    Lisez plus vite le rapport de clôture et imprimez-le sur une page.

## Version 0.3.50-beta

- **Mobile money**

    Encaissez par Mobile money à la caisse et choisissez le compte. Chaque compte garde ses mouvements et sa ligne à la clôture.

- **Documents à votre image**

    Choisissez parmi dix modèles de factures et de proforma, et reprenez les couleurs de votre logo. Partagez ensuite le document par lien ou par code QR.

- **Tableau de bord**

    Retrouvez vos chiffres et ce qui reste à traiter dès l'ouverture. Cliquez sur « Personnaliser » pour déplacer ou masquer les cartes. En savoir plus sur le **[tableau de bord](../dashboard.md)**.

- **Statistiques**

    Comparez vos périodes et suivez vos créances selon leur retard, avec la balance âgée.

- **Caisse**

    Connectez un vendeur en scannant un code QR. La clôture détaille les ventes par banque et par compte Mobile money.

- **Colonnes affichées**

    Choisissez les colonnes visibles dans les tableaux des factures et des dépenses. En savoir plus sur les **[tableaux](../outils/tableaux.md)**.

- **Pack Restauration**

    Prenez les commandes à table, envoyez-les en cuisine et au bar, puis encaissez. Découvrez le **[Pack Restauration](../pack-restauration/presentation.md)**.

- **Pack Flotte**

    Suivez vos véhicules, leur entretien et vos conducteurs. Découvrez le **[Pack Flotte](../pack-flotte/presentation.md)**.

## Version 0.2.4-beta

- **Sélection multiple et actions groupées**

    Fini les traitements ligne par ligne : cochez plusieurs lignes d'un tableau et appliquez-leur la même action en une seule fois.

    - Survolez une ligne : une case apparaît à gauche. Cliquez dessus pour passer en mode sélection, puis cochez les autres lignes.
    — Vous pouvez aussi passer par le bouton d'options en haut à droite du tableau, puis « Actions groupées ».

    ![Sélection multiple et actions groupées](/img/selection-multiple.webp)

    - Choisissez l'action dans la barre qui s'affiche : exporter, supprimer, annuler, activer ou désactiver… selon le tableau.
    — Pour les articles, changez aussi la catégorie, la gestion de stock, ou retirez-les des stocks.

    - Suivez le traitement grâce à la barre de progression. À la fin, un bilan indique ce qui a été traité et ce qui a été refusé, avec la raison.
    — Les lignes refusées restent cochées.

    - Disponible sur les tableaux : articles, prestations, catégories, factures, paiements, dépenses, bons (sortie, réception, retour, transfert, ajustement), mouvements libres, banques, caisses, entrepôts et emplacements, clients, prospects, fournisseurs, consultants, sous-traitants, points de vente, vendeurs, tables et codes de validation.
    — Les suppressions et les annulations restent réservées aux administrateurs et aux responsables.

- **Glisser-déposer des lignes**

    Réorganisez vos lignes à la souris ou au doigt, sans passer par le menu.

    - Pendant l'édition des factures, proforma, dépenses et bons, attrapez une ligne et déposez-la où vous voulez. Les autres lignes s'écartent pour lui faire de la place.
    — Prenez la ligne par sa poignée (la colonne du menu ⋮) ou, à la souris, par une zone vide de la ligne.

    ![Glisser-déposer des lignes](/img/glisser-deposer.webp)

    - Les valeurs déjà saisies sont conservées pendant le déplacement.
    — Un article en location reste attaché à son panneau de durée : ils bougent ensemble.

    - Fonctionne aussi pour la composition des articles, les mouvements libres et les tableaux des paramètres.

    - Changé d'avis ? Appuyez sur Échap pour annuler le déplacement.
    — Les options « Déplacer en haut / en bas » du menu ⋮ restent disponibles.

- **Réinitialisation de l'espace Themerys, par module** `BÊTA`

    Plus besoin de tout effacer pour repartir sur de bonnes bases : choisissez précisément les données à supprimer.

    Rendez-vous dans le menu principal, puis dans « Paramètres > AUTRES ». Dans la section « Réinitialisation de votre espace », cliquez sur le bouton d'action.

    - Cochez les modules à purger : Facturation, Ventes POS, Stocks, Trésorerie, Projets, Contacts, Catalogue, Équipe et structure.
    — Les modules liés sont inclus automatiquement, pour ne laisser aucune donnée orpheline.

    ![Réinitialisation de l'espace par module](/img/purge-modules.webp)

    - Pour confirmer, tapez **SUPPRIMER** puis cliquez sur « Purger la sélection ».
    — Tout cocher revient à une réinitialisation complète de l'espace, paramètres compris.

    - Un récapitulatif vous est envoyé par e-mail.

    :::warning
    Cette action est **irréversible** et réservée aux administrateurs. Les quotas déjà consommés de votre formule ne sont pas recrédités. La suppression par module est en **bêta** : en cas de souci, contactez notre support.
    :::

## Version 0.1.688-beta

- **Nouveaux modèles de facture** `BÊTA`

    Donnez à vos factures un style qui vous ressemble. Quatre modèles sont désormais disponibles : **Mark 1**, **Mark 2**, **Mark 3** et **Mark 4**.

    Rendez-vous dans le menu principal, puis dans « Paramètres > FACTURATION ». Ouvrez la section « Modèle » et cliquez sur celui qui vous plaît. L'aperçu à droite se met à jour tout de suite.

    ![image.png](/img/modeles-facture.webp)

    :::note
    Cette fonctionnalité est en **bêta**. Elle peut encore évoluer. Si vous remarquez un souci, contactez notre support.
    :::

## Version 0.1.64-beta

- **Amélioration de la gestion des stocks**

    Rendez-vous dans le menu principal, puis dans « Paramètres > AUTRES ».

    - Activez le **déstockage automatique** lorsque vous créez vos factures.
    — Génération automatique des bons de sortie.

    ![image.png](/img/destockage-auto.webp)

    - Activez la **réception automatique des marchandises commandées** chez vos fournisseurs lorsque vous enregistrez vos dépenses.
    — Génération automatique des bons de réception.

    ![image.png](/img/reception-auto.webp)

- **Attribuez des rôles à vos entrepôts**

    - Si vous avez plusieurs entrepôts (magasins), précisez à THEMERYS lesquels sont destinés à la livraison des clients et/ou à la réception des marchandises commandées chez vos fournisseurs.

    Rendez-vous dans le menu principal, puis dans « Stocks > Entrepôts ». Cliquez sur l'entrepôt concerné dans la liste ou créez-en un nouveau.

    ![image.png](/img/roles-entrepot.webp)

    Des icônes apparaissent pour indiquer le rôle de chaque entrepôt.

    ![image.png](/img/roles-entrepot-icons.webp)

- **Purgez la file d'attente et reprenez une gestion saine**

    Vous n'avez pas eu le temps de générer manuellement les bons de sortie et de réception pendant un certain temps, ce qui a considérablement rempli votre file d'attente dans la rubrique « Inventaire » ? Pas de problème !

    Vous pouvez désormais purger toute la file d'attente grâce à cette nouvelle fonctionnalité, sans que cela n'impacte vos stocks. Vous pourrez ensuite créer des ajustements pour mettre à jour vos stocks et reprendre le suivi.

    Rendez-vous dans le menu principal, puis dans « Inventaires > FILE D'ATTENTE ». Cliquez sur le bouton d'options situé en haut à droite du tableau.

    ![image.png](/img/purge-attentes.webp)

- **Enregistrement des articles mis à jour**

    - Désactivez la gestion des stocks pour l'article.

    ![image.png](/img/disable-gestion-stock.webp)

    - Ajoutez la photo de l'article.
    — Pour le moment, cette fonction est surtout utile pour les ventes POS.

    ![image.png](/img/photo-article.webp)

    - Modifiez les débouchés des articles.
    — Tant qu'ils n'ont pas encore enregistré de vente.

    ![image.png](/img/debouches-article.webp)

- **La création des devis, factures, dépenses et bons a été améliorée**

    - Ajoutez jusqu'à 10 lignes d'articles et/ou de prestations en un click.

    ![image.png](/img/ajouter-multi-lignes.webp)

- **La fonction de suppression des factures a été retirée**

    - Annulez les factures au lieu de les supprimer !
    — Sous réserve d'un accès administrateur.

    ![image.png](/img/annuler-facture.webp)

- **L'enregistrement des dépenses a été amélioré**

    - Dupliquez une dépense.

    ![image.png](/img/duplique-depense.webp)

    - Utilisez des motifs ou des descriptions prédéfinis.
    — Cliquez pour remplir automatiquement.

    ![image.png](/img/motifs-predefinis.webp)

## Version 0.1.62-beta

- **Données statistiques au niveaux des pages de Banques et Caisses** 
    
    - Données générales et par période
    
    ![image.png](/img/stats-page-caisses.webp)

    - Retrouvez également les totaux des colonnes en bas des tableaux de mouvements.
    — cela peut vous être utile, quand vous manipuler les tableaux avec des tries. Par exemple : Totaux de toutes les sorties dans une interval de dates données.

    ![image.png](/img/totaux-mouvements-caisses-banque.webp)

- **Masquez les annulations** 
    
    - Désormais, vous pouvez choisir de rendre **invisibles** les lignes annulées dans les tableaux. 
    — Par exemple : les paiements annulés.
    — Pour cela rendez-vous dans les **“Paramètres > AUTRES”** et défilez la page vers le bas. Vous y trouvez le bouton d’action.
    
    ![image.png](/img/masquer-elements-annules.webp)

    ![image.png](/img/ligne-element-annule.webp)

## Version 0.1.56-beta

- **Ajoutez vos articles en location** 
    
    - Sur le formulaire d’ajout d’article, choisissez l’option “À louer” au niveau de “Débouché”.
    
    Définissez le prix unitaire.
    — Vous serrez ensuite invité(e) à sélectionner la période de location à facturer.
    
    ![image.png](/img/add-article-location.webp)

    - Après l’enregistrement, une icone représentant la location apparaîtra sur la ligne de l’article à louer.

    ![image.png](/img/liste-articles-location-icon.webp)

- **Ajoutez vos prestations périodiques** 
    
    - Sur le formulaire d’ajout de prestation, activez le bouton “Par période”.
    
    Définissez le prix unitaire.
    — Vous serrez ensuite invité(e) à sélectionner la période de facturation.
    
    ![image.png](/img/add-prestation-location.webp)

    - Après l’enregistrement, une icone représentant la facturation par période apparaîtra sur la ligne de la prestation périodique.

    ![image.png](/img/liste-prestation-location.webp)

- **Facturez vos Articles en location et des prestations périodiques**

    - Pendant l’édition de la facture/proforma, dès que vous sélectionnez l’article en location (ou la prestation périodique), un panneau de configuration de la durée apparaît en dessous de la ligne.
    
    Définissez : la durée OU la date - heure de début et la date - heure de fin.

    ![image.png](/img/edition-facture-article-location.webp)

- **Gérez la livraison aux clientx de vos Articles en location puis leur retour en stock**

    - Retrouvez dans la file d’attente les articles à livrer ou à retourner selon la date et générez des bons de sortie ou de retour en stock.

    ![image.png](/img/fil-attente-location.webp)

    - Enregistrez un bon de retour [NOUVEAU]

    ![image.png](/img/save-bon-retour-location.webp)

    

## Version 0.1.47-beta

- **Cliquer pour copier le lien de partage des documents générés** 
    
    Nous avons rajouté un nouveau bouton sur la fenêtre d’apreçu des documents.
    Il vous permettra de copier automatiquement le lien de téléchargement de la version PDF des documents que génère Themerys (Factures, Proforma, Bons, …)

    Cela peut vous permettre d’envoyer rapidement le lien de téléchargement d’une facture par WhatsApp à un client, par exemple.
    
    ![image.png](/img/bouton-lien-partage.webp)

- **Colonne de l’auteur du document de facturation** 
    
    Une nouvelle colonne est désormais ajoutée aux tableaux des Factures, Proforma et Dépenses pour afficher les utilisateurs qui en sont les auteurs.

    Un plus pour la transparence, dans le cadre d’une facturation gérée par plusieurs collaborateurs.
    
    ![image.png](/img/colonne-creee-par.webp)

- **Affichage des articles disponibles par Entrepôts** 
    
    Il est désormais beaucoup plus facile de voir les articles disponibles avec leurs lots, en fonction de leur emplacement et entrepôt.

    Pour cela, Rdv sur la page Stocks > Entrepôts. Cliquez ensuite sur l’option “Consulter les lots” dans les actions de n’importe quel entrepôt ou emplacement.
    
    ![image.png](/img/list-articles-par-entrepot.webp)

- **Corrections de bugs & quelques améliorations.** 


## Version 0.1.46-beta

- **Réinitialisation de votre espace Themerys** 
    
    Il est désormais possible d’effacer TOUT vos enregistrements pour tout simplement repartir de Zéro dans :  Menu > Paramètres > Autres.

    Cela peut être utiliser **si vous voulez d’abord tester Themerys Pro avant l’utilisation réelle**.

    :::danger
    - Notez que cette action sera IRREVERSIBLE. 
    - vous avez des doutes, contacter notre support.
    :::
    
    ![image.png](/img/reinitialisation.webp)

## Version 0.1.44-beta

- **La barre de filtre par période s’adapte** 
    
    Le bouton de sélection de la période d’affichage, gagne en options et affiche désormais les totaux.
    
    ![image.png](/img/barre-filtre-new.webp)
    
    Définissez n’importe quelle période comme “Par défaut” pour l’affichage des données, en fonction des pages, si cela vous semble plus pertinent.
    
    ![image.png](/img/barre-filtre-new-comme-defaut.webp)

- **UI/UX** 
    
    - Marquage de la ligne de l’élément qui vient d’être modifier ou ajouter au tableau.
    
    — cela peut vous aider à vous retrouver, si vous avez plusieurs enregistrements à faire, par exemple.
    
    ![image.png](/img/marque-new-ligne-datatable.webp)

    - Les lignes de création rapide persistent, après enregistrement et rechargement du tableau, pour fluidifier les saisies de plusieurs lignes.
    - Numérotations discrètes sur les formulaires d’édition des factures, proforma, dépenses, … pour aider les nouveaux utilisateurs à savoir dans quelle ordre saisir les informations.
    
    ![image.png](/img/numerotation-add-modal.webp)

- **Groupe de Taxes applicables ou déductibles** 
    
    - Il est désormais possible de regrouper les taxes pour les utiliser, lors de l’édition de vos documents de facturation.
    Les groupes peuvent être créés au même endroit que les taxes :
    **Menu > Paramètres > Autres**
    
    ![image.png](/img/groupe-taxes.webp)

## Version 0.1.41-beta

- **TVA & Autres taxes** 
    
    THEMERYS Pro prend désormais en charge la gestion de plusieurs taxes, à appliquer sur vos documents de facturation et de dépenses.
    Vous pourrez le faire dans **Paramètres > AUTRES**
    
    ![image.png](/img/reglage-tva.webp)

- **Taxe par article et par prestations** 
    
    Vous avez la possibilité de prédéfinir les taxes à l'achat et à la vente de chaque article et prestation.
    
    ![image.png](/img/taxe-par-article.webp)

- **Taxe par ligne du tableau des documents de facturation** 
    
    En plus des taxes globaux, il est maintenant possible dans THEMERYS Pro de définir les taxes différentes ligne par ligne, sur les formulaires d'édition de facture, proforma et dépense.
    
    ![image.png](/img/taxe-lignes-article.webp)

- **Distinguez facilement les articles des prestations**

    Pendant l'édition dans la facturation, vous avez maintenant des codes couleurs pour vous aider à mieux distinguer les articles des prestations.
    
    ![image.png](/img/code-couleur-edition-doc.webp)

- **Analyse des mouvements d'article dans le journal** 
    
    Nouvelle option dans les boutons d'action des bons générés, pour retrouver leurs mouvements précis dans le journal des stocks.
    
    ![image.png](/img/option-afficher-mvm.webp)

- **Apparence des documents** 
    
    Nous avons apporté quelques modifications dans les réglages pour les factures et autres documents.
    
    - Possibilité de **masquer le nom et l'adresse de l'entreprise**. Cela peut être utile, si ces informations se retrouvent déjà dans votre entête de page.
        
        ![image.png](/img/reglage-masquer-nom-entreprise.webp)

    - Modifiez le **wording sur les documents**. Titres, noms des colonnes du tableau et autres intitulés : personnalisez les libellés par défaut sur vos documents.
        
        ![image.png](/img/reglage-wording.webp)


## Version 0.1.35-beta

- **Formulaire de création rapide pour les dépenses diverses.** 
    Enregistrez plus rapidement vos dépenses qui ne sont pas liées aux articles dans vos stocks.
    
    ![image.png](/img/depenses-add-rapide.webp)
    
    - **Possibilité d’enregistrer un paiement initial total ou partiel** pendant l'enregistrement.
        
        ![image.png](/img/depenses-add-rapide-paiement-initial.webp)

- **Amélioration de l’expérience d’annulation** lors de la saisie sur les ligne d’”*Ajout rapide*”.
    
    ![image.png](/img/bouton-annuler.webp)
    
- **Bouton de filtre des tableaux par leurs entités parentes**
    Par exemple, vous pouvez afficher le tableau des factures selon le client, sans forcément passer par les filtres
    
    ![image.png](/img/affichage-par.webp)
    
- **Marquage de la ligne récemment cliquée dans les tableaux**, selon la pertinence. Afin de vous aider à vous retrouver plus facilement.
    
    ![image.png](/img/ligne-marquee.webp)
    
- **Insertion de la colonne des “coûts unitaires” pour la liste des Articles.**

![image.png](/img/articles-cout-unitaire.webp)

- **Insertion de la colonne  “Articles commandés” pour la liste des Dépenses.**

![image.png](/img/depenses-articles-commandes.webp)

- Nouveau réglage permettant d’**autoriser ou non le dépassement des quantités disponibles** pendant l’édition des factures.

![image.png](/img/facturer-au-dela.webp)

- Mise en place de la **reprise à zéro du séquençage des numéros de dépense** à chaque changement d’année.
Exemple : 
DEP/24/00**47** — DEP/24/00**48** — DEP/24/00**49** —(changement d’année)— DEP/25/00**01** — DEP/25/00**02**, …

- **Retrait de la sélection des types de dépense**. Maintenant, vous avez un seul bouton de sélection pour les fournisseurs et autres prestataires externes. Plus quelques changements :
— Liberté d’enregistrer des articles commandés ou non
— Une dépense contenant des articles commandés sera automatiquement de type “Achat d’article”.

![image.png](/img/add-depense-changement.webp)

## Version 0.1.33-beta

- Séparation de la gestion des paiements clients dans un onglet dédié.
  - Enregistrement rapide des paiements.
  - Possibilité d'annulation des paiements.
- Séparation de la gestion des paiements aux fournisseurs dans un onglet dédié.
  - Enregistrement rapide des paiements.
  - Possibilité d'annulation des paiements.
- Quelques petits changements mineurs...

## Version 0.1.15-beta

- Ajout de la page des Mouvements rapides d'Articles.
  - Localisée dans le menu **Stocks > Entrées & Sorties Libres**.
- Amélioration de la lecture des différentes rubriques de la page des **Inventaires**.
- Prise en charge de la gestion des **lots d'article**.
- Prise en charge des **catégories d'article**.
- Ajouts d'attributs supplémentaires dans l'enregistrement des articles :
  - Coût unitaire.
  - Composition (pour les formats packagés).
  - Péremption.
- Quelques petits changements mineurs...
