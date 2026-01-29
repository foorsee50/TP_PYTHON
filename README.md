# Travaux Pratiques Python - Licence 3


##  Structure du Repository
```
tp-python-l3/
│
├── README.md                    # Ce fichier
│
├── TP01_bases/
│   ├── tp01.py
│   └── README.md
│
├── TP02_fonctions/
│   ├── tp02.py
│   └── README.md
│
├── TP03_structures_donnees/
│   ├── tp03.py
│   └── README.md
│
├── TP04_chaines/
│   ├── tp04.py
│   └── README.md
│
├── TP05_fichiers/
│   ├── tp05.py
│   ├── notes.txt
│   ├── resultat.txt
│   └── README.md
│
├── TP06_exceptions/
│   ├── tp06.py
│   └── README.md
│
├── TP07_poo/
│   ├── tp07.py
│   ├── etudiant.py
│   └── README.md
│
├── TP08_algorithmes/
│   ├── tp08.py
│   └── README.md
│
├── TP09_csv/
│   ├── tp09.py
│   ├── employes.csv
│   ├── rapport.txt
│   └── README.md
│
└── TP10_projet_final/
    ├── main.py
    ├── models.py
    ├── utils.py
    ├── data/
    ├── docs/
    │   └── rapport.pdf
    └── README.md
```



## Liste des Travaux Pratiques

### TP 1 - Prise en main et structures de base
**Contexte:** Création d'un premier script pour un service de scolarité  
**Concepts:** Variables, conditions, boucles

**Travail demandé:**
1. Programme demandant nom et âge de l'utilisateur
2. Affichage si mineur ou majeur
3. Affichage des nombres pairs entre 1 et 100

**Compétences:**
- `input()`, `print()`
- `if` / `else`
- Boucles `for`

**Dossier:** [TP01_bases/](./TP01_bases/)

---

### TP 2 - Fonctions et modularité
**Contexte:** Automatisation du calcul des moyennes d'une classe  
**Concepts:** Définition et utilisation de fonctions

**Travail demandé:**
1. Fonction `calcul_moyenne(liste_notes)`
2. Fonction `mention(moyenne)` retournant: Ajourné, Passable, Bien, Très bien
3. Tests avec plusieurs listes de notes

**Compétences:**
- `def`
- Paramètres et valeurs de retour

 **Dossier:** [TP02_fonctions/](./TP02_fonctions/)

---

### TP 3 - Listes, tuples et dictionnaires
**Contexte:** Gestion simplifiée des résultats académiques  
**Concepts:** Structures de données

**Travail demandé:**
1. Stocker une liste d'étudiants (nom, âge, moyenne)
2. Afficher les étudiants admis (moyenne ≥ 10)
3. Calculer la moyenne générale de la classe

**Compétences:**
- Listes
- Dictionnaires
- Parcours de collections

 **Dossier:** [TP03_structures_donnees/](./TP03_structures_donnees/)

---

### TP 4 - Manipulation de chaînes de caractères
**Contexte:** Analyse de commentaires saisis par des utilisateurs  
**Concepts:** Traitement de texte

**Travail demandé:**
1. Demander une phrase à l'utilisateur
2. Compter le nombre de mots
3. Trouver le mot le plus long
4. Vérifier si la phrase est un palindrome

**Compétences:**
- Méthodes sur les chaînes
- Découpage et analyse

**Dossier:** [TP04_chaines/](./TP04_chaines/)

---

### TP 5 - Fichiers (lecture et écriture)
**Contexte:** Sauvegarde et exploitation de données scolaires  
**Concepts:** Persistance des données

**Travail demandé:**
1. Créer un fichier `notes.txt` contenant des notes
2. Lire le fichier et calculer la moyenne
3. Écrire le résultat dans `resultat.txt`

**Compétences:**
- `open()`
- Modes `r`, `w`, `a`

 **Dossier:** [TP05_fichiers/](./TP05_fichiers/)

---

### TP 6 - Gestion des exceptions
**Contexte:** Sécurisation d'une application pour non-informaticiens  
**Concepts:** Robustesse des programmes

**Travail demandé:**
1. Créer un programme de division
2. Gérer les erreurs: division par zéro, saisie invalide
3. Afficher des messages personnalisés

**Compétences:**
- `try` / `except` / `finally`
 **Dossier:** [TP06_exceptions/](./TP06_exceptions/)

---

### TP 7 - Programmation Orientée Objet (POO)
**Contexte:** Modélisation d'un système de gestion des étudiants  
**Concepts:** Classes et objets

**Travail demandé:**
1. Créer une classe `Etudiant`
2. Attributs: nom, matricule, notes
3. Méthodes: calculer la moyenne, afficher les informations

**Compétences:**
- `class`
- `__init__`
- Méthodes

 **Dossier:** [TP07_poo/](./TP07_poo/)

---

### TP 8 - Algorithmes et complexité
**Contexte:** Optimisation d'un programme à grande échelle  
**Concepts:** Raisonnement algorithmique

**Travail demandé:**
1. Implémenter le tri à bulles
2. Implémenter la recherche linéaire
3. Comparer le temps d'exécution avec les fonctions Python

**Compétences:**
- Algorithmes
- Complexité

 **Dossier:** [TP08_algorithmes/](./TP08_algorithmes/)

---

### TP 9 - Manipulation de données (CSV)
**Contexte:** Analyse de données RH d'une entreprise  
**Concepts:** Traitement de données

**Travail demandé:**
1. Lire un fichier CSV d'employés
2. Calculer le salaire moyen par département
3. Générer un rapport textuel

**Compétences:**
- Module `csv`
- Structuration des données

 **Dossier:** [TP09_csv/](./TP09_csv/)

---

### TP 10 - Mini-projet de synthèse
**Contexte:** Développement d'une application pour une organisation réelle  
**Concepts:** Intégration des acquis

**Travail demandé:**
Développer une application Python permettant de:
- Gérer des étudiants
- Enregistrer les données dans un fichier
- Afficher des statistiques
- Utiliser la POO

**Livrables:**
- Code source
- Rapport explicatif

**Dossier:** [TP10_projet_final/](./TP10_projet_final/)

---

##  Installation et Configuration

### Prérequis

- **Python 3.8+** installé sur votre machine
- Un éditeur de code (VS Code avec les extensions python, PyCharm, Sublime Text, etc.) 
- Git (optionnel mais recommandé)

### Installation

```bash
# Cloner le repository
git clone https://github.com/GBADAMASS/tp-python-l3.git

# Accéder au dossier
cd tp-python-l3

# Vérifier la version de Python
python --version

# Ou sur certains systèmes
python3 --version
```

### Exécution d'un TP

```bash
# Naviguer vers le dossier du TP
cd TP01_bases

# Exécuter le script
python tp01.py

# Ou sur certains systèmes
python3 tp01.py
```
