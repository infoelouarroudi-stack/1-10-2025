# Corrections Mathématiques - Ensembles de Nombres

## Exercice 1 — Classification des nombres

### Méthode générale

* **ℕ** (Entiers naturels) : 0, 1, 2, 3, …
* **ℤ** (Entiers relatifs) : …, -2, -1, 0, 1, 2, …
* **ℚ** (Nombres rationnels) : quotient de deux entiers, s'écrit a/b avec b≠0. Les rationnels ont un développement décimal fini ou périodique.
* **ℝ \ ℚ** (Irrationnels) : développement décimal non périodique.

### Exemples de classification

| Nombre | Valeur simplifiée | Plus petit ensemble | Justification |
|--------|------------------|---------------------|---------------|
| √4 | 2 | ℕ | Racine carrée parfaite |
| 22/11 | 2 | ℕ | Fraction simplifiable en entier naturel |
| -17,2 | -86/5 | ℚ | Décimal négatif (rationnel non entier) |
| 10/3 | 3,333… | ℚ | Développement périodique |
| -√144 | -12 | ℤ | Entier relatif négatif |

---

## Exercice 2 — Trois entiers consécutifs

**Énoncé :** Trouver trois entiers naturels consécutifs dont la somme des carrés vaut 365.

### Solution

Soit les trois entiers : n, n+1, n+2

**Équation :**
```
n² + (n+1)² + (n+2)² = 365
n² + (n² + 2n + 1) + (n² + 4n + 4) = 365
3n² + 6n + 5 = 365
3n² + 6n - 360 = 0
```

**Simplification :** (diviser par 3)
```
n² + 2n - 120 = 0
```

**Discriminant :**
```
Δ = 2² - 4(1)(-120) = 4 + 480 = 484
√Δ = 22
```

**Solutions :**
```
n = (-2 ± 22) / 2
n = 10  ou  n = -12
```

Comme n doit être naturel : **n = 10**

### Réponse : 10, 11, 12

**Vérification :**
```
10² + 11² + 12² = 100 + 121 + 144 = 365 ✓
```

---

## Exercice 3 — Vrai ou Faux

### a) L'opposé d'un entier naturel est un entier naturel

**❌ FAUX**

**Justification :** L'opposé de 3 est -3, qui n'appartient pas à ℕ.  
*Exception :* l'opposé de 0 est 0.

### b) L'opposé d'un entier relatif est un entier négatif

**❌ FAUX**

**Contre-exemple :** L'opposé de -5 est 5, qui est positif.  
**Conclusion :** L'opposé d'un entier relatif est toujours un entier relatif, mais pas nécessairement négatif.

### c) L'inverse d'un entier non nul est un décimal

**❌ FAUX**

**Justification :** L'inverse d'un entier non nul est toujours un rationnel (1/n), mais pas forcément un décimal fini.

**Contre-exemple :** 1/3 = 0,333… (périodique, donc pas un décimal fini)

**Conclusion :** L'inverse est toujours **rationnel**, pas nécessairement décimal fini.

---

## Exercice 4 — Nombres périodiques et fractions

# Transformer un nombre décimal périodique en fraction

## Exemple principal : x = 8,333...

On veut transformer le nombre **décimal périodique** x = 8,333... (où le chiffre 3 se répète indéfiniment) en **fraction**.

### Étape 1 : Poser l'égalité

On écrit :
```
x = 8,3333...  (3 se répète à l'infini)
```

### Étape 2 : Multiplier par 10

Comme la période est **1 chiffre** (le "3"), on multiplie par **10** :
```
10x = 83,3333...
```

### Étape 3 : Faire la soustraction

On soustrait les deux équations :
```
10x - x = 83,3333... - 8,3333...
```

**Observation importante :** Les parties périodiques (,3333...) **s'annulent** !

Le résultat du côté droit est **75**. Donc :
```
9x = 75
```

### Étape 4 : Résoudre

```
x = 75/9
```

On simplifie en divisant numérateur et dénominateur par 3 :
```
x = 25/3
```

### ✅ Conclusion

```
8,3333... = 25/3
```

---

## 👉 La logique

**Multiplier par 10 "aligne" les parties périodiques pour pouvoir les faire disparaître par soustraction.**

Quand on fait `10x - x`, les ",3333..." se trouvent au même endroit dans les deux nombres, donc ils disparaissent !

---

## Exemple plus simple : 0,333...

Pour bien comprendre **pourquoi ça marche**, regardons un exemple encore plus simple.

### Étape par étape

**On veut transformer :** x = 0,333...

#### 1. Poser l'égalité
```
x = 0,3333...
```

#### 2. Multiplier par 10
```
10x = 3,3333...
```

#### 3. Soustraire
```
10x - x = 3,3333... - 0,3333...
9x = 3
```

#### 4. Résoudre
```
x = 3/9 = 1/3
```

### ✅ Résultat

```
0,3333... = 1/3
```

---

## Pourquoi multiplier par 10, 100 ou 1000 ?

| Période | Longueur | Multiplier par | Exemple |
|---------|----------|----------------|---------|
| 0,3̄ | 1 chiffre | **10** | 0,333... |
| 0,2̄3̄ | 2 chiffres | **100** | 0,232323... |
| 0,1̄8̄5̄ | 3 chiffres | **1000** | 0,185185... |

**Règle :** On multiplie par 10^n où n = nombre de chiffres dans la période.

---

## Exemple avec période de 2 chiffres : 0,232323...

### Solution complète

```
z = 0,232323...
100z = 23,232323...  (on multiplie par 100 car période = 2 chiffres)

100z - z = 23,232323... - 0,232323...
99z = 23

z = 23/99
```

### ✅ Résultat

```
0,232323... = 23/99
```

---

## Récapitulatif de la méthode

1. **Identifier la période** (les chiffres qui se répètent)
2. **Multiplier par 10^n** (n = longueur de la période)
3. **Soustraire** l'équation originale pour éliminer la partie périodique
4. **Résoudre** l'équation pour trouver x
5. **Simplifier** la fraction si possible

---

## Exercice pratique

Essaie de transformer ces nombres en fractions :

- [ ] 0,777...
- [ ] 0,454545...
- [ ] 2,666...

<details>
<summary>Voir les solutions</summary>

### 0,777...
```
x = 0,777...
10x = 7,777...
9x = 7
x = 7/9 ✓
```

### 0,454545...
```
y = 0,454545...
100y = 45,454545...
99y = 45
y = 45/99 = 5/11 ✓
```

### 2,666...
```
z = 2,666...
10z = 26,666...
9z = 24
z = 24/9 = 8/3 ✓
```

</details>

---

**💡 Astuce :** Cette technique fonctionne pour **tous** les nombres périodiques ! C'est une preuve que tout nombre périodique est un nombre rationnel.


### Méthode générale

Pour convertir un nombre périodique en fraction :
1. Poser x = le nombre périodique
2. Multiplier par 10ⁿ (n = longueur de la période)
3. Soustraire pour éliminer la partie périodique
4. Résoudre l'équation

### Exemple 1 : x = 8,333…

```
x = 8,333…
10x = 83,333…
10x - x = 75
9x = 75
x = 75/9 = 25/3
```

### Exemple 2 : y = 0,777…

```
y = 0,777…
10y = 7,777…
10y - y = 7
9y = 7
y = 7/9
```

### Exemple 3 : z = 0,232323…

```
z = 0,232323…
100z = 23,232323…
100z - z = 23
99z = 23
z = 23/99
```

### Autre conversion

5/27 = 0,185185… = 0,1̄8̄5̄

---

## Exercice 5 — Division euclidienne

### 1. Identifier la bonne division

**Question :** Quelle égalité correspond à la division euclidienne de 647 par 12 ?

**Calcul :**
```
12 × 53 = 636
Reste : 647 - 636 = 11
```

**Réponse :** 647 = 12 × 53 + 11  
**→ Quotient = 53, Reste = 11** ✓

### 2. Trouver n dans chaque cas

#### a) Division de n par 7 : quotient 8, reste 5

```
n = 7 × 8 + 5 = 56 + 5 = 61
```
**Réponse : n = 61**

#### b) Division de 68 par n : quotient 7, reste 5

```
68 = n × 7 + 5
n × 7 = 63
n = 63/7 = 9
```
**Réponse : n = 9**

#### c) Division de 127 par 17 : quotient 7, reste n

```
127 = 17 × 7 + n
127 = 119 + n
n = 127 - 119 = 8
```
**Réponse : n = 8**

### 3. Utilisation de 226 = 24 × 9 + 10

#### a) Division de 226 par 24
**Quotient = 9, Reste = 10**

#### b) Division de 226 par 9
```
9 × 25 = 225
Reste = 226 - 225 = 1
```
**Quotient = 25, Reste = 1**

#### c) Division de 216 par 24
```
24 × 9 = 216
Reste = 0
```
**Quotient = 9, Reste = 0**

---

## Exercice 6 ★ — Algorithme de Luhn

**Numéro de carte :** `4520 3373 4310 5504`

### Méthode de l'algorithme de Luhn

1. Prendre les 15 premiers chiffres
2. Doubler les chiffres aux positions impaires (1, 3, 5, …, 15)
3. Si le double ≥ 10, additionner les deux chiffres du produit
4. Sommer tous les résultats
5. Clé Luhn = 10 - (somme mod 10)

### Calcul détaillé

| Position | Chiffre | Double ? | Calcul | Contribution |
|----------|---------|----------|--------|--------------|
| 1 | 4 | Oui | 4×2 = 8 | 8 |
| 2 | 5 | Non | - | 5 |
| 3 | 2 | Oui | 2×2 = 4 | 4 |
| 4 | 0 | Non | - | 0 |
| 5 | 3 | Oui | 3×2 = 6 | 6 |
| 6 | 3 | Non | - | 3 |
| 7 | 7 | Oui | 7×2 = 14 | 1+4 = 5 |
| 8 | 3 | Non | - | 3 |
| 9 | 4 | Oui | 4×2 = 8 | 8 |
| 10 | 3 | Non | - | 3 |
| 11 | 1 | Oui | 1×2 = 2 | 2 |
| 12 | 0 | Non | - | 0 |
| 13 | 5 | Oui | 5×2 = 10 | 1+0 = 1 |
| 14 | 5 | Non | - | 5 |
| 15 | 0 | Oui | 0×2 = 0 | 0 |

**Somme totale :** 8 + 5 + 4 + 0 + 6 + 3 + 5 + 3 + 8 + 3 + 2 + 0 + 1 + 5 + 0 = **53**

**Division euclidienne :** 53 ÷ 10 = quotient 5, reste **3**

**Clé calculée :** 10 - 3 = **7**

**Clé du numéro :** **4**

### Conclusion

❌ **La carte N'EST PAS valide** selon l'algorithme de Luhn  
(Clé calculée : 7 ≠ Clé donnée : 4)

---

## Notes

- Pour l'Exercice 1, si vous avez d'autres nombres à classer, envoyez une liste plus lisible.
- Toutes les solutions sont vérifiées et détaillées pas à pas.
- Les formules mathématiques sont écrites en notation standard pour GitHub.

---

**Auteur :** Corrections mathématiques détaillées  
**Date :** Octobre 2025
