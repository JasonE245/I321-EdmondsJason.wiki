# Étape 04 - Lier les ressources Pizzas et Ingredients

Cette page présente la modélisation de la relation entre les ressources Pizzas et Ingredients : diagramme de classes, modèle logique de données mis à jour, et séquence de création d'une pizza avec gestion des cas d'erreur.

## Diagramme de classes

<img width="380" height="771" alt="diagramme de classes" src="https://github.com/user-attachments/assets/1293f1df-ac17-4e25-b53f-e7be0c01b8ec" />

## Modèle logique de données

Le MLD intègre désormais les deux ressources ainsi que la table de jonction `pizzas_ingredients`, avec les colonnes de suivi (`created_at`, `updated_at`) ajoutées pour rester cohérent avec l'implémentation réelle.

<img width="732" height="218" alt="MLD - Pizzas IMG" src="https://github.com/user-attachments/assets/3ca704f2-11ab-4b0c-bd6c-2c6e57d3a13d" />

## Séquence de création d'une pizza

Le contrôleur "Pizzas" ne communique jamais directement avec l'entité "Ingredients" — il passe systématiquement par le contrôleur "Ingredients", garantissant le découplage entre les deux ressources.

<img width="1368" height="645" alt="sequence-post-pizza1" src="https://github.com/user-attachments/assets/1abe5c18-a3b6-43cb-bd56-a306b28a5d74" />
<img width="1368" height="422" alt="sequence-post-pizza2" src="https://github.com/user-attachments/assets/2b69ced9-39b2-42ec-be54-4c85ab38c5cf" />
