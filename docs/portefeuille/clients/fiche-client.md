---
sidebar_position: 2
description: Consultez sur une seule page les coordonnées, le chiffre d'affaires, les factures, les paiements et les mémos d'un client dans THEMERYS Pro.
---

# Fiche du client

Voyez sur une seule page qui est votre client, ce qu'il a acheté et ce qu'il vous doit.

## Accéder à la fiche

Dans la **[liste des clients](./liste-clients.md#accéder-à-la-liste)**, ouvrez la flèche en bout de ligne et cliquez sur `Consulter la fiche`. La fiche s'ouvre dans un nouvel onglet.

## Présentation

### Le bloc d'information

![Haut de la fiche d'un client avec ses groupes, son commercial, ses coordonnées et ses chiffres](/img/v350-fiche-client-infos.webp)

- `Groupe(s) d'appartenance` (1) : cliquez sur un groupe pour voir ses clients.
- `Commercial en charge` (2) : la personne qui suit ce client.
- Les coordonnées (3), avec les boutons pour modifier ou supprimer le client.
- Les chiffres (4), calculés à partir de ses factures.

La carte, en haut de la page, situe le client. Si la latitude et la longitude ne sont pas renseignées, un message signale que la position n'est pas exacte.

### Comprendre les chiffres

- `CA` : total des factures du client, y compris celles de ses projets.
- `Restes à payer` : ce total, moins les paiements reçus.
- `Total des Marges` : factures de ses projets, moins les dépenses de ces projets. Les factures sans projet ne comptent pas. Ce chiffre dépend de votre formule.

Les factures annulées ne sont jamais comptées.

### Le bloc des activités

![Onglets de la fiche d'un client, ouverts sur la liste de ses factures](/img/v350-fiche-client-activites.webp)

- `Projets` (1) : les projets du client, selon votre formule.
- `Facturation` (2) : ses factures et ses proformas, dans deux listes séparées (3).
- `Paiements` (4) : ses paiements, avec la facture concernée et le mode de paiement.
- `Mémos` (5) : vos notes internes sur le client.

## Actions possibles

### Modifier le client

Cliquez sur `Editer`, corrigez les informations, puis cliquez sur `Enregistrer`.

### Ajouter une facture ou un proforma

Dans l'onglet `Facturation`, choisissez `Factures` ou `Proforma`, puis cliquez sur `+ Créer`. Le client est déjà choisi.

Pour revoir un document, ouvrez la flèche en bout de ligne et cliquez sur `Afficher`. Pour modifier ou annuler une facture, passez par la **[liste des factures](../../facturation/factures/liste-factures.md)**.

### Ajouter une note

1. Ouvrez l'onglet `Mémos` et cliquez sur le bouton rond `+`.
2. Choisissez un statut : standard, à rappeler ou urgent.
3. Écrivez votre note, 300 caractères au maximum, puis cliquez sur `Enregistrer`.

### Supprimer le client

Le bouton rouge avec une corbeille est réservé aux administrateurs et aux responsables. La suppression est définitive. Elle est refusée si le client a des projets, des proformas ou des factures.
