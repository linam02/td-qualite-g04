# S4 · PySpark : construire silver puis gold

Groupe : g04  ·  Date : 13/11/2026  ·  Rédacteurs : Amadou Macka Diallo, LE Thi Quynh  ·  Étiquette : `seance-4`

Un constat = un chiffre mesuré (règle, couche) + la preuve qui le reproduit + ce que cela change. Voir `README.md`.

**Preuve commune** : `notebooks/S4_silver_gold.ipynb` (relançable de bout en bout), lot `L-2026-10-01`. Rôles en S4 : Data Owner = Lyse Ndifo ; Data Steward = Fatine Mourid ; Ingénieur qualité = Lina Merazga ; Rédacteurs = Amadou Macka Diallo et LE Thi Quynh. Les décisions n° 3 (correction de `type_personne`) et n° 7 (prospect titulaire d'un contrat devenu souscripteur) sont appliquées par le code de silver depuis la finalisation de décembre : les chiffres ci-dessous en tiennent compte.

## 1. Silver et quarantaine (US-21, US-22)

Scripts ou notebooks (chemins) : `notebooks/S4_silver_gold.ipynb`, cellule US-21 (fonctions de standardisation PySpark `maj`, `identite`, `adresse`, `telephone`, `pays`, `courriel`, `type_personne`) et cellule US-21, 22 (fonction idempotente `construire_silver`) ; tables `silver.client`, `silver.contrat`, `silver.sinistre`, `silver.type_contrat` ; quarantaine `dq.rejets` (porte S).

Traitements appliqués (pays, code postal, identité, autres), avec le nombre de lignes touchées par chacun :

| Traitement | Table | Lignes modifiées | Garde-fou (ce que le traitement ne doit pas faire) |
|---|---|---|---|
| Pays : `France`, `F`, `fr`, `Frnace` (après TRIM et majuscules) ramenés à `FR` | client (crm) | 2 600 (1 200 + 600 + 400 + 400, répartition mesurée en S1) ; variantes distinctes : 18 en bronze, 9 en silver | Ne jamais deviner un pays vide ou inconnu : les 400 vides et les 50 codes hors référentiel (`UK`, `ZZ`, `EN`, `XX`) partent en quarantaine (RQ-007) |
| Code postal : zéro initial restauré (`1500` devient `01500`), ligne marquée `A_SURVEILLER` | client (crm) | 1 456 (codes à 4 chiffres, adresse FR : 1 456 en bronze, 0 en silver) | Seulement pour la France et un code de 4 chiffres exactement ; un code étranger n'est jamais complété (612 codes belges, suisses ou luxembourgeois restent intacts) |
| `type_personne` : casse, accent et abréviation corrigés (`Souscripteur` et `SOUSCRIPTEUR` deviennent `souscripteur`, `assuré` devient `assure`, `prosp.` devient `prospect`), décision n° 3 | client (crm) | 140 (80 casse, 40 accent, 20 abréviation) | `client` ne correspond à aucun rôle : les 60 lignes partent en quarantaine, sans valeur devinée (RQ-009) |
| Prospect titulaire d'au moins un contrat devenu `souscripteur`, décision n° 7 | client (crm) | 478 (479 prospects titulaires d'un contrat en bronze, dont 1 en quarantaine pour son pays) | Un souscripteur sans contrat n'est pas rétrogradé (1 183 en silver, signalés par RQ-016) |
| Sentinelle `assure_id = '0'` remplacée par NULL (décision n° 6) | contrat | 40 000 | Seule la valeur `'0'` est concernée ; aucun identifiant réel n'est modifié |
| Téléphone : vide et blanc ramenés à NULL ; espaces, points, tirets retirés ; `+33` et `0033` deviennent `0` | client (crm, cif) | 3 981 vides ou blancs ramenés à NULL et 21 171 numéros reformatés (crm, téléphone silver différent du téléphone bronze) | Ne jamais inventer un numéro ; un numéro étranger garde ses chiffres |
| Identité : majuscules, sans accent, préfixes `SOCIETE`, `SOC.`, `STE`, `ETS` retirés, `S.A.R.L.` devient `SARL` | client (crm, cif) | 1 244 raisons sociales du CRM avec un préfixe ou la forme `S.A.R.L.`, sur 4 252 en silver ; toutes les identités passent en majuscules sans accent ; ex. `Sté Meunier S.A.R.L.` devient `MEUNIER SARL` | La normalisation sert à comparer ; la valeur d'origine reste en bronze, retrouvable par `bronze_row_id` |
| Types : dates converties en DATE, primes en DECIMAL, durée en entier | contrat, sinistre | 100 000 + 100 000 | Aucune conversion en flottant (pas de `184.1` pour `184.10`) |

Invariant silver + rejets = bronze :

| Table | Lignes bronze | Lignes silver | Lignes rejetées | Écart |
|---|---|---|---|---|
| client (crm) | 100 000 | 99 490 | 510 | 0 |
| client (cif) | 40 000 | 40 000 | 0 | 0 |
| contrat | 100 000 | 98 600 | 1 400 | 0 |
| sinistre | 100 000 | 100 000 | 0 | 0 |

Mesuré aussi comme règle : RQ-024 (silver + rejets = bronze) à 100 % sur les quatre tables, couche SILVER, dans `dq.dq_history`.

Rejets par règle (`dq.rejets`) :

| Règle | Table | Lignes rejetées | Raison métier |
|---|---|---|---|
| RQ-007 | client (crm) | 450 | Pays vide (400) ou code absent du référentiel après normalisation (50) : on ne devine pas le pays d'un client |
| RQ-009 | client (crm) | 60 | `type_personne` = `client`, qui ne correspond à aucun rôle (décision n° 3) ; les 140 autres valeurs hors domaine sont corrigées |
| RQ-001 | contrat | 800 | Date de fin antérieure ou égale à la date de début : aucune période de garantie |
| RQ-010 | contrat | 600 | Durée hors catalogue {12, 24, 36, 60}, sans arrondi (décision n° 5) |

Idempotence : le traitement relancé deux fois donne le même résultat (preuve) : cellule « US-21 idempotence et traçabilité », signature (nombre de lignes, somme CRC32 du contenu) identique aux deux passages : client [139 490 ; 299 311 695 769 073], contrat [98 600 ; 211 847 065 244 515], sinistre [100 000 ; 214 473 881 724 483]. 0 ligne silver sans ligne bronze d'origine (RQ-023 à 100 %).

## 2. Porte S : bronze contre silver (US-23)

Great Expectations relancé sans modification avec `COUCHE=SILVER` (`pipelines/S2_regles_great_expectations.py`, code retour 0) ; Soda sur silver avec `soda/checks/silver/integrite_checks.yml` (code retour 2 : règles d'intégrité, mesurées pour la porte G). Les avertissements RQ-004, RQ-006 et RQ-008, qui n'ont ni suite Great Expectations ni fichier Soda, sont mesurés dans la cellule « US-23 (suite) ».

| Règle | Sévérité | Taux bronze | Taux silver | Écart | Explication de l'écart |
|---|---|---|---|---|---|
| RQ-001 | Bloquante (porte S) | 99,200 % | 100,000 % | +0,800 | Les 800 contrats incohérents sont en quarantaine |
| RQ-007 | Bloquante (porte S) | 96,950 % | 100,000 % | +3,050 | 2 600 variantes ramenées à `FR`, 450 lignes en quarantaine |
| RQ-009 | Bloquante (porte S) | 99,800 % | 100,000 % | +0,200 | 140 valeurs corrigées, 60 `client` en quarantaine |
| RQ-010 | Bloquante (porte S) | 99,400 % | 100,000 % | +0,600 | Les 600 durées hors catalogue sont en quarantaine |
| RQ-020 | Bloquante (porte S) | 100 % | 100 % | 0 | Clés toujours uniques |
| RQ-005 | Avertissement (porte S) | 98,474 % | 100,000 % | +1,526 | Zéro initial restauré sur 1 456 codes postaux |
| RQ-003 | Avertissement (porte S) | 87,998 % | 88,049 % | +0,051 | Un téléphone absent ne se corrige pas par traitement ; la légère hausse vient du changement de population (478 prospects devenus souscripteurs, souscripteurs en quarantaine retirés) |
| RQ-004 | Avertissement (porte S) | non mesurée | 99,277 % | - | Mesurée pour la première fois sur silver : 879 téléphones français non conformes sur 121 540 (ex. `044915574`, 9 chiffres) |
| RQ-006 | Avertissement (porte S) | non mesurée | 99,492 % | - | 698 couples code postal / commune absents de `silver.ref_postal` sur 137 380 adresses françaises (ex. 06000 NANCY) |
| RQ-008 | Avertissement (porte S) | non mesurée | 98,778 % | - | 1 239 e-mails au format invalide sur 101 360 (ex. `celine.robin6230@@laposte.net`) : de justesse au-dessus du seuil de 98 % |
| RQ-015 | Bloquante (porte G) | 99,521 % | 100,000 % | +0,479 | Décision n° 7 : les prospects titulaires d'un contrat sont devenus souscripteurs |
| RQ-002 | Bloquante (porte G) | 99,699 % | 99,701 % | +0,002 | Même nombre de souscripteurs mineurs sur un dénominateur plus petit ; 295 contrats écartés à la porte G |
| RQ-011 | Bloquante (porte G) | 99,800 % | 99,798 % | -0,002 | Même nombre de codes inconnus sur un dénominateur plus petit (98 600 contrats) |
| RQ-012 | Bloquante (porte G) | 99,000 % | 98,518 % | -0,482 | Effet domino : les 510 clients mis en quarantaine laissent leurs contrats sans souscripteur |
| RQ-013 | Bloquante (porte G) | 99,700 % | 99,397 % | -0,303 | Même effet domino sur les assurés |
| RQ-016 | Avertissement (porte G) | 98,086 % | 97,646 % | -0,440 | Contrats en quarantaine (RQ-001, RQ-010) : des souscripteurs perdent leur seul contrat, et les 478 nouveaux souscripteurs agrandissent la population testée |

Toute règle dont le taux baisse de bronze à silver doit être expliquée : les quatre baisses (RQ-011, 012, 013, 016) sont des règles d'intégrité entre tables. Elles baissent parce que la quarantaine de silver retire des clients et des contrats, ce qui rend orphelins des contrats ou des souscripteurs jusque-là reliés. C'est l'effet domino attendu : il ne se masque pas, il se traite à la porte G (section 4), où les quatre règles remontent à 100 %.

Règles bloquantes de la porte S toutes conformes sur silver ? Sinon, lesquelles et pourquoi : oui. Les cinq règles bloquantes mesurées de la porte S (RQ-001, 007, 009, 010, 020) et les règles de traçabilité (RQ-023, 024) sont à 100 % : la porte S est franchie. RQ-014, bloquante de la porte S, n'est pas mesurée sur silver : écart accepté par le Data Owner (décision n° 13), mesuré et argumenté en annexe (US-26). Seule RQ-003, un avertissement, reste sous son seuil (88,0 % pour 98 %) : elle ne bloque pas la porte, mais le manque de téléphones doit être traité à la source.

## 3. Dédoublonnage et golden record (US-24, US-25)

| Paramètre | Valeur retenue | Justification |
|---|---|---|
| Normalisation appliquée avant comparaison | Identité en majuscules sans accent, préfixes `SOCIETE`, `STE`... retirés, `S.A.R.L.` devient `SARL` ; adresses abrégées développées (`R.` devient `RUE`, `AV.` devient `AVENUE`) | Sans normalisation, `Sté Meunier S.A.R.L.` et `MEUNIER SARL` ne se ressemblent pas |
| Clé(s) de blocage | Trois clés : code postal + 3 premières lettres de l'identité ; code postal + date de naissance (insensible à l'inversion jour / mois) ; ville + 4 premières lettres ; bloc de plus de 400 lignes ignoré | Comparer 139 490 lignes deux à deux est impossible ; le blocage ramène le travail à 2 787 983 paires candidates |
| Mesure de similarité | `fuzz.ratio` (rapidfuzz) sur l'identité normalisée, de 0 à 100, plus trois signaux : adresse ressemblante (80 ou plus), même téléphone ou courriel, même date de naissance | Le nom seul confond les homonymes ; les signaux confirment |
| Seuil de fusion automatique | Similarité de 85 ou plus ET même code postal ET au moins un signal concordant ; jamais une personne morale avec une personne physique ; même initiale de prénom ; dates de naissance non contradictoires | 85 donne la même précision et le même rappel que 80 (1,0 et 1,0) avec 4 fusions de moins ; à 90, le rappel tombe à 0,91 (9 vraies paires manquées) |
| Seuil de la zone de revue | Entre 70 et 85, ou sans signal concordant : non fusionné, à relire | Exemple : `DIALLO SAS` (A-2297) et `DIALLO SAS` (H-22558), similarité 100 mais 0 signal : deux sociétés homonymes possibles |

| Mesure | Valeur |
|---|---|
| Groupes de doublons trouvés | 18 269 CLI regroupant au moins deux identifiants source (`gold.xref_identifiants`) ; 18 902 lignes silver rattachées à l'identité d'une autre (139 490 lignes donnent 120 588 identités) |
| Paires fusionnées automatiquement | 19 537 |
| Paires en zone de revue | 2 128 |
| Précision sur les 200 paires étiquetées | 1,0 (100 vrais positifs, 0 faux positif ; paires dont une ligne est en quarantaine non jugées) |
| Rappel sur les 200 paires étiquetées | 1,0 (0 faux négatif) |
| Identités distinctes obtenues | 120 588 |

Golden record de la Société Meunier :

| Identifiant source | Système | CLI attribué |
|---|---|---|
| A-4471 (`Société Meunier SARL`) | crm | CLI-008426 |
| H-9012 (`MEUNIER SARL`) | crm | CLI-008426 |
| S-2208 (`Sté Meunier S.A.R.L.`) | crm | CLI-008426 |
| K471226 (`SOCIETE MEUNIER S.A.R.L.`) | cif | CLI-008426 |

Les quatre écritures se normalisent en `MEUNIER SARL`, code postal 69003 : un seul CLI. Le numéro CLI est attribué à chaque construction de gold : il peut changer d'une exécution à l'autre, c'est `gold.xref_identifiants` qui garantit la correspondance avec les identifiants source.

Règle de survie par attribut :

| Attribut | Source retenue | Règle (priorité, plus récent, non nul) | Cas où la règle se trompe |
|---|---|---|---|
| Nom | CIF, puis CRM | Priorité au CIF (dépôt central) ; dans une source, la ligne silver la plus ancienne ; première valeur non nulle | Une raison sociale changée récemment dans le CRM est écrasée par l'ancienne valeur du CIF |
| Adresse | CIF, puis CRM (code postal, ville, pays) | Même règle | Le client a déménagé et seul le CRM le sait : le CIF, prioritaire, garde l'ancienne adresse. L'adresse complète n'est pas reprise dans `gold.client_unique` (seulement code postal, ville, pays) |
| Téléphone | CIF, puis CRM | Première valeur non nulle dans l'ordre de priorité (15,8 % de téléphones absents dans le CIF : le CRM prend alors le relais) | Un numéro ancien mais renseigné dans le CIF l'emporte sur le numéro récent du CRM |
| Courriel | CIF, puis CRM | Première valeur non nulle (47,2 % de courriels absents dans le CIF) | La règle ne vérifie pas le format : une adresse invalide (1 239 en silver, RQ-008) peut l'emporter |

Règle et seuils validés par : le Data Owner de la séance (Lyse Ndifo), sur proposition du Data Steward (Fatine Mourid), reportés dans `JOURNAL_DECISIONS.md` (décision n° 10 : seuils de fusion 85 et 70 ; décision n° 11 : règle de survie CIF puis CRM).

## 4. Gold et client actif (US-27)

| Table gold | Lignes | Lignes écartées (porte G) | Règles responsables |
|---|---|---|---|
| client_unique | 120 588 | 0 (510 clients CRM déjà mis en quarantaine en porte S) | Porte S : RQ-007 (450), RQ-009 (60) |
| xref_identifiants | 139 490 | 0 | 99 490 identifiants CRM + 40 000 CIF, tous rattachés à un CLI |
| contrat_certifie | 96 059 | 2 541 contrats sur 98 600 (2 550 rejets, certains contrats violent deux règles) | RQ-012 (1 461), RQ-013 (595), RQ-002 (295), RQ-011 (199) |
| sinistre_certifie | 96 717 | 3 283 sur 100 000 | RQ-017 : 2 118 dont le contrat est absent du gold, 1 165 hors période de garantie |

Orphelins dans gold (contrat sans client, sinistre sans contrat) : **0**. Aucun contrat certifié dont le souscripteur ou l'assuré est absent de `gold.client_unique`, aucun sinistre certifié dont le contrat est absent de `gold.contrat_certifie`. Porte G franchie : toutes les règles bloquantes mesurées sur gold sont à 100 % (RQ-001, 002, 007, 010 à 013, 015, 017 à 020, 023). RQ-016 (avertissement) est désormais mesurée sur gold : 100 %, car le statut ACTIF ou INACTIF n'est attribué qu'à un client qui détient un contrat certifié. Seule RQ-003 (avertissement, téléphone renseigné) reste sous son seuil : 89,9 % pour 98 % attendus (4 697 clients sans téléphone). Preuve : `notebooks/S4_silver_gold.ipynb`, cellules US-27 et US-27 (suite) ; `dq.dq_history`, couche GOLD ; `dq.rejets`, porte G.

Client actif publié par la vue `v_client_actif` : **36 052** clients (`gold.v_client_actif`, la même vue pour les trois directions). Écart avec la définition de la fiche CD-001 : **0 sur gold**. RQ-018 vérifie que le statut ACTIF de chaque client correspond exactement à la condition CD-001 recalculée sur les contrats certifiés (120 588 clients testés, 0 écart). L'écart de 1 997 avec les 38 049 clients actifs calculés sur bronze en S3 ne vient pas de la définition. Il a deux causes : le dédoublonnage (plusieurs identifiants souscripteur d'une même personne ne comptent plus qu'une fois sous un seul CLI) et les contrats écartés en porte S et G, qui ne peuvent plus rendre un client actif.

Effet de la quarantaine sur l'intégrité en aval : oui, un client écarté laisse des contrats orphelins, que la porte G écarte à leur tour (effet domino). Sur les 1 461 contrats rejetés par RQ-012, 1 000 étaient déjà orphelins en bronze (S3), mais **461** ont un souscripteur présent en bronze et mis en quarantaine en silver (pays hors référentiel ou type de personne `client`). De même, RQ-013 écarte 595 contrats contre 300 orphelins en bronze, et **2 118** sinistres sont écartés uniquement parce que leur contrat a été rejeté en amont. C'est pourquoi RQ-012 et RQ-013 se dégradent de bronze à silver (99,0 % puis 98,5 % ; 99,7 % puis 99,4 %). Le gold reste cohérent (0 orphelin), mais au prix de lignes perdues : corriger à la source les 510 clients en quarantaine récupérerait jusqu'à 461 contrats et les sinistres qui en dépendent. Appliquer les décisions n° 3 et n° 7 a déjà réduit cette perte : avant la finalisation, 650 clients étaient en quarantaine et 595 contrats étaient écartés par ricochet.

## 5. Traçabilité de trois données (US-28)

| Donnée | Valeur dans gold | Silver (identifiants de ligne) | Bronze (identifiants de ligne, lot) | Source (table, clé) |
|---|---|---|---|---|
| Société Meunier | `gold.client_unique` CLI-008426, `MEUNIER SARL` | `silver.client` 426646, 486454, 477592 (crm), 534300 (cif) | `bronze.crm_client` 634450, 673793, 688069 ; `bronze.cif_clients` 256620 ; lot L-2026-10-01 | `crm.client` A-4471, H-9012, S-2208 ; `cif.clients` K471226 |
| Un code postal à zéro initial | CLI-037001, code postal `01500` | `silver.client`, source A-10062, `cp = 01500`, statut `A_SURVEILLER` | `bronze.crm_client` 600070, `cp = 1500`, lot L-2026-10-01 | `crm.client` A-10062 |
| Une adresse de sinistre | `gold.sinistre_certifie` SIN0000012, `89 RUE DE L'HOTEL DE VILLE` | `silver.sinistre` 300012 | `bronze.crm_sinistre` 600012, `89 rue de l'Hôtel de Ville`, lot L-2026-10-01 | `crm.sinistre` SIN0000012 |

Chaîne : `gold.client_unique` (cli_id), puis `gold.xref_identifiants`, puis `silver.client` (silver_row_id), puis `bronze.*` (bronze_row_id, `_batch_id`), puis la source (identifiant source).

Requête de traçabilité (chemin) : `notebooks/S4_silver_gold.ipynb`, cellule US-28 (trois requêtes, une par cas).

## 6. Critères de fin

- [x] Pour chaque table, silver + rejets = bronze, sans suppression silencieuse. (écart 0 sur les quatre tables, RQ-024 à 100 %, section 1)
- [x] Relancer le traitement deux fois donne le même résultat. (signatures identiques, section 1)
- [x] Les règles bloquantes de la porte S sont conformes sur silver. (RQ-001, 007, 009, 010, 020, 023, 024 à 100 %, section 2)
- [x] Le gold ne contient aucun orphelin ; le client actif est publié par une seule vue. (RQ-012, 013, 017 à 100 % ; `gold.v_client_actif` : 36 052, section 4)
- [x] Les trois traces remontent du gold à la source avec identifiants de ligne et de lot. (section 5)

## 7. Difficultés, écarts avec l'attendu, reprise

Difficultés rencontrées et temps perdu : le traitement S4 dure plusieurs minutes (Spark, comparaison de 2,8 millions de paires) et ne doit pas être interrompu ; le message de fusion de Git s'est ouvert dans l'éditeur Vim, qu'il a fallu apprendre à quitter (`:wq`).

Écart avec l'attendu, corrigé lors de la finalisation : en novembre, les décisions n° 3 (correction de `type_personne`) et n° 7 (prospect titulaire d'un contrat devenu souscripteur) n'étaient pas appliquées par le code de silver. Elles le sont désormais (cellules US-21 et US-21, 22), ce qui a fait passer la quarantaine client de 650 à 510 lignes et RQ-015 de 99,524 % à 100 % sur silver.

Point de reprise utilisé (oui / non, lequel, à quel moment) : non.

Ce que nous ferions autrement : appliquer les décisions de gouvernance dans le code avant de construire silver, plutôt que de constater l'écart après coup ; faire afficher par le notebook le nombre de lignes modifiées par chaque normalisation ; relire les 2 128 paires de la zone de revue, en commençant par les homonymes à similarité 100 sans signal.

## Annexe · Adresses de sinistre et BAN (US-26, Should)

Mesuré par `notebooks/S4_silver_gold.ipynb`, cellule US-26, sur les 100 000 sinistres de silver :
- Taux d'adresses non reconnues dans l'extrait de la BAN : 11,87 % avant correction (11 871 adresses), 7,96 % après (3 914 voies corrigées, un seul candidat ressemblant, ex. `R JEAN MOULIN` devient `RUE JEAN MOULIN`, `AVENUE FOH` devient `AVENUE FOCH`).
- Pareto par canal de saisie : la ressaisie manuelle concentre 8 066 des 11 871 adresses non reconnues (68 %), pour 30 % des sinistres.
- Restent non corrigées : 3 939 couples code postal / commune absents de la BAN, 2 020 numéros absents de la BAN, 1 982 adresses sans numéro, 16 cas ambigus. La cible de 2 % est hors d'atteinte avec la BAN seule : ces adresses n'ont aucun candidat fiable, il faut les faire corriger à la saisie (ressaisie manuelle) ou en revue par un Data Steward.
- Conséquence pour RQ-014 (bloquante, porte S) : la mesurer sur silver fermerait la porte S à 92,04 %, et mettre en quarantaine les 7 957 sinistres non reconnus écarterait surtout des adresses correctes, absentes d'un extrait de la BAN limité à 22 856 adresses. Le Data Owner a donc déclaré RQ-014 non couverte par le certificat (décision n° 13) : c'est une condition à lever avant la migration.