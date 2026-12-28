---
sidebar_position: 1
description: Créez, modifiez et importez vos fournisseurs, enregistrez leurs dépenses et suivez ce que vous devez à chacun dans THEMERYS Pro.
---

# Liste des fournisseurs

Retrouvez vos fournisseurs, le total de vos achats chez chacun et ce qu'il vous reste à leur payer.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Portefeuille`, puis sur `Fournisseurs`.

![Liste des fournisseurs avec le bouton Créer, le CA, le reste à payer et le menu d'une ligne](/img/v350-fournisseurs-liste.webp)

- `+ Créer` (1) ajoute un fournisseur.
- `CA` (2) : total des dépenses enregistrées chez ce fournisseur.
- `Reste à payer` (3) : ce total, moins vos paiements.
- La flèche (4) ouvre les actions du fournisseur.

Pour la recherche, le tri et l'affichage, consultez **[Les tableaux de liste](../../outils/tableaux.md)**.

## Créer un fournisseur

1. Cliquez sur `+ Créer`.
2. Saisissez la raison sociale, ou le nom et le prénom. Ce champ est obligatoire.
3. Vérifiez la `Date d'entrée`, déjà remplie avec la date du jour.
4. Complétez les autres informations si vous les avez : adresse, contacts, dirigeant, correspondant.
5. Cliquez sur `Enregistrer`.

## Modifier un fournisseur

Cliquez sur la ligne du fournisseur, ou ouvrez la flèche en bout de ligne et choisissez `Modifier`. Corrigez les informations, puis cliquez sur `Enregistrer`.

## Enregistrer une dépense

Ouvrez la flèche en bout de ligne et cliquez sur `Ajouter une dépense`. La page des **[dépenses](../../depenses.md)** s'ouvre pour ce fournisseur.

Dans le même menu, `Consulter la fiche` ouvre la **[fiche du fournisseur](./fiche-fournisseur.md)**.

## Importer des fournisseurs depuis Excel

L'importation est réservée aux administrateurs.

1. Cliquez sur la petite flèche à côté de `+ Créer`, puis sur `Importer des données`.
2. Cliquez sur `Télécharger les modèles` et remplissez le modèle des fournisseurs, sans changer l'ordre des colonnes.
3. Cliquez sur `Choisir le fichier`. Il doit être au format .csv, .xls ou .xlsx et peser 1 Mo au maximum.
4. Cliquez sur `Lancer l'importation`.

Chaque fournisseur doit avoir une raison sociale. Un fichier qui contient deux fois la même est refusé.

## Exporter la liste

Cliquez sur `Excel`, au-dessus du tableau. Le fichier contient les fournisseurs affichés, selon votre recherche en cours.

## Supprimer un fournisseur

La suppression est réservée aux administrateurs et aux responsables.

1. Ouvrez la flèche en bout de ligne et cliquez sur `Supprimer`.
2. Confirmez avec `Oui supprimer`.

:::warning

La suppression est **définitive**. Elle est refusée si le fournisseur est lié à d'autres enregistrements, comme des dépenses.

:::

## Agir sur plusieurs lignes

Cliquez sur `Options`, puis sur `Actions groupées`. Cochez les lignes, puis choisissez `Exporter` ou `Supprimer`.

`Supprimer` suit les mêmes règles : les lignes liées à d'autres enregistrements sont refusées, les autres sont supprimées.
