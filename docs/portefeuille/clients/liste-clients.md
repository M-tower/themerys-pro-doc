---
sidebar_position: 1
description: Créez, modifiez, importez et classez vos clients par groupe, et voyez d'un coup d'œil ce que chacun vous doit dans THEMERYS Pro.
---

# Liste des clients

Retrouvez tous vos clients au même endroit, avec le total facturé et le reste à payer de chacun.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Portefeuille`, puis sur `Clients`.

![Liste des clients avec le bouton Créer, le menu Options, les montants et le menu d'une ligne](/img/v350-clients-liste.webp)

- `+ Créer` (1) ajoute un client.
- `Options` (2) donne accès aux actions groupées et au nombre de lignes affichées par défaut.
- `Total Facturé` et `Reste à payer` (3) additionnent les factures du client, y compris celles de ses projets. Les factures annulées ne comptent pas.
- La flèche (4) ouvre les actions du client.

La colonne `Nbre. Projets` n'apparaît que si les projets clients sont activés dans votre espace.

Pour la recherche, le tri et l'affichage, consultez **[Les tableaux de liste](../../outils/tableaux.md)**.

## Créer un client

Cliquez sur `+ Créer`.

![Formulaire de création d'un client avec la raison sociale, le commercial, la date d'entrée et la position GPS](/img/v350-clients-creation.webp)

1. Saisissez la raison sociale, ou le nom et le prénom (1). Ce champ est obligatoire.
2. Choisissez le `Commercial` (2) qui suit ce client.
3. Vérifiez la `Date d'entrée` (3), déjà remplie avec la date du jour.
4. Complétez les autres informations si vous les avez : adresse, contacts, dirigeant, correspondant.
5. Cliquez sur `Enregistrer` (4).

La latitude et la longitude servent à placer le client sur la carte de sa fiche.

## Modifier un client

Cliquez sur la ligne du client, ou ouvrez la flèche en bout de ligne et choisissez `Modifier`. Corrigez les informations, puis cliquez sur `Enregistrer`.

:::note

Si vous changez le commercial d'un client, seules ses nouvelles factures et ses nouveaux devis sont comptés pour le nouveau commercial.

:::

## Autres actions sur un client

La flèche en bout de ligne permet aussi de :

- `Consulter la fiche` : ouvrir la **[fiche du client](./fiche-client.md)** ;
- `Ajouter un proforma` ou `Ajouter une facture` : préparer un document pour ce client.

## Classer vos clients par groupe

En haut de la page `Clients`, cliquez sur `Groupes de clients`. Chaque carte affiche un groupe et son nombre de clients.

![Page des groupes de clients avec le nombre de clients, le menu Options et l'ajout d'un groupe](/img/v350-clients-groupes.webp)

- Cliquez sur une carte (1) pour voir les clients du groupe.
- `Options` (2) permet d'`Ajouter des clients`, de `Retirer des clients`, de `Renommer` le groupe ou de le `Supprimer`.
- `Ajouter un nouveau groupe` (3) crée un groupe. Donnez-lui un nom, ajoutez des clients si vous le souhaitez, puis cliquez sur `Créer`.

Un client peut appartenir à plusieurs groupes. Ouvert depuis un groupe, le tableau ne propose ni la création, ni l'export `Excel`, ni la suppression.

## Importer des clients depuis Excel

L'importation est réservée aux administrateurs.

1. Cliquez sur la petite flèche à côté de `+ Créer`, puis sur `Importer des données`.
2. Cliquez sur `Télécharger les modèles` et remplissez le modèle des clients, sans changer l'ordre des colonnes.
3. Cliquez sur `Choisir le fichier`. Il doit être au format .csv, .xls ou .xlsx et peser 1 Mo au maximum.
4. Cliquez sur `Lancer l'importation`.

Seule la raison sociale est obligatoire. Un fichier qui contient deux fois la même raison sociale est refusé. Un commercial inconnu est créé automatiquement.

## Exporter la liste

Cliquez sur `Excel`, au-dessus du tableau. Le fichier contient les clients affichés, selon votre recherche en cours.

## Supprimer un client

La suppression est réservée aux administrateurs et aux responsables.

1. Ouvrez la flèche en bout de ligne et cliquez sur `Supprimer`.
2. Confirmez avec `Oui supprimer`.

:::warning

La suppression est **définitive**. Elle est refusée si le client est lié à d'autres enregistrements : projets, proformas ou factures.

:::

## Agir sur plusieurs lignes

Cliquez sur `Options`, puis sur `Actions groupées`. Cochez les lignes, puis choisissez `Exporter` ou `Supprimer`.

`Supprimer` suit les mêmes règles : les lignes liées à d'autres enregistrements sont refusées, les autres sont supprimées.
