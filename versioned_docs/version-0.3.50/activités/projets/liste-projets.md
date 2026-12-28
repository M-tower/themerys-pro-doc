---
sidebar_position: 1
description: Créez vos projets clients, suivez leur état et leurs finances, ajoutez des factures et des dépenses, puis bouclez-les dans THEMERYS Pro.
---

# Liste des projets

Regroupez les factures, proforma et dépenses d'un même chantier ou contrat, et suivez ce qu'il vous rapporte.

:::info

Les projets sont réservés aux formules payantes. Le menu `Activités` apparaît quand un administrateur active `Activer le module des projets clients`, dans **[Paramètres](../../parametres.md#autres)**, onglet `Autres`.

:::

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Activités`, puis sur `Projets`.

## Structure de la page

![Page des projets avec le filtre par période, les chiffres clés, les barres de progression, la liste et le menu d'une ligne](/img/v350-projets-structure.webp)

- La **[barre de filtre](../../outils/barre-de-filtre.md)** (1) choisit la période affichée.
- Les chiffres clés (2) : clients associés, projets non facturés, dépenses et chiffre d'affaires (`CA`).
- Les barres (3) comparent le dû aux dépenses, le reste à payer au total facturé, les projets non bouclés à l'ensemble, et la marge des projets bouclés à la marge totale.
- La colonne `État` (4) montre où en est chaque projet.
- La flèche (5) ouvre les actions du projet.

Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../../outils/tableaux.md)** dédiée.

### Les états d'un projet

- `Non facturé` : aucune facture n'est rattachée au projet.
- `Non démarré` : le projet est facturé, mais sa date de début n'est pas atteinte.
- `En cours` : le projet est facturé et a commencé.
- `Hors délai` : la date de fin est dépassée.
- `Bouclé` : le projet est soldé et verrouillé.
- `Exécuté` : le projet a été bouclé, puis rouvert.

## Créer un projet

Cliquez sur `+ Créer`.

1. Choisissez la saison, si vous en avez plusieurs, puis le client ou le prospect.
2. Gardez `::auto::` dans le code du projet pour un numéro automatique, ou saisissez le vôtre.
3. Donnez un nom unique au projet et indiquez sa date de début.
4. Complétez si besoin la description, le taux de `Marge prévisionnelle` et les coordonnées GPS du lieu.
5. Cliquez sur `Enregistrer`.

## Agir sur un projet

Ouvrez le menu de la ligne :

- `Modifier` ouvre le formulaire du projet.
- `Détails des finances` affiche son bilan. Un clic sur la ligne fait la même chose.
- `Consulter la fiche` ouvre la **[fiche du projet](./fiche-projet.md)**.
- `Ajouter un proforma`, `Ajouter une facture` et `Ajouter une dépense` créent un document déjà rattaché au projet.
- `Boucler le projet` le verrouille. `Rouvrir le projet` le déverrouille.
- `Supprimer` efface le projet.

## Boucler un projet

Bouclez un projet quand le travail est terminé. Toutes ses factures et ses dépenses doivent être soldées.

Toutes ses prestations passent alors à l'état terminé, et les ajouts ou modifications de factures, de proforma et de dépenses sont bloqués. Rouvrez le projet pour reprendre.

:::warning

Un projet qui a des factures ou des dépenses ne peut pas être supprimé. Sinon, la suppression efface aussi ses proforma.

:::
