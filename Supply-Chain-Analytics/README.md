# Analyse de la performance commerciale et logistique d'une chaîne de distribution - SupplyChainAnalysis

:large_blue_circle: **1. Présentation du projet**

Ce projet consiste à analyser et présenter les performances commerciales et logistiques d'une chaîne de distribution à partir du jeu de données DataCo Smart Supply Chain.

L'objectif est de transformer des données transactionnelles brutes en indicateurs de performance permettant d'étudier les modes de transport, les volumes de commandes, les délais de livraison ainsi que les résultats économiques.

Périmètre de l'analyse : le projet porte principalement sur la distribution des produits vendus, depuis leurs commandes jusqu'à leurs livraisons aux clients. Il ne couvre pas directement les approvisionnements fournisseurs ou la gestion des stocks.

Les outils utilisés pour ce projet sont : 

- Jira : pour la création d'un Backlog référençant et structurant les questions métiers
- SQL Server : pour la visualisation, la transformation et le nettoyage des données
- Power BI Desktop : pour la modélisation des données, la création d'indicateurs DAX et la création de rapports interactifs

:large_blue_circle: **2. Objectifs et problématiques métier**

L'analyse s'articule autour de deux axes complémentaires : caractériser la performance logistique et la performance économique.

Les questions métiers ont été référencées et organisées dans un Backlog sur Jira. 

<img width="1549" height="626" alt="image" src="https://github.com/user-attachments/assets/ca8986cb-fed5-47d0-a228-e6a71ecb0fc1" />

Les problématiques métiers ont été structurées sous la forme de 2 "epics" intitulés "Analyse de la performance logistique" et "Analyse de la performance commerciale et économique".

Au sein d'un epic, les problématiques métiers sont référencées sous la forme de tickets : 

<img width="950" height="600" alt="image" src="https://github.com/user-attachments/assets/04e15f7c-596e-4ded-96d5-c0dcbf98670f" />

Voici la construction d'un ticket qui comprend la description et les critères d'acceptation afin de répondre à la problématique métier posée : 

<img width="954" height="366" alt="image" src="https://github.com/user-attachments/assets/cdf2df8a-858d-4acc-b98c-5d0d8e636fa1" />

:green_circle: **Performance logistique**

- Comment évoluent les volumes de commandes dans le temps ?
- Quels sont les délais de livraison réels par rapport aux délais prévus ?
- Quelle est la fréquence des retards de livraison ?
- Quels marchés et quelles régions présentent les taux de retard les plus élevés ?
- Les performances de livraison varient-elles selon les modes de transport ?
- Certaines catégories de produits sont-elles davantage associées aux retards ?

:green_circle: **Performance commerciale et économique**

- Quel est le montant du chiffre d'affaires ? 
- Quelle est la marge bénéficiaire globale ?
- Quels marchés et quelles catégories de produits contribuent le plus aux résultats économiques ?
- Comment se répartissent les commandes entre les différents modes de transport selon les marchés ?
- Observe-t-on des différences de performance économique selon les marchés et les catégories de produits ?

Approche analytique : les résultats permettent d'identifier des tendances et des associations entre indicateurs. Ils ne permettent pas, à eux seuls, de démontrer que les retards provoquent une baisse des ventes ou des bénéfices.

:large_blue_circle: **3. Source et description des données**
Le jeu de données utilisé est "DataCo Smart Supply Chain for Big Data Analysis", il a été téléchargé sur la plateforme Kaggle. 

Lien : https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

Le fichier utilisé "DataCoSupplyChainDataset.csv" regroupe 180 519 lignes pour 53 colonnes et couvre une période d'enregistrement allant de 2015 à 2018. 

:large_blue_circle: **4. Traitement et mise en forme des données**

Afin de répondre aux problématiques métier définies en amont, les données sont importées et explorées dans SQL Server. 

Une première sélection des variables pertinentes est réalisée, avant leur exploitation dans Power BI.

Les données sont ensuite préparées et structurées pour permettre la création d'un modèle de données en étoile, le développement d'indicateurs DAX et la conception de rapports interactifs.

:large_blue_circle: **4.A. Import et visualisation des données sur SQL server**

La première étape consiste à créer une base de données dédiée au projet dans SQL Server, intitulée SupplyChain_Analysis.

<img width="723" height="255" alt="image" src="https://github.com/user-attachments/assets/7e814a04-4c04-42ed-b0b2-5243fdac8d95" />


Après avoir tenu compte de l'aperçu des données, les fichiers de données "DataCoSupplyChainDataset" , "DescriptionDataCoSupplyChain" , "tokenized_access_logs" au format csv sont ensuite importés dans notre nouvelle base de données intitulée : "SupplyChain_Analysis".

Les colonnes pouvant contenir des valeurs nulles sont configurées pour les autoriser lors de l'importation. Cette configuration permet de conserver les enregistrements incomplets afin de pouvoir les examiner et décider de leur traitement au cours de l'analyse.

<img width="821" height="747" alt="image" src="https://github.com/user-attachments/assets/da45b241-c40c-4535-bab6-7df710650498" />

L'importation des tables est ensuite contrôlée : 

:yellow_circle: USE SupplyChain_Analysis;\
GO

:yellow_circle: SELECT\
TABLE_SCHEMA,\
TABLE_NAME\
FROM INFORMATION_SCHEMA.TABLES\
WHERE TABLE_TYPE = 'BASE TABLE';

<img width="1459" height="132" alt="image" src="https://github.com/user-attachments/assets/caa9e4b6-67e4-47df-89e2-499c5d2328d5" />

Le contenu de la table pour les 10 premières lignes est également observé pour contrôler la bonne importation de la table.

:yellow_circle: SELECT TOP (10) *\
FROM dbo.[Raw_DataCoSupplyChainDataset];

<img width="1458" height="262" alt="image" src="https://github.com/user-attachments/assets/cb45bf98-e6f3-466c-9e73-38d0cf45fc55" />

:yellow_circle: SELECT COLUMN_NAME\
FROM INFORMATION_SCHEMA.COLUMNS\
WHERE TABLE_NAME = 'Raw_DataCoSupplyChainDataset'\
ORDER BY ORDINAL_POSITION;

<img width="1462" height="439" alt="image" src="https://github.com/user-attachments/assets/5849c0ff-a643-4902-bbef-34f57b996e09" />

L'ensemble des colonnes est ensuite listé afin de permettre de choisir les données qui permettront de répondre aux problématiques métiers. 

:large_blue_circle: **4.B. Sélection et préparation des données en SQL**

Afin de faciliter l'exploitation des données dans Power BI, une vue SQL est créée à partir de la table brute Raw_DataCoSupplyChainDataset.

Cette vue regroupe les variables nécessaires aux analyses commerciales et logistiques, c'est à dire les informations relatives aux commandes, délais de livraison, modes de transport, produits, données géographiques et indicateurs économiques.

Cette étape permet de disposer d'une source de données structurée et ciblée pour la suite du projet, tout en conservant la table brute comme référence.

:yellow_circle: GO\
CREATE VIEW dbo.vw_SupplyChain_Analysis AS\
SELECT\
    [Order_Id],\
    [Order_Status],\
    [order_date_DateOrders],\
    [Delivery_Status],\
    [Late_delivery_risk],\
    [Days_for_shipping_real],\
    [Days_for_shipment_scheduled],\
    [shipping_date_DateOrders],\
    [Shipping_Mode],\
    [Category_Name],\
    [Department_Name],\
    [Product_Name],\
    [Order_Item_Quantity],\
    [Sales],\
    [Sales_per_customer],\
    [Order_Item_Total],\
    [Benefit_per_order],\
    [Order_Profit_Per_Order],\
    [Order_Item_Profit_Ratio],\
    [Market],\
    [Order_Region],\
    [Order_Country],\
    [Order_State],\
    [Customer_Segment]\
FROM dbo.[Raw_DataCoSupplyChainDataset];

Le contenu de la table est contrôlé en observant les 10 premières lignes. 

:yellow_circle: GO\
SELECT TOP (10) *\
FROM dbo.vw_SupplyChain_Analysis;

<img width="1462" height="260" alt="image" src="https://github.com/user-attachments/assets/a31eb28c-a18d-48ee-ba2f-beb22e05250e" />

:large_blue_circle: **4.C. Import des données sur Power BI et transformation via Power Query**

La vue vw_SupplyChain_Analysis est ensuite importée dans Power BI Desktop via une connexion à SQL Server.

Power Query est utilisé pour examiner et préparer les données avant leur chargement dans le modèle analytique.

Cette étape permet de vérifier les types de données et de réaliser les transformations nécessaires à leur exploitation dans Power BI.

<img width="1501" height="875" alt="image" src="https://github.com/user-attachments/assets/e899dd93-66dc-46c6-8700-6552f90659d1" />


:large_blue_circle: **4.D. Modélisation et DAX**

Les données sont organisées selon un modèle en étoile composé d'une table de faits Faits_Ventes et de quatre tables de dimensions : Dim_Date, Dim_Produits, Dim_Clients et Dim_Géographie.

**Création des tables de dimensions**

Les dimensions Produits, Clients et Géographie sont créées dans Power Query à partir de références de la requête source.

Cette méthode permet de sélectionner les attributs nécessaires à chaque dimension, puis de supprimer les doublons afin d'obtenir une liste de valeurs distinctes. Chaque dimension apporte ainsi un axe d'analyse spécifique :

**Dim_Produits :** informations relatives aux produits, catégories et départements.

**Dim_Clients :** informations relatives aux clients.

**Dim_Géographie :** informations relatives aux marchés et aux régions.

**Création de la dimension temporelle**

La table Dim_Date est créée directement en DAX à l'aide des fonctions CALENDAR et ADDCOLUMNS.

Une plage de dates allant du 1er janvier 2015 au 31 décembre 2018 est définie. La table est ensuite amendée avec plusieurs attributs temporels : année, trimestre, numéro du mois, nom du mois, année-mois et jour de la semaine.

:yellow_circle: DIM_Date = 
ADDCOLUMNS(
    CALENDAR(
        DATE(2015, 1, 1),
        DATE(2018, 12, 31)
    ),
    "Annee", YEAR([Date]),
    "Trimestre", "T" & FORMAT([Date], "Q"),
    "Mois_Numero", MONTH([Date]),
    "Mois", FORMAT([Date], "MMMM"),
    "Annee_Mois", FORMAT([Date], "YYYY-MM"),
    "Jour", DAY([Date]),
    "Jour_Semaine", FORMAT([Date], "DDDD")
)

Cette dimension permet d'analyser l'évolution des indicateurs selon différentes granularités temporelles.

**Suppression des colonnes redondantes**

Lors de la préparation des données dans Power Query, plusieurs colonnes d'identifiants présentant exactement les mêmes valeurs ont été identifiées. Afin d'éviter les redondances et de simplifier le modèle de données, les colonnes suivantes ont été supprimées :

Order_Item_Cardprod_Id, redondante avec Product_Card_Id.

Product_Category_Id, redondante avec Category_Id.

Order_Customer_Id, redondante avec Customer_Id.

Pour chaque paire, une seule colonne d'identification a été conservée. Cette opération permet d'alléger le modèle, de limiter les informations dupliquées et de faciliter sa compréhension et sa maintenance.

**Mise en place des relations**

Les quatre dimensions sont reliées à la table de faits selon des relations de type un-à-plusieurs (1:*), avec un sens de filtrage unique des dimensions vers la table de faits.

Cette organisation constitue un modèle en étoile qui facilite la navigation entre les données et permet de croiser les indicateurs commerciaux et logistiques selon différentes perspectives.

Le modèle relationnel crée sur Power Bi est le suivant : 

<img width="1169" height="801" alt="image" src="https://github.com/user-attachments/assets/5f220e97-395a-4fdf-8040-09a7dea7593c" />

**Création des indicateurs DAX**

Des mesures DAX sont ensuite développées pour répondre aux problématiques métier. Elles permettent notamment de calculer :

:yellow_circle: Le nombre de commandes : Nombre de commandes = DISTINCTCOUNT(Faits_Ventes[Order_Id])
  
:yellow_circle: Le nombre de commandes en retard : Nombre de commandes en retard = CALCULATE(DISTINCTCOUNT(Faits_Ventes[Order_Id]),FILTER(Faits_Ventes, Faits_Ventes[Days_for_shipping_real] > Faits_Ventes[Days_for_shipment_scheduled]))
  
:yellow_circle: Le chiffre d'affaires : Chiffre d'affaire total = SUM(Faits_Ventes[Sales])

:yellow_circle: Le bénéfice total : Bénéfice total = SUM(Faits_Ventes[Benefit_per_order])

:yellow_circle: La marge bénéficiaire : Marge bénéficiaire = DIVIDE([Bénéfice total],[Chiffre d'affaire total])

:yellow_circle: Les délais moyens de livraison : Delai réel moyen = AVERAGE(Faits_Ventes[Days_for_shipping_real])

:yellow_circle: Le taux de retard : Taux de retard = DIVIDE(CALCULATE(COUNTROWS(Faits_Ventes), FILTER(Faits_Ventes, Faits_Ventes[Days_for_shipping_real] > Faits_Ventes[Days_for_shipment_scheduled])), COUNTROWS(Faits_Ventes))

:large_blue_circle: **4.E. Création des Rapports sur PowerBI**

À partir du modèle de données et des mesures DAX développées précédemment, deux pages de rapports interactifs sont créées dans Power BI Desktop.

Chaque page répond à un axe d'analyse défini dans les problématiques métier du projet.

**1. Analyse de la performance logistique**

Cette première page est consacrée à l'analyse des volumes de commandes et de la performance des livraisons.

Elle regroupe plusieurs indicateurs et visualisations permettant notamment de :

Suivre l'évolution du nombre de commandes dans le temps.

Comparer les délais de livraison réels aux délais prévus.

Mesurer le taux de retard des livraisons.

Comparer les performances selon les modes de transport.


<img width="1457" height="811" alt="image" src="https://github.com/user-attachments/assets/9c13fa69-edf4-4996-b903-ce1640868e6a" />


**2. Analyse de la performance commerciale et économique**

La seconde page porte sur l'analyse des ventes et de la rentabilité de l'activité commerciale.

Elle permet notamment de :

Suivre le chiffre d'affaires et le bénéfice généré.

Évaluer la marge bénéficiaire.

Comparer les résultats économiques selon les marchés et les catégories de produits.

Analyser la répartition des commandes entre les différents modes de transport et les marchés.

Les indicateurs sont présentés sous forme de cartes KPI, de graphiques et de tableaux afin de faciliter la lecture et la comparaison des résultats. Des filtres interactifs permettent d'affiner les analyses selon les dimensions disponibles dans le modèle de données.


<img width="1444" height="809" alt="image" src="https://github.com/user-attachments/assets/74c69c07-b85f-47da-8045-cf529f790c7a" />


:large_blue_circle: **4.F. Harmonisation linguistique du rapport**

Afin d'assurer une lecture cohérente et accessible des rapports, une harmonisation linguistique ciblée est réalisée dans Power BI.

Les titres des pages, les intitulés des indicateurs et les libellés des visualisations sont traduits en français. Les principales catégories de données utilisées dans les analyses, notamment les modes d'expédition et les statuts de livraison, sont également harmonisées dans Power Query.

**Les correspondances suivantes sont appliquées :**

**Modes d'expédition :**

First Class : Expédition prioritaire

Second Class : Expédition en deuxième classe

Same Day : Expédition le jour même

Standard Class : Expédition standard

**Statuts de livraison :**

Shipping on time : Livraison dans les temps

Advance shipping : Livraison en avance

Late delivery : Livraison en retard

Shipping canceled : Livraison annulée

Les noms propres des produits et les identifiants techniques sont conservés dans leur langue d'origine afin d'éviter des transformations inutiles et de préserver la cohérence des données sources.

Cette approche permet d'obtenir des rapports majoritairement francophones tout en conservant l'intégrité des informations initiales.

:large_blue_circle: **5. Interprétation des données et réponse aux questions métiers**

**5.A. Analyse de la performance logistique**

**Évolution des volumes de commandes**

Le suivi mensuel montre une activité relativement régulière sur une grande partie de la période étudiée, avec des fluctuations du nombre de commandes et de commandes en retard. Les deux indicateurs permettent de suivre conjointement l'évolution de l'activité et celle des retards.

**Comparaison des délais réels et prévus**

Le délai moyen réel de livraison est de 3,50 jours, contre 2,93 jours prévus. L'écart moyen est donc de 0,57 jour, ce qui indique que les délais observés sont globalement supérieurs aux délais prévus.

**Fréquence des retards**

Le taux de retard affiché est de 57 %. Cet indicateur correspond à la proportion de lignes de commande dont le délai réel dépasse le délai prévu. Il permet de mesurer la fréquence des retards à l'échelle des lignes de commande, et non des commandes distinctes.

**Analyse des performances selon les modes d'expédition**

Les délais moyens varient selon les modes d'expédition. Les graphiques permettent de comparer les délais réels et prévus, ainsi que les volumes de commandes et de commandes en retard pour chaque mode. Ces résultats mettent en évidence des différences de fonctionnement entre les modes d'expédition, mais les volumes de retards doivent être interprétés en tenant compte du volume total de commandes associé à chaque mode.

**Analyse des marchés et des catégories de produits**

L'arbre de décomposition permet d'explorer les écarts de livraison selon les modes d'expédition, les catégories de produits et les marchés. Parmi les marchés affichés, les valeurs du retard moyen sont proches, autour de 2,5 jours pour LATAM, l'Europe et le Pacific Asia. Ces résultats décrivent les durées de retard observées et ne constituent pas une comparaison des taux de retard.

L'analyse actuelle permet donc d'explorer les différences de durée de retard selon plusieurs dimensions. Une comparaison spécifique des taux de retard par marché, région et catégorie de produits reste à approfondir.

**5.B. Analyse de la performance commerciale et économique**

**Chiffre d'affaires et bénéfice**

Le chiffre d'affaires total enregistré sur la période atteint 36 784 735 €. Le bénéfice total s'élève à 3 966 903 €. Le bénéfice moyen par ligne de commande est de 21,97 €.

**Marge bénéficiaire globale**

La marge bénéficiaire globale atteint 10,78 %, calculée en rapportant le bénéfice total au chiffre d'affaires total. Cet indicateur donne une vision synthétique de la rentabilité de l'activité sur la période étudiée.

**Contribution des marchés aux résultats économiques**

L'Europe représente la première contribution au bénéfice total, avec environ 1,17 million d'euros, soit 29,48 % du bénéfice. LATAM arrive en deuxième position avec environ 1,12 million d'euros, soit 28,32 %. Le Pacific Asia contribue à hauteur de 0,86 million d'euros (21,62 %), suivi de l'USCA avec 0,56 million (14,23 %) et de l'Afrique avec 0,25 million (6,35 %).

Ces résultats montrent que l'Europe et LATAM représentent ensemble une part importante du bénéfice total enregistré.

**Contribution des catégories de produits**

Le graphique du bénéfice moyen par catégorie permet de comparer les résultats économiques moyens associés aux différentes catégories de produits. Les valeurs affichées apparaissent relativement proches. Il ne met donc pas en évidence, à lui seul, une différence très marquée entre les catégories.

**Répartition des commandes selon les modes d'expédition et les marchés**

Les visualisations permettent de comparer le nombre de commandes par mode d'expédition et par marché, ainsi que la répartition relative des modes au sein de chaque marché. Le mode d'expédition standard représente la part la plus importante des volumes observés dans les différents marchés.

**Performance économique selon les modes d'expédition**

Le bénéfice total varie selon les modes d'expédition. Le mode standard concentre le bénéfice total le plus élevé, suivi des modes de deuxième classe et de première classe. Cette comparaison porte sur les montants totaux : elle ne permet pas de conclure que le mode standard présente la meilleure rentabilité unitaire, car les volumes de commandes diffèrent selon les modes.

**5.C. Synthèse**

Cette analyse met en évidence plusieurs caractéristiques de la chaîne de distribution étudiée : des délais réels globalement supérieurs aux délais prévus, des différences de durée de livraison selon les modes d'expédition, ainsi qu'une contribution économique importante de l'Europe et de LATAM.

Le modèle de données et les rapports Power BI permettent de croiser les indicateurs logistiques et économiques selon plusieurs dimensions, notamment le temps, les marchés, les catégories de produits et les modes d'expédition.

Les résultats présentés décrivent les tendances et les associations observées dans le jeu de données. Ils ne permettent pas, à eux seuls, d'établir des relations de causalité entre les retards de livraison et les résultats commerciaux ou économiques.
