---
sidebar_position: 1
description: Créez vos entrepôts et leurs emplacements, choisissez ceux qui servent à livrer ou à recevoir, et retrouvez les lots rangés dans THEMERYS Pro.
---

# Entrepôts

Organisez vos lieux de stockage : chaque entrepôt contient des emplacements, et chaque emplacement contient des lots d'articles.

## Accéder à la page

Dans le menu de gauche, cliquez sur `Stocks`, puis sur `Entrepôts`.

## Structure de la page

![Page Entrepôts avec les onglets Entrepôts et Emplacements, le bouton Créer, la colonne État et le menu d'actions](/img/v350-entrepots-liste.webp)

- Les onglets (1) affichent les `Entrepôts` ou les `Emplacements`.
- `+ Créer` (2) ajoute un entrepôt ou un emplacement, selon l'onglet ouvert.
- La colonne `État` (3) porte un camion si l'entrepôt sert à livrer, et un chariot s'il sert à recevoir.
- La flèche (4) ouvre les actions de la ligne.

Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

:::info

Votre espace contient déjà un entrepôt et un emplacement de départ. Vous pouvez les modifier, mais pas les supprimer.

:::

## Créer un entrepôt

Dans l'onglet `Entrepôts`, cliquez sur `+ Créer`.

![Formulaire de création d'un entrepôt avec le code et les options de livraison et de réception](/img/v350-entrepots-creation.webp)

1. Saisissez le nom.
2. Gardez `::auto::` dans le champ `Code` (1) pour que **THEMERYS Pro** le génère, ou saisissez votre propre code, de 10 caractères au maximum.
3. Laissez activé `Utiliser pour livrer les clients` (2) si les bons de sortie peuvent prendre des articles dans cet entrepôt.
4. Laissez activé `Utiliser pour recevoir les articles achetés` (3) si les bons de réception peuvent y ranger des articles.
5. Cliquez sur `Enregistrer`.

:::tip

Un dépôt de produits abîmés ou réservés ? Désactivez `Utiliser pour livrer les clients`. Ses articles ne seront pas proposés dans les bons de sortie.

:::

Selon votre formule, le nombre d'entrepôts peut être limité.

## Créer un emplacement

Un emplacement est une zone de l'entrepôt : un rayon, une étagère, une pièce.

1. Ouvrez l'onglet `Emplacements` et cliquez sur `+ Créer`. Vous pouvez aussi utiliser `Ajouter un emplacement` dans le menu d'un entrepôt.
2. Choisissez l'entrepôt.
3. Gardez `::auto::` ou saisissez votre code.
4. Cliquez sur `Enregistrer`.

## Modifier un entrepôt ou un emplacement

Cliquez sur la ligne, ou choisissez `Modifier` dans son menu. Corrigez les informations, puis cliquez sur `Enregistrer`.

## Retrouver ce qui est rangé

Dans le menu d'un entrepôt :

- `Consulter les emplacements` affiche ses emplacements ;
- `Consulter les lots` affiche les lots d'articles qu'il contient.

`Consulter les lots` existe aussi dans le menu d'un emplacement. Pour voir les quantités de tous vos articles, ouvrez les **[Inventaires](./inventaires.md)**.

## Supprimer

`Supprimer` se trouve dans le menu de la ligne. Seuls un administrateur ou un responsable voient cette option.

:::warning

La suppression est définitive. Supprimer un entrepôt supprime aussi ses emplacements. Elle est refusée si l'un d'eux contient des lots.

:::

Pour déplacer des articles vers un autre emplacement, créez un **[bon de transfert](./bons-transfert.md)**.
