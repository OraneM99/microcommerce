# Microcommerce

Microcommerce est une application de commerce composée de trois microservices métier et d'une API Gateway. Chaque service métier possède sa propre base H2 en mémoire et communique avec les autres uniquement par HTTP.

## Architecture

| Service | Port | Responsabilité |
|---|---:|---|
| `gateway` | 8080 | Point d'entrée unique ; route les requêtes vers les API métier |
| `product` | 8900 | Catalogue des produits |
| `inventory` | 8901 | Stock associé à l'identifiant d'un produit |
| `order` | 8902 | Création des commandes et déduction du stock |

Lors de la création d'un produit, `product` l'enregistre puis appelle `inventory` avec `RestClient` pour initialiser son stock à zéro. Lors d'une commande, `order` lit le stock auprès de `inventory`, vérifie la quantité disponible, puis demande la mise à jour avant d'enregistrer la commande.

Les appels entre services sont directs : `product` et `order` appellent `inventory` sur le port `8901`. Ils ne transitent pas par la Gateway. Les bases H2 étant en mémoire, leurs données sont perdues à l'arrêt des services.

## Prérequis

- Java 25
- Aucun Maven global requis : chaque module inclut le Maven Wrapper (`mvnw.cmd`)

## Lancer l'application

Démarrer chaque commande dans un terminal séparé, depuis la racine du dépôt :

```powershell
.\product\mvnw.cmd -f product\pom.xml spring-boot:run
```

```powershell
.\inventory\mvnw.cmd -f inventory\pom.xml spring-boot:run
```

```powershell
.\order\mvnw.cmd -f order\pom.xml spring-boot:run
```

```powershell
.\gateway\mvnw.cmd -f gateway\pom.xml spring-boot:run
```

Attendre que les quatre applications soient démarrées. Pour les appels depuis Bruno, utiliser uniquement l'adresse de la Gateway : `http://localhost:8080`.

## Routes API

| Méthode | Chemin via la Gateway | Description |
|---|---|---|
| `POST` | `/products` | Crée un produit et initialise son stock à zéro |
| `GET` | `/products/{id}` | Consulte un produit |
| `POST` | `/inventory` | Crée une entrée de stock |
| `GET` | `/inventory/{productId}` | Consulte le stock d'un produit |
| `PUT` | `/inventory/{productId}` | Définit la quantité en stock |
| `POST` | `/order` | Crée une commande si le stock est suffisant |

Toutes les requêtes de création ou de mise à jour avec un corps JSON doivent utiliser l'en-tête `Content-Type: application/json`.

### Exemples de corps JSON

Créer un produit :

```json
{
  "name": "Clavier",
  "category": "Informatique",
  "description": "Clavier USB"
}
```

Définir le stock à 5 :

```json
{
  "quantity": 5
}
```

Créer une commande :

```json
{
  "productId": 1,
  "quantity": 2
}
```

## Scénario de vérification avec Bruno

Dans Bruno, créer une variable de collection `baseUrl` avec la valeur `http://localhost:8080`, ainsi qu'une variable `productId`.

1. **Créer un produit** — `POST {{baseUrl}}/products`, avec le JSON de création ci-dessus. Copier le champ `id` de la réponse dans `productId`.
2. **Vérifier le stock initial** — `GET {{baseUrl}}/inventory/{{productId}}`. La quantité attendue est `0`.
3. **Définir le stock** — `PUT {{baseUrl}}/inventory/{{productId}}`, avec `{"quantity":5}`.
4. **Vérifier la quantité** — refaire le `GET` sur l'inventaire. La quantité attendue est `5`.
5. **Commander deux unités** — `POST {{baseUrl}}/order`, avec `{"productId":{{productId}},"quantity":2}`. La commande doit être créée.
6. **Vérifier le stock restant** — refaire le `GET` sur l'inventaire. La quantité attendue est `3`.
7. **Tester le stock insuffisant** — envoyer une autre commande pour `4` unités. La réponse attendue est HTTP `400` avec le message `Stock insuffisant`.
8. **Confirmer que le stock n'a pas changé** — refaire le `GET` sur l'inventaire. La quantité doit toujours être `3`.

## Tests

Depuis la racine du dépôt, lancer les tests de chaque module :

```powershell
.\product\mvnw.cmd -f product\pom.xml test
.\inventory\mvnw.cmd -f inventory\pom.xml test
.\order\mvnw.cmd -f order\pom.xml test
.\gateway\mvnw.cmd -f gateway\pom.xml test
```

## Limites connues

- La réponse de `GET /inventory/{productId}` contient actuellement les champs de l'entité de stock (`id`, `productId`, `quantity`). Le nom et la catégorie du produit ne sont pas encore récupérés auprès de `product`.
- L'entité `Product` doit avoir un constructeur sans argument pour qu'Hibernate puisse la recharger. Sans celui-ci, `GET /products/{id}` peut échouer avec une erreur HTTP 500 (`No default constructor for entity`).
