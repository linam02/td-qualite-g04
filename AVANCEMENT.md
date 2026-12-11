# Avancement du groupe

Groupe : 04

Mettez à jour ce tableau à chaque fin de séance (et dès qu'une story change d'état). Statut : `À faire`, `En cours`, `Fait`, `Bloqué`. La preuve est un chemin du dépôt (notebook, fichier de checks, requête) ou une commande ; pas de preuve, pas de `Fait`.

| Séance | Story | Intitulé | Statut | Preuve (chemin ou commande) | Remarque |
|---|---|---|---|---|---|
| S1 | US-01 | Inventorier les sources | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-01 | 7 tables, 385 262 lignes, toutes avec une clé primaire |
| S1 | US-02 | Alimenter bronze | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-02 | 4 métadonnées par ligne ; 2e ingestion du lot : 0 doublon |
| S1 | US-03 | Porte B : réconcilier source et bronze | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-03 ; `dq.dq_history` (RQ-021, RQ-022) | 0 écart sur 7 tables ; écart volontaire détecté (1 puis 2) |
| S1 | US-04 | Dictionnaire du CIF | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-04 ; `livrables/S1_bronze_profilage.md` section 4 | 10 colonnes de `cif.clients` et 4 de `cif.compte` nommées à partir des mesures |
| S1 | US-06 | Profil de crm.client | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-06 ; `reports/ydata_profiling_client.html` | 6 constats chiffrés (livrable S1, section 3) |
| S1 | US-07 | Motifs code postal, téléphone, pays | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-07 | 1 456 codes postaux FR sans zéro ; 886 téléphones non conformes ; 3 050 pays hors référentiel |
| S1 | US-09 | Trois définitions du client actif | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-09 | 50 508 / 44 116 / 38 049 |
| S2 | US-10 | Règles en tests Great Expectations | Fait | `notebooks/S2_regles_great_expectations.ipynb` cellule US-10 ; `reports/ge/gx/expectations/` | 7 règles du modèle + RQ-007, chaque expectation porte son `rule_id` |
| S2 | US-11 | Lignes en échec | Fait | `notebooks/S2_regles_great_expectations.ipynb` cellule US-11 | Échantillon de 20 lignes ; 3 familles corrigeables, 2 à décider |
| S2 | US-13 | Âge à la date de début du contrat | Fait | `notebooks/S2_regles_great_expectations.ipynb` cellule US-13 | 301 mineurs à la signature contre 157 à la date de référence (décision n° 4) |
| S2 | US-15 | Mesure de référence sur bronze | Fait | `notebooks/S2_regles_great_expectations.ipynb` cellule US-15 ; `dq.dq_history` couche BRONZE | Complétude 88,0 %, dimension la plus faible |
| S3 | US-12 | Checks Soda, une source par couche | Fait | `notebooks/S3_integrite_soda.ipynb` cellule US-12 ; `soda/configuration.yml` ; `soda/checks/*.yml` | Code retour 2 ; chaque contrôle porte l'identifiant de sa règle (décision n° 19) |
| S3 | US-16 | Clés étrangères | Fait | `notebooks/S3_integrite_soda.ipynb` cellule US-16 | 5 relations, conclusion par relation (livrable S3, section 2) |
| S3 | US-17 | Valeur sentinelle | Fait | `notebooks/S3_integrite_soda.ipynb` cellule US-17 ; `soda/checks/bronze/sentinelle_avant.yml` | 40 300 orphelins avant, 300 après (décision n° 6) |
| S3 | US-18 | Statuts de personne | Fait | `notebooks/S3_integrite_soda.ipynb` cellule US-18 | RQ-015 : 479 prospects avec contrat ; RQ-016 : 955 souscripteurs sans contrat (décision n° 7) |
| S3 | US-19 | Période de garantie | Fait | `notebooks/S3_integrite_soda.ipynb` cellule US-19 | 1 200 sinistres hors période, dont 344 couverts par un autre contrat (décision n° 9) |
| S3 | US-14 | Définition unique du client actif | Fait | `notebooks/S3_integrite_soda.ipynb` cellule US-14 ; vue `dq.v_client_actif_bronze` | 38 049 pour les trois directions (décision n° 8) |
| S4 | US-21 | Silver : standardiser | Fait | `notebooks/S4_silver_gold.ipynb` cellules US-21 et US-21, 22 | Pays, code postal, téléphone, identité, `type_personne` (décisions n° 3 et 7 appliquées) ; idempotence prouvée |
| S4 | US-22 | Quarantaine | Fait | `notebooks/S4_silver_gold.ipynb` cellule US-21, 22 ; `dq.rejets` | Silver + rejets = bronze, écart 0 sur 4 tables (RQ-024) ; 510 clients et 1 400 contrats en quarantaine |
| S4 | US-23 | Porte S : re-mesurer sur silver | Fait | `notebooks/S4_silver_gold.ipynb` cellules US-23 et US-23 (suite) | Porte S franchie ; RQ-004, RQ-006, RQ-008 mesurées sur silver (décision n° 17) ; RQ-014 non couverte (décision n° 13) |
| S4 | US-24 | Dédoublonnage | Fait | `notebooks/S4_silver_gold.ipynb` cellule US-24 | Précision et rappel 1,0 sur 200 paires ; seuil 85 (décision n° 10) |
| S4 | US-25 | Golden record | Fait | `notebooks/S4_silver_gold.ipynb` cellule US-25 | 120 588 identités ; Société Meunier : 4 identifiants, un seul CLI (décision n° 11) |
| S4 | US-27 | Gold et client actif unique | Fait | `notebooks/S4_silver_gold.ipynb` cellules US-27 et US-27 (suite) ; vue `gold.v_client_actif` | 0 orphelin ; porte G franchie ; 36 052 clients actifs (décisions n° 14 et 15) |
| S4 | US-28 | Traçabilité de trois données | Fait | `notebooks/S4_silver_gold.ipynb` cellule US-28 | Société Meunier, un code postal restauré, une adresse de sinistre, du gold à la source |
| S5 | US-29 | Historique des mesures | Fait | `notebooks/S5_certificat_publication.ipynb` cellule US-29 ; vue `dq.v_derniere_mesure` | 24 règles mesurées à la couche de leur porte ; seule RQ-014 reste sans mesure sur silver |
| S5 | US-30 | Courbes d'évolution | Fait | `notebooks/S5_certificat_publication.ipynb` cellules US-30 et US-30 (suite) ; `reports/courbe_qualite.png` | Courbe plate démontrée : 31 mesures relancées, 0 taux modifié |
| S5 | US-31 | Certificat de qualité | Fait | `notebooks/S5_certificat_publication.ipynb` cellule US-31 ; `livrables/certificat_qualite.txt` | GO, 36/36 ; lot dégradé L-TEST : NO_GO, 35/36 (décision n° 12) |
| S5 | US-32 | Publication vers le CRM | Fait | `notebooks/S5_certificat_publication.ipynb` cellules US-32 et US-32 (suite) | 3 refus, publication, RQ-025 à 0 écart ; chargement tout-ou-rien démontré par une panne simulée |
| S5 | US-34 | Catalogue, propriétaires, lineage | Fait | `notebooks/S5_certificat_publication.ipynb` cellule US-34 ; `catalogue/catalog.json` | 30 tables ; Owner = Steward pour 26 tables (décision n° 16) |
| S5 | US-35 | Dossier go/no-go | Fait | `notebooks/S5_certificat_publication.ipynb` cellule US-35 ; `livrables/DOSSIER_GO_NOGO.md` | GO sous conditions, signé par le Data Owner (Lina Merazga) |

Stories d'extension (facultatives) : US-05, US-08, US-20, US-26, US-33. Ajoutez une ligne si vous les traitez.

| Séance | Story | Intitulé | Statut | Preuve (chemin ou commande) | Remarque |
|---|---|---|---|---|---|
| S1 | US-05 | Recouvrement CIF / CRM | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-05 | 11 625 personnes du CIF retrouvées dans le CRM ; téléphone différent pour 2 694 |
| S1 | US-08 | Seuils d'alerte sur les clés | Fait | `notebooks/S1_bronze_profilage.ipynb` cellule US-08 | 0 doublon sur les 3 clés ; un doublon ajouté déclenche l'ALERTE |
| S3 | US-20 | Dépendance code postal / commune | Fait | `notebooks/S3_integrite_soda.ipynb` cellule US-20 | 682 couples absents du référentiel sur bronze (0,71 %) ; RQ-006 mesurée ensuite sur silver |
| S4 | US-26 | Adresses de sinistre et BAN | Fait | `notebooks/S4_silver_gold.ipynb` cellule US-26 | 11,87 % puis 7,96 % d'adresses non reconnues ; cible de 2 % hors d'atteinte avec la BAN seule |
| S5 | US-33 | Planifier la chaîne quotidienne | Fait | `notebooks/S5_certificat_publication.ipynb` cellule US-33 | Portes B, S, G ouvertes ; une porte fermée bloque la suite |
