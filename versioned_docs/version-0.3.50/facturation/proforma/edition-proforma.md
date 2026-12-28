---
sidebar_position: 2
description: Créez un proforma dans THEMERYS Pro, fixez sa durée de validité, ajoutez articles et prestations, puis imprimez-le ou envoyez-le par mail.
---

# Édition du Proforma

Préparez une offre de prix et voyez le résultat à l'écran avant de l'enregistrer.

La page est la même que pour une facture. Vous trouverez ici l'essentiel et ce qui est propre au proforma. Pour le détail, consultez **[Édition de la Facture](../factures/edition-facture.md)**.

## Accéder à la page

- Pour un nouveau proforma, cliquez sur `+ Créer` dans la **[liste de proforma](./liste-proforma.md)**, ou sur le bouton `+` de la barre du haut, puis sur `Nouveau proforma`.
- Pour un proforma existant, cliquez sur `Modifier` dans le menu de sa ligne.

## Structure de la page

À gauche, l'aperçu du document, en `Web` ou en `PDF`. À droite, le numéro, le bouton `Enregistrer` et les onglets `Réglages` et `Envoyer`.

Le PDF n'existe qu'après le premier enregistrement. Le numéro est définitif une fois le proforma enregistré. Pour changer sa forme, voir le **[séquençage](../../outils/sequencage.md)**.

## Le formulaire d'édition

Le formulaire s'ouvre tout seul pour un nouveau proforma. Ensuite, cliquez sur l'aperçu `Web`, sur « Cliquez pour modifier ».

![Formulaire d'un proforma avec le client, la fin de validité, le tableau de commandes, les détails du solde et les modalités](/img/v350-edition-proforma-formulaire.webp)

1. Choisissez le client ou le prospect (1), puis la date.
2. Indiquez la `Fin de validité` (2). Passé cette date, l'état devient `Sans suite`.
3. Ouvrez le `Tableau de commandes` (3) et ajoutez les articles et les prestations.
4. Vérifiez les totaux, la remise et la TVA dans `Détails du solde` (4).
5. Prévoyez un paiement en plusieurs fois dans `Modalités de paiement` (5), si besoin.
6. Cliquez sur `Fermer pour visualiser`, contrôlez l'aperçu, puis cliquez sur `Enregistrer`.

:::warning

Fermer le formulaire n'enregistre rien. Cliquez sur `Enregistrer` avant de quitter la page.

:::

Après le premier enregistrement, vous ne pouvez plus changer le client, le prospect ou le projet.

### Les détails de la commande

Les sections, les lignes et les taxes fonctionnent comme sur **[une facture](../factures/edition-facture.md#les-détails-de-la-commande)**. Une différence : la quantité n'est pas limitée au stock disponible.

### Les modalités de paiement

Choisissez `Par étapes` ou `Par échéances`, comme pour **[une facture](../factures/edition-facture.md#les-modalités-de-paiement)**. Un proforma ne reçoit pas de paiement : générez d'abord la facture.

## Les réglages du document

L'onglet `Réglages` règle l'apparence, l'arrondi, la TVA et les mentions. Voir **[Les réglages du document](../factures/edition-facture.md#les-réglages-du-document)**.

Le modèle et les couleurs se choisissent dans les paramètres. Voir **[Documents générés](../../premiers-pas/configuration/documents-generes.md)**.

## Après l'enregistrement

Une fenêtre propose `Nouveau proforma`, `Imprimer` et `Envoyer par mail`.

Pour envoyer le proforma plus tard, ouvrez l'onglet `Envoyer`, vérifiez l'adresse, le sujet et le message, puis cliquez sur `Envoyer le proforma`. Le PDF est joint au mail.

Votre client accepte ? **[Générez la facture](./liste-proforma.md#générer-la-facture)**.
