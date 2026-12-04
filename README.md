# GreenTech Solutions – Diagnostic énergétique DPE (Lyon \& Toulouse)

Projet réalisé pour la SAÉ Reporting (BUT Science des Données, S3 2026), pour le client fictif **Enedis**.

L’application Power BI donne un état des lieux de la performance énergétique (DPE) des logements neufs et existants de **Lyon** et de **Toulouse** (446 574 logements). Elle sert à repérer les **passoires énergétiques** (étiquettes F et G) et à choisir où agir en priorité.

## Équipe

|Membre|Rôles joués pendant le projet|
|-|-|
|Julien PORTAL|Chef de projet, Data Analyst|
|Clément MOUQUET|UX/UI, Data Analyst|
|Nirmal SHRESTHA|UX/UI, Data Analyst|

## Liens du projet

* **Rapport Power BI en ligne** : https://app.powerbi.com/groups/362327cb-fa83-4be8-be87-3c784cfc918d/list?ctid=a51a6642-5911-4306-a13c-f4731ab9c63f&experience=power-bi 
* **Maquette Canva** : https://canva.link/fwtu3rilirggxj8
* **Vidéo de démonstration** (YouTube, privée) : https://youtu.be/eZY-JdVIXhk

## Contenu du dépôt

|Fichier|Description|
|-|-|
|`PowerBI-Projet.pbix`|Fichier source du rapport (Power BI Desktop)|
|`Documentation_Technique.pdf`|Pour les développeurs : sources, Power Query, modèle de données, mesures DAX, sécurité RLS, analyse de performance|
|`Documentation_Fonctionnelle.pdf`|Pour les utilisateurs : navigation, filtres, rôles et lecture de chaque page|
|`README.md`|Ce fichier|

## Ce que contient le rapport

Le rapport a 4 pages, avec un bandeau de navigation en haut :

1. **Vue d’ensemble** : chiffres clés, répartition des étiquettes DPE et carte par code postal.
2. **Analyse Technique** : effet de la période de construction, de l’isolation et du chauffage.
3. **Outil Comparatif** : comparaison côte à côte de deux villes ou de deux codes postaux.
4. **Ciblage Passoires F \& G** : classement des codes postaux et tableau détaillé des passoires.

## Fonctionnalités réalisées

* ✅ **Standard** : import des CSV, nettoyage avec Power Query, mesures DAX, filtres interactifs, navigation entre les pages.
* ✅ **Intermédiaire** : modèle en étoile (2 tables de faits et 4 dimensions : `Dim\_Territoire`, `Dim\_DPE`, `Dim\_Periode`, `Dim\_Calendrier`), carte interactive, filtre hiérarchique Ville > Code postal, boutons de navigation personnalisés.
* ✅ **Expert** : comparaison de deux territoires, rôles de sécurité RLS (`Admin`, `Responsable\_Lyon`, `Responsable\_Toulouse`) et diagnostic avec l’Analyseur de performances.

## Données

Les données viennent de l’ADEME. Les fichiers CSV sont sur le SharePoint de l’équipe, ce qui permet à tous de modifier le `.pbix`.

* [DPE logements existants](https://data.ademe.fr/datasets/dpe03existant)
* [DPE logements neufs](https://data.ademe.fr/datasets/dpe02neuf)
* [Base Adresse Nationale](https://adresse.data.gouv.fr/donnees-nationales)
* Contexte du défi : [Challenge Enedis](https://defis.data.gouv.fr/defis/65b76f15d7874915c8e41298)

## Ouvrir et mettre à jour le rapport

1. Installer **Power BI Desktop** et ouvrir `powerbi.pbix`.
2. Se connecter avec son compte de l’université quand Power BI demande l’accès au SharePoint.
3. Cliquer sur **Accueil > Actualiser** pour recharger les données.
4. Si le dossier SharePoint a changé de place : **Accueil > Transformer les données > Paramètres de la source de données**.

Le détail est dans la documentation technique.

