# TD 2 : Structures & Listes Chaînées
## MODULE : Structures de données

**Université Abdelmalek Essaadi**  
**Faculté des Sciences - Tétouan**  
**Département d'Informatique**  
**MI- Semestre 4 | AU : 2025/2026**  
**Pr. El Mostapha Salouat**

---

## Exercice 1 : Matrices Creuses

### Énoncé
On considère les matrices suivantes :

```
    0 0 6 0 0        0 0 1 0 0
    0 2 0 0 0        0 4 0 0 0
A = 0 0 0 0 7    B = 0 0 0 0 2
    2 0 0 0 0        3 0 0 0 0
    0 0 0 3 0        0 0 0 5 0
```

### 1) Proposer une technique de stockage permettant de ne conserver que les éléments non nuls d'une matrice

La technique standard s'appelle la **représentation par triplets** (ou format COO - Coordinate List). Plutôt que de stocker un grand tableau 2D rempli de zéros, on utilise un tableau à une dimension (ou une liste) où chaque case contient une structure à 3 champs :

1. L'indice de la ligne
2. L'indice de la colonne
3. La valeur (non nulle) à cette position

**Convention :** Très souvent, on utilise la case 0 du tableau pour stocker les dimensions globales de la matrice (Nombre total de lignes, Nombre total de colonnes, Nombre total d'éléments non nuls).

### 2) Donner la représentation compacte de la matrice A

La matrice A est de taille 5×5 et possède 5 éléments non nuls. Voici sa représentation compacte :

| Indice | Ligne | Colonne | Valeur | Remarque |
|:------:|:-----:|:-------:|:------:|:---------|
| **0** | **5** | **5** | **5** | *(Infos générales : 5 lignes, 5 cols, 5 éléments)* |
| 1 | 0 | 2 | 6 | |
| 2 | 1 | 1 | 2 | |
| 3 | 2 | 4 | 7 | |
| 4 | 3 | 0 | 2 | |
| 5 | 4 | 3 | 3 | |

### 3) Donner la représentation compacte de la matrice B

La matrice B est aussi de taille 5×5 et possède 5 éléments non nuls :

| Indice | Ligne | Colonne | Valeur | Remarque |
|:------:|:-----:|:-------:|:------:|:---------|
| **0** | **5** | **5** | **5** | *(Infos générales : 5 lignes, 5 cols, 5 éléments)* |
| 1 | 0 | 2 | 1 | |
| 2 | 1 | 1 | 4 | |
| 3 | 2 | 4 | 2 | |
| 4 | 3 | 0 | 3 | |
| 5 | 4 | 3 | 5 | |

### 4) Comparer la structure des matrices A et B

En observant les représentations compactes de A et B, on constate que **les deux matrices ont exactement la même structure** (le même "squelette"). Leurs éléments non nuls sont situés exactement aux mêmes coordonnées (mêmes lignes et mêmes colonnes). **Seules les valeurs changent.**

### 5) Donner une fonction qui permet de calculer la matrice C = A + B (Format classique 2D)

Ici, on demande l'addition classique en utilisant des tableaux 2D standards.

```c
#define N 5 // Taille de la matrice (5x5)

void sommeMatricesClassiques(int A[N][N], int B[N][N], int C[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            C[i][j] = A[i][j] + B[i][j];
        }
    }
}
```

### 6) Donner une fonction permettant de calculer la somme de deux matrices creuses en utilisant la forme compacte

C'est ici que ça devient intéressant. Pour faire ce code proprement, il faut définir la structure. L'algorithme ressemble à la "fusion" de deux tableaux triés. On compare les lignes et les colonnes pour savoir si on doit additionner les valeurs ou juste copier l'élément de A ou de B.

```c
#include <stdio.h>

// 1. Définition de la structure de stockage
typedef struct {
    int ligne;
    int colonne;
    int valeur;
} Element;

// Fonction de somme de deux matrices creuses (M1 + M2 = M3)
// Les tableaux contiennent les éléments. L'indice 0 contient les dimensions.
void sommeMatricesCreuses(Element M1[], Element M2[], Element M3[]) {
    // Vérification que les matrices ont la même taille
    if (M1[0].ligne != M2[0].ligne || M1[0].colonne != M2[0].colonne) {
        printf("Erreur : Dimensions incompatibles.\n");
        return;
    }

    int i = 1; // Pointeur pour parcourir M1 (on commence à 1, car 0 = entête)
    int j = 1; // Pointeur pour parcourir M2
    int k = 1; // Pointeur pour remplir M3

    // Initialisation de l'entête de M3
    M3[0].ligne = M1[0].ligne;
    M3[0].colonne = M1[0].colonne;

    // Parcours simultané de M1 et M2
    while (i <= M1[0].valeur && j <= M2[0].valeur) {
        
        // Cas 1 : L'élément de M1 est placé "avant" l'élément de M2
        if (M1[i].ligne < M2[j].ligne || 
            (M1[i].ligne == M2[j].ligne && M1[i].colonne < M2[j].colonne)) {
            M3[k] = M1[i];
            i++; k++;
        }
        // Cas 2 : L'élément de M2 est placé "avant" l'élément de M1
        else if (M1[i].ligne > M2[j].ligne || 
                 (M1[i].ligne == M2[j].ligne && M1[i].colonne > M2[j].colonne)) {
            M3[k] = M2[j];
            j++; k++;
        }
        // Cas 3 : Les deux éléments sont EXACTEMENT à la même position
        // (Même ligne, même colonne)
        else {
            int sommeVal = M1[i].valeur + M2[j].valeur;
            // On ne stocke pas si la somme s'annule (ex: 5 + -5 = 0)
            if (sommeVal != 0) {
                M3[k].ligne = M1[i].ligne;
                M3[k].colonne = M1[i].colonne;
                M3[k].valeur = sommeVal;
                k++;
            }
            i++; j++;
        }
    }

    // Copier les éléments restants de M1 s'il y en a
    while (i <= M1[0].valeur) {
        M3[k] = M1[i];
        i++; k++;
    }

    // Copier les éléments restants de M2 s'il y en a
    while (j <= M2[0].valeur) {
        M3[k] = M2[j];
        j++; k++;
    }

    // Mise à jour du nombre total d'éléments non nuls dans M3
    M3[0].valeur = k - 1;
}
```

**Note pour votre exercice spécifiquement :** Dans votre cas précis (Question 4), les matrices A et B ont exactement la même structure. L'algorithme ci-dessus va donc toujours déclencher le "Cas 3" (addition pure et simple). Mais l'algorithme fourni est universel, il fonctionnera pour n'importe quelles matrices creuses de mêmes dimensions, ce qui est ce que le professeur attend pour la question 6.

---

## Exercice 2 : Représentation Dynamique des Polynômes

### Énoncé
Soit P(x) = 7x⁵ + 12x⁴ + x² + 1

### 1) Quelle est la structure minimale qu'on peut associer à P(x) pour le représenter dynamiquement ?

Pour représenter un polynôme dynamiquement (c'est-à-dire sans gaspiller d'espace mémoire avec un tableau dont beaucoup de cases seraient à zéro), la structure minimale est une **liste chaînée simple** (ou liste simplement chaînée).

Dans cette structure, chaque nœud (ou maillon) de la liste représente un monôme non nul, contenant :
- Son **coefficient**
- Son **degré**
- Un pointeur vers le monôme suivant (généralement classé par ordre de degré décroissant)

### 2) À l'aide des algorithmes vus en cours, construire :

#### a) La structure associée à ce polynôme en précisant le type de l'élément

**Le type de l'élément (en langage C) :** Pour anticiper la question suivante (la primitive crée des fractions), le coefficient doit obligatoirement être un nombre à virgule (float ou double), et le degré un entier (int).

```c
typedef struct Monome {
    float coefficient;      // Le coefficient (ex: 7.0)
    int degre;              // La puissance de x (ex: 5)
    struct Monome* suivant; // Pointeur vers le monôme de degré inférieur
} Monome;
```

**La structure associée à P(x) = 7x⁵ + 12x⁴ + x² + 1 :**

Visuellement, la liste chaînée en mémoire ressemblera à ceci :

```
[ 7.0 | 5 | ➔ ] ➔ [ 12.0 | 4 | ➔ ] ➔ [ 1.0 | 2 | ➔ ] ➔ [ 1.0 | 0 | NULL ]
```

*(Note : 1 correspond à 1x⁰, c'est pourquoi son degré est 0)*

#### b) La structure associée à une primitive de P(x)

**Rappel mathématique :** La primitive d'un monôme ax^n est **a/(n+1) × x^(n+1)**.

**Calculons la primitive de P(x)** (en ignorant la constante d'intégration C) :

- Pour 7x⁵ → 7/6 × x⁶
- Pour 12x⁴ → 12/5 × x⁵ = 2.4x⁵
- Pour x² → 1/3 × x³
- Pour 1 → 1 × x¹

**La primitive est donc :**

P_prim(x) = 7/6 × x⁶ + 12/5 × x⁵ + 1/3 × x³ + x

**La structure associée à cette primitive :**

En utilisant le même type de liste chaînée défini précédemment, la nouvelle liste aura les valeurs suivantes :

```
[ 7/6 | 6 | ➔ ] ➔ [ 12/5 | 5 | ➔ ] ➔ [ 1/3 | 3 | ➔ ] ➔ [ 1.0 | 1 | NULL ]
```

*(En valeurs décimales évaluées par l'ordinateur, cela donnerait environ :)*

```
[ 1.16 | 6 | ➔ ] ➔ [ 2.40 | 5 | ➔ ] ➔ [ 0.33 | 3 | ➔ ] ➔ [ 1.00 | 1 | NULL ]
```

---

**Fin du TD 2 - Solutions Exercices 1 et 2**
