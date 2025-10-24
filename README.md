# 🎲 Instagram Collaboration Random Draw

Une application web interactive pour organiser des tirages au sort mensuels pour des collaborations Instagram avec Aurélien ou Anthony.

## 📋 Table des matières

- [Fonctionnalités](#-fonctionnalités)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Système de pondération](#-système-de-pondération)
- [Configuration](#️-configuration)
- [Structure du projet](#-structure-du-projet)
- [Données persistantes](#-données-persistantes)

## ✨ Fonctionnalités

- **Système de pondération intelligent** basé sur le classement (Top 1-10)
- **Exclusion automatique des modérateurs** du tirage au sort
- **Double méthode d'import** :
  - Import depuis un leaderboard texte (copier-coller)
  - Ajout manuel participant par participant
- **Validation robuste** :
  - Détection des doublons
  - Vérification des points négatifs
  - Limite de 10 participants
  - Exclusion automatique des modérateurs
- **Historique complet** des tirages avec export CSV
- **Persistance des données** : les participants et l'historique sont sauvegardés automatiquement
- **Interface intuitive** avec statistiques en temps réel

## 🚀 Installation

### Prérequis

- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)

### Étapes d'installation

1. Clonez le dépôt :
```bash
git clone <url-du-repo>
cd instagram-collab-draw
```

2. Installez les dépendances :
```bash
pip install -r requirements.txt
```

3. Lancez l'application :
```bash
streamlit run app.py
```

L'application s'ouvrira automatiquement dans votre navigateur à l'adresse `http://localhost:8501`

## 📖 Utilisation

### Ajouter des participants

#### Option 1 : Import depuis un leaderboard

1. Copiez votre leaderboard depuis Instagram (format texte)
2. Collez-le dans la zone de texte "Paste your leaderboard here"
3. Cliquez sur "Import from Leaderboard"

**Formats supportés :**
```
1 John Doe 150
2 Jane Smith 120
...
```
ou
```
1
John Doe
+150
2
Jane Smith
+120
...
```

#### Option 2 : Ajout manuel

1. Remplissez le formulaire avec :
   - Nom du participant
   - Position dans le classement (1-10)
   - Nombre de points
2. Cliquez sur "Add"

### Effectuer un tirage au sort

1. Vérifiez la liste des participants
2. Consultez le nombre total d'entrées
3. Cliquez sur "🎲 Draw Winner"
4. Le gagnant est affiché avec une animation

### Gérer l'historique

- **Voir l'historique** : Tous les tirages sont affichés en bas de page
- **Exporter** : Cliquez sur "📥 Download History (CSV)" pour télécharger l'historique
- **Effacer** : Cliquez sur "🗑️ Clear History" pour réinitialiser

## 🎟️ Système de pondération

Le système attribue un nombre d'entrées différent selon le classement :

| Position | Entrées | Probabilité |
|----------|---------|-------------|
| 🥇 Top 1 | 4 | 25% |
| 🥈 Top 2 | 3 | 18.75% |
| 🥉 Top 3 | 2 | 12.5% |
| 🏅 Top 4-10 | 1 | 6.25% |

*Les probabilités sont calculées dynamiquement en fonction des participants présents*

## ⚙️ Configuration

### Fichier config.json

Le fichier `config.json` permet de personnaliser l'application :

```json
{
  "moderators": [
    "Tsukoon Art",
    "Melanie Materne",
    ...
  ],
  "weighting_system": {
    "1": 4,
    "2": 3,
    "3": 2,
    "4": 1,
    ...
  },
  "max_participants": 10
}
```

### Modifier la liste des modérateurs

1. Ouvrez `config.json`
2. Ajoutez ou supprimez des noms dans la liste "moderators"
3. Redémarrez l'application

## 📁 Structure du projet

```
instagram-collab-draw/
├── app.py              # Application principale
├── requirements.txt    # Dépendances Python
├── config.json         # Configuration (modérateurs, pondération)
├── .gitignore         # Fichiers à ignorer par Git
├── README.md          # Documentation
└── data/              # Données persistantes (créé automatiquement)
    ├── participants.json  # Liste des participants
    └── history.json       # Historique des tirages
```

## 💾 Données persistantes

### Sauvegarde automatique

Les données sont automatiquement sauvegardées dans le dossier `data/` :

- **participants.json** : Liste actuelle des participants
- **history.json** : Historique complet des tirages

### Restauration

Les données sont chargées automatiquement au démarrage de l'application. Vous pouvez :

- Fermer et rouvrir l'application sans perdre vos données
- Sauvegarder le dossier `data/` pour faire un backup
- Restaurer des données en remplaçant les fichiers JSON

### Réinitialisation

Pour remettre à zéro l'application :

1. Supprimez le dossier `data/`
2. Ou cliquez sur "🗑️ Clear All" pour les participants
3. Et "🗑️ Clear History" pour l'historique

## 🔧 Technologies utilisées

- **Streamlit** 1.31.0 - Framework web interactif
- **Pandas** 2.2.0 - Manipulation de données
- **Python** 3.8+ - Langage de programmation

## 📝 Notes importantes

- Les **modérateurs sont automatiquement exclus** des tirages
- Impossible d'ajouter un modérateur manuellement
- Maximum **10 participants** par tirage
- Les **points négatifs ne sont pas autorisés**
- Chaque **position est unique** (pas de doublons de rang)

## 🐛 Problèmes connus

Si vous rencontrez des problèmes :

1. Vérifiez que vous avez les bonnes versions des dépendances
2. Supprimez le cache Streamlit : `.streamlit/`
3. Redémarrez l'application

## 📄 Licence

Ce projet est destiné à un usage personnel pour les collaborations Instagram.

## 👥 Contributeurs

Développé pour les collaborations Instagram avec Aurélien et Anthony.
