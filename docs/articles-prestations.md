---
sidebar_position: 5
description: Créez vos articles et prestations, classez-les par catégorie, composez-les et importez-les depuis Excel dans THEMERYS Pro.
---

# Articles & Prestations

Enregistrez une fois ce que vous vendez, louez ou achetez, puis retrouvez-le dans vos factures et vos dépenses.

- Un **article** est un produit. Son stock peut être suivi.
- Une **prestation** est un service, sans stock.

## Accéder à la page

Dans le menu de gauche, cliquez sur `Articles & prestations`.

## Structure de la page

![Page Articles et prestations avec les onglets, les listes, le bouton Créer, les options et le menu d'une ligne](/img/v350-articles-structure.webp)

- Choisissez `Articles` ou `Prestations` (1).
- Dans `Articles`, passez de `Tous vos Articles` à `Catégories` (2).
- Le bouton `+ Créer` (3) ajoute un élément. Sa flèche donne accès à l'import.
- Le menu `Options` (4) règle l'affichage et ouvre les actions groupées.
- La flèche d'une ligne (5) ouvre ses actions.

Si les points de vente sont activés, les onglets `Options` et `Groupes d'options` s'ajoutent. Voir **[Créer vos options](./pack-restauration/options-note-cuisine.md#créer-vos-options)**.

Dans `Options`, sous `Colonnes affichées`, choisissez les colonnes visibles. `Bénéfice`, par exemple, est masquée au départ.

Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](./outils/tableaux.md)** dédiée.

## Créer un article

Cliquez sur `+ Créer`. Pour aller plus vite, utilisez la ligne `Création rapide`, en haut du tableau.

![Formulaire d'un article avec la référence, l'origine, le débouché, les catégories et les rubriques à déplier](/img/v350-articles-creation.webp)

1. Gardez `::auto::` dans `Référence` (1) pour un numéro automatique, ou saisissez la vôtre. Indiquez ensuite le nom et l'unité.
2. Dans `Origine` (2), activez `À acheter` ou `À fabriquer / composer`, puis indiquez le coût.
3. Dans `Débouché` (3), choisissez `À vendre`, `À louer` ou `À ne pas vendre`, puis indiquez le prix hors taxes.
4. Choisissez une ou plusieurs catégories (4).
5. Dépliez les autres rubriques (5) si besoin, puis cliquez sur `Enregistrer`.

:::note

Le prix de la fiche sert à préremplir vos documents. Le modifier ne change pas les documents déjà enregistrés.

:::

### Composer un article

Un article composé réunit d'autres articles : un menu, un kit ou une recette.

1. Dans `Origine`, activez `À fabriquer / composer` et laissez `À acheter` désactivé.
2. Dépliez la rubrique `Composition`. Elle s'appelle `Composition & Options` si les points de vente sont activés.
3. Cliquez sur `Ajouter un autre article au tableau`, puis indiquez l'article et sa quantité.

Un article composé se crée sans stock de départ.

### Suivre le stock

Dans la rubrique `Stocks`, `Activer la gestion de stock` fait apparaître l'article dans vos **[inventaires](./stocks/inventaires.md)**. Vous pouvez y régler le `Seuil d'Alerte`, la `Durée de vie` et l'alerte d'expiration.

La quantité maximale doit être supérieure au seuil d'alerte.

La quantité d'un article existant se change avec un **[bon de réception](./stocks/bons-reception.md)** ou un **[ajustement](./stocks/bons-ajustement.md)**.

Sans gestion de stock, l'article reste utilisable dans les ventes et les achats, mais sans alerte de rupture.

## Créer une prestation

Ouvrez l'onglet `Prestations` et cliquez sur `+ Créer`.

1. Renseignez la référence et le nom.
2. Activez `À facturer` et indiquez le prix hors taxes.
3. Activez `Par période` si le prix dépend d'une durée.
4. Activez `Peut être sous-traitée` si un tiers peut la réaliser, puis indiquez son coût.
5. Cliquez sur `Enregistrer`.

## Classer par catégorie

Dans `Articles`, ouvrez l'onglet `Catégories`, puis cliquez sur `+ Créer`. Donnez un nom et une couleur.

Le menu d'une ligne permet de modifier la catégorie, de `Consulter les articles` ou, pour un administrateur ou un responsable, de la supprimer. Pour faire le ménage, ouvrez `Options` et cliquez sur `Supprimer toutes les catégories vides`.

:::note

Avec le module Restaurant, la catégorie indique aussi le poste qui prépare ses articles. Les articles sans poste portent une icône orange, et le repère `Sans poste`, au-dessus du tableau, les affiche d'un clic. Voir **[Écrans cuisine et bar](./pack-restauration/ecrans-cuisine-bar.md)**.

:::

## Importer depuis Excel

Vous avez déjà une liste ? Ouvrez la flèche à côté de `+ Créer`, puis cliquez sur `Importer des données`.

![Fenêtre d'import avec le téléchargement des modèles, le choix du fichier et le lancement](/img/v350-articles-importation.webp)

1. Cliquez sur `Télécharger les modèles` (1) et remplissez celui qui vous intéresse, sans changer son organisation.
2. Cliquez sur `Choisir le fichier` (2). Il doit être en .xlsx, .xls ou .csv, et peser 1 Mo au plus.
3. Cliquez sur `Lancer l'importation` (3) et gardez la fenêtre ouverte jusqu'à la fin.

Lancez l'import depuis l'onglet concerné : `Articles` pour des articles, `Prestations` pour des prestations.

## Modifier, retirer ou supprimer

Cliquez sur une ligne pour ouvrir sa fiche et la modifier. Les autres actions sont dans le menu de la ligne :

- `Dupliquer` crée un nouvel élément à partir de celui-ci.
- `Ajuster la qté. dispo.` corrige le stock d'un article suivi et non composé.
- `Retirer des stocks`, ou `Désactiver` pour une prestation, empêche de l'utiliser dans les nouvelles opérations. Les opérations existantes ne changent pas. Les articles composés qui dépendent d'un article retiré peuvent l'être aussi.
- `Remettre en stock`, ou `Activer`, annule ce choix.
- `Supprimer` efface définitivement l'élément. Cette action est réservée aux administrateurs et aux responsables.

:::warning

Un élément lié à d'autres enregistrements ne peut pas être supprimé. Retirez-le des stocks ou désactivez-le.

:::

### Agir sur plusieurs lignes

Ouvrez `Options`, puis cliquez sur `Actions groupées`. Cochez les lignes et choisissez l'action, par exemple changer la catégorie de plusieurs articles.
