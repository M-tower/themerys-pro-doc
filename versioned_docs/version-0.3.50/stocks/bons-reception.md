---
sidebar_position: 3
description: Enregistrez les articles reçus de vos fournisseurs, en une ou plusieurs fois, et rangez-les dans le bon emplacement avec THEMERYS Pro.
---

# Bons de réception

Enregistrez les articles livrés par vos fournisseurs : le stock augmente et vous savez ce qu'il reste à recevoir.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Stocks`, puis sur `Bons de réception`.

![Liste des bons de réception avec la barre de filtre, le bouton Créer, la colonne État et le menu d'actions](/img/v350-bons-reception-liste.webp)

- La barre de filtre (1) choisit la période. Voir **[La barre de filtre](../outils/barre-de-filtre.md)**.
- `+ Créer` (2) prépare un nouveau bon.
- `État` (3) distingue les bons valides des bons annulés.
- La flèche (4) ouvre les actions du bon.

Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

## Créer un bon

Un bon de réception part toujours d'une **[dépense](../depenses.md)** de type `Achat de marchandise`. Après l'enregistrement de cette dépense, **THEMERYS Pro** vous propose de créer le bon. Vous pouvez aussi cliquer sur `+ Créer` dans la liste.

![Formulaire d'un bon de réception avec la dépense, l'option Tout est reçu, la quantité, les lots et le reste à recevoir](/img/v350-bons-reception-creation.webp)

1. Vérifiez la date et choisissez la dépense (1). La composition se remplit avec ce qu'il reste à recevoir.
2. Corrigez la quantité (2) si vous n'avez pas tout reçu. Le `Reste à recev.` (3) se met à jour.
3. Cliquez sur le nombre de lots (4) pour choisir l'emplacement, le numéro de lot et la date d'expiration.
4. Cliquez sur `Enregistrer`.

`Tout est reçu` (5) remplit de nouveau la composition avec toutes les quantités restantes. `Description` ajoute une ligne de texte au bon.

Modifier les quantités pour une réception partielle est réservé aux formules payantes.

:::note

Les articles sont rangés dans un entrepôt dont l'option `Utiliser pour recevoir les articles achetés` est activée. Voir **[Entrepôts](./entrepots.md)**.

:::

## Recevoir automatiquement

Vous recevez toujours vos achats en totalité ? Dans `Paramètres`, onglet `Autres`, activez `Réception automatique des articles achetés`. Le stock se met alors à jour après chaque dépense d'achat d'articles.

## Consulter un bon

Cliquez sur la ligne pour afficher et imprimer le bon. Son menu permet aussi de :

- `Consulter la dépense à l'origine` ;
- `Retrouver dans le journal` les mouvements du bon.

## Corriger ou annuler un bon

Un bon enregistré ne se modifie pas et ne se supprime pas. En cas d'erreur, annulez-le puis créez-en un autre.

1. Dans le menu du bon, cliquez sur `Annuler`. Seuls un administrateur ou un responsable voient cette option.
2. Indiquez le motif de l'annulation.
3. Confirmez.

:::warning

L'annulation est **irréversible**. Les quantités reçues sont retirées du stock et redeviennent à recevoir. Elle est refusée si les articles du lot ont déjà été utilisés.

:::

Pour annuler plusieurs bons à la fois, ouvrez `Options`, puis `Actions groupées`.

Pour revoir les bons annulés dans la liste, activez `Afficher les éléments annulés` dans `Paramètres`, onglet `Autres`.

Vous rendez des articles à un fournisseur ? Voir **[Retours au fournisseur](./bons-renvoi.md)**.
