---
sidebar_position: 8
description: Enregistrez vos dépenses dans THEMERYS Pro, joignez la facture ou le reçu, suivez ce que vous devez à vos fournisseurs et annulez une dépense.
---

# Dépenses

Enregistrez vos achats et vos frais, gardez leurs justificatifs et suivez ce que vous devez encore à vos fournisseurs.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Trésorerie`, puis sur `Dépenses`.

## Structure de la page

![Page Dépenses avec la période, les chiffres, les barres de progression, les onglets et le bouton Créer](/img/v350-depenses-structure.webp)

- `Affichage par période` (1) limite la page à la période choisie. Voir la **[barre de filtre](./outils/barre-de-filtre.md)**.
- Les chiffres (2) : `Créanciers`, `Total`, `Dû` et `Réceptions non réglées`, c'est-à-dire les commandes reçues qui restent à payer.
- Les barres (3) comparent le montant réglé au total, les commandes reçues aux dépenses avec livraison, et les dépenses soldées à toutes les dépenses.
- Les onglets (4) : `Vos dépenses` et `Vos paiements fournisseurs`.
- Le bouton `+ Créer` (5) ouvre le formulaire complet. Sa flèche propose `Importer des données`.

:::note

Les chiffres et les barres ne sont visibles que par les administrateurs et les collaborateurs autorisés à voir les statistiques.

:::

`Affichage par fournisseur` montre les dépenses d'un seul fournisseur. Pour les filtres, la recherche et l'export, consultez la page **[Les tableaux de liste](./outils/tableaux.md)**.

### Choisir les colonnes affichées

Ouvrez `Options`, au-dessus du tableau. Dans `Colonnes affichées`, activez ou masquez `Fournisseur`, `Articles commandés` et `Créé par`. Les colonnes marquées d'un cadenas restent toujours affichées. `Lignes par défaut` fixe le nombre de lignes. Ce réglage est personnel.

### Lire la situation d'une dépense

Dans la colonne `État` :

- **pastille verte cochée** : la dépense est soldée ;
- **camion vert** : les articles commandés sont reçus ;
- **trombone** : une facture ou un reçu est joint ;
- **croix rouge** : la dépense est annulée, sa ligne est grisée.

## Ajouter rapidement une dépense

Pour un frais simple du quotidien, saisissez la dépense directement dans le tableau.

![Ligne de création rapide d'une dépense avec le motif, le total, le règlement et le bouton Enregistrer](/img/v350-depenses-creation-rapide.webp)

1. Cliquez sur la première ligne, `Création rapide`.
2. Indiquez la date, le motif (1) et le total (2).
3. Choisissez le règlement (3) :
   - `En espèces` : tout est payé le jour même. Choisissez la caisse ;
   - `Personnalisé` : une fenêtre s'ouvre pour détailler le paiement, voir ci-dessous ;
   - `Non payée` : vous payerez plus tard.
4. Choisissez le fournisseur (4), si besoin.
5. Cliquez sur `Enregistrer` (5).

### Détailler le paiement

La fenêtre `Paiement personnalisé` convient à un paiement partiel, ou qui ne sort pas de la caisse.

![Fenêtre Paiement personnalisé avec le montant, la date, le mode, la référence et le compte](/img/v351-depenses-paiement.webp)

1. Indiquez le montant (1) et la date (2). Le reste à payer se calcule tout seul.
2. Choisissez le mode de paiement (3), puis la caisse ou le compte (5).
3. Ajoutez une référence (4). Elle est obligatoire pour un chèque.
4. Cliquez sur `Valider` (6) pour revenir à la ligne, puis sur `Enregistrer`.

La dépense et son paiement sont enregistrés ensemble. Tant que vous n'avez pas cliqué sur `Enregistrer`, rien n'est gardé.

:::note

Un mode de paiement n'est proposé que si vous avez un compte actif pour lui, en banque ou en Mobile money.

:::

## Créer une nouvelle dépense

Utilisez le formulaire complet pour détailler des articles, appliquer une taxe ou joindre un justificatif.

Cliquez sur `+ Créer`. Depuis une autre page, cliquez sur le bouton `+` de la barre du haut, puis sur `Nouvelle dépense`.

![Formulaire d'une dépense avec le fournisseur, le motif, le montant, le tableau de commandes et le reçu ou la facture](/img/v350-depenses-formulaire.webp)

1. Indiquez la date et choisissez le `Fournisseur` (1). La liste réunit vos fournisseurs, vos consultants et vos sous-traitants. Laissez `N/A` si personne n'est concerné.
2. Écrivez le `Motif` (2), ou cliquez sur l'un des motifs proposés, comme `Exploitation`.
3. Saisissez le `Montant` (3), taxe comprise.
4. Complétez le `Tableau de commandes` (4) et joignez le `Reçu ou Facture` (5), si besoin.
5. Cliquez sur `Enregistrer`.

Si le module des projets est actif, `Lier à un projet` rattache la dépense à un projet. Après l'enregistrement, ce choix est verrouillé.

:::tip

Le fournisseur n'existe pas encore ? Créez-le depuis ce formulaire. Voir l'**[édition dynamique](./outils/edition-dynamique.md)**.

:::

### Les détails du solde

`TVA global déduite` calcule la taxe comprise dans le montant et affiche le `Total HT`. Pour des taxes différentes, laissez `N/A` et réglez la colonne `Taxe` de chaque ligne.

### Les détails de la commande

Dans `Tableau de commandes`, ajoutez vos lignes avec `Article` ou `Prestation`, puis indiquez la quantité et le coût.

Ajoutez les articles si vous comptez les recevoir en stock : sans eux, aucune réception n'est possible. Si le sous-total dépasse le montant de la dépense, un message vous prévient.

### Le document attaché

Dans `Reçu ou Facture`, déposez le scan ou la photo du justificatif : un seul fichier, en PDF, JPG, PNG ou WEBP, de 2 Mo au maximum. L'`Espace de Stockage` indique la place utilisée.

Pour retirer le fichier d'une dépense enregistrée, cliquez sur `Options`, sous le fichier, puis sur `Supprimer`. Il est supprimé définitivement.

## Après l'enregistrement

Une fenêtre propose la suite :

- `Paiements` : enregistrer ce que vous avez payé ;
- `Réception d'article` : déclarer les articles reçus dans un **[bon de réception](./stocks/bons-reception.md)** ;
- `Nouvelle dépense`.

Le stock peut aussi se mettre à jour seul après chaque achat d'articles : activez `Réceptionner à l'achat` dans **[Paramètres](./parametres.md)**, onglet `Autres`.

## Les détails des paiements

Un paiement s'ajoute après l'enregistrement de la dépense.

1. Dans le menu de la ligne, cliquez sur `Paiements`. L'onglet `Vos paiements fournisseurs` s'ouvre sur cette dépense.
2. Cliquez sur la première ligne du tableau, `Ajouter un paiement`.
3. Choisissez la dépense. Le montant reprend ce qui reste dû. Diminuez-le pour un paiement partiel.
4. Choisissez le mode, puis d'où sort l'argent : une caisse pour `Espèce`, un compte bancaire pour `Chèque`, `Virement` ou `Carte B.`, un compte mobile money pour `Mobile money`.
5. Cliquez sur `Enregistrer`.

Pour annuler un paiement, un administrateur ou un responsable ouvre le menu de sa ligne, clique sur `Annuler` et indique le motif. L'annulation est définitive.

## Modifier une dépense

Retrouvez la dépense avec le champ de recherche. Dans le menu de la ligne, cliquez sur `Modifier`, faites vos changements, puis cliquez sur `Enregistrer`.

Si le menu affiche `Modification impossible`, la dépense est liée à une intervention de maintenance déjà exécutée ou terminée. Son coût est verrouillé. Voir **[Maintenance](./pack-flotte/maintenance.md)**.

## Annuler une dépense

Une dépense ne se supprime pas : elle s'annule et reste dans la liste, grisée, avec une croix rouge.

:::warning

L'annulation est **irréversible**. La dépense, ses paiements et ses mouvements associés sont marqués comme annulés, de façon définitive. Les justificatifs sont conservés.

:::

Seuls les **administrateurs** et les **responsables** voient cette option.

1. Dans le menu de la ligne, cliquez sur `Annuler`.
2. Lisez le message et indiquez le `Motif de l'annulation`. Il est obligatoire.
3. Cliquez sur `Oui je confirme`. Pour renoncer, cliquez sur `Abandonner`.

L'annulation est refusée si la dépense est liée à un projet bouclé, ou à une intervention exécutée ou terminée.

Pour en annuler plusieurs, ouvrez `Options`, cliquez sur `Actions groupées`, cochez les dépenses, puis cliquez sur `Annuler`.

## Autres actions

![Menu d'une ligne de dépense avec les actions Modifier, Dupliquer, Paiements, Réceptions d'articles et Annuler](/img/v350-depenses-menu.webp)

Selon la dépense, le menu de la ligne propose aussi :

- `Afficher la facture` : ouvre le justificatif joint ;
- `Dupliquer` : prépare une copie ;
- `Consulter la fiche du projet` : ouvre la **[fiche du projet](./activités/projets/fiche-projet.md)** lié ;
- `Réceptions d'articles` : ouvre les **[bons de réception](./stocks/bons-reception.md)** de la dépense.
