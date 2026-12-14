# Kraya — kit de démarrage (Brief 12)

Agence de location de voitures fictive à Nador. Vous concevez la base de données relationnelle à partir du cahier des charges et de l'export brut du cahier de Hassan.

> Toutes les données sont fictives : noms, téléphones, e-mails et immatriculations sont inventés.

## Contenu

```
kraya-starter/
├── README.md                      ← ce fichier : règles de gestion
├── README_TEMPLATE.md             ← modèle de README pour votre dépôt
├── cahier_des_charges_kraya.pdf   ← besoin client, acteurs, questions métier
└── data/                          ← export brut (CSV, séparateur ;, UTF-8)
    ├── clients_brut.csv
    ├── vehicules_brut.csv
    ├── reservations_brut.csv
    ├── paiements_brut.csv
    └── entretiens_brut.csv
```

Il n'y a **pas** de schéma de départ : c'est à vous de le construire.

## Attention : les données sont brutes

Les CSV sont une recopie à la main du cahier papier. Ils ne sont **pas** prêts à être importés :

- les références (`ref_carnet`, `ref`) sont celles du cahier, pas des clés primaires ;
- les réservations désignent le client par son **téléphone** et le véhicule par son **immatriculation** : à vous de les transformer en clés étrangères ;
- certaines lignes sont en double, certaines valeurs ne respectent pas les formats imposés, certaines colonnes n'appartiennent à aucune entité claire.

Chaque anomalie repérée doit être **corrigée ou écartée, et documentée** dans votre README. Rien n'est ignoré en silence.

## Formats imposés (toute la promo)

| Donnée | Format | Exemple |
|---|---|---|
| Date | `AAAA-MM-JJ` | `2026-12-14` |
| Montant | centimes entiers | 350,00 DH → `35000` |
| Immatriculation | `12345-A-6` | `48213-A-6` |
| Téléphone | `06XXXXXXXX` | `0612345601` |

## Règles de gestion

**Clients**
- RG-01 — Un client est identifié de façon unique par son téléphone. L'e-mail est facultatif.
- RG-02 — Nom, prénom et téléphone sont obligatoires.

**Véhicules**
- RG-03 — Une immatriculation est unique dans le parc.
- RG-04 — Le prix par jour d'un véhicule est compris entre 20000 et 80000 centimes.
- RG-05 — L'historique des locations doit être conservé : on ne doit pas pouvoir perdre les réservations passées d'un véhicule en le supprimant.

**Réservations**
- RG-06 — Une réservation concerne exactement un client et un véhicule.
- RG-07 — La date de fin est strictement postérieure à la date de début.
- RG-08 — Le prix par jour est copié dans la réservation au moment où elle est créée (un changement de tarif ne modifie pas les réservations existantes). Il reste entre 20000 et 80000 centimes.
- RG-09 — La caution est comprise entre 0 et 500000 centimes.
- RG-10 — Statuts possibles : `en_attente` (valeur par défaut), `confirmee`, `en_cours`, `terminee`, `annulee`.
- RG-11 — Un même client ne peut pas avoir deux réservations qui commencent le même jour.
- RG-12 — Un véhicule ne peut pas être loué deux fois sur des périodes qui se chevauchent (hors réservations annulées). *Cette règle est difficile à garantir avec une simple contrainte SQL : expliquez dans votre README comment vous la vérifiez (requête de contrôle, au minimum).*

**Paiements**
- RG-13 — Un paiement est toujours rattaché à une réservation existante.
- RG-14 — Une réservation peut avoir plusieurs paiements (acompte, solde). Le montant d'un paiement est strictement positif.
- RG-15 — Un paiement n'a pas de sens sans sa réservation : si une réservation est supprimée, ses paiements le sont aussi.
- RG-16 — Mode de paiement parmi `especes`, `carte`, `virement`.

**Entretiens**
- RG-17 — Un entretien est rattaché à un véhicule.
- RG-18 — La date réalisée est vide tant que l'entretien n'est pas fait. Le coût est positif ou nul.

## Chiffre d'affaires

Le chiffre d'affaires d'un mois correspond aux **paiements encaissés** pendant ce mois (date du paiement), pas au prix théorique des réservations. Si vous choisissez une autre définition, justifiez-la.

## Volume minimal attendu dans `seed.sql`

8 clients · 6 véhicules · 20 réservations · 12 paiements · 8 entretiens — cohérents entre eux.

## Pour démarrer

1. Lisez le PDF, puis ouvrez chaque CSV (tableur ou éditeur de texte).
2. Listez entités, attributs, types et anomalies (US-01).
3. Dessinez l'ERD (US-02) avant d'écrire la moindre ligne de SQL.
4. Copiez `README_TEMPLATE.md` en `README.md` dans votre dépôt `kraya-<votre-nom>` et remplissez-le au fil du sprint.
