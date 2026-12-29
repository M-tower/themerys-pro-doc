---
sidebar_position: 1
description: Retrouvez vos factures dans THEMERYS Pro, suivez les paiements en retard, enregistrez un paiement, partagez une facture par lien ou QR code et annulez-la.
---

# Liste de Factures

Suivez toutes vos factures sur une page : ce qui est payé, ce qui reste dû et ce qui est en retard.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Facturation`, puis sur `Factures`.

## Structure de la page

![Page Factures avec la période, les chiffres, les barres de progression, les onglets et le bouton Créer](/img/v350-liste-factures-structure.webp)

- `Affichage par période` (1) limite la page à la période choisie. Voir la **[barre de filtre](../../outils/barre-de-filtre.md)**.
- Les chiffres (2) : `Clients facturés`, `Total facturé`, `Reste à payer` et `Paiements en retard`. Sous ce dernier, `Consulter la liste` affiche les factures concernées.
- Les barres (3) comparent le montant payé au total facturé, les livraisons effectuées aux factures avec livraison, et les factures soldées à toutes les factures.
- Les onglets (4) : `Vos factures`, `Les paiements clients` et `Classement clients`.
- Le bouton `+ Créer` (5) ouvre une nouvelle facture. Sa flèche propose `Importer des données`.

:::note

Les chiffres et les barres ne sont visibles que par les administrateurs et les collaborateurs autorisés à voir les statistiques.

:::

Au-dessus du tableau, `Affichage par client` montre les factures d'un seul client, avec son total, le montant réglé et le montant dû.

Pour les filtres, la recherche et l'export, consultez la page **[Les tableaux de liste](../../outils/tableaux.md)**.

### Choisir les colonnes affichées

Ouvrez `Options`, au-dessus du tableau.

- `Colonnes affichées` : activez ou masquez `Payé`, `Reste à payer`, `Proch. étape à payer`, `Composition` et `Créé par`. Les colonnes marquées d'un cadenas restent toujours affichées.
- `Colonnes par défaut` rétablit l'affichage d'origine.
- `Lignes par défaut` fixe le nombre de lignes affichées à l'ouverture de la page.

Ce réglage est personnel : il ne change rien pour vos collègues.

### Lire la situation d'une facture

La colonne `État` réunit plusieurs icônes. Passez la souris dessus pour lire leur signification.

| Icône | Signification |
| --- | --- |
| Pastille verte cochée | La facture est soldée |
| Croix rouge | La facture est annulée, sa ligne est grisée |
| Camion vert | Les commandes sont livrées |
| Remorque bleue | Les articles loués sont chez le client |
| Remorque verte | Les articles loués sont revenus |
| Document gris | La facture vient d'un proforma |
| Ticket gris | La facture vient d'un ticket de caisse |
| Enveloppe | La facture a été envoyée par mail |

La colonne `Proch. étape à payer`, masquée au départ, donne la prochaine étape ou la prochaine date de paiement, avec son montant. Pour les paiements par échéances, un point la complète :

- **orange** : le paiement est attendu dans les 3 jours ;
- **rouge** : la date est arrivée ou dépassée.

## Créer une nouvelle facture

Cliquez sur `+ Créer`. Depuis une autre page, cliquez sur le bouton `+` de la barre du haut, puis sur `Nouvelle facture`.

La **[page d'édition](./edition-facture.md)** s'ouvre.

## Modifier une facture

1. Retrouvez la facture avec le champ de recherche, par son numéro ou le nom du client.
2. Ouvrez le menu de la ligne avec la flèche, à droite.
3. Cliquez sur `Modifier`.

:::note

Une facture annulée ou issue d'un ticket de caisse ne se modifie pas.

:::

## Afficher, imprimer et partager une facture

Cliquez sur la ligne de la facture. Le document s'ouvre.

![Facture affichée avec les boutons pour imprimer, modifier, copier le lien et afficher le code QR](/img/v350-liste-factures-apercu.webp)

- L'imprimante (1) prépare le PDF.
- Le crayon (2) ouvre la page d'édition.
- Le maillon (3) copie le lien de téléchargement. Collez-le dans un message à votre client. Le lien est **valable jusqu'à minuit**.
- Le code QR (4) s'affiche à la place du document. Votre client le scanne pour ouvrir le même lien. `Retour au document` revient à la facture.

Pour envoyer la facture par mail, utilisez l'onglet `Envoyer` de la **[page d'édition](./edition-facture.md#envoyer-la-facture-par-mail)**.

## Enregistrer un paiement

Un paiement s'ajoute après l'enregistrement de la facture. Dans le menu de la ligne, cliquez sur `Paiements` : l'onglet `Les paiements clients` s'ouvre sur cette facture.

![Onglet Les paiements clients avec la ligne d'ajout d'un paiement remplie](/img/v350-liste-factures-paiement.webp)

1. Dans la première ligne du tableau, `Ajouter un paiement`, cliquez sur le `+` (1).
2. Choisissez la facture. Le montant (2) reprend le reste à payer. Diminuez-le pour un paiement partiel.
3. Choisissez le mode de paiement (3), puis la caisse ou le compte qui reçoit l'argent (4).
4. Ajoutez une référence si besoin : numéro de chèque ou de reçu.
5. Cliquez sur `Enregistrer` (5).

| Mode | Où va l'argent |
| --- | --- |
| `Espèce` | La caisse choisie |
| `Virement` ou `Carte B.` | Le compte bancaire choisi |
| `Mobile money` | Le compte mobile money choisi |
| `Chèque` | Aucun compte : le chèque reste en attente de dépôt |

Seuls les caisses et les comptes actifs sont proposés. Vous pouvez ensuite `Imprimer la facture avec le nouveau solde`.

### Annuler un paiement

Seuls les administrateurs et les responsables peuvent annuler un paiement.

1. Dans l'onglet `Les paiements clients`, ouvrez le menu de la ligne et cliquez sur `Annuler`.
2. Indiquez le motif, puis cliquez sur `Oui je confirme`.

L'annulation est définitive. Un paiement par chèque dont le dépôt est déjà déclaré ne peut pas être annulé.

## Les relances sur les paiements

Gardez la trace de vos rappels, ou envoyez un mail de relance.

1. Dans le menu de la ligne, cliquez sur `Relance de paiement`.
2. Choisissez le type :
   - `Par Appel` : notez la date et le résumé de la conversation, puis cliquez sur `Enregistrer` ;
   - `Par Mail` : vérifiez l'adresse et l'objet, écrivez le message, puis cliquez sur `Envoyer`.

Les relances déjà faites apparaissent à droite, avec leur contenu.

:::note

Une relance porte sur une étape ou une échéance à payer. Si la facture n'en a pas, ajoutez-en dans ses **[modalités de paiement](./edition-facture.md#les-modalités-de-paiement)**.

:::

## Annuler une facture

Une facture ne se supprime pas : elle s'annule et reste dans la liste, grisée, avec une croix rouge.

:::warning

L'annulation est **irréversible**. La facture, ses paiements et ses mouvements associés sont marqués comme annulés, de façon définitive.

:::

Seuls les **administrateurs** et les **responsables** voient cette option.

1. Dans le menu de la ligne, cliquez sur `Annuler`.
2. Lisez le message et indiquez le `Motif de l'annulation`.
3. Cliquez sur `Oui je confirme`. Pour renoncer, cliquez sur `Abandonner`.

Bon à savoir :

- si la facture vient d'un proforma, ce proforma redevient modifiable ;
- la facture d'un projet bouclé ne peut pas être annulée ;
- une facture issue d'un ticket de caisse ne s'annule pas ici.

### Annuler plusieurs factures

Ouvrez `Options`, cliquez sur `Actions groupées`, cochez les factures, puis cliquez sur `Annuler`. Le motif s'applique à toute la sélection. Les factures non concernées sont ignorées.

## Autres actions

![Menu d'une ligne de facture avec les actions Afficher, Modifier, Dupliquer, Paiements, Relance de paiement et Annuler](/img/v350-liste-factures-menu.webp)

Selon la facture, le menu de la ligne propose aussi :

- `Dupliquer` : prépare une copie, sans les paiements. Cette action n'existe pas pour une facture issue d'un ticket de caisse ;
- `Consulter la fiche du projet` : ouvre la **[fiche du projet](../../activités/projets/fiche-projet.md)** lié ;
- `Afficher le devis parent` : ouvre le proforma d'origine ;
- `Afficher le ticket POS parent` : ouvre le ticket de caisse d'origine ;
- `Livraisons d'articles` : ouvre les **[bons de sortie](../../stocks/bons-sortie.md)** de la facture ;
- `Retours après location` : ouvre les **[bons de retour](../../stocks/bons-retour.md)** des articles loués.
