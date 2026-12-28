---
sidebar_position: 4
description: Enregistrez les articles livrés à vos clients, en une ou plusieurs fois, et gardez un stock juste avec les bons de sortie de THEMERYS Pro.
---

# Bons de sortie

Enregistrez ce que vous livrez à vos clients : le stock diminue et vous savez ce qu'il reste à livrer.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Stocks`, puis sur `Bons de sortie`.

La barre de filtre choisit la période. Voir **[La barre de filtre](../outils/barre-de-filtre.md)**. Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

## Créer un bon

Un bon de sortie part toujours d'une **[facture](../facturation/factures/liste-factures.md)** qui contient des articles. Cliquez sur `+ Créer`.

![Formulaire d'un bon de sortie avec la facture, l'option Tout est livré, la quantité, les lots et le reste à livrer](/img/v350-bons-sortie-creation.webp)

1. Vérifiez la date et choisissez la facture (1). La composition se remplit avec ce qu'il reste à livrer.
2. Corrigez la quantité (2) si vous ne livrez pas tout. Le `Reste à livrer` (3) se met à jour.
3. Cliquez sur le nombre de lots (4) si vous voulez choisir les lots à utiliser. Par défaut, **THEMERYS Pro** prend les lots les plus anciens.
4. Cliquez sur `Enregistrer`.

`Tout est livré` (5) remplit de nouveau la composition avec toutes les quantités restantes. `Description` ajoute une ligne de texte au bon.

Modifier les quantités pour une livraison partielle est réservé aux formules payantes.

:::note

Les articles sont pris dans les entrepôts dont l'option `Utiliser pour livrer les clients` est activée. Voir **[Entrepôts](./entrepots.md)**.

:::

## Si le stock est insuffisant

Vous ne pouvez pas sortir plus que la quantité disponible. Le bon est refusé et rien n'est enregistré. Seuls les articles sans gestion de stock échappent à ce contrôle.

1. Vérifiez la quantité réelle dans votre entrepôt.
2. Si elle est différente de celle affichée, corrigez-la avec un **[bon d'ajustement](./bons-ajustement.md)**.
3. Enregistrez de nouveau le bon de sortie.

## Déstocker automatiquement

Vous livrez toujours au moment de la facture ? Dans `Paramètres`, onglet `Autres`, activez `Déstocker automatiquement les articles facturés (locations comprises)`. Le stock se met alors à jour après chaque facture.

## Consulter un bon

Cliquez sur la ligne pour afficher et imprimer le bon.

![Liste des bons de sortie avec le menu d'un bon ouvert](/img/v350-bons-sortie-menu.webp)

Le menu de la ligne permet de :

- `Consulter la facture à l'origine` (1) ;
- `Retrouver dans le journal` (2) les mouvements du bon ;
- `Annuler` (3) le bon.

## Corriger ou annuler un bon

Un bon enregistré ne se modifie pas et ne se supprime pas. En cas d'erreur, annulez-le puis créez-en un autre.

1. Dans le menu du bon, cliquez sur `Annuler`. Seuls un administrateur ou un responsable voient cette option.
2. Indiquez le motif de l'annulation.
3. Confirmez.

:::warning

L'annulation est **irréversible**. Les quantités reviennent en stock et redeviennent à livrer. Pour une location, les bons de retour liés sont aussi annulés.

:::

Un bon lié à un ticket de caisse ne peut pas être annulé depuis cette page.

Pour annuler plusieurs bons à la fois, ouvrez `Options`, puis `Actions groupées`.

## Sortir des articles sans facture

Pour une utilisation interne, un échantillon ou une casse, utilisez `Stocks`, puis `Entrées & Sorties libres`. Voir **[Entrées et sorties libres](./mouvements-libres.md)**.
