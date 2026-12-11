# Dossier go/no-go : migration des données consolidées vers le CRM

Groupe : g04  ·  Date de remise : 11/12/2026  ·  Étiquette : `livrable-final`

Destinataire : la Directrice Générale. Registre : un rapport court, sans jargon, quatre pages au plus hors annexes. Chaque chiffre renvoie à une preuve du dépôt (livrable de séance, requête, fichier).

## 1. Recommandation

Recommandation (GO, NO-GO, ou GO sous conditions) et trois raisons chiffrées, en dix lignes au plus :

**Nous recommandons un GO sous conditions** : charger dans le nouveau CRM les données consolidées du lot du 1er octobre 2026, puis lever trois conditions dans les mois qui suivent.

1. **Les données chargées sont fiables.** Les 36 contrôles bloquants sont conformes : aucun contrat sans client, aucun sinistre hors garantie, aucun client en double (certificat CERT-L-2026-10-01, `livrables/S5_certificat_publication.md`, section 2).
2. **Rien n'a été perdu ni modifié en cachette.** Chaque ligne écartée est enregistrée avec son motif (7 743 lignes, dont 510 clients), et le CRM contient exactement ce qui a été certifié : 120 588 clients, 96 059 contrats, 96 717 sinistres, 0 écart. Une panne pendant le chargement ne laisse aucune donnée à moitié chargée (`livrables/S5_certificat_publication.md`, section 3).
3. **Deux faiblesses restent à corriger après la bascule.** 4 697 clients, actifs ou ayant eu un contrat, n'ont pas de téléphone (89,9 % de fiches complètes, pour un objectif de 98 %), et les adresses de sinistre ne sont pas certifiées (7,96 % d'adresses non reconnues après correction).

## 2. Les preuves

Qualité mesurée par couche et par dimension (reprise de S5, avec la courbe `reports/courbe_qualite.png`) :

| Dimension | Bronze | Silver | Gold | Seuil visé | Atteint ? |
|---|---|---|---|---|---|
| Cohérence (dates de contrat) | 99,20 % | 100,00 % | 100,00 % | 100 % | Oui |
| Intégrité référentielle (pays, types, clients, assurés) | 98,86 % | 99,43 % | 100,00 % | 100 % | Oui |
| Cohérence inter-tables (sinistres dans la garantie) | 98,80 % | 98,80 % | 100,00 % | 100 % | Oui |
| Cohérence de statut (prospects, souscripteurs) | 98,80 % | 98,82 % | 100,00 % | 100 % (RQ-015), 98 % (RQ-016) | Oui |
| Validité format (code postal, téléphone, e-mail) | 98,47 % | 99,35 % | 100,00 % | 98 % | Oui |
| Exactitude (code postal cohérent avec la commune) | non mesurée | 99,49 % | non mesurée | 98 % | Oui |
| Validité métier (souscripteur majeur) | 99,70 % | 99,70 % | 100,00 % | 100 % | Oui |
| Unicité (un seul identifiant par client) | 100,00 % | 100,00 % | 100,00 % | 100 % | Oui |
| Complétude (téléphone du client) | 88,00 % | 88,05 % (RQ-003) | 89,95 % | 98 % | Non |

Certificat joint : numéro CERT-L-2026-10-01, décision GO (36 contrôles bloquants conformes sur 36), empreinte `3dfc39014edff704b6cbe6020d1ab6e4b2fd226db7c98ae7ee26eb868acaa161`. Le certificat ne vaut que pour ces données exactes : nous avons vérifié qu'une seule ligne modifiée après sa signature bloque le chargement.

Trois données retracées de la source à gold : renvoi vers `livrables/S4_silver_gold.md`, section 5. Résumé en trois lignes :
- La Société Meunier, saisie de quatre façons différentes dans les deux systèmes, est devenue un seul client (CLI-008426), et chacune de ses quatre fiches d'origine est retrouvable.
- Un code postal abîmé (`1500`) a été corrigé en `01500` et marqué « à surveiller », avec le lien vers sa ligne d'origine.
- Une adresse de sinistre (SIN0000012) a été mise au format standard, et sa saisie d'origine reste consultable.

## 3. Les écarts

| Écart | Chiffre | Règle | Conséquence pour le CRM | Qui doit agir |
|---|---|---|---|---|
| Anomalies résiduelles dans gold | 0 sur les contrôles bloquants | RQ-001 à RQ-025, sauf RQ-014 | Aucune anomalie bloquante mesurée n'entre dans le CRM | Personne : rien à corriger dans gold |
| Lignes mises en quarantaine, par règle | 7 743 : pays inconnu 450, type de personne `client` 60, dates de contrat 800, durée hors catalogue 600, souscripteur mineur 295, type de contrat inconnu 199, souscripteur absent 1 461, assuré absent 595, sinistres 3 283 | RQ-007, 009, 001, 010, 002, 011, 012, 013, 017 | Ces clients, contrats et sinistres n'apparaissent pas dans le CRM tant qu'ils ne sont pas corrigés | Data Steward, avec la gestion des contrats et des sinistres |
| Avertissements restants | 4 697 clients sans téléphone (89,9 %) | RQ-003 | Clients joignables seulement par courrier ou e-mail | Direction commerciale (collecte), Data Owner |
| Règles non mesurées ou non couvertes par le certificat | Adresses de sinistre : 7,96 % non reconnues après correction | RQ-014 (bloquante) | La qualité des adresses de sinistre n'est pas garantie | Gestion des sinistres (la ressaisie manuelle concentre 68 % des erreurs), Data Steward |

Hypothèses à faire valider par le métier (listez-les, ne les cachez pas) :
- Pour fusionner deux fiches, le dépôt central (CIF) l'emporte sur le CRM : si un client a déménagé et que seul le CRM le sait, l'ancienne adresse est conservée.
- La valeur `0` du champ assuré signifie « pas d'assuré distinct du souscripteur ».
- Les durées de 6, 9, 18 et 48 mois sont considérées hors catalogue, et 120 mois comme une erreur de saisie probable (12 mois).
- Un prospect qui détient un contrat est en réalité un souscripteur (478 clients reclassés), et les fautes de frappe du type de personne sont corrigées (140 clients) ; seule la valeur `client` (60 clients) reste à arbitrer.
- Le nombre de clients actifs certifiés (36 052) est inférieur au comptage brut (38 049) : une même personne n'est plus comptée qu'une fois, et les contrats écartés ne rendent plus un client actif.

## 4. La décision

Seuils retenus et leur justification devant le Data Owner (renvoi vers `JOURNAL_DECISIONS.md`, numéros) : sévérités et seuils des règles confirmés (n° 2) ; correction de `type_personne` (n° 3) ; âge calculé à la date de signature (n° 4) ; quarantaine des durées hors catalogue (n° 5) ; valeur `0` de l'assuré (n° 6) ; statuts de personne (n° 7) ; définition unique du client actif CD-001 (n° 8 et 15) ; sinistres hors garantie (n° 9) ; seuils de fusion 85 et 70 (n° 10) ; règle de survie CIF puis CRM (n° 11) ; signature du certificat et recommandation (n° 12) ; acceptation des écarts connus RQ-003 et RQ-014 (n° 13) ; quarantaine en cascade à la porte G (n° 14) ; propriété du domaine client (n° 16) ; mesure des avertissements RQ-004, RQ-006, RQ-008 et RQ-016 (n° 17 et 18).

Rôles : qui décide, qui contrôle, qui exécute la migration : le Data Owner décide et signe le certificat ; le Data Steward contrôle les règles, les quarantaines et les corrections ; l'Ingénieur qualité exécute la chaîne et la publication, qui ne part que si le certificat est valide. En S5 : Data Owner Lina Merazga ; Data Steward LE Thi Quynh ; Ingénieurs qualité Amadou Macka Diallo et Lyse Ndifo.

Conditions à lever avant migration, avec échéance et responsable :

| Condition | Responsable | Échéance |
|---|---|---|
| Mesurer RQ-014 sur silver avec une base d'adresses complète et faire corriger les adresses de sinistre non reconnues (priorité à la ressaisie manuelle) | Data Steward, gestion des sinistres | 31/01/2027 |
| Rendre le téléphone obligatoire à la saisie et lancer une collecte auprès des 4 697 clients concernés | Direction commerciale | 15/02/2027 |
| Examiner les 7 743 lignes en quarantaine et décider de leur correction à la source ou de leur abandon | Data Steward, gestion des contrats | 15/01/2027 |
| Nommer un Data Owner métier distinct du Data Steward pour les domaines contrat et sinistre | Direction générale | 15/01/2027 |

Signature du Data Owner (nom, rôle, date) : Lina Merazga, Data Owner (S5), 15/11/2026 ; certificat réémis avec la même décision lors de la finalisation du 11/12/2026.

## Annexes

Certificat de qualité : ligne de `dq.certificat_qualite` exportée dans `livrables/certificat_qualite.txt` (CERT-L-2026-10-01, GO, 36/36, signataire Lina Merazga, Data Owner). Démonstration : `notebooks/S5_certificat_publication.ipynb`, déjà exécuté.

Dépôt : https://github.com/linam02/td-qualite-g04 (étiquette `livrable-final`).

Liens vers les livrables : `livrables/S1_bronze_profilage.md`, `S2_regles_great_expectations.md`, `S3_integrite_soda.md`, `S4_silver_gold.md`, `S5_certificat_publication.md`, `JOURNAL_DECISIONS.md`, `AVANCEMENT.md`. Les chiffres du dossier sont recalculés par `notebooks/S5_certificat_publication.ipynb`, cellule US-35, qui les exporte dans `reports/go_nogo_*.csv` (régénérés à chaque exécution, non versionnés). Courbe : `reports/courbe_qualite.png`.