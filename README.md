# 🔧 Organized - Gestionnaire d'Inventaire d'Atelier

## 📋 Description

**Organized** est un système de gestion d'inventaire pour atelier permettant de stocker, organiser et trier efficacement différents types de matériel. Le programme fournit une interface en ligne de commande pour gérer votre inventaire de composants électroniques et mécaniques.

## 🎯 Objectifs

Ce projet répond à trois défis principaux :

1. **Stockage et gestion** du matériel d'atelier
2. **Tri et organisation** selon différents critères
3. **Performance** - traitement efficace de grandes quantités de matériel

## 🛠️ Types de Matériel Supportés

Le système supporte 5 catégories de matériel :

- `ACTUATOR` - Actionneurs
- `DEVICE` - Appareils
- `PROCESSOR` - Processeurs
- `SENSOR` - Capteurs
- `WIRE` - Câbles

## 📚 Commandes Disponibles

### `ADD` - Ajouter du matériel

```bash
ADD <TYPE> <NOM> [TYPE2] [NOM2] ...
```

**Exemple :** `ADD SENSOR Temperature ACTUATOR Motor`

### `DEL` - Supprimer du matériel

```bash
DEL <ID> [ID2] [ID3] ...
```

**Exemple :** `DEL 0 1 2`

### `SORT` - Trier l'inventaire

```bash
SORT <CRITÈRE> [-r]
```

**Critères disponibles :**

- `id` - Tri par identifiant
- `name` - Tri par nom
- `type` - Tri par type

**Option :** `-r` pour tri inversé

**Exemples :**

- `SORT name` - Tri alphabétique par nom
- `SORT id -r` - Tri par ID décroissant

### `DISP` - Afficher l'inventaire

```bash
DISP
```

Affiche tous les éléments de l'inventaire.

## 🚀 Installation et Compilation

### Prérequis

- GCC ou compatible
- Make
- Bibliothèque my, shell (incluse)

### Compilation

```bash
make
```

Si la compilation échoue avec "Nothing to be done for 'all'", utilisez :

```bash
make re
```

## 🧪 Tests

### Tests unitaires

```bash
make unit_tests
make tests_run
```

### Nettoyage

```bash
make clean      # Nettoyage des fichiers objets
make fclean     # Nettoyage complet
```

### Vérification du style de code

```bash
make cs
```

⚠️ **Note :** Recompilez lib/my avant toute nouvelle compilation après vérification du style.

## 📁 Structure du Projet

```text
organized/
├── src/                    # Code source principal
│   ├── add.c              # Gestion de l'ajout
│   ├── del.c              # Gestion de la suppression
│   ├── sort.c             # Algorithmes de tri
│   ├── disp.c             # Affichage
│   └── ...
├── include/               # Fichiers d'en-tête
│   ├── shell.h            # Interface principale
│   ├── my.h               # Bibliothèque utilitaire
│   └── ansi_color_code.h  # Codes couleurs
├── lib/my/                # Bibliothèque personnalisée
├── tests/                 # Tests unitaires
├── Makefile              # Configuration de compilation
└── README.md             # Documentation
```

## 🎮 Utilisation

1. **Lancez le programme :**

   ```bash
   ./organized
   ```

2. **Exemple de session :**

   ```bash
   $> ADD SENSOR Temperature
   SENSOR n°0 - "Temperature" added.
   $> ADD ACTUATOR Motor
   ACTUATOR n°1 - "Motor" added.
   $> DISP
   SENSOR n°0 - "Temperature"
   ACTUATOR n°1 - "Motor"
   $> SORT name
   ACTUATOR n°1 - "Motor"
   SENSOR n°0 - "Temperature"
   $> DEL 0
   SENSOR n°0 - "Temperature" deleted.
   ```

## ⚡ Performance

Le système utilise un algorithme de tri optimisé (bubble sort amélioré) capable de traiter efficacement de grandes quantités de matériel tout en maintenant une interface utilisateur réactive.

## 🐛 Gestion d'Erreurs

- **Code de retour 0 :** Succès
- **Code de retour 84 :** Erreur (argument invalide, matériel inexistant, etc.)

## 👥 Contributeurs

Projet développé dans le cadre du cursus EPITECH.

## 📄 Licence

Ce projet est développé à des fins éducatives dans le cadre du programme EPITECH.
