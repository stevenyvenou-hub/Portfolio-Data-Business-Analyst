# Analyse de la performance commerciale et logistique d'une chaîne de distribution

:large_blue_circle: **1. Présentation du projet**

Ce projet consiste à analyser et présenter les performances commerciales et logistiques d'une chaîne de distribution à partir du jeu de données DataCo Smart Supply Chain.

L'objectif est de transformer des données transactionnelles brutes en indicateurs de performance permettant d'étudier les modes de transport, les volumes de commandes, les délais de livraison ainsi que les résultats économiques.

Périmètre de l'analyse : le projet porte principalement sur la distribution des produits vendus, depuis leurs commandes jusqu'à leurs livraisons aux clients. Il ne couvre pas directement les approvisionnements fournisseurs ou la gestion des stocks.

Les outils utilisés pour ce projet sont : 

- Jira : Pour la création d'un Backlog référençant et structurant les questions métiers
- SQL serveur : Pour la visualisation, la transformation et le nettoyage des données
- PowerBI Desktop : Pour la modélisation des données, la création d'indicateurs DAX et la création de rapports intéractifs

:large_blue_circle: **2. Objectifs et problématiques métier**

L'analyse s'articule autour de deux axes complémentaires : caractériser la performance logistique et la performance économique.

Les questions métiers ont été référencées et organisées dans un Backlog sur Jira. 

CAPTURE D'ECRAN JIRA

**Performance logistique**

Comment évoluent les volumes de commandes dans le temps ?

Quels sont les délais de livraison réels par rapport aux délais prévus ?

Quelle est la fréquence des retards de livraison ?

Quels marchés et quelles régions présentent les taux de retard les plus élevés ?

Les performances de livraison varient-elles selon les modes de transport ?

Certaines catégories de produits sont-elles davantage associées aux retards ?

**Performance commerciale et économique**

Comment évoluent les ventes et les bénéfices ?

Quels marchés et quelles catégories de produits contribuent le plus aux résultats économiques ?

Quelle est la marge bénéficiaire globale ?

Comment se répartissent les commandes entre les différents modes de transport selon les marchés ?

Observe-t-on des différences de performance économique selon les marchés et les catégories de produits ?

Approche analytique : les résultats permettent d'identifier des tendances et des associations entre indicateurs. Ils ne permettent pas, à eux seuls, de démontrer que les retards provoquent une baisse des ventes ou des bénéfices.

**3. Source et description des données**
Le jeu de données utilisé est "DataCo Smart Supply Chain for Big Data Analysis", il a été téléchargé sur la plateforme Kaggle. 

Lien : https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

Le fichier utilisé "DataCoSupplyChainDataset.csv" regroupe 180 519 lignes pour 53 colonnes et couvre une période d'enregistrement allant de 2015 à 2018. 

**4. Traitement et mise en forme des données**
**4.A. Import des données sur SQL serveur**
**4.B. Nettoyage des données en SQL**
**4.C. Import des données sur PowerBI et transformation via PowerQuerry**
**4.D. Modélisation et DAX**
**4.E. Création des Rapports sur PowerBI**

**5. Interprétation des données et réponse aux questions métiers**


> [!NOTE]
>Donc coila

:rocket:
