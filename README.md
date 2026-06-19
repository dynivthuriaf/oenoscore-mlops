# ŒnoScore

ŒnoScore est un projet MLOps de bout en bout qui estime la qualité d'un vin rouge à partir de onze caractéristiques physico-chimiques. Il couvre l'ingestion et la validation des données, la préparation du jeu d'entraînement, l'entraînement d'un modèle ElasticNet, son évaluation avec MLflow et la mise à disposition des prédictions dans une application web Flask.

## Fonctionnalités

- téléchargement automatique du jeu de données Wine Quality ;
- validation des colonnes à partir d'un schéma YAML ;
- séparation des données en jeux d'entraînement et de test ;
- entraînement configurable d'un modèle de régression ElasticNet ;
- calcul des métriques RMSE, MAE et R² avec journalisation MLflow ;
- interface web de prédiction ;
- exécution locale ou déploiement avec Docker.

## Pipeline

```text
Wine Quality dataset
        │
        ▼
Ingestion ──► Validation ──► Train/test split ──► Entraînement
                                                        │
                          Interface Flask ◄── Modèle ◄──┤
                                                        ▼
                                                 Évaluation MLflow
```

Les paramètres du modèle se trouvent dans `params.yaml`, le schéma des données dans `schema.yaml` et les chemins du pipeline dans `config/config.yaml`.

## Technologies

Python, pandas, scikit-learn, MLflow, Flask, Gunicorn, YAML et Docker.

## Prérequis

- Python 3.10 ou 3.11 ;
- Git ;
- Docker, uniquement pour le déploiement conteneurisé.

## Installation locale

```bash
git clone https://github.com/dynivthuriaf/oenoscore-mlops.git
cd oenoscore-mlops
python -m venv .venv
```

Activez ensuite l'environnement virtuel :

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# Linux ou macOS
source .venv/bin/activate
```

Installez les dépendances :

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Pour travailler avec les notebooks de recherche, installez plutôt les dépendances de développement :

```bash
python -m pip install -r requirements-dev.txt
```

## Entraînement du modèle

Lancez le pipeline complet avant le premier démarrage de l'application :

```bash
python main.py
```

Les fichiers générés sont placés dans `artifacts/`. Les expériences MLflow locales sont stockées dans `mlflow.db` et leurs artefacts dans `mlartifacts/`. Ces éléments ne sont pas versionnés.

Pour consulter les expériences :

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db
```

L'interface MLflow est alors disponible sur `http://localhost:5000`. Pour utiliser un serveur MLflow distant, définissez la variable d'environnement `MLFLOW_TRACKING_URI` avant l'entraînement.

## Lancement de l'application

```bash
python app.py
```

Ouvrez `http://localhost:8080`, renseignez les onze mesures du vin, puis lancez la prédiction. La route `GET /train` permet également de réexécuter le pipeline depuis l'application.

## Déploiement avec Docker

Construisez l'image :

```bash
docker build -t oenoscore-mlops .
```

Le modèle est entraîné pendant la construction de l'image afin que le conteneur soit prêt à servir des prédictions.

Lancez le conteneur :

```bash
docker run --rm -p 8080:8080 oenoscore-mlops
```

L'application est accessible sur `http://localhost:8080`.

### Déploiement sur une plateforme cloud

Le dépôt peut être déployé sur toute plateforme acceptant un `Dockerfile` (Render, Railway, Fly.io ou un service cloud équivalent) :

1. connectez le dépôt GitHub à la plateforme ;
2. choisissez un service web basé sur Docker ;
3. laissez la plateforme construire le `Dockerfile` à la racine ;
4. exposez la variable `PORT` fournie par la plateforme, ou utilisez `8080` par défaut ;
5. utilisez `/` comme chemin de vérification de santé.

Gunicorn écoute automatiquement sur `0.0.0.0:$PORT`.

## Structure du projet

```text
├── app.py                         # Application Flask
├── main.py                        # Orchestration du pipeline d'entraînement
├── config/config.yaml             # Configuration des étapes
├── params.yaml                    # Hyperparamètres du modèle
├── schema.yaml                    # Schéma et variable cible
├── src/datascience/
│   ├── components/                # Implémentation des étapes
│   ├── config/                    # Chargement de la configuration
│   ├── entity/                    # Objets de configuration
│   ├── pipeline/                  # Pipelines d'entraînement et de prédiction
│   └── utils/                     # Fonctions utilitaires
├── templates/                     # Pages HTML
├── research/                      # Notebooks d'expérimentation
└── Dockerfile                     # Image de déploiement
```

## Licence

Ce projet est distribué sous licence [GNU GPL v3](LICENSE).

## Auteur

[@dynivthuriaf](https://github.com/dynivthuriaf)
