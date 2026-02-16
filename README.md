# API Pokémon - Documentation

## Vue d'ensemble

Cette application est une API web Pokémon développée en Go qui permet de consulter et filtrer des cartes Pokémon à partir de fichiers JSON.

## Structure du projet

```
API TP/
├── main.go                          # Point d'entrée de l'application
├── go.mod                           # Dépendances du projet
├── card.json                        # Données des cartes Pokémon
├── serie.json                       # Données des séries
├── caracteristiques.json            # Caractéristiques des cartes
├── assets/
│   └── css/
│       └── style.css               # Styles CSS
├── src/
│   ├── controllers/
│   │   ├── pokemon.controllers.go   # Handlers pour les Pokémon
│   │   └── test.controllers.go      # Handler pour la page de test
│   ├── services/
│   │   └── pokemon.service.go       # Logique métier pour les cartes
│   ├── routes/
│   │   ├── main.routes.go           # Routes principales
│   │   ├── pokemon.routes.go        # Routes Pokémon
│   │   └── test.routes.go           # Routes test
│   └── helper/
│       └── templates.helper.go      # Fonctions pour rendre les templates
└── templates/
    ├── list_pokemons.html           # Page liste des cartes
    ├── filter_pokemon.html          # Page de filtre
    └── exemple_formulaire.html      # Page de formulaire test
```

## Routes disponibles

| Route | Méthode | Description |
|-------|---------|-------------|
| `/` | GET | Accueil - Liste tous les Pokémon |
| `/pokemons` | GET | Liste complète des cartes |
| `/pokemons/filter` | GET | Formulaire de recherche |
| `/pokemons/filter` | POST | Traite la recherche |
| `/test` | GET | Page de test avec formulaire |
| `/assets/` | GET | Fichiers statiques (CSS, images) |

## Comment utiliser

### 1. Compiler l'application
```bash
go build -o app.exe
```

### 2. Lancer l'application
```bash
./app.exe
```

L'application démarre sur `http://localhost:8080`

### 3. Accéder à l'interface web

- **Accueil** : http://localhost:8080/
- **Filtrer les cartes** : http://localhost:8080/pokemons/filter
- **Page de test** : http://localhost:8080/test

## Fonctionnalités

### 1. Consultation des cartes
- Affichage en grille de toutes les cartes Pokémon
- Images des cartes (avec fallback en cas de lien cassé)
- Informations (ID, nom)

### 2. Filtrage des cartes
- Formulaire de recherche par nom
- Recherche en temps réel
- Résultats affichés dans la même grille

### 3. Page de test
- Formulaire d'exemple avec différents types d'entrées
- Validation de base
- Styles cohérents

## Dépendances

Aucune dépendance externe requise. Le projet utilise uniquement les packages standard de Go:
- `net/http` - Serveur web
- `html/template` - Rendu des templates
- `encoding/json` - Parsing JSON
- `io/ioutil` - Lecture de fichiers
- `log` - Logging

## Architecture

### Services
- **CardService** : Gère le chargement et l'accès aux données des cartes

### Controllers
- **pokemon.controllers.go** : Handlers pour l'affichage et le filtrage
- **test.controllers.go** : Handler pour la page de test

### Helpers
- **templates.helper.go** : Utilitaires pour rendre les templates HTML

### Routes
- **main.routes.go** : Initialisation de toutes les routes
- **pokemon.routes.go** : Routes Pokémon
- **test.routes.go** : Routes de test

## Améliorations possibles

1. **Base de données** : Remplacer les fichiers JSON par une base de données
2. **API RESTful** : Ajouter des endpoints JSON pour une intégration API
3. **Pagination** : Implémenter la pagination pour les listes longues
4. **Recherche avancée** : Filtrer par série, rareté, type, etc.
5. **Authentification** : Ajouter un système d'authentification utilisateur
6. **Tests** : Ajouter des tests unitaires et d'intégration
7. **Docker** : Créer un Dockerfile pour faciliter le déploiement

## Débogage

Pour activer des logs plus détaillés, consultez les messages affichés dans la console au démarrage.

## License

Libre d'utilisation à des fins éducatives.
