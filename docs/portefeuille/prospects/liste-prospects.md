---
sidebar_position: 1
description: Enregistrez vos prospects, classez-les par groupe, envoyez-leur des proformas et voyez comment ils deviennent clients dans THEMERYS Pro.
---

# Liste des prospects

Gardez la trace des personnes et des entreprises intéressées par votre offre, avant leur premier achat.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Portefeuille`, puis sur `Prospects`.

![Liste des prospects avec le bouton Créer, les totaux retenus, la date d'entrée et le menu d'une ligne](/img/v350-prospects-liste.webp)

- `+ Créer` (1) ajoute un prospect.
- `Totaux retenus` (2) additionne les proformas retenus dans les projets du prospect.
- `Date d'entrée` (3) indique depuis quand vous le suivez.
- La flèche (4) ouvre les actions du prospect.

La colonne `Nbre. Projets` n'apparaît que si les projets clients sont activés dans votre espace.

Pour la recherche, le tri et l'affichage, consultez **[Les tableaux de liste](../../outils/tableaux.md)**.

## Créer un prospect

1. Cliquez sur `+ Créer`.
2. Saisissez la raison sociale, ou le nom et le prénom. Ce champ est obligatoire.
3. Choisissez le `Commercial` qui suit ce prospect.
4. Vérifiez la `Date d'entrée`, déjà remplie avec la date du jour.
5. Complétez les autres informations si vous les avez, puis cliquez sur `Enregistrer`.

## Transformer un prospect en client

Vous n'avez rien à ressaisir : le prospect devient client dès que vous enregistrez une facture à son nom.

1. Ouvrez la flèche en bout de ligne.
2. Cliquez sur `Ajouter une facture`, puis enregistrez-la.

Il quitte la liste des prospects et rejoint la **[liste des clients](../clients/liste-clients.md)**, avec ses informations et ses proformas. Un proforma seul ne change rien : le prospect reste un prospect.

## Modifier un prospect

Cliquez sur la ligne du prospect, ou ouvrez la flèche en bout de ligne et choisissez `Modifier`. Corrigez les informations, puis cliquez sur `Enregistrer`.

## Autres actions sur un prospect

La flèche en bout de ligne permet aussi de :

- `Consulter la fiche` : ouvrir la **[fiche du prospect](./fiche-prospect.md)** ;
- `Ajouter un proforma` : lui préparer une offre.

## Classer vos prospects par groupe

En haut de la page `Prospects`, cliquez sur `Groupes de prospects`. Chaque carte affiche un groupe et son nombre de prospects.

- Cliquez sur une carte pour voir les prospects du groupe.
- `Options` permet d'`Ajouter des prospects`, de `Retirer des prospects`, de `Renommer` le groupe ou de le `Supprimer`.
- `Ajouter un nouveau groupe` crée un groupe. Donnez-lui un nom, ajoutez des prospects si vous le souhaitez, puis cliquez sur `Créer`.

Un prospect peut appartenir à plusieurs groupes. Ouvert depuis un groupe, le tableau ne propose ni la création, ni l'export `Excel`, ni la suppression.

## Importer des prospects depuis Excel

L'importation est réservée aux administrateurs.

1. Cliquez sur la petite flèche à côté de `+ Créer`, puis sur `Importer des données`.
2. Cliquez sur `Télécharger les modèles` et remplissez le modèle des prospects, sans changer l'ordre des colonnes.
3. Cliquez sur `Choisir le fichier`. Il doit être au format .csv, .xls ou .xlsx et peser 1 Mo au maximum.
4. Cliquez sur `Lancer l'importation`.

Seule la raison sociale est obligatoire. Un fichier qui contient deux fois la même raison sociale est refusé. Un commercial inconnu est créé automatiquement.

## Exporter la liste

Cliquez sur `Excel`, au-dessus du tableau. Le fichier contient les prospects affichés, selon votre recherche en cours.

## Supprimer un prospect

La suppression est réservée aux administrateurs et aux responsables.

1. Ouvrez la flèche en bout de ligne et cliquez sur `Supprimer`.
2. Confirmez avec `Oui supprimer`.

:::warning

La suppression est **définitive**. Elle est refusée si le prospect est lié à d'autres enregistrements : projets, proformas ou factures.

:::

## Agir sur plusieurs lignes

Cliquez sur `Options`, puis sur `Actions groupées`. Cochez les lignes, puis choisissez `Exporter` ou `Supprimer`.

`Supprimer` suit les mêmes règles : les lignes liées à d'autres enregistrements sont refusées, les autres sont supprimées.
