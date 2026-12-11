# S5 · Certifier, publier vers le CRM, gouverner

Groupe : g04  ·  Date : 14/11/2026  ·  Rédacteur : Fatine Mourid  ·  Étiquette : `seance-5`

Un constat = un chiffre mesuré (règle, couche) + la preuve qui le reproduit + ce que cela change. Voir `README.md`.

**Preuve commune** : `notebooks/S5_certificat_publication.ipynb` (relançable de bout en bout, après S1 à S4), lot `L-2026-10-01`. Rôles en S5 : Data Owner = Lina Merazga ; Data Steward = LE Thi Quynh ; Ingénieurs qualité = Amadou Macka Diallo et Lyse Ndifo ; Rédacteur = Fatine Mourid. Les chiffres du dossier sont recalculés par la cellule US-35 et exportés dans `reports/go_nogo_*.csv`, régénérés à chaque exécution et non versionnés (le dépôt interdit les CSV hors de `livrables/`).

## 1. Historique des mesures (US-29, US-30)

Une ligne par règle mesurée ; laissez vide la couche où la règle ne s'applique pas, et dites pourquoi. Quand une règle porte sur plusieurs tables, le taux affiché est le pire de la couche.

| Règle | Dimension | Taux bronze | Taux silver | Taux gold | Évolution (monte, stable, descend) | Explication |
|---|---|---|---|---|---|---|
| RQ-001 date de fin > début | Cohérence | 99,200 | 100,000 | 100,000 | monte | 800 contrats incohérents en quarantaine (porte S) |
| RQ-002 souscripteur majeur | Validité métier | 99,699 | 99,701 | 100,000 | monte | 295 contrats de mineurs écartés à la porte G |
| RQ-003 téléphone renseigné | Complétude | 87,998 | 88,049 | 89,945 | monte, mais reste sous 98 % | Un téléphone absent ne se corrige pas par traitement. En gold, la règle porte sur les clients ACTIF et INACTIF (46 711) ; la hausse vient du dédoublonnage, un CLI gardant le téléphone de l'un de ses identifiants |
| RQ-004 format du téléphone | Validité format | - | 99,277 | - | - | Avertissement de la porte S, mesuré sur silver, la couche de sa porte : en bronze, les formats ne sont pas encore uniformisés |
| RQ-005 code postal FR | Validité format | 98,474 | 100,000 | 100,000 | monte | Zéro initial restauré sur 1 456 codes |
| RQ-006 couple code postal / commune | Exactitude | - | 99,492 | - | - | Avertissement de la porte S, mesuré sur silver après restauration du zéro initial ; 698 couples absents du référentiel |
| RQ-007 pays dans le référentiel | Intégrité référentielle | 96,950 | 100,000 | 100,000 | monte | 2 600 variantes ramenées à `FR`, 450 lignes en quarantaine |
| RQ-008 format de l'e-mail | Validité format | - | 98,778 | - | - | Avertissement de la porte S, mesuré sur silver : 1 239 e-mails invalides, de justesse au-dessus du seuil |
| RQ-009 type de personne | Validité domaine | 99,800 | 100,000 | - | monte | 140 valeurs corrigées, 60 `client` en quarantaine ; gold ne garde pas `type_personne` (remplacé par `statut_client`) |
| RQ-010 durée de garantie | Validité domaine | 99,400 | 100,000 | 100,000 | monte | 600 durées hors catalogue en quarantaine |
| RQ-011 type de contrat connu | Intégrité référentielle | 99,800 | 99,798 | 100,000 | descend puis monte | Dénominateur réduit en silver ; 199 contrats écartés à la porte G |
| RQ-012 souscripteur existant | Intégrité référentielle | 99,000 | 98,518 | 100,000 | descend puis monte | Effet domino : les 510 clients en quarantaine laissent des contrats orphelins ; 1 461 contrats écartés à la porte G |
| RQ-013 assuré existant | Intégrité référentielle | 99,700 | 99,397 | 100,000 | descend puis monte | Même effet domino ; 595 contrats écartés à la porte G |
| RQ-015 prospect sans contrat | Cohérence de statut | 99,521 | 100,000 | 100,000 | monte | Décision n° 7 : 478 prospects titulaires d'un contrat deviennent souscripteurs en silver |
| RQ-016 souscripteur avec contrat | Cohérence de statut | 98,086 | 97,646 | 100,000 | descend puis monte | Contrats en quarantaine : des souscripteurs perdent leur seul contrat ; en gold, le statut ACTIF ou INACTIF n'est donné qu'à un client titulaire d'un contrat certifié |
| RQ-017 sinistre dans la garantie | Cohérence inter-tables | 98,800 | 98,800 | 100,000 | stable puis monte | 3 283 sinistres écartés à la porte G |
| RQ-018 client actif CD-001 | Cohérence de définition | - | - | 100,000 | - | Ne s'applique qu'à gold, où le statut ACTIF est calculé |
| RQ-019 un seul CLI par personne | Unicité | - | - | 100,000 | - | Ne s'applique qu'à gold (golden record) |
| RQ-020 clés uniques | Unicité | 100,000 | 100,000 | 100,000 | stable | Aucune clé nulle ni en double à aucune couche |
| RQ-021 réconciliation source-bronze | Complétude, intégrité | 100,000 | - | - | - | Règle de la porte B, mesurée sur bronze seulement |
| RQ-022 métadonnées bronze | Traçabilité | 100,000 | - | - | - | Règle de la porte B |
| RQ-023 lien vers la ligne d'origine | Traçabilité | - | 100,000 | 100,000 | stable | Chaque ligne silver et gold garde son `bronze_row_id` |
| RQ-024 silver + rejets = bronze | Complétude | - | 100,000 | - | - | Règle de la porte S |
| RQ-025 gold = CRM cible | Intégrité | - | - | - | - | Mesurée sur la couche CRM : 100 % sur les trois tables (section 3) |

Une seule règle n'a aucune mesure à la couche de sa porte : RQ-014 (adresse de sinistre reconnue dans la BAN, bloquante, porte S). Elle est mesurée sur bronze par Soda en S3 (12,1 % d'adresses non reconnues) et argumentée en S4 (7,96 % après correction), mais elle n'entre pas dans le certificat (section 2, décision n° 13).

Courbes (chemin des images) : `reports/courbe_qualite.png` (une courbe par dimension, bronze, silver puis gold, avec la ligne du seuil de 98 %).

Lecture de la courbe pour un non-technicien : la qualité monte à chaque étape. Sur les données brutes, plusieurs familles de contrôles sont imparfaites (cohérence 99,2 %, intégrité 98,9 %, format 98,5 %, complétude 88,0 %) ; après nettoyage et consolidation, toutes atteignent 100 %, sauf la complétude du téléphone, qui reste à 89,9 % parce qu'un numéro manquant ne s'invente pas : il faut le demander aux clients.

Toute règle qui descend d'une couche à l'autre : cause (filtre mal posé, conversion, effet de la quarantaine) et preuve :
- RQ-011, 012, 013 et 016 descendent de bronze à silver : c'est l'effet de la quarantaine. Retirer 510 clients et 1 400 contrats en silver rend orphelins des contrats ou des souscripteurs jusque-là reliés. La porte G écarte ensuite ces contrats, et les quatre règles remontent à 100 % sur gold (preuve : cellule US-29, vue `dq.v_derniere_mesure` ; `livrables/S4_silver_gold.md`, sections 2 et 4).
- La courbe « Complétude » semble descendre de silver (97,61 %) à gold (89,95 %). Ce n'est pas une dégradation : la dimension ne regroupe pas les mêmes règles selon la couche. En silver, elle fait la moyenne de RQ-003 (88,0 %) et de RQ-024 (100 % sur quatre tables) ; en gold, seule RQ-003 est mesurée (89,9 %). Règle par règle, RQ-003 monte : 88,0 %, puis 88,0 %, puis 89,9 %.

Courbe « plate tant que rien ne change » : démontrée (cellule « US-30 (suite) »). Les mesures Great Expectations de bronze sont relancées sans rien modifier : 31 mesures comparées, 0 taux modifié. Une courbe qui bouge sans changement de données signalerait un contrôle instable.

## 2. Certificat de qualité (US-31)

| Élément | Valeur |
|---|---|
| Numéro du certificat | CERT-L-2026-10-01 |
| Lot | L-2026-10-01 |
| Décision (GO ou NO_GO) | GO |
| Règles bloquantes testées | 36 mesures (règles bloquantes des portes B, S et G, une mesure par table, chacune sur la couche de sa porte) |
| Règles bloquantes conformes | 36 sur 36 |
| Écarts connus (avertissements) | RQ-003 sur gold : 89,945 % pour un seuil de 98 % (4 697 clients sans téléphone). RQ-016 est sous son seuil sur silver (97,646 %) mais à 100 % sur gold, la couche de sa porte |
| Empreinte du gold | `3dfc39014edff704b6cbe6020d1ab6e4b2fd226db7c98ae7ee26eb868acaa161` (SHA-256) |
| Signataire (rôle) | Data Owner Lina Merazga ; émis le 11/12/2026 à 11:48 ; ligne exportée : `livrables/certificat_qualite.txt` |

Requête de décision (chemin) : `notebooks/S5_certificat_publication.ipynb`, cellule US-31, requête `DECISION` : GO si aucune règle BLOQUANTE des portes B, S et G n'est sous son seuil, chaque règle étant lue sur la couche de sa porte (B : bronze, S : silver, G : gold).

Épreuve du NO_GO : lot volontairement dégradé (comment), décision obtenue, preuve : les mesures du lot ont été copiées sous l'identifiant `L-TEST`, en fixant 10 échecs sur RQ-012 (souscripteur absent) dans `gold.contrat_certifie`, sans toucher au lot réel. Décision obtenue : NO_GO, 35 règles conformes sur 36, commentaire « Règles en échec : RQ-012 (contrat_certifie) ». Le lot `L-TEST` est supprimé à la fin de la cellule US-32. Preuve : cellule US-31.

Règles bloquantes non mesurées par votre pipeline et donc non couvertes par le certificat : RQ-014 (adresse de sinistre reconnue dans la BAN, porte S) seulement. Le GO ne garantit donc pas la qualité des adresses de sinistre : c'est une condition du dossier go/no-go. Tous les avertissements sont désormais mesurés à la couche de leur porte : RQ-004, RQ-006 et RQ-008 sur silver, RQ-016 sur gold.

## 3. Publication vers le CRM (US-32)

Script (chemin) : `notebooks/S5_certificat_publication.ipynb`, cellule US-32, fonction `publier`.

| Scénario | Message obtenu | Chargement effectué ? | Preuve |
|---|---|---|---|
| Sans certificat | « REFUS : aucun certificat de qualité » | Non | `publier("CERT-INEXISTANT")` |
| Certificat NO_GO | « REFUS : décision NO_GO sur CERT-L-TEST » | Non | `publier("CERT-L-TEST")` |
| Gold modifié après émission du certificat | « REFUS : le gold a changé depuis l'émission du certificat » | Non | Téléphone d'une ligne de `gold.client_unique` remplacé par `0000000000`, puis restauré (bloc `try/finally`) |
| Certificat GO et gold intact | « PUBLIÉ : CERT-L-2026-10-01 » | Oui | `publier("CERT-L-2026-10-01")` ; republication idempotente : même résultat |

Réconciliation après chargement (RQ-025) :

| Table | Lignes gold | Lignes CRM cible | Somme de contrôle gold | Somme de contrôle CRM cible | Écart |
|---|---|---|---|---|---|
| client | 120 588 | 120 588 | égale (SUM(CRC32) calculée, non affichée par le notebook) | égale | 0 |
| contrat | 96 059 | 96 059 | égale | égale | 0 |
| sinistre | 96 717 | 96 717 | égale | égale | 0 |

RQ-025 à 100 % sur les trois tables, couche CRM, dans `dq.dq_history` (un écart de comptage ou de somme de contrôle aurait compté comme échec).

Le chargement est-il tout-ou-rien ? Comment l'avez-vous vérifié : oui. Les trois tables sont vidées et rechargées dans une seule transaction (`with eng().begin()`). La cellule « US-32 (suite) » rejoue ce chargement et simule une panne après la première table : la transaction est annulée et le CRM cible garde exactement ses comptages d'avant (120 588 clients, 96 059 contrats, 96 717 sinistres), alors que la table client avait déjà été vidée dans la transaction.

## 3 bis. Gouvernance (US-34)

Fiche de catalogue de `gold.client_unique` (chemin) : `catalogue/catalog.json`, entrée `"name": "gold.client_unique"`. Le catalogue documente 30 tables (sources cif et crm, bronze, silver, gold, dq), avec leurs colonnes, leur propriétaire, leur steward, le glossaire et le lineage. Il est généré par `notebooks/S5_certificat_publication.ipynb`, cellule US-34.

Définition de la table : référentiel unique des personnes d'AssurConnect ; une ligne par client réel (CLI), obtenue par dédoublonnage des clients CRM et CIF (139 490 identifiants source réunis en 120 588 clients, 11 colonnes), avec son golden record et son statut (ACTIF selon la fiche CD-001, INACTIF, ASSURE, PROSPECT).

| Élément | Valeur |
|---|---|
| Propriétaire (Data Owner) | Claire Dumontier, Directrice Risques, Data Owner du domaine « client » |
| Steward (Data Steward) | Yanis Belkacem, responsable qualité des données |
| Définition de « client actif » rattachée à la fiche | Contrat en cours ET à jour de cotisation sur 3 mois glissants (fiche CD-001, validée le 01/04/2026 par Claire Dumontier), publiée par une seule vue `gold.v_client_actif` : 36 052 clients actifs |
| Règles RQ rattachées à la table | 8 règles mesurées sur gold : RQ-003 (téléphone renseigné, avertissement : 89,9 % pour 98 %), RQ-005 (code postal FR, 100 %), RQ-007 (pays ISO, 100 %), RQ-015 (prospect sans contrat, 100 %), RQ-016 (souscripteur avec contrat, 100 %), RQ-018 (client actif CD-001, 100 %), RQ-019 (un seul CLI par personne, 100 %), RQ-020 (clé unique, 100 %) |

Lineage de `gold.client_unique` jusqu'aux sources :

    gold.client_unique  <- silver.client         [dédoublonnage, porte G, RQ-019]
      silver.client     <- bronze.crm_client     [standardisation et quarantaine, porte S]
        bronze.crm_client  <- crm.client         [ingestion, porte B, RQ-021]
      silver.client     <- bronze.cif_clients    [standardisation et quarantaine, porte S]
        bronze.cif_clients <- cif.clients        [ingestion, porte B, RQ-021]
    en aval : gold.client_unique -> crm_cible.client   [publication sous certificat CERT-L-2026-10-01, RQ-025 : 120 588 lignes, 0 écart]

La correspondance ligne à ligne (CLI vers identifiant source, ligne silver, ligne bronze et lot) est portée par `gold.xref_identifiants` (139 490 lignes). Exemple : la Société Meunier (CLI-008426) remonte vers ses 4 identifiants source K471226 (CIF), A-4471, H-9012 et S-2208 (CRM), lot L-2026-10-01 (US-28).

Limites de gouvernance observées dans le catalogue :
- **Owner et Steward confondus** : pour 26 tables sur 30, la même personne (Yanis Belkacem) est Data Owner et Data Steward. Or, selon le cours, le Data Owner décide et rend des comptes, tandis que le Data Steward applique et escalade ; un même rôle ne peut pas valider ce qu'il applique. Un Data Owner métier doit être nommé pour les domaines contrat et sinistre (par exemple la direction des Sinistres).
- **Domaine « client » incohérent** : l'Owner est attribué automatiquement aux tables dont le nom finit par « client ». Les tables CIF `cif.clients` et `bronze.cif_clients` (finales en « clients ») ne sont donc pas rattachées à Claire Dumontier, alors qu'elles alimentent `gold.client_unique`. La propriété d'un domaine doit être déclarée, pas déduite du nom des tables (décision n° 16).

## 4. Décisions de la séance

Reportez dans `JOURNAL_DECISIONS.md` chaque seuil, sévérité ou règle de survie arrêté, avec son rôle. Nombre de décisions ajoutées en S5 : 3 (n° 12 : signature du certificat CERT-L-2026-10-01 et recommandation GO sous conditions ; n° 13 : acceptation des écarts connus RQ-003 et RQ-014 ; n° 16 : propriété du domaine client dans le catalogue), par le Data Owner Lina Merazga. Décisions de la finalisation de décembre : n° 17 à 19 (mesure des avertissements RQ-004, RQ-006, RQ-008 sur silver et RQ-016 sur gold, nommage des contrôles Soda).

## 5. Critères de fin

- [x] Un lot volontairement dégradé produit un NO_GO, le lot nominal un GO. (L-TEST : NO_GO, 35/36 ; L-2026-10-01 : GO, 36/36)
- [x] La publication refuse sans certificat, avec une décision NO_GO, et quand le gold a changé. (trois refus, section 3)
- [x] Après un chargement réussi, comptage et somme de contrôle sont égaux entre gold et CRM cible. (RQ-025 à 100 % sur trois tables)
- [x] Chaque décision de seuil ou de sévérité est attribuée à un rôle. (journal, décisions 1 à 19)

## 6. Difficultés, écarts avec l'attendu, reprise

Difficultés rencontrées et temps perdu : fusion de `main` dans la branche personnelle par l'éditeur Vim de Git (message de fusion à valider, Échap puis `:wq`) ; temps perdu non mesuré précisément.

Écarts avec l'attendu : RQ-014, règle bloquante, n'est pas mesurée sur silver et n'est donc pas couverte par le certificat (décision n° 13). Les autres écarts de novembre sont corrigés lors de la finalisation : la courbe plate est démontrée, les avertissements RQ-004, RQ-006, RQ-008 et RQ-016 sont mesurés, et les décisions n° 3 et 7 sont appliquées par le code de silver.

Point de reprise utilisé (oui / non, lequel) : non.

Ce que nous ferions autrement : enrichir le référentiel d'adresses (BAN complète) pour pouvoir mesurer RQ-014 sur silver et la faire entrer dans le certificat ; inscrire chaque décision au journal pendant la séance plutôt qu'après.