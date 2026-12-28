---
sidebar_position: 2
description: Créez une facture dans THEMERYS Pro, ajoutez articles, prestations, remise, TVA et modalités de paiement, puis imprimez-la ou envoyez-la par mail.
---

# Édition de la Facture

Composez votre facture et voyez le résultat à l'écran avant de l'enregistrer.

## Accéder à la page

- Pour une nouvelle facture, cliquez sur `+ Créer` dans la **[liste de factures](./liste-factures.md)**, ou sur le bouton `+` de la barre du haut, puis sur `Nouvelle facture`.
- Pour une facture existante, cliquez sur `Modifier` dans le menu de sa ligne.

## Structure de la page

![Page d'édition d'une facture avec l'aperçu, le numéro, le bouton Enregistrer et les onglets Réglages et Envoyer](/img/v350-edition-facture-structure.webp)

- L'aperçu (1) montre la facture et se met à jour à chaque modification. Cliquez dessus pour ouvrir le formulaire.
- Les onglets `Web` et `PDF` (2) changent l'affichage. Le PDF n'existe qu'après le premier enregistrement.
- Le numéro (3) est définitif une fois la facture enregistrée. Le crayon ouvre le **[séquençage](../../outils/sequencage.md)**.
- `Enregistrer` (4) sauvegarde la facture.
- Les onglets `Réglages` et `Envoyer` (5) règlent la présentation et envoient le document.

:::warning

Fermer le formulaire n'enregistre rien. Cliquez sur `Enregistrer` avant de quitter la page.

:::

## Le formulaire d'édition

Le formulaire s'ouvre tout seul pour une nouvelle facture. Ensuite, cliquez sur l'aperçu `Web`, sur « Cliquez pour modifier ».

![Formulaire d'une facture avec la facturation, les détails du solde, le tableau de commandes, les paiements et les modalités](/img/v350-edition-facture-formulaire.webp)

1. `Facturation` (1) : choisissez le client ou le prospect, et la date.
2. `Tableau de commandes` (2) : ajoutez les articles et les prestations.
3. `Détails du solde` (3) : vérifiez les totaux, la remise et la TVA.
4. `Modalités de paiement` (4) : prévoyez un paiement en plusieurs fois, si besoin.
5. Cliquez sur `Fermer pour visualiser`, contrôlez l'aperçu, puis cliquez sur `Enregistrer`.

:::tip

Le client, l'article ou la prestation n'existe pas encore ? Créez-le depuis ce formulaire. Voir l'**[édition dynamique](../../outils/edition-dynamique.md)**.

:::

### Les informations de facturation

Choisissez le `Client` et la `Date`. Si le module des projets est actif, `Lier à un projet` remplace le choix du client par celui du projet.

:::note

Après le premier enregistrement, vous ne pouvez plus changer le client, le prospect ou le projet.

:::

### Les détails de la commande

Les lignes se rangent par sections, dans le `Tableau de commandes`. Chaque section est un tableau, avec un nom et une description.

![Tableau de commandes avec le nom de la section, les boutons d'ajout, la colonne Taxe, la consultation des stocks et le menu d'une ligne](/img/v350-edition-facture-lignes.webp)

- Le nom de la section (1) sépare, par exemple, les produits et les services. Le bouton `+`, sous la dernière section, en ajoute une autre.
- Les boutons d'ajout (2) : `Article`, `Prestation`, ou `Autres éléments` pour un `GRAND TITRE`, un `Titre` ou un `Champ de texte`. Pour un article ou une prestation, indiquez combien de lignes ajouter.
- La colonne `Taxe` (3) fixe la taxe de la ligne.
- `Consulter les stocks` (4) affiche la quantité disponible de vos articles.
- Les trois points (5) déplacent la ligne vers le haut ou le bas, ou la suppriment.

Pour un article loué, indiquez la `Durée de location` sous la ligne.

:::note

Si l'option `Facturer ou Vendre au-delà de la quantité disponible` est désactivée, la quantité facturée d'un article suivi en stock est limitée au stock disponible. Cette option se trouve dans `Paramètres`, onglet `Autres`.

:::

Une ligne déjà livrée ne peut plus être retirée.

### Les détails du solde

- `Définir une Remise globale` applique une remise à toute la facture, en montant ou en pourcentage.
- `TVA global` applique la même taxe à toutes les lignes. Pour des taxes différentes, laissez `N/A` et réglez la colonne `Taxe` ligne par ligne.
- `Total HT`, `Total TTC`, `Total Payé` et `Solde` se calculent seuls.
- `Arrondi` apparaît seulement si le total a été arrondi. Voir **[Arrondir le total](#arrondir-le-total)**.

Vos taxes se créent dans **[Paramètres](../../parametres.md)**, onglet `Autres`, bloc `TVA & Autres taxes`.

### Les modalités de paiement

Choisissez le type, puis complétez.

**Par étapes** : cliquez sur `Ajouter une étape`, donnez son nom et son pourcentage. Par exemple, 60 % à la commande et 40 % à la livraison. Le montant se calcule seul.

**Par échéances** :

1. Indiquez la première date dans `A partir du`.
2. Indiquez le nombre de paiements dans `Paiement en`.
3. Indiquez le nombre de jours entre deux paiements dans `Interval`.

Le total est partagé en parts égales. Vous pouvez changer chaque montant. Les échéances servent à repérer les paiements en retard dans la **[liste de factures](./liste-factures.md#lire-la-situation-dune-facture)**.

### Les détails des paiements

La rubrique `Paiements` montre le total payé et le reste à payer. Les paiements eux-mêmes s'enregistrent dans la liste de factures, une fois la facture enregistrée. Voir **[Enregistrer un paiement](./liste-factures.md#enregistrer-un-paiement)**.

## Les réglages du document

![Onglet Réglages avec la configuration par défaut, l'apparence, l'arrondi, la TVA et les mentions](/img/v350-edition-facture-reglages.webp)

- La case (1) garde ces réglages pour vos prochains documents. Les documents déjà créés ne changent pas.
- `Apparence du document` (2) : affichez le document en français et en anglais, les modalités, le projet ou le vendeur.
- `Arrondi` (3) arrondit le total.
- `Taxes` (4) reprend la `TVA global` du formulaire.
- `Termes & conditions` (5) ajoute un texte au-dessus ou en dessous du tableau.

Le type de modalités et les dates de location se règlent aussi dans cet onglet.

:::note

Certaines options, comme le document bilingue ou la TVA, sont réservées aux formules payantes.

:::

### Arrondir le total

1. Dans `Arrondi`, choisissez `Plus petite monnaie`.
2. Indiquez le montant, par exemple 5 ou 25.

Le total TTC est arrondi au multiple le plus proche. La différence, en plus ou en moins, apparaît sur la ligne `Arrondi`. Le montant de la TVA ne change pas.

### Changer le modèle et les couleurs

Le modèle, la couleur principale, la police, l'en-tête, la signature et le pied de page se choisissent dans `Paramètres`, onglet `Facturation`. Dix modèles sont proposés, de `Mark 1` à `Mark 10`. Le modèle choisi s'applique aux nouvelles factures et aux nouveaux proforma.

`Afficher les paramètres avancés`, en bas des réglages, y conduit. Voir **[Documents générés](../../premiers-pas/configuration/documents-generes.md)**.

## Après l'enregistrement

Une fenêtre propose la suite :

- `Paiements` : enregistrer ce que le client a payé ;
- `Sortie de stock` : déclarer la livraison dans un **[bon de sortie](../../stocks/bons-sortie.md)**, si la facture contient des articles ;
- `Nouvelle facture` ;
- `Imprimer` ;
- `Envoyer par mail`.

## Envoyer la facture par mail

1. Enregistrez la facture.
2. Ouvrez l'onglet `Envoyer`.
3. Vérifiez l'adresse dans `À`, le sujet et le message. `CC` et `BCC` mettent d'autres personnes en copie.
4. Cliquez sur `Envoyer la facture`. Le PDF est joint au mail.

Une enveloppe apparaît alors dans la colonne `État` de la liste.

Pour partager par lien ou par QR code, voir **[Afficher, imprimer et partager une facture](./liste-factures.md#afficher-imprimer-et-partager-une-facture)**.
