# TODO — Offline Meal Planner

## Principes du projet

- [ ] Fonctionner hors ligne pour les fonctionnalités principales.
- [ ] Utiliser un fichier JSON statique comme catalogue de recettes initial.
- [ ] Conserver les données de l’utilisateur localement, sans dépendance obligatoire à un serveur.
- [ ] Normaliser les identifiants d’ingrédients et les unités pour faciliter les correspondances entre recettes, inventaire et courses.
- [ ] Adapter l’interface aux différents formats d’écran.

## V1 — MVP : inventaire, recettes et courses

### Gestion du stock

- [] Ajouter un ingrédient au stock avec son nom, sa quantité et son unité (g, ml, pièce, etc.).
- [] Modifier un ingrédient existant.
- [] Supprimer un ingrédient du stock.
- [] Classer les ingrédients par emplacement : frigo, placards ou congélateur.
- [] Décrémenter rapidement les quantités après avoir cuisiné.
- [] Enregistrer les données de stock dans le stockage local choisi.

### Catalogue et recherche de recettes

- [] Créer le fichier JSON statique des recettes.
- [] Définir un format de recette avec un identifiant unique, un titre, des tags, un temps de préparation, un nombre de portions de base, des ingrédients et des étapes.
- [] Afficher les recettes réalisables à 100 % avec le stock actuel.
- [] Afficher les recettes presque réalisables et indiquer les ingrédients manquants (par exemple, une ou deux choses).
- [] Filtrer les recettes par tags : bon pour la santé, plaisir, rapide, végétarien, etc.
- [] Indiquer les quantités, unités et ingrédients facultatifs dans chaque recette.

### Calculateur de portions

- [] Permettre de choisir le nombre de convives, par exemple de 1 à 10.
- [] Recalculer automatiquement les quantités d’ingrédients à partir du nombre de portions de base.
- [] Afficher les quantités recalculées sur la fiche recette.

### Liste de courses

- [] Ajouter manuellement des articles à la liste de courses.
- [] Ajouter à la liste les ingrédients manquants depuis une fiche recette.
- [] Tenir compte des quantités déjà présentes dans le stock.
- [] Cocher les articles achetés en magasin.
- [] Proposer de transférer les articles cochés vers l’inventaire.
- [] Enregistrer la liste de courses dans le stockage local.

## V2 — Planification et confort d’utilisation

### Semainier

- [ ] Afficher un calendrier de planification sur 7 jours.
- [ ] Prévoir des créneaux pour le midi et le soir.
- [ ] Affecter une recette à un créneau.
- [ ] Mémoriser le nombre de convives pour chaque repas planifié.
- [ ] Générer une liste de courses à partir des repas de la semaine.
- [ ] Regrouper les quantités d’un même ingrédient dans la liste (par exemple, 200 g + 300 g de farine = 500 g).

### Anti-gaspillage

- [ ] Ajouter une date de péremption facultative aux ingrédients de l’inventaire.
- [ ] Mettre en avant les recettes qui utilisent les ingrédients dont la date de péremption approche.

### Ingrédients de base

- [ ] Permettre de définir des ingrédients considérés comme toujours disponibles (sel, poivre, huile, épices, eau, etc.).
- [ ] Ne pas exiger de quantité précise pour ces ingrédients de base.

## V3 — Expérience avancée, toujours hors ligne

### Éditeur de recettes

- [ ] Créer et modifier des recettes depuis l’application.
- [ ] Conserver les recettes personnelles localement, en complément du catalogue JSON.
- [ ] Exporter les recettes personnalisées dans un fichier JSON.
- [ ] Importer des recettes depuis un fichier JSON.
- [ ] Prévoir une solution de sauvegarde et de partage des données personnelles.

### Mode cuisine

- [ ] Proposer un affichage de recette adapté à la cuisine : plein écran et texte agrandi.
- [ ] Permettre de cocher les étapes au fur et à mesure.
- [ ] Étudier l’utilisation de l’API Wake Lock pour éviter la mise en veille de l’écran lorsque la plateforme le permet.

### Gestion des équivalences

- [ ] Définir des ingrédients de remplacement dans les données de recettes ou dans une base d’équivalences.
- [ ] Suggérer des substitutions possibles (par exemple, crème fraîche par fromage blanc ou lait de coco).

## Exemple de structure pour `recipes.json`

```json
[
  {
    "id": "burger-maison",
    "title": "Burger classique",
    "tags": ["plaisir"],
    "prepTime": 25,
    "baseServings": 2,
    "ingredients": [
      {
        "id": "pain-burger",
        "name": "Pain à burger",
        "quantity": 2,
        "unit": "pièce",
        "optional": false
      },
      {
        "id": "steak-hache",
        "name": "Steak haché",
        "quantity": 2,
        "unit": "pièce",
        "optional": false
      },
      {
        "id": "cheddar",
        "name": "Cheddar",
        "quantity": 2,
        "unit": "tranche",
        "optional": true
      }
    ],
    "steps": [
      "Faire cuire les steaks.",
      "Toaster les pains.",
      "Assembler les burgers."
    ]
  }
]
```

> Chaque ingrédient doit avoir un identifiant stable et normalisé (par exemple `oeuf`) pour éviter les erreurs de correspondance entre différentes écritures comme « Œufs », « Oeuf » et « œufs ».
