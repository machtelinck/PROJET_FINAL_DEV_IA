# Redressement d’adresses avec la BAN

Projet de fin de formation Développeur IA, réalisé pendant mon alternance à la Caisse d’Épargne Hauts de France.

## Le problème

Une rue mal orthographiée, abrégée ou écrite différemment du référentiel peut faire échouer une jointure exacte. L’objectif était de rapprocher des adresses internes de la Base Adresse Nationale (BAN) pour fiabiliser leur saisie et faciliter des croisements avec des données ouvertes, comme les diagnostics de performance énergétique (DPE).

## La démarche

1. **Règles de correction et recherche exacte.** Vérifier le couple code postal–commune, limiter les candidats aux rues de ce secteur et chercher d’abord une correspondance exacte, sans tenir compte de la casse.
2. **Similarité des libellés.** En cas d’écart, comparer le nom saisi à chaque candidat avec plusieurs mesures : Damerau-Levenshtein, Jaro, Jaro-Winkler, Sørensen-Dice et longueur de la plus longue sous-chaîne commune.
3. **Classement avec XGBoost.** Entraîner un classifieur sur des paires de rues étiquetées. Le prototype FastAPI classe les rues candidates et propose jusqu’à dix suggestions avec leur score. Le formulaire Django les présente pour vérification humaine.

## Résultats

Dans [une expérience du notebook](creation_model_2.ipynb), le modèle a correctement classé **91 % de 500 paires** d’un jeu de test issu d’une séparation aléatoire. Sur les paires correspondant à la même rue : **86 % de précision**, **79 % de rappel**, **F1 de 0,83**.

Ces chiffres évaluent la classification de paires, pas le taux d’adresses corrigées en production ni la proportion de bonnes rues classées en première position.

## Aperçu du prototype

![Formulaire Django de vérification de rue et tableau de suggestions avec scores](docs/ban-prototype.jpg)

*Capture du formulaire d’origine rendu avec une réponse simulée. Les adresses et scores sont illustratifs.*

## Stack et code

- **Préparation et modèle** : Python, pandas, textdistance, scikit-learn, XGBoost et MLflow ([notebook](creation_model_2.ipynb)).
- **Référentiel et API** : PostgreSQL, SQL, SQLAlchemy et FastAPI ([main.py](main.py)).
- **Interface** : Django, HTML et CSS ([formulaire](app_django/appli_django/templates/verifier_rue.html)).

Le dépôt public conserve le code du prototype, pas une application prête à déployer. Son exécution suppose notamment une base PostgreSQL chargée avec le référentiel et un modèle entraîné accessible à l’API.
