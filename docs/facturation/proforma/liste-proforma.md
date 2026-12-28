---
sidebar_position: 1
description: Suivez vos proforma dans THEMERYS Pro, créez une nouvelle version, activez celle que le client retient et transformez-la en facture.
---

# Liste de Proforma

Suivez vos proforma, gardez plusieurs versions d'une même offre et transformez la bonne en facture.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Facturation`, puis sur `Proforma`.

## Structure de la page

![Page Proforma avec la période, les barres de progression, le bouton Créer et les colonnes État et Version active](/img/v350-liste-proforma-structure.webp)

- `Affichage par période` (1) limite la page à la période choisie. Voir la **[barre de filtre](../../outils/barre-de-filtre.md)**.
- Les barres (2) comparent les proforma approuvés et en attente aux versions actives, et les versions non actives à l'ensemble.
- Le bouton `+ Créer` (3) ouvre un nouveau proforma.
- La colonne `État` (4) donne la situation de la version active.
- La colonne `Version active` (5) marque d'une étoile la version retenue. Un document gris indique qu'une facture en a été tirée, une enveloppe que le proforma a été envoyé par mail.

Pour les filtres, la recherche et l'export, consultez la page **[Les tableaux de liste](../../outils/tableaux.md)**.

### Les états d'un proforma

- `En attente` : l'offre est en cours de validité.
- `Approuvé` : une facture a été générée.
- `Sans suite` : la date de fin de validité est dépassée.

## Créer un nouveau proforma

Cliquez sur `+ Créer`. Depuis une autre page, cliquez sur le bouton `+` de la barre du haut, puis sur `Nouveau proforma`.

La **[page d'édition](./edition-proforma.md)** s'ouvre.

## Modifier un proforma

Dans le menu de la ligne, cliquez sur `Modifier`.

:::note

Dès qu'une facture est générée, aucune version du proforma ne peut plus être modifiée. Si la facture est annulée, le proforma redevient modifiable.

:::

## Gérer les versions

Votre client demande un changement ? Gardez l'offre d'origine et créez une version.

![Menu d'une ligne de proforma avec les actions Modifier, Nouvelle version, Générer la facture, Dupliquer et Supprimer](/img/v350-liste-proforma-menu.webp)

1. Dans le menu de la ligne, cliquez sur `Nouvelle version`.
2. Modifiez le document, puis cliquez sur `Enregistrer`. La version enregistrée devient la version active.

Le client préfère une version précédente ? Dans le menu de celle-ci, cliquez sur `Activer cette version`. Une seule version est active à la fois.

## Générer la facture

1. Ouvrez le menu de la version active.
2. Cliquez sur `Générer la facture`. La **[page d'édition de la facture](../factures/edition-facture.md)** s'ouvre, déjà remplie. Le client ne peut pas être changé.
3. Vérifiez, puis cliquez sur `Enregistrer`.

Le proforma passe à `Approuvé`. `Afficher la facture générée` ouvre la facture.

## Afficher, imprimer et partager

Cliquez sur la ligne du proforma. Vous pouvez l'imprimer, copier son lien de téléchargement, valable jusqu'à minuit, ou afficher son code QR. Les boutons sont les mêmes que pour **[une facture](../factures/liste-factures.md#afficher-imprimer-et-partager-une-facture)**.

## Supprimer un proforma

Un proforma se supprime, à la différence d'une facture, qui s'annule.

:::warning

La version supprimée ne reste pas dans la liste. S'il s'agit de la seule version, tout le proforma disparaît.

:::

Dans le menu de la ligne, cliquez sur `Supprimer`, lisez le message, puis cliquez sur `Oui supprimer`.

La suppression est refusée dans deux cas :

- la version est approuvée : annulez d'abord la facture correspondante ;
- la version est active et il en existe d'autres : activez-en d'abord une autre.

## Autres actions

- `Dupliquer` prépare un nouveau proforma à partir de celui-ci.
- `Consulter la fiche du projet` ouvre la **[fiche du projet](../../activités/projets/fiche-projet.md)** lié.
