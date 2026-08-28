# Etape 01 - Conception de la ressource pizzas

# Routes de la ressource "pizzas"

## Lister les pizzas

| Critères | Valeur |
|---|---|
| Verbe HTTP | GET |
| Chemin | /pizzas |
| Paramètres | Aucun |

**Réponse "Successful"**

| Critères | Valeur |
|---|---|
| Code | 200 |
| Description | List of pizzas |
| Media type | JSON |

Exemple :
```json
[
  {
    "id": 1,
    "title": "Margherita",
    "image": null,
    "ingredients": ["Tomato", "Mozzarella", "Basil"],
    "price": 8.5
  }
]
```

## Afficher une pizza

| Critères | Valeur |
|---|---|
| Verbe HTTP | GET |
| Chemin | /pizzas/{id} |
| Paramètres | id (path, requis) — identifiant de la pizza |

**Réponse "Successful"**

| Critères | Valeur |
|---|---|
| Code | 200 |
| Description | Pizza details |
| Media type | JSON |

Exemple :
```json
{
  "id": 1,
  "title": "Margherita",
  "image": null,
  "ingredients": ["Tomato", "Mozzarella", "Basil"],
  "price": 8.5
}
```

**Réponse "Not Found"**

| Critères | Valeur |
|---|---|
| Code | 404 |
| Description | Pizza not found |

## Ajouter une pizza

| Critères | Valeur |
|---|---|
| Verbe HTTP | POST |
| Chemin | /pizzas |
| Paramètres | Body (JSON) : title, ingredients, price |

**Corps de la requête**
```json
{
  "title": "La DIAVOLA",
  "ingredients": ["Merguez", "Salami piquant", "Poivrons", "Oignons rouge", "Mozzarella"],
  "price": 19.0
}
```

**Réponse "Successful"**

| Critères | Valeur |
|---|---|
| Code | 201 |
| Description | Pizza created |
| Media type | JSON |

**Réponse "Validation Error"**

| Critères | Valeur |
|---|---|
| Code | 400 |
| Description | Bad Request — missing or invalid fields |

## Mettre à jour une pizza

| Critères | Valeur |
|---|---|
| Verbe HTTP | PUT |
| Chemin | /pizzas/{id} |
| Paramètres | id (path, requis) ; Body (JSON) : title, ingredients, price |

**Réponse "Successful"**

| Critères | Valeur |
|---|---|
| Code | 200 |
| Description | Pizza updated |
| Media type | JSON |

**Réponse "Not Found"**

| Critères | Valeur |
|---|---|
| Code | 404 |
| Description | Pizza not found |

## Supprimer une pizza

| Critères | Valeur |
|---|---|
| Verbe HTTP | DELETE |
| Chemin | /pizzas/{id} |
| Paramètres | id (path, requis) |

**Réponse "Successful"**

| Critères | Valeur |
|---|---|
| Code | 204 |
| Description | Pizza deleted (No Content) |

**Réponse "Not Found"**

| Critères | Valeur |
|---|---|
| Code | 404 |
| Description | Pizza not found |