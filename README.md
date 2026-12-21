# Kari (`KARI_DB`) — Base de données de location de voitures

> Projet SQL · **Ismail El Harouachi** · **Rendu : 17/12/2026**

---

## 1. Présentation du projet

**Kari** est une agence de location de voitures située à **Nador**, disposant d'un parc de 6 véhicules loués à des clients locaux et à des visiteurs. Ce dépôt contient la base relationnelle MySQL réalisée à partir des fichiers du projet :

* `schema.sql` : création de la base `KARI_DB`, des 5 tables et des contraintes (`PK`, `FK`, `UNIQUE`, `CHECK`, `DEFAULT`).
* `seed.sql` : insertion des données de test (10 clients, 6 véhicules, 9 entretiens, 22 réservations, 18 paiements).
* `queries.sql` : les 10 requêtes métier numérotées (`-- 1` à `-- 10`).
* `docs/erd.png` : diagramme Entité-Association (ERD).
* `README.md` : documentation du modèle et des choix techniques.

---

## 2. Installation et exécution

* **SGBD utilisé :** MySQL

```bash
# 1. Créer la base KARI_DB et les tables
mysql -u root -p < schema.sql

# 2. Insérer les données dans KARI_DB
mysql -u root -p < seed.sql

# 3. Exécuter les requêtes métier
mysql -u root -p < queries.sql
```

> **Note sur les fichiers actuels :** `schema.sql` et `seed.sql` utilisent tous les deux `KARI_DB`, alors que `queries.sql` utilise `USE KARI_DB2;`. Pense à aligner le nom de base dans `queries.sql` (`USE KARI_DB;`) ou à corriger `schema.sql` / `seed.sql` avant l'exécution complète.

---

## 3. Modélisation (US-01 & US-02)

### 3.1 Tables, colonnes et clés

| Table | Clé primaire (PK) | Colonnes principales | Rôle |
| :--- | :--- | :--- | :--- |
| `CLIENTS` | `TELEPHONE` | `NOM`, `PRENOM`, `EMAIL` (`UNIQUE`), `VILLE`, `DATE_PERMIS`, `SOURCE`, `REMARQUE` | Clients locaux et visiteurs |
| `VEHICULES` | `IMMATRICULATION` | `MARQUE`, `MODELE`, `ANNEE`, `CARBURANT`, `COULEUR`, `PRIX_JOUR_CENTIMES`, `KILOMETRAGE` | Parc automobile (6 véhicules) |
| `RESERVATIONS` | `REF_RESERVATION` | `TELEPHONE_CLIENT` (FK), `IMMATRICULATION` (FK), `PRIX_JOUR_CENTIMES`, `CAUTION_CENTIMES`, `DATE_DEBUT`, `DATE_FIN`, `STATUT`, `NOTE` | Contrats de location (table pivot `CLIENTS` ↔ `VEHICULES`) |
| `PAIEMENTS` | `REF_PAIEMENT` | `REF_RESERVATION` (FK), `DATE_PAIEMENT`, `MONTANT`, `MODE` | Règlements liés aux réservations |
| `ENTRETIENS` | `REF_ENTRETIEN` | `IMMATRICULATION` (FK), `TYPE`, `DATE_PREVUE`, `DATE_REALISEE`, `COUT_CENTIMES`, `DETAIL` | Suivi de maintenance des véhicules |

### 3.2 Relations et cardinalités

| Relation | Cardinalité | Clé étrangère | Comportement actuel dans `schema.sql` |
| :--- | :---: | :--- | :--- |
| `CLIENTS` → `RESERVATIONS` | `1:N` | `RESERVATIONS.TELEPHONE_CLIENT` → `CLIENTS.TELEPHONE` | `ON DELETE CASCADE` |
| `VEHICULES` → `RESERVATIONS` | `1:N` | `RESERVATIONS.IMMATRICULATION` → `VEHICULES.IMMATRICULATION` | `ON DELETE RESTRICT` |
| `RESERVATIONS` → `PAIEMENTS` | `1:N` | `PAIEMENTS.REF_RESERVATION` → `RESERVATIONS.REF_RESERVATION` | `ON DELETE CASCADE` |
| `VEHICULES` → `ENTRETIENS` | `1:N` | `ENTRETIENS.IMMATRICULATION` → `VEHICULES.IMMATRICULATION` | Comportement par défaut MySQL (pas de `ON DELETE` explicite) |

### 3.3 Diagramme ERD

![Diagramme ERD](docs/Kari_db_v2.png)

La relation `N:N` entre `CLIENTS` et `VEHICULES` est portée par `RESERVATIONS`, qui conserve la période (`DATE_DEBUT`, `DATE_FIN`), le statut (`STATUT`), la caution (`CAUTION_CENTIMES`) et le tarif (`PRIX_JOUR_CENTIMES`).

---

## 4. Choix de modélisation (US-01)

1. **Clé naturelle sur `CLIENTS` et `VEHICULES` :** `TELEPHONE` sert de clé primaire pour `CLIENTS` et `IMMATRICULATION` pour `VEHICULES` (avec `EMAIL` en `UNIQUE` sur `CLIENTS`).
2. **Montants en centimes (`INT`) :** `PRIX_JOUR_CENTIMES`, `CAUTION_CENTIMES`, `MONTANT` (dans `PAIEMENTS`) et `COUT_CENTIMES` sont stockés en entiers pour éviter les erreurs de flottants.
3. **Historique de location protégé :** `FK_IMMATRICULATION` utilise `ON DELETE RESTRICT` sur `RESERVATIONS` afin d'empêcher la suppression d'un véhicule déjà réservé.
4. **Contrôle du chevauchement :** La vérification des périodes qui se chevauchent est gérée côté requêtes (`queries.sql`).

---

## 5. Contraintes d'intégrité (`schema.sql` — US-03)

* `VEHICULES` : `CHECK_PRIX` (`PRIX_JOUR_CENTIMES BETWEEN 20000 AND 80000`)
* `RESERVATIONS` : `CHECK_DATE` (`DATE_FIN > DATE_DEBUT`), `CHECK_PRIX_RESERVATION` (`BETWEEN 20000 AND 80000`), `CHECK_CAUTION` (`BETWEEN 0 AND 500000`), `DEFAULT 'EN_ATTENTE'` sur `STATUT`, `CHECK_STATUT` (`IN ('EN_ATTENTE', 'CONFIRMEE', 'EN_COURS', 'TERMINEE', 'ANNULEE')`), `FK_TELEPHONE` (`ON DELETE CASCADE`), `FK_IMMATRICULATION` (`ON DELETE RESTRICT`)
* `PAIEMENTS` : `FK_RESERVATION` (`ON DELETE CASCADE`), `CHECK_POSITVE` (`MONTANT > 0`), `CHECK_MODE` (`IN ('ESPECES', 'CARTE', 'VIREMENT')`)
* `ENTRETIENS` : `FK_VEHICULE`, `CHECK_COUT` (`COUT_CENTIMES >= 0`), `DATE_REALISEE` nullable

> **À corriger dans `schema.sql` avant exécution :** il manque des virgules entre plusieurs `ADD CONSTRAINT` dans `ALTER TABLE RESERVATIONS`, un point-virgule remplace une virgule après `FK_RESERVATION` dans `ALTER TABLE PAIEMENTS`, et les valeurs `CHECK_STATUT` / `CHECK_MODE` sont en majuscules alors que `seed.sql` insère des minuscules (`terminee`, `en_cours`, `especes`, `carte`, `virement`, etc.).

---

## 6. Jeu d'essai (`seed.sql` — US-04)

| Table | Lignes insérées |
| :--- | :---: |
| `CLIENTS` | 10 |
| `VEHICULES` | 6 |
| `ENTRETIENS` | 9 |
| `RESERVATIONS` | 22 |
| `PAIEMENTS` | 18 |

### Tests d'erreur à démontrer

```sql
-- Doublon d'immatriculation (clé primaire / UNIQUE)
INSERT INTO VEHICULES VALUES ("48213-A-6", "Dacia", "Logan", 2021, "diesel", "blanc", 25000, 45200);

-- Suppression d'un véhicule référencé (ON DELETE RESTRICT)
DELETE FROM VEHICULES WHERE IMMATRICULATION = "48213-A-6";
```

---

## 7. Requêtes métier (`queries.sql` — US-05 & US-06)

Le fichier `queries.sql` contient 10 requêtes simples numérotées (`-- 1` à `-- 10`) :

1. Véhicules sans réservation active non annulée couvrant `CURDATE()`
2. Jointure `RESERVATIONS` + `CLIENTS` + `VEHICULES` triée par client et date de début
3. Somme des paiements (`MONTANT`) groupée par mois (`DATE_FORMAT(DATE_PAIEMENT, '%Y-%m')`)
4. Clients sans réservation via `LEFT JOIN` et `WHERE RESERVATIONS.REF_RESERVATION IS NULL`
5. Véhicules dont `PRIX_JOUR_CENTIMES` dépasse la moyenne (`AVG`)
6. Nombre de réservations par `STATUT` (`GROUP BY`)
7. Clients avec plus de 2 réservations (`HAVING NB > 2`)
8. Somme des paiements par véhicule (`LEFT JOIN` sur `RESERVATIONS` et `PAIEMENTS`)
9. Entretiens dont `DATE_PREVUE` est dans les 30 prochains jours
10. Top 3 des immatriculations les plus présentes dans `RESERVATIONS` (`LIMIT 3`)

---

## 8. Captures d'écran

* **ERD :** `[à ajouter]`
* **Exécution `schema.sql` & `seed.sql` :** `[à ajouter]`
* **Tests d'erreur (`UNIQUE` / `FK`) :** `[à ajouter]`
* **Résultats `queries.sql` :** `[à ajouter]`