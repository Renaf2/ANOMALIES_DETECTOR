README – Détecteur d'anomalies textuelles et financières V4
Description
Cette application est un outil de recherche et d’analyse conçu pour détecter des signaux faibles d’anomalies dans les rapports financiers, les débats parlementaires, la presse et les tendances de recherche. Elle croise plusieurs sources de données (SEC EDGAR, Euronext, Assemblée nationale, flux RSS, Google Trends) et applique des méthodes de traitement du langage naturel (analyse de fréquence, disparition de termes, dissonance sémantique, score de flou) ainsi que des tests micro‑financiers (loi de Benford, arrondis suspects, micro‑prélèvements).

L’application est destinée aux chercheurs, journalistes d’investigation, analystes financiers ou toute personne souhaitant surveiller et comparer des corpus textuels d’une année sur l’autre, et identifier des écarts ou des anomalies potentielles.

Fonctionnalités principales
Collecte automatique de données depuis :

SEC EDGAR (États‑Unis) – rapports annuels 10‑K des sociétés du S&P 500.

Euronext (France) – informations sur les sociétés du CAC 40 (fiabilité limitée, voir notes).

Assemblée nationale – amendements déposés (archives OpenData par législature).

Presse – flux RSS de plusieurs médias français (Les Echos, Le Monde, Boursorama).

Google Trends – intérêt de recherche pour des mots‑clés d’alerte.

Analyses textuelles :

Comptage et évolution de termes d’alerte (français / anglais).

Détection de disparitions de termes entre deux années (seuils configurables).

Calcul de dissonance sémantique entre les rapports officiels et la presse (via SBERT multilingue).

Score de flou (vagueness) basé sur l’emploi de termes imprécis.

Extraction d’extraits contextuels (KWIC) pour une vérification humaine rapide.

Micro‑anomalies financières :

Test de Benford sur les montants.

Détection d’arrondis suspects (trop de valeurs à .00).

Repérage de micro‑prélèvements répétitifs.

Score composite de suspicion :
Combine normalisé (0‑1) le flou, la dissonance et les disparitions de termes pour produire une watchlist priorisée.

Interface graphique (PyQt5) :

Sélection de l’indice (S&P 500 / CAC 40).

Choix des années à comparer.

Filtrage et sélection des entreprises.

Paramétrage des mots‑clés d’alerte.

Chargement d’un fichier de transactions (CSV / FEC).

Bouton de rafraîchissement forcé du cache.

Bouton Annuler pour interrompre une analyse longue.

Rapport détaillé :
Affichage des résultats dans un onglet dédié, avec possibilité de sauvegarder en CSV.

Sources de données utilisées
Source	Description
SEC EDGAR	Rapports 10‑K des entreprises du S&P 500 (via l’index JSON des dépôts).
Euronext	Pages produits des sociétés du CAC 40 (scraping simple – peu fiable).
Assemblée nationale	Archives OpenData des amendements (fichiers JSON zipés par législature).
Presse	Flux RSS de : Les Echos, Le Monde, Boursorama.
Google Trends	Intérêt moyen annuel pour les mots‑clés d’alerte.
Note sur Euronext : le site live.euronext.com est une application JavaScript monopage (SPA) ; le scraping simple ne récupère pas le contenu textuel complet. Pour une collecte robuste, il est recommandé d’utiliser l’API de l’AMF ou de récupérer directement les rapports annuels sur les sites des sociétés.

Installation
Prérequis
Python 3.8 ou supérieur.

Un environnement virtuel (recommandé).

Dépendances
Installez les paquets suivants :

bash
pip install pandas numpy requests beautifulsoup4 feedparser pytrends PyQt5 sentence-transformers scikit-learn
Téléchargement
Clonez ce dépôt ou récupérez le fichier Anomalie_Research_v4.py.

Premier lancement
bash
python Anomalie_Research_v4.py
Au premier démarrage, le modèle SBERT multilingue (paraphrase-multilingual-MiniLM-L12-v2) sera téléchargé automatiquement (environ 500 Mo). Assurez‑vous d’avoir une connexion internet.

Utilisation
1. Configuration
Indice : choisissez S&P 500 (rapports SEC) ou CAC 40 (Euronext).

Années : saisissez l’année précédente et l’année courante à comparer.

Liste des entreprises : cliquez sur Charger la liste pour récupérer les sociétés de l’indice. Vous pouvez filtrer par nom et sélectionner/désélectionner des entreprises individuellement.

Options avancées : cochez Forcer le rafraîchissement pour ignorer le cache local et re‑télécharger toutes les données. Ajustez la législature de l’Assemblée nationale si nécessaire.

Fichier de transactions : optionnel. Chargez un fichier CSV ou FEC contenant des montants pour les analyses micro‑financières. Le format attendu est celui des exports comptables français (séparateur | pour FEC, virgule ou point comme séparateur décimal).

Mots‑clés d’alerte : modifiez les listes anglaises et françaises selon vos besoins (un mot par ligne).

2. Lancement de l’analyse
Cliquez sur Lancer l’analyse. La progression s’affiche dans la barre et le statut en bas de fenêtre. L’opération peut être longue (plusieurs minutes) selon le nombre d’entreprises et la disponibilité des sources.

Pendant l’exécution, vous pouvez cliquer sur Annuler pour interrompre proprement l’analyse.

3. Résultats
Une fois terminée, l’onglet Résultats affiche un rapport structuré comprenant :

Statut des sources.

Disparitions de termes dans les rapports officiels, la presse et l’Assemblée nationale.

Dissonance sémantique et score de flou.

Signaux croisés (officiel vs presse).

Résultats des micro‑anomalies financières.

Score composite de suspicion (watchlist).

Extraits contextuels (KWIC) pour les sociétés les plus suspectes.

Évolution des intérêts Google Trends.

Vous pouvez sauvegarder ce rapport au format CSV via le bouton Sauvegarder le rapport.

Structure du cache
Les données téléchargées sont stockées dans le dossier cache_data/ à la racine de l’application. Les fichiers sont conservés 7 jours par défaut (modifiable dans le code via CACHE_TTL_HOURS). Utilisez le bouton Forcer le rafraîchissement pour ignorer le cache et tout re‑télécharger.

Limitations connues
Collecte Euronext : peu fiable pour l’instant (voir note ci‑dessus). Nous travaillons sur une intégration avec l’API de l’AMF.

Flux RSS : ne fournissent que les articles récents ; pour un historique sur plusieurs années, il est nécessaire de maintenir une base de données locale ou d’utiliser une archive payante.

Google Trends : les données sont sujettes à des variations de disponibilité et à des limites de requêtes.

Modèle SBERT : nécessite une connexion internet pour le premier téléchargement et consomme environ 2 Go de RAM lors de l’inférence.

Performances : l’analyse de toutes les sociétés du S&P 500 peut prendre plus de 20 minutes, selon la latence réseau et la charge des serveurs SEC.

Contribuer
Les contributions sont les bienvenues ! Vous pouvez :

Signaler des bugs via les issues.

Proposer des améliorations (nouveaux indices, meilleures sources pour le CAC 40, optimisation du cache, etc.).

Soumettre des pull requests.

Merci de respecter les conventions de codage existantes et d’ajouter des tests lorsque c’est pertinent.

Licence
Ce projet est distribué sous licence MIT. Vous êtes libre de l’utiliser, de le modifier et de le redistribuer, à condition de conserver la mention de copyright et la licence dans les copies.

Remerciements
Ce projet s’appuie sur des bibliothèques open source : PyQt5, pandas, scikit‑learn, sentence‑transformers, feedparser, pytrends, etc. Un grand merci à leurs développeurs.

Auteur : [Renaf2]
Version : 4.0 – corrigée et enrichie suite à l’audit de Claude IA.