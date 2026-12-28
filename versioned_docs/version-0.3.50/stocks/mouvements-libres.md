---
sidebar_position: 10
description: Enregistrez une entrée ou une sortie de stock sans facture ni dépense, avec son motif, pour un usage interne, un échantillon ou une casse.
---

# Entrées et sorties libres

Ajoutez ou retirez des articles du stock sans passer par une facture ni une dépense : usage interne, échantillon, casse, article rendu.

## Accéder à la page

Dans le menu de gauche, cliquez sur `Stocks`, puis sur `Entrées & Sorties libres`. Utilisez un ordinateur : la liste et la saisie ne sont pas disponibles sur téléphone.

## Structure de la page

![Page des mouvements libres avec le total des entrées et des sorties, le bouton Créer plusieurs, la ligne de création rapide et le menu d'actions](/img/v350-mouvements-libres-liste.webp)

- `Entrées et Sorties enregistrés` (1) compte les mouvements de la période, sans les mouvements annulés.
- `Créer plusieurs` (2) enregistre plusieurs articles à la fois.
- `Cliquer pour ajouter` (3) enregistre un article directement dans le tableau.
- La flèche (4) permet de `Dupliquer` ou d'`Annuler` un mouvement.

La période se choisit avec la **[barre de filtre](../outils/barre-de-filtre.md)**. Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

## Entrée ou sortie ?

- Une **entrée** augmente le stock, par exemple un article vendu que le client vous rend.
- Une **sortie** diminue le stock, par exemple un échantillon ou un article cassé.

Un mouvement libre n'est lié à aucune facture ni dépense. Pour une livraison ou un achat, utilisez un **[bon de sortie](./bons-sortie.md)** ou un **[bon de réception](./bons-reception.md)**. Après un comptage, utilisez un **[bon d'ajustement](./bons-ajustement.md)**.

## Ajouter un mouvement dans le tableau

1. Cliquez sur `Cliquer pour ajouter`, en haut du tableau.
2. Choisissez l'article et son lot, puis saisissez la quantité.
3. Choisissez l'opération, `Entrée` ou `Sortie`, et écrivez le motif.
4. Cliquez sur `Enregistrer`.

L'article entre ou sort du lot choisi. Pour ranger une entrée dans un nouveau lot, utilisez `Créer plusieurs`.

## Ajouter plusieurs mouvements

Ouvrez `Créer plusieurs` et choisissez `entrée` ou `sortie`. Ce choix vaut pour tous les articles de la fenêtre.

![Fenêtre des mouvements libres avec le motif, le bouton Mouvement libre, la quantité et les lots](/img/v350-mouvements-libres-sortie.webp)

1. Vérifiez la date.
2. Écrivez le motif (1), ou cliquez sur un motif proposé : `Utilisation interne`, `Échantillon` ou `Avarie ou casse`.
3. Cliquez sur `Mouvement libre` (2), choisissez le nombre de lignes et validez.
4. Choisissez chaque article et sa quantité (3).
5. Cliquez sur le nombre de lots (4) si besoin. Pour une sortie, choisissez les lots à utiliser. Pour une entrée, choisissez l'emplacement et les dates du nouveau lot.
6. Cliquez sur `Enregistrer`.

:::note

Vous ne pouvez pas sortir plus que la quantité disponible.

:::

## Refaire un mouvement

Dans le menu du mouvement, cliquez sur `Dupliquer`. L'article et le motif sont repris. Choisissez le lot, la quantité et l'opération, puis enregistrez.

## Annuler un mouvement

Un mouvement enregistré ne se modifie pas. En cas d'erreur, annulez-le puis créez-en un autre.

Dans le menu du mouvement, cliquez sur `Annuler`, puis confirmez. Seuls un administrateur ou un responsable voient cette option.

:::warning

L'annulation est **irréversible**. La quantité du lot est rétablie. L'annulation d'une entrée est refusée si ses articles ont déjà été utilisés.

:::

Un mouvement marqué `Intervention` vient d'une pièce remplacée sur un véhicule. Il se gère depuis l'intervention. Voir **[Maintenance](../pack-flotte/maintenance.md)**.

## Codes QR

La carte `QR Code d'enregistrement direct des mouvements` est visible sur la page, mais cette fonction n'est pas encore disponible.
