# Supply Chain Analytics

> [!NOTE]
>Donc coila
> :rocket:

Analyse de la performance commerciale et logistique d'une chaîne de distribution

**1. Présentation du projet**

Ce projet consiste à analyser les performances commerciales et logistiques d'une activité de distribution à partir du jeu de données DataCo Smart Supply Chain.

L'objectif est de transformer des données transactionnelles brutes en indicateurs de performance permettant d'étudier les volumes de commandes, les délais de livraison, les modes de transport ainsi que les résultats économiques.

Le projet mobilise SQL Server pour l'exploitation et la structuration des données, puis Power BI pour la modélisation analytique, la création d'indicateurs DAX et la conception de tableaux de bord interactifs.

Périmètre de l'analyse : le projet porte principalement sur la distribution des produits vendus, depuis les commandes jusqu'à leur livraison aux clients. Il ne couvre pas directement les approvisionnements fournisseurs ou la gestion des stocks.

**2. Objectifs et problématiques métier**

L'analyse s'articule autour de deux axes complémentaires : la performance logistique et la performance commerciale et économique.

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

Source du jeu de données

DataCo Smart Supply Chain for Big Data Analysis

Plateforme : Kaggle

Lien : https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

Fichier principal : DataCoSupplyChainDataset.csv

Nombre de lignes : 180 519

Nombre de colonnes initiales : 53

Période couverte : 2015–2018


