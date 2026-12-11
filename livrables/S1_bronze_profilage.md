# S1 · Stack Docker, profilage, construction de bronze

Groupe : `04`  ·  Date : 14/10/2026  ·  Rédacteur : Fatine Mourid  ·  Étiquette : `seance-1`

Rappel : un constat = un chiffre mesuré (règle, couche) + la preuve qui le reproduit + ce que cela change. Voir `README.md`.

**Preuve commune** : `notebooks/S1_bronze_profilage.ipynb`, exécuté de bout en bout sur le lot `L-2026-10-01` (date de référence 01/10/2026). Chaque section renvoie à la cellule qui produit ses chiffres.

## 1. Inventaire des sources (US-01)

| Source | Table | Lignes | Clé primaire | Observation chiffrée |
|---|---|---|---|---|
| crm | client | 100 000 | client_id | 13 colonnes ; 4 277 noms nuls, qui sont exactement les 4 277 personnes morales (raison sociale renseignée) ; 19 365 e-mails nuls |
| crm | contrat | 100 000 | contrat_id | 9 colonnes ; 40 000 contrats ont `assure_id = '0'` (valeur sentinelle, voir S3) ; 7 460 dates de dernière cotisation nulles |
| crm | sinistre | 100 000 | sinistre_id | 10 colonnes ; 4 canaux de saisie, dont la ressaisie manuelle (30 000 sinistres) |
| crm | type_contrat | 12 | code_type | Référentiel de 12 types de contrat (libellé et branche) |
| cif | clients | 40 000 | column0 | 10 colonnes anonymes `column0` à `column9` ; 645 dates de naissance nulles, 18 872 e-mails nuls |
| cif | compte | 45 000 | column0 | 4 colonnes anonymes ; 40 000 clients distincts en `column1`, dont 4 692 ont plusieurs comptes |
| cif | pays | 250 | code_pays | Référentiel ISO de 250 pays (code à deux lettres et nom) |

Total : 385 262 lignes dans 7 tables, toutes avec une clé primaire déclarée (« Tables sans clé primaire : [] »).

Preuve (notebook, requête) : `notebooks/S1_bronze_profilage.ipynb`, cellule US-01 (inventaire et types) ; cellules US-04 et US-06 pour les observations.

## 2. Bronze et porte B (US-02, US-03)

Méthode d'ingestion en trois lignes (lecture, conversion, métadonnées, relance du lot) : chaque table source est lue avec le compte `reader`, en lecture seule, et copiée en texte sans aucune correction (`coerce_float=False` : un montant 184.10 ne devient pas 184.1). Quatre métadonnées sont ajoutées à chaque ligne : `_batch_id`, `_source_system`, `_ingested_at` et `_row_hash`, l'empreinte de la ligne calculée avant les métadonnées. Pour relancer un lot, ses lignes sont d'abord supprimées puis réinsérées dans la même transaction : relancer donne le même résultat, sans doublon.

Réconciliation RQ-021 (comptage) et RQ-022 (somme de contrôle), pour le lot mesuré :

| Table bronze | Lignes source | Lignes bronze | Écart de comptage | Écart de somme de contrôle |
|---|---|---|---|---|
| crm_client | 100 000 | 100 000 | 0 | 0 |
| crm_contrat | 100 000 | 100 000 | 0 | 0 |
| crm_sinistre | 100 000 | 100 000 | 0 | 0 |
| crm_type_contrat | 12 | 12 | 0 | 0 |
| cif_clients | 40 000 | 40 000 | 0 | 0 |
| cif_compte | 45 000 | 45 000 | 0 | 0 |
| cif_pays | 250 | 250 | 0 | 0 |

La porte B passe : 0 écart sur les 7 tables, RQ-021 et RQ-022 à 100 %, écrites dans `dq.dq_history`, couche BRONZE.

Épreuves de la porte (à documenter, avec la preuve de chacune) :

| Épreuve | Résultat obtenu | Preuve |
|---|---|---|
| Relance du même lot : doublons créés | Aucun. Après une 2e ingestion, chaque table bronze a toujours le même nombre de lignes que sa source, un seul lot et 0 doublon de `client_id`. | `notebooks/S1_bronze_profilage.ipynb`, cellule US-02 |
| Écart introduit volontairement sur une copie : la porte échoue-t-elle ? | Oui. En modifiant une seule ville sur une copie de `crm_client`, on garde 100 000 lignes mais la somme de contrôle change (1 écart). En supprimant ensuite une ligne, on passe à 99 999 lignes (2 écarts). Compter les lignes ne suffit pas : la somme de contrôle repère une valeur modifiée. | `notebooks/S1_bronze_profilage.ipynb`, cellule US-03 |
| Un problème de conversion rencontré (décimales, NULL, accents) et sa correction | Les montants sont en DECIMAL dans la source. Lus comme des nombres, « 184.10 » deviendrait « 184.1 » et la somme de contrôle ne correspondrait plus. Ils sont donc lus en texte (`coerce_float=False`), ce qui donne 0 écart. Les NULL sont conservés tels quels (pas de chaîne « None »). | `notebooks/S1_bronze_profilage.ipynb`, cellule US-02, fonction `ingerer` |

## 3. Profil de crm.client (US-06, US-07)

Au moins cinq constats chiffrés.

| N° | Colonne | Indicateur (nulls, vides, distincts, motif…) | Valeur mesurée | Ce que cela change pour la qualité |
|---|---|---|---|---|
| 1 | client_id | distincts, nuls | 100 000 distincts, 0 nul | La clé est fiable : on peut s'appuyer dessus pour relier les tables (RQ-020). |
| 2 | type_personne | valeurs hors domaine (prospect, souscripteur, assure) | 200 lignes : `client` 60, `Souscripteur` 50, `assuré` 40, `SOUSCRIPTEUR` 30, `prosp.` 20 | Des fautes de casse, d'accent ou d'abréviation, corrigeables en silver ; `client` ne correspond à aucun rôle et doit être arbitré (RQ-009). |
| 3 | nom / raison_sociale | nuls | 4 277 noms nuls, qui sont exactement les 4 277 lignes avec une raison sociale (et sans date de naissance) ; 0 ligne sans l'un ni l'autre | Ce ne sont pas des erreurs mais des entreprises : le contrôle doit porter sur « nom ou raison sociale ». |
| 4 | telephone | nuls, vides, blancs | 5 999 nuls + 2 000 vides + 2 000 blancs = 9 999 (10 %) | Trois formes d'absence : un simple test IS NULL n'en verrait que 5 999 (RQ-003). |
| 5 | date_naissance | âge au 01/10/2026 | 10 479 mineurs, dont 10 301 assurés, mais 156 `souscripteur` (162 en comptant les variantes `Souscripteur` et `SOUSCRIPTEUR`) | Un enfant peut être assuré, mais pas signer un contrat : ces souscripteurs mineurs sont à vérifier en S2 (RQ-002). |
| 6 | pays | valeurs distinctes | 18 valeurs pour un même pays parfois : `FR` 95 437, `France` 1 200, `F` 600, `fr` 400, `Frnace` 400, vide 400 | Un filtre `pays = 'FR'` oublierait 2 600 clients français (RQ-007). |

Le rapport YData-Profiling signale sans requête les nuls du nom, de la raison sociale et de l'e-mail, ainsi que le nombre de valeurs distinctes du pays. Il ne signale pas le zéro initial perdu du code postal : un code `1000` est un texte valide pour lui. C'est la recherche de motifs qui le révèle.

Motifs (conformes / non conformes) :

| Attribut | Motif testé | Lignes conformes | Lignes non conformes | Exemple de valeur non conforme |
|---|---|---|---|---|
| Code postal | 5 chiffres `[0-9]{5}`, adresses en France | 93 981 sur 95 437 | 1 456 (1,526 %) | `1000` (Bourg-en-Bresse, zéro initial perdu) |
| Téléphone | français `0X`, `+33` ou `0033`, avec ou sans séparateurs, ou étranger `+indicatif` | 89 115 sur 90 001 renseignés | 886 (0,98 %) | `044915574` (9 chiffres), `3379O165647` (lettre O au lieu de 0) |
| Pays | code présent dans le référentiel `silver.ref_pays` | 96 950 sur 100 000 | 3 050 | `Frnace` |

Seuls 66 470 téléphones renseignés sur 90 001 (73,9 %) sont déjà au format canonique `0XXXXXXXXX` : les autres sont justes mais écrits autrement (espaces, points, tirets, `+33`) et seront uniformisés en silver.

Preuve (notebook, requête) : `notebooks/S1_bronze_profilage.ipynb`, cellules US-06 et US-07 ; rapport `reports/ydata_profiling_client.html`.

## 4. Dictionnaire du CIF (US-04)

| Colonne d'origine | Nom proposé | Type | Justification chiffrée (comment l'avez-vous déduit ?) |
|---|---|---|---|
| column0 | id_client | VARCHAR(7) | 40 000 valeurs distinctes sur 40 000, 0 nulle, motif unique `A999999` (ex. K186124) : c'est la clé |
| column1 | nom | VARCHAR(120) | 0 nulle, 731 valeurs distinctes, lettres en majuscules (ex. GAILLARD, RIVIERE) ; contient aussi les raisons sociales (`SOCIETE MEUNIER S.A.R.L.`) |
| column2 | prenom | VARCHAR(80) | 645 nulles (les personnes morales), 180 valeurs distinctes (ex. Nathalie, Samira) |
| column3 | date_naissance | DATE (format `JJ/MM/AAAA` à convertir) | motif unique `99/99/9999`, 645 nulles, les mêmes lignes que `column2` |
| column4 | adresse | VARCHAR(120) | 9 811 valeurs distinctes, motif « numéro + voie » (ex. 49 AVENUE DE LA LIBÉRATION) |
| column5 | code_postal | VARCHAR(10), jamais un entier | motif dominant `99999`, longueurs de 4 à 8 (codes étrangers), zéro initial à conserver (ex. 06000) |
| column6 | ville | VARCHAR(80) | 172 valeurs distinctes, en majuscules (ex. THONON-LES-BAINS) |
| column7 | code_pays | CHAR(2) | 9 valeurs distinctes de deux lettres, toutes présentes dans `cif.pays` (ex. FR) |
| column8 | telephone | VARCHAR(25) | motif `9999999999` (10 chiffres), 6 324 nulles (15,8 %) |
| column9 | email | VARCHAR(120) | toutes les valeurs contiennent un « @ » ; 18 872 nulles (47,2 %) |

Pour `cif.compte`, la même méthode donne : `column0` numéro de compte (45 000 valeurs distinctes, motif `CPT0000000`), `column1` identifiant client (100 % des valeurs retrouvées dans `cif.clients.column0` : c'est une clé étrangère), `column2` date d'ouverture (motif `9999-99-99`), `column3` statut du compte (deux valeurs : `O` 39 611, `F` 5 389, ouvert ou fermé).

Preuve : `notebooks/S1_bronze_profilage.ipynb`, cellule US-04 (nuls, distincts, longueurs, motif dominant et exemples par colonne).

## 5. Trois définitions du « client actif » (US-09)

| Direction | Définition utilisée | Nombre de clients | Écart avec la définition de la fiche CD-001 |
|---|---|---|---|
| Commerciale | au moins un contrat | 50 508 | +12 459 |
| Sinistres | au moins un contrat en cours au 01/10/2026 | 44 116 | +6 067 |
| Risques | contrat en cours au 01/10/2026 ET cotisation depuis le 01/07/2026 (fiche CD-001) | 38 049 | 0 |

Conséquence pour la gouvernance, en trois phrases : un même mot, « client actif », donne trois chiffres différents, avec jusqu'à 12 459 clients d'écart. Tant que chaque direction garde sa propre requête, les tableaux de bord se contredisent et aucun chiffre n'est opposable. Il faut une seule définition, celle de la fiche CD-001, validée par le Data Owner et publiée par une seule vue que les trois directions interrogent (fait en S3 puis en S4, voir `gold.v_client_actif`).

Preuve : `notebooks/S1_bronze_profilage.ipynb`, cellule US-09.

## 6. Critères de fin (cochez, avec la preuve si elle n'est pas dans une section ci-dessus)

- [x] Les sept tables bronze existent et chaque ligne porte ses quatre métadonnées. (RQ-022 à 100 % sur les 7 tables, section 2)
- [x] La porte B ne montre aucun écart de comptage ni de somme de contrôle. (RQ-021 à 100 %, section 2)
- [x] Relancer l'ingestion du même lot ne crée aucun doublon. (2e ingestion : mêmes comptages, un seul lot, 0 doublon, cellule US-02)
- [x] Un écart introduit volontairement fait échouer la porte. (1 ville modifiée : 1 écart ; 1 ligne supprimée : 2 écarts, cellule US-03)
- [x] RQ-021 est écrite dans `dq.dq_history` (couche BRONZE). (cellule US-03, 7 mesures RQ-021 et 7 mesures RQ-022)

## Annexe · Extensions de S1 (US-05, US-08, Should)

- US-05, recouvrement CIF / CRM : 11 625 personnes du CIF sont retrouvées dans le CRM (11 930 lignes CRM concernées). Les attributs divergent souvent : téléphone différent pour 2 694 d'entre elles, e-mail différent pour 253, code postal différent pour 176, pays différent pour 330. Une règle de survie par attribut est donc nécessaire en S4. Preuve : cellule US-05.
- US-08, seuils d'alerte sur les clés : 0 doublon et 0 nul sur `client_id`, `contrat_id` et `sinistre_id`. Sur une copie avec un doublon ajouté, le contrôle passe en ALERTE (100 001 lignes, 1 doublon). Preuve : cellule US-08.

## 7. Difficultés, écarts avec l'attendu, reprise

Difficultés rencontrées et temps perdu : prise en main de Docker, de MariaDB et du noyau Jupyter du conteneur depuis VS Code (nom d'hôte `mariadb` inconnu hors du conteneur, jeton d'accès, chemin des scripts ; temps perdu non mesuré) ; identification des dix colonnes anonymes de `cif.clients`, qui demande de mesurer avant de nommer ; lecture des formats de téléphone, de code postal et de pays.

Point de reprise utilisé (oui / non, lequel) : non.

Ce que nous ferions autrement : travailler dès le début dans le conteneur Jupyter plutôt qu'avec le Python de Windows ; documenter la règle de nommage du CIF au fur et à mesure des mesures ; fusionner les branches de chacun dans `main` avant la fin de la séance, pour éviter d'avoir plusieurs versions du même livrable.
