# Kraya — Base de données de location de voitures

> Brief 12 · Sprint 4 · **[Ismail El Harouachi]** · **Rendu : 17/12/2026**

---

## 1. Présentation du projet

**Kraya** est une agence de location de voitures située à **Nador**, disposant d'un parc de six véhicules loués à des clients locaux et à des visiteurs (MRE, touristes). Jusqu'ici, le gérant (Hassan) tenait l'ensemble du suivi dans un cahier papier, entraînant des pertes d'informations, des doubles réservations sur une même période, un suivi incomplet des paiements partiels et des oublis d'entretien.

Ce dépôt contient la conception complète et l'implémentation de la base de données relationnelle permettant à **Hassan** (gérant), **Salma** (accueil) et **Youssef** (apprenti) de fiabiliser les données et d'interroger l'activité via 10 questions métier :

* `docs/erd.png` (et/ou `.pdf`) : Diagramme Entité-Association (ERD).
* `schema.sql` : Script DDL de création de la base et des tables avec contraintes d'intégrité.
* `seed.sql` : Jeu de données nettoyé et cohérent.
* `queries.sql` : Les 10 requêtes SQL métier numérotées et commentées.
* `README.md` : Documentation complète des choix de modélisation, du nettoyage des CSV et des tests.

---

## 2. Installation et exécution

* **SGBD utilisé :** `[MySQL 8.x / PostgreSQL 16.x]`

```bash
# 1. Créer la base de données et la structure des tables
mysql -u root -p < schema.sql
# (PostgreSQL : psql -U postgres -f schema.sql)

# 2. Alimenter la base avec le jeu de données nettoyé
mysql -u root -p kari < seed.sql
# (PostgreSQL : psql -U postgres -d kari -f seed.sql)

# 3. Exécuter les 10 requêtes métier
mysql -u root -p kari < queries.sql
# (PostgreSQL : psql -U postgres -d kari -f queries.sql)
```

*(Adaptez le nom de la base `kari` ou `kraya` selon le nom exact défini dans votre `schema.sql`.)*

---

## 3. Modélisation (US-01 & US-02)

### 3.1 Entités, attributs et types

Le modèle s'articule autour de **5 entités** extraites du cahier des charges et des fichiers CSV :

| Entité / Table | Attributs et types SQL | Clé primaire (PK) | Rôle métier |
| :--- | :--- | :--- | :--- |
| **`clients`** | `ref_carnet` (ou `id`), `nom`, `prenom`, `telephone` (`VARCHAR(10)`), `email` (`VARCHAR`), `ville` (`VARCHAR`), `date_permis` (`DATE`), `source` (`VARCHAR`), `remarque` (`TEXT`) | `ref_carnet` *(ou `id`)* | Référentiel des locataires (locaux et visiteurs). |
| **`vehicules`** | `immatriculation` (`VARCHAR(15)`), `marque` (`VARCHAR`), `modele` (`VARCHAR`), `annee` (`SMALLINT`/`INT`), `carburant` (`VARCHAR`), `couleur` (`VARCHAR`), `prix_jour_centimes` (`INT`), `kilometrage` (`INT`) | `immatriculation` *(ou `id`)* | Parc automobile de l'agence (6 véhicules). |
| **`reservations`** | `ref_reservation` (ou `id`), `client_id` / `ref_carnet` (FK), `immatriculation` (FK), `prix_jour_centimes` (`INT`), `caution_centimes` (`INT`), `date_debut` (`DATE`), `date_fin` (`DATE`), `statut` (`VARCHAR`), `note` (`TEXT`), `date_creation` (`TIMESTAMP`/`DATE`) | `ref_reservation` *(ou `id`)* | Contrats de location liant un client et un véhicule sur une période donnée. |
| **`paiements`** | `ref_paiement` (ou `id`), `ref_reservation` (FK), `date_paiement` (`DATE`), `montant_centimes` (`INT`), `mode` (`VARCHAR`) | `ref_paiement` *(ou `id`)* | Règlements (acomptes ou soldes) associés à une réservation. |
| **`entretiens`** | `ref_entretien` (ou `id`), `immatriculation` (FK), `type` (`VARCHAR`), `date_prevue` (`DATE`), `date_realisee` (`DATE`), `cout_centimes` (`INT`), `detail` (`TEXT`) | `ref_entretien` *(ou `id`)* | Suivi de la maintenance préventive et corrective du parc. |

> **Note sur les attributs CSV hors entité :** `[Indiquez ici si des colonnes du CSV brut comme "source" ou "remarque" ont été conservées ou écartées, et pourquoi — conformément à US-01.]`

### 3.2 Relations et cardinalités

| Relation | Cardinalité | Clé étrangère (FK) | Comportement `ON DELETE` |
| :--- | :---: | :--- | :--- |
| `clients` → `reservations` | `1:N` | `reservations.ref_carnet` → `clients.ref_carnet` *(ou `client_id`)* | `[RESTRICT / NO ACTION]` |
| `vehicules` → `reservations` | `1:N` | `reservations.immatriculation` → `vehicules.immatriculation` *(ou `vehicule_id`)* | `[RESTRICT / NO ACTION]` (RG-05) |
| `reservations` → `paiements` | `1:N` | `paiements.ref_reservation` → `reservations.ref_reservation` | `ON DELETE CASCADE` (RG-15) |
| `vehicules` → `entretiens` | `1:N` | `entretiens.immatriculation` → `vehicules.immatriculation` | `[RESTRICT / CASCADE]` |

### 3.3 Diagramme Entité-Association (ERD)

![Diagramme ERD Kraya](docs/erd.png)

#### Explication de la relation `N:N` et de la table pivot (`reservations`)

Sur le plan métier, une relation **plusieurs-à-plusieurs (`N:N`)** existe entre **`clients`** et **`vehicules`** :
* Un même **client** peut effectuer plusieurs locations au fil du temps (sur le même véhicule ou des véhicules différents).
* Un même **véhicule** est loué successivement par de nombreux **clients**.

Dans un modèle relationnel, une relation `N:N` ne peut pas être implémentée directement entre deux tables. Elle est donc décomposée en **deux relations `1:N`** grâce à la table **`reservations`**, qui joue le rôle de **table pivot (ou table associative)** :
1. `clients` (`1`) ── (`N`) `reservations` via la clé étrangère référençant le client.
2. `vehicules` (`1`) ── (`N`) `reservations` via la clé étrangère référençant le véhicule.

De plus, `reservations` est une table associative porteuse de données propres à chaque contrat : elle possède sa propre clé primaire (`ref_reservation`) et stocke les dates (`date_debut`, `date_fin`), le tarif figé au moment de la réservation (`prix_jour_centimes`), la caution (`caution_centimes`) et le `statut`.

---

## 4. Choix de modélisation justifiés (US-01)

1. **Choix 1 — Décomposition de la relation `N:N` via la table pivot `reservations` et historisation du tarif (RG-08) :**
   * **Décision :** La table `reservations` sert de table de jonction entre `clients` et `vehicules` et duplique volontairement la colonne `prix_jour_centimes`.
   * **Justification :** Cela permet de relier chaque location à un client et un véhicule uniques tout en conservant le prix appliqué le jour de la réservation. Si le tarif journalier d'un véhicule évolue dans la table `vehicules`, l'historique financier des anciennes réservations reste intact.

2. **Choix 2 — Normalisation des clés étrangères (`FK`) à la place des références textuelles du cahier :**
   * **Décision :** Dans le fichier `reservations_brut.csv`, le client était identifié par son téléphone. Dans le schéma relationnel, la clé étrangère de `reservations` pointe vers la clé primaire de `clients` (`ref_carnet` ou `id`), tandis que `telephone` reste un attribut `UNIQUE` sur `clients`.
   * **Justification :** Pointer vers la clé primaire garantit l'intégrité référentielle et évite de devoir modifier toutes les réservations si un client change de numéro de téléphone.

3. **Choix 3 — Stockage des montants en centimes entiers (`INT`) et contraintes `CHECK` :**
   * **Décision :** Tous les montants financiers (`prix_jour_centimes`, `caution_centimes`, `montant_centimes`, `cout_centimes`) sont stockés sous forme d'entiers (`INT`) représentant des centimes ($350{,}00\text{ DH} = 35000$), encadrés par des contraintes `CHECK`.
   * **Justification :** L'utilisation d'entiers élimine tout risque d'erreur d'arrondi lié aux nombres flottants (`FLOAT`), et les contraintes `CHECK` bloquent directement en base les montants négatifs ou hors grille tarifaire (`20000` à `80000` centimes).

4. **Choix 4 — Gestion du chevauchement des réservations d'un même véhicule (RG-12) :**
   * **Décision :** Une contrainte `UNIQUE` simple ne suffisant pas à empêcher deux réservations qui se chevauchent sur un intervalle `[date_debut, date_fin]`, cette règle est contrôlée par une requête SQL dédiée avant toute confirmation.
   * **Justification :** Deux intervalles $[D_1, F_1]$ et $[D_2, F_2]$ se chevauchent si et seulement si $D_1 < F_2 \text{ et } F_1 > D_2$ (pour les réservations dont le statut n'est pas `annulee`). `[Ajoutez ici votre requête SQL de contrôle RG-12 si souhaité.]`

---

## 5. Contraintes d'intégrité (`schema.sql` — US-03)

| Table | Colonne(s) | Contrainte SQL | Règle de gestion couverte |
| :--- | :--- | :--- | :--- |
| `clients` | `ref_carnet` *(ou `id`)* | `PRIMARY KEY` | Identification unique du client |
| `clients` | `nom`, `prenom`, `telephone` | `NOT NULL` | **RG-02** — Champs obligatoires |
| `clients` | `telephone` | `UNIQUE` (format `06XXXXXXXX`) | **RG-01** — Unicité du numéro de téléphone |
| `vehicules` | `immatriculation` | `PRIMARY KEY` *(ou `UNIQUE NOT NULL`)* | **RG-03** — Immatriculation unique (`12345-A-6`) |
| `vehicules` | `prix_jour_centimes` | `NOT NULL`, `CHECK (prix_jour_centimes BETWEEN 20000 AND 80000)` | **RG-04** — Tarif journalier borné |
| `reservations` | `ref_reservation` *(ou `id`)* | `PRIMARY KEY` | Identification unique de la réservation |
| `reservations` | `ref_carnet` / `client_id` | `NOT NULL`, `FOREIGN KEY REFERENCES clients(...)` | **RG-06** — Rattachement obligatoire à un client |
| `reservations` | `immatriculation` | `NOT NULL`, `FOREIGN KEY REFERENCES vehicules(...) ON DELETE RESTRICT` | **RG-05, RG-06** — Conservation de l'historique |
| `reservations` | `(client_id, date_debut)` | `UNIQUE (client_id, date_debut)` | **RG-11** — Pas de double départ le même jour pour un client |
| `reservations` | `date_debut`, `date_fin` | `NOT NULL`, `CHECK (date_fin > date_debut)` | **RG-07** — Cohérence chronologique |
| `reservations` | `prix_jour_centimes` | `NOT NULL`, `CHECK (prix_jour_centimes BETWEEN 20000 AND 80000)` | **RG-08** — Tarif appliqué borné |
| `reservations` | `caution_centimes` | `NOT NULL`, `CHECK (caution_centimes BETWEEN 0 AND 500000)` | **RG-09** — Caution bornée |
| `reservations` | `statut` | `NOT NULL DEFAULT 'en_attente'`, `CHECK (statut IN ('en_attente', 'confirmee', 'en_cours', 'terminee', 'annulee'))` | **RG-10** — Statuts autorisés et valeur par défaut |
| `paiements` | `ref_paiement` *(ou `id`)* | `PRIMARY KEY` | Identification unique du paiement |
| `paiements` | `ref_reservation` | `NOT NULL`, `FOREIGN KEY REFERENCES reservations(...) ON DELETE CASCADE` | **RG-13, RG-15** — Suppression en cascade des paiements |
| `paiements` | `montant_centimes` | `NOT NULL`, `CHECK (montant_centimes > 0)` | **RG-14** — Montant strictement positif |
| `paiements` | `mode` | `NOT NULL`, `CHECK (mode IN ('especes', 'carte', 'virement'))` | **RG-16** — Modes de paiement autorisés |
| `entretiens` | `ref_entretien` *(ou `id`)* | `PRIMARY KEY` | Identification unique de l'entretien |
| `entretiens` | `immatriculation` | `NOT NULL`, `FOREIGN KEY REFERENCES vehicules(...)` | **RG-17** — Rattachement à un véhicule |
| `entretiens` | `cout_centimes` | `CHECK (cout_centimes >= 0)` | **RG-18** — Coût positif ou nul (`date_realisee` nullable) |

### Règle de suppression d'un véhicule référencé (RG-05)

* **Comportement choisi :** **Suppression refusée** (`ON DELETE RESTRICT` / `ON DELETE NO ACTION`).
* **Justification :** Conformément à la règle **RG-05**, l'agence doit conserver l'historique complet des locations et des revenus associés à chaque véhicule. Empêcher la suppression physique d'un véhicule dès lors qu'il possède des réservations (ou entretiens) évite toute perte accidentelle de données comptables.

---

## 6. Nettoyage des données brutes (`data/*.csv` — US-01 & US-04)

Les fichiers CSV fournis étant issus d'une saisie manuelle du cahier de Hassan, les anomalies suivantes ont été identifiées et traitées avant insertion dans `seed.sql` :

| Fichier brut | Anomalie repérée | Décision (`Corrigée` / `Écartée`) | Justification |
| :--- | :--- | :--- | :--- |
| `clients_brut.csv` | `[Ex: Numéros de téléphone avec espaces/tirets ou doublon sur un même numéro]` | `[Corrigée / Écartée]` | `[Mise au format strict 06XXXXXXXX (RG-01) et fusion/suppression du doublon]` |
| `clients_brut.csv` | `[Ex: Colonnes source / remarque]` | `[Conservée / Écartée]` | `[Expliquez votre choix sur ces colonnes]` |
| `vehicules_brut.csv` | `[Ex: Format d'immatriculation non conforme ou prix en DH au lieu de centimes]` | `[Corrigée]` | `[Normalisation au format 12345-A-6 et conversion en centimes entiers]` |
| `reservations_brut.csv` | `[Ex: Réservation avec date_fin < date_debut ou client identifié par téléphone]` | `[Corrigée / Écartée]` | `[Résolution de la FK client et correction/rejet de la ligne incohérente (RG-07)]` |
| `paiements_brut.csv` | `[Ex: Montants saisis en dirhams décimaux ou mode de paiement mal orthographié]` | `[Corrigée]` | `[Conversion en centimes entiers et alignement sur especes/carte/virement (RG-16)]` |
| `entretiens_brut.csv` | `[Ex: Date réalisée vide pour les entretiens à venir]` | `[Corrigée]` | `[Remplacement des chaînes vides par NULL conformément à RG-18]` |

---

## 7. Jeu d'essai (`seed.sql`) et tests d'erreur (US-04)

### 7.1 Volumétrie insérée

| Table | Volume minimum exigé | Volume inséré dans `seed.sql` | Cohérence vérifiée |
| :--- | :---: | :---: | :--- |
| `clients` | $\ge 8$ | `[ ]` | Téléphones uniques, formats valides |
| `vehicules` | $\ge 6$ | `[ ]` | Immatriculations uniques, tarifs entre `20000` et `80000` |
| `reservations` | $\ge 20$ | `[ ]` | Tous rattachés à un client et un véhicule existants, `date_fin > date_debut` |
| `paiements` | $\ge 12$ | `[ ]` | Tous rattachés à une réservation existante (incluant paiements partiels) |
| `entretiens` | $\ge 8$ | `[ ]` | Tous rattachés à un véhicule existant (passés et à venir) |

### 7.2 Tests d'erreur provoqués (démonstration des contraintes)

1. **Test 1 — Insertion d'une immatriculation en double (`UNIQUE` — RG-03) :**
   * **Requête exécutée :**
     ```sql
     -- [Collez ici votre requête INSERT provocant le doublon d'immatriculation]
     ```
   * **Message d'erreur obtenu :**
     ```text
     [Collez ici le message d'erreur exact renvoyé par MySQL/PostgreSQL]
     ```

2. **Test 2 — Suppression d'un véhicule référencé (`FOREIGN KEY` — RG-05) :**
   * **Requête exécutée :**
     ```sql
     -- [Collez ici votre requête DELETE sur un véhicule ayant des réservations]
     ```
   * **Message d'erreur obtenu :**
     ```text
     [Collez ici le message d'erreur de contrainte référentielle]
     ```

3. **Test 3 — Violation d'une contrainte `CHECK` (dates ou montants) :**
   * **Requête exécutée :**
     ```sql
     -- [Collez ici un test sur date_fin <= date_debut ou prix hors bornes]
     ```
   * **Message d'erreur obtenu :**
     ```text
     [Collez ici le message d'erreur obtenu]
     ```

---

## 8. Requêtes métier (`queries.sql` — US-05 & US-06)

Le fichier `queries.sql` contient les **10 requêtes statiques** numérotées et commentées répondant aux besoins d'Hassan et Salma :

| N° | Question métier | Notions SQL mobilisées | Hypothèse métier retenue |
| :---: | :--- | :--- | :--- |
| **1** | Quels véhicules sont disponibles aujourd'hui ? | `NOT IN` / `LEFT JOIN`, `CURRENT_DATE` | Exclut les véhicules ayant une réservation `confirmee` ou `en_cours` couvrant la date du jour. |
| **2** | Quelles sont les réservations d'un client, avec modèle et immatriculation ? | `INNER JOIN`, `WHERE`, `ORDER BY` | Recherche ciblée sur un client (via son identifiant ou téléphone). |
| **3** | Quel est le chiffre d'affaires par mois ? | `SUM`, `GROUP BY`, fonctions de date | Calculé sur les **paiements encaissés** (`date_paiement`), conformément au cahier des charges. |
| **4** | Quels clients n'ont jamais réservé ? | `LEFT JOIN`, `IS NULL` | Permet d'identifier les prospects enregistrés sans contrat. |
| **5** | Quels véhicules ont un prix par jour supérieur à la moyenne ? | Sous-requête scalaire, `AVG()` | Compare `prix_jour_centimes` de chaque véhicule à la moyenne du parc. |
| **6** | Combien de réservations par statut ? | `COUNT(*)`, `GROUP BY` | Répartition globale entre `en_attente`, `confirmee`, `en_cours`, `terminee`, `annulee`. |
| **7** | Quels clients ont plus de 2 réservations ? | `INNER JOIN`, `COUNT()`, `GROUP BY`, `HAVING` | Identification des clients fidèles (`HAVING COUNT(*) > 2`). |
| **8** | Combien a été encaissé par véhicule ? | Multi-jointures (`vehicules` → `reservations` → `paiements`), `SUM`, `GROUP BY` | Utilisation de `LEFT JOIN` + `COALESCE(..., 0)` pour afficher aussi les véhicules à `0` encaissé. |
| **9** | Quels entretiens sont prévus dans les 30 prochains jours ? | `INNER JOIN`, `WHERE`, `BETWEEN`, `INTERVAL 30 DAY` | Filtre sur `date_prevue` entre aujourd'hui et $J+30$ (et `date_realisee IS NULL`). |
| **10** | Quels sont les 3 véhicules les plus loués ? | `INNER JOIN`, `COUNT()`, `GROUP BY`, `ORDER BY DESC`, `LIMIT 3` | Hors réservations `annulee` (si applicable). |

---

## 9. Difficultés rencontrées et solutions

* **Difficulté 1 — `[Titre court, ex: Nettoyage des références dans reservations_brut.csv]` :**
  * *Problème :* `[Décrivez le blocage rencontré]`
  * *Recherche / Diagnostic :* `[Comment vous avez analysé le problème]`
  * *Solution :* `[Comment vous l'avez résolu]`

* **Difficulté 2 — `[Titre court, ex: Syntaxe des contraintes CHECK ou gestion des dates selon le SGBD]` :**
  * *Problème :* `[Décrivez le blocage rencontré]`
  * *Recherche / Diagnostic :* `[Comment vous avez analysé le problème]`
  * *Solution :* `[Comment vous l'avez résolu]`

---

## 10. Captures d'écran

### 10.1 Diagramme ERD
`[Insérer la capture de votre diagramme ERD final]`

### 10.2 Exécution de `schema.sql` et `seed.sql` sans erreur
`[Insérer la capture du terminal montrant l'import réussi]`

### 10.3 Tests d'erreur provoqués (`UNIQUE` et `FK`)
`[Insérer la capture des messages d'erreur SQL lors des tests d'insertion en double et de suppression référencée]`

### 10.4 Résultats des requêtes métier (`queries.sql`)
`[Insérer des captures de l'exécution des requêtes]`