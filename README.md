# 📊 Baromètre du Marché de l'Emploi Data en France

Ce projet automatise la collecte, le traitement et la visualisation des offres d'emploi liées à la Data en France en utilisant l'API officielle de France Travail.

## 🚀 Fonctionnalités
- **Collecte automatisée :** Requêtes paginées sur l'API France Travail pour 4 profils clés (Data Analyst, Data Engineer, Data Scientist, BI).
- **Nettoyage de données (Regex) :** Extraction et normalisation des salaires (calcul des moyennes annuelles) et des années d'expérience requises.
- **Analyse des compétences (Text Mining) :** Détection automatique des mots-clés techniques (`Python`, `SQL`, `Power BI`, `Cloud`, etc.) dans les descriptions de postes.
- **Stockage :** Sauvegarde des données nettoyées dans une base de données relationnelle `SQLite`.
- **Data Visualisation :** Génération de graphiques (Matplotlib) analysant la répartition des salaires, les technos les plus demandées et le top des départements recruteurs.

## 🛠️ Technologies utilisées
- **Langage :** Python 3
- **Librairies :** `requests`, `pandas`, `matplotlib`, `sqlite3`, `re`
- **Source de données :** API Partenaire France Travail

## 📈 Résultats obtenus
Le script génère un tableau de bord (sauvegardé en image) mettant en avant :
1. Les compétences les plus recherchées (Power BI, Machine Learning, SQL, Azure, Python en tête).
2. Le salaire moyen annuel par type de métier.
3. Les départements géographiques qui recrutent le plus.
4. Le niveau d'expérience demandé.

## ⚙️ Installation et Utilisation
1. Clonez ce dépôt.
2. Créez un compte sur le portail développeur de France Travail pour obtenir vos clés d'API.
3. Remplacez `CLIENT_ID` et `CLIENT_SECRET` dans le script par vos identifiants.
4. Exécutez le notebook pour générer la base de données `emploi_data.db` et les graphiques.
