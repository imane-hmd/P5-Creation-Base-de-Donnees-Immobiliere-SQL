# P5 – Créez et utilisez une base de données immobilière avec SQL

<img src="./Visuels/Logo_Laplace_Immo.png" width="300" alt="Logo Laplace Immo">

**Projet DATAImmo – Laplace Immo | Parcours Data Analyst – OpenClassrooms | Novembre 2026**

## Sommaire

1. [Contexte et besoins métiers](#1-contexte-et-besoins-métiers)
2. [Données et périmètre](#2-données-et-périmètre)
3. [Démarche et méthodologie](#3-démarche-et-méthodologie)
4. [Outils et technologies](#4-outils-et-technologies)
5. [Résultats de l'analyse](#5-résultats-de-lanalyse)
6. [Impact métier et recommandations](#6-impact-métier-et-recommandations)
7. [Limites et prochaines pistes](#7-limites-et-prochaines-pistes)
8. [Compétences mobilisées](#8-compétences-mobilisées)
9. [Livrables et preuves associées](#9-livrables-et-preuves-associées)

---

## 1. Contexte et besoins métiers

Laplace Immo, réseau immobilier fictif, souhaite mieux connaître le marché français afin d'accompagner ses agences régionales et leurs clients. À terme, l'entreprise envisage de développer un modèle d'estimation des prix de vente.

Le projet DATAImmo consiste à créer, modéliser et exploiter une base de données immobilière normalisée, hébergée dans le cloud. Une preuve de concept (POC) sur le premier semestre 2020 permet de tester la structure et de répondre à douze questions métiers avant d'envisager une généralisation à d'autres périodes.

## 2. Données et périmètre

| Source Open Data | Contenu | Volumétrie initiale |
|---|---|---:|
| DGFiP – Demandes de valeurs foncières (DVF) | Transactions, prix, caractéristiques et localisation des biens | 34 169 lignes |
| data.gouv.fr – Référentiel géographique | Codes et noms des communes, départements et régions | 38 916 lignes |
| INSEE – Données communes | Population municipale | 34 991 lignes |

L'analyse porte sur le fichier de transactions fourni pour la période du 2 janvier au 30 juin 2020. Les données ont été explorées, filtrées et rapprochées à l'aide des codes géographiques. La préparation a notamment conduit à écarter des champs redondants, vides ou non nécessaires, et 18 transactions sans prix.

Le périmètre du référentiel géographique est plus large que celui des transactions disponibles. Le principe de minimisation des données a été pris en compte conformément aux enjeux du RGPD.

## 3. Démarche et méthodologie

1. **Exploration et préparation des données** : contrôle des types, doublons, valeurs manquantes, sélection des champs utiles, préservation des codes géographiques et rapprochement des sources avec Python et Pandas.
2. **Dictionnaire de données** : documentation des champs, formats, règles de gestion et de calcul, clés primaires et étrangères.
3. **Modélisation relationnelle** : conception d'un schéma visant la troisième forme normale (3NF), avec séparation des entités Bien, Vente, Commune, Département, Région et Population.
4. **Création et déploiement de la base** : définition des tables SQL et chargement des données dans Databricks, en cohérence avec le modèle.
5. **Contrôles de qualité** : vérification du chargement, notamment par comptage des enregistrements.
6. **Interrogation SQL avancée** : réalisation de 12 requêtes métiers comprenant des jointures multiples, agrégations, conditions, filtres, regroupements et expressions de tables communes (CTE).
7. **Restitution** : présentation du modèle, de la stratégie de sauvegarde et des résultats des requêtes.

## 4. Outils et technologies

| Outil / méthode | Utilisation |
|---|---|
| Python, Pandas | Exploration, nettoyage et préparation des données |
| MySQL Workbench | Conception du schéma relationnel |
| SQL, Databricks | Création des tables, stockage cloud, contrôles et requêtes métiers |
| 3NF, clés primaires et étrangères | Organisation des données et relations entre entités |
| Excel | Dictionnaire de données et documentation des règles de gestion |

## 5. Résultats de l'analyse

La base DATAImmo est structurée en six tables. Les contrôles de chargement présentés confirment les volumétries suivantes :

| Table | Nombre d'enregistrements |
|---|---:|
| Région | 19 |
| Département | 109 |
| Commune | 38 916 |
| Population | 34 991 |
| Bien | 34 136 |
| Vente | 34 151 |

![Schéma relationnel normalisé de DATAImmo – extrait de la présentation du projet](Visuels/vignette.png)

Les douze requêtes SQL abordent notamment la dynamique des ventes, le prix au mètre carré, la comparaison des marchés régionaux, les types de biens et le nombre de transactions rapporté à la population.

| Exemple de résultat | Valeur sur le périmètre étudié |
|---|---:|
| Ventes d'appartements au premier semestre 2020 | 31 362 |
| Prix moyen au m² des maisons en Île-de-France | 3 997,71 € |
| Évolution du nombre de ventes entre le T1 et le T2 2020 | +3,66 % |
| Écart de prix moyen au m² des appartements de 3 pièces par rapport aux 2 pièces | −12,40 % |

Ces résultats proviennent des requêtes exécutées dans Databricks et présentées dans le support de soutenance. Ils décrivent les données étudiées, et non l'ensemble du marché national.

## 6. Impact métier et recommandations

Le POC fournit une structure de données réutilisable et une méthode d'interrogation permettant de mieux comparer les dynamiques immobilières par zone géographique et caractéristiques des biens.

Les recommandations de déploiement portent notamment sur :

- L'élargissement de la base à d'autres périodes pour étudier les tendances du marché.
- La documentation et le contrôle régulier des données intégrées.
- La conservation des fichiers sources et des scripts permettant de reconstruire la base.
- La gouvernance des accès par profil et la définition de règles de conservation des données.

Ces pistes visent à faciliter la prise de décision des agences. Elles ne constituent pas une mesure d'impact commercial réel.

## 7. Limites et prochaines pistes

- Les transactions portent sur un seul semestre : les résultats ne permettent pas de conclure à une tendance de long terme ou de représenter intégralement le marché national.
- La qualité des indicateurs dépend de la couverture et de la complétude des sources, ainsi que des règles de rapprochement.
- Les règles de conservation et de gouvernance des accès constituent des recommandations de déploiement, et non une certification de conformité RGPD.
- La construction d'un modèle de prévision des prix reste une perspective : ce projet porte sur la création et l'exploitation de la base et non sur la réalisation d'un modèle prédictif.

## 8. Compétences mobilisées

- Créer et modéliser une base de données relationnelle selon les principes de la troisième forme normale (3NF).
- Concevoir un dictionnaire de données et formaliser des règles de gestion et d'intégrité.
- Intégrer les principes de minimisation et de gouvernance des données liés au RGPD.
- Créer et exploiter une base SQL dans un environnement cloud (Databricks).
- Écrire des requêtes SQL avancées pour répondre à des problématiques métiers (jointures multiples, agrégations, filtres complexes et CTE).
- Contrôler la qualité des données chargées, interpréter les résultats et les présenter aux parties prenantes.

## 9. Livrables et preuves associées

| Livrable | Description | Accès |
|---|---|---|
| Dictionnaire de données | Définition des variables, types, règles de gestion, clés et règles de calcul | [Consulter le dictionnaire Excel](Livrables/Hamidouche_Imane_1_dictionnaire_de_donnees_112026.xlsx) |
| Support de présentation | Schéma relationnel, création et chargement des tables, stratégie de sauvegarde, RGPD, 12 requêtes SQL et résultats | [Consulter la présentation PDF](Livrables/Hamidouche_Imane_2_support_presentation_112026.pptx.pdf) |

Les données sources, l'espace de travail Databricks et les échanges avec Companion ne sont pas publiés. Les requêtes et leurs résultats sont consultables dans la présentation.

---

[Retour au portfolio professionnel](https://github.com/imane-hmd)
