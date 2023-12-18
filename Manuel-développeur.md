# API

## Introduction

L'application intègre une API externe pour récupérer des informations sur les films et les séries télévisées. L'API propose divers points de terminaison pour obtenir des détails, effectuer des recherches et découvrir de nouveaux contenus. Voici les principales fonctionnalités et méthodes utilisées à partir de l'API externe.

## Détails de film

Méthode : getFilmDetails($id)

Objectif : Récupérer les détails d'un film spécifique.

Paramètres :
- $id (entier) : ID du film.

Retour :
- \App\Models\Film|null : Instance du modèle Film ou null si non trouvé.

Lien de l'API : [https://api.themoviedb.org/3/movie/{id}?language={api_language}](https://api.themoviedb.org/3/movie/%7Bid%7Dlanguage=%7Bapi_language%7D)

## Détails de Série TV

Méthode : getSerieDetails($id)

Objectif : Récupérer les détails d'une série TV spécifique.

Paramètres :
- $id (entier) : ID de la série.

Retour :
- \App\Models\Serie|null : Instance du modèle Serie ou null si non trouvé.

Lien de l'API : [https://api.themoviedb.org/3/tv/{id}?language={api_language}](https://api.themoviedb.org/3/tv/%7Bid%7D?language=%7Bapi_language%7D)

## Recherche de Films

Méthode : getFilmsList($query, $page = 1)

Objectif : Rechercher des films en fonction d'une requête.

Paramètres :
- $query (chaîne) : Requête de recherche.
- $page (entier, optionnel) : Numéro de page (par défaut 1).

Retour :
- array|null : Tableau de modèles Film ou null s'il n'y a pas de résultats.

Lien de l'API : [https://api.themoviedb.org/3/search/movie?query={query}&language={api_language}&page={page}](https://api.themoviedb.org/3/search/movie?query=%7Bquery%7D&language=%7Bapi_language%7D&page=%7Bpage%7D)

## Recherche de Séries TV

Méthode : getSeriesList($query, $page = 1)

Objectif : Rechercher des séries TV en fonction d'une requête.

Paramètres :
- $query (chaîne) : Requête de recherche.
- $page (entier, optionnel) : Numéro de page (par défaut 1).

Retour :
- array|null : Tableau de modèles Serie ou null s'il n'y a pas de résultats.

Lien de l'API : [https://api.themoviedb.org/3/search/tv?query={query}&language={api_language}&page={page}](https://api.themoviedb.org/3/search/tv?query=%7Bquery%7D&language=%7Bapi_language%7D&page=%7Bpage%7D)

## Découvrir des Films

Méthode : getDiscoverFilms()

Objectif : Obtenir une liste de films à découvrir.

Retour :
- array|null : Tableau de modèles Film ou null s'il n'y a pas de résultats.

Lien de l'API : [https://api.themoviedb.org/3/discover/movie?language={api_language}](https://api.themoviedb.org/3/discover/movie?language=%7Bapi_language%7D)

## Découvrir des Séries TV

Méthode : getDiscoverSeries()

Objectif : Obtenir une liste de séries TV à découvrir.

Retour :
- array|null : Tableau de modèles Serie ou null s'il n'y a pas de résultats.

Lien de l'API : [https://api.themoviedb.org/3/discover/tv?language={api_language}](https://api.themoviedb.org/3/discover/tv?language=%7Bapi_language%7D)

