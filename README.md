
# Traitement d'images avec OpenCV

**Auteur :** Alain David Berimana
**Cours :** Informatique graphique et vision – Licence 3, Université Lumière Lyon 2
**Fichier :** `Traitement_image.ipynb`

---

## 1. Objectif du mini-projet

**La photographie a toujours fait partie de mes passions. Savoir et comprendre la science et la technologie qui se cachent derrière les fonctionnalités des logiciels de traitement d'image est l'une des points clés de ma passion pour la photographie!**

Ce notebook met en pratique les bases du traitement d'images en Python avec **OpenCV** , **pyplot** de **matplotlib** et **NumPy** :

1. **Créer** des images à partir de rien (noire, blanche, verte).
2. **Manipuler** une image : la lire, la redimensionner, la retourner, la convertir en niveaux de gris, étudier ses histogrammes.
3. **Assembler** plusieurs résultats dans une seule image « Résultat » (mosaïque).
4. **Segmenter** une image dans l'espace de couleur **HSV**, pour isoler chaque boule de crochet selon sa couleur.
5. **Nettoyer** le résultat de la segmentation avec des **opérations morphologiques** (érosion, dilatation, ouverture, fermeture).

L'idée centrale : **une image est un tableau NumPy**. Toutes les opérations (créer, copier, découper, colorer) reviennent à manipuler ce tableau.

---

## 2. Prérequis et lancement

### Bibliothèques

| Bibliothèque | Import | Rôle |
|---|---|---|
| NumPy | `import numpy as np` | Tableaux : stocke les pixels |
| OpenCV | `import cv2 as cv` | Lire, afficher, transformer, segmenter |
| Matplotlib | `from matplotlib import pyplot as plt` | Tracer les histogrammes |

Installation (dans le terminal Anaconda) :

```bash
pip install opencv-python matplotlib
```

### Fichiers nécessaires

Placer dans **le même dossier que le notebook** :

- `Singe.jpg` : image utilisée pour la manipulation
- `crochet.jpg` : image des trois boules de crochet, utilisée pour la segmentation HSV

### Exécution

1. Lancer `jupyter notebook` (ou `jupyter lab`) et ouvrir `Traitement_image.ipynb`.
2. Exécuter la cellule (**Maj + Entrée**).
3. À chaque fenêtre OpenCV : **cliquer sur la fenêtre, puis appuyer sur une touche** pour passer à la suivante.
4. Dans la fenêtre de réglage HSV (curseurs) : appuyer sur **q** pour quitter.

---

## 3. Rappels indispensables

| Notion | À retenir | Exemple |
|---|---|---|
| Forme d'une image | NumPy : `[hauteur, largeur, canaux]` | `np.zeros([120, 160, 3])` → 160 de large, 120 de haut |
| Taille pour OpenCV | `cv.resize` attend `(largeur, hauteur)` | `cv.resize(img, (189, 208))` |
| Type des pixels | `np.uint8` : entiers de 0 à 255 | 0 = noir, 255 = intensité max |
| Ordre des couleurs | OpenCV utilise **BGR**, pas RGB | vert = `(0, 255, 0)`, rouge = `(0, 0, 255)` |
| Image en gris | 2 dimensions seulement | `imgNG.shape` → `(416, 379)` |
| HSV dans OpenCV | H de 0 à **179**, S et V de 0 à 255 | rouge : H ≈ 0–10 et 165–179 |

---

## 4. Les fonctions du projet

| Fonction | Paramètres | Renvoie | Rôle |
|---|---|---|---|
| `afficher` | `titre`, `image`, `largeur_max=1400`, `hauteur_max=800` | — | Affiche une image dans une fenêtre OpenCV et attend une touche |
| `afficher_etape` | `titre`, `image` | — | Comme `afficher`, mais seulement si `AFFICHER_ETAPES = True` |
| `redimensionner` | `image`, `largeur`, `hauteur` | image | Change la taille de l'image |
| `retourner_verticalement` | `image` | image | Retourne l'image haut ↔ bas |
| `afficher_histogrammes` | `image`, `titre` | — | Trace l'histogramme de chaque canal (gris ou B, G, R) |
| `copier_image` | `A`, `B`, `dx=0`, `dy=0` | — | Copie l'image A dans B, décalée de `dx` (horizontal) et `dy` (vertical) |
| `copier_gris_dans_couleur` | `gris`, `B`, `dx=0`, `dy=0` | — | Copie une image en gris dans les 3 canaux d'une image BGR |
| `extraire_canal` | `image`, `canal` | image 2D | Isole un canal (0, 1 ou 2) d'une image à 3 canaux |
| `segmenter_par_intervalle` | `imageHSV`, `valeurMinimale`, `valeurMaximale` | masque | Garde en blanc les pixels dont (H, S, V) est dans l'intervalle |
| `erosion` | `image`, `taille_element` | image | Rétrécit les zones blanches |
| `dilatation` | `image`, `taille_element` | image | Agrandit les zones blanches |
| `ouverture` | `image`, `taille_element` | image | Érosion puis dilatation |
| `fermeture` | `image`, `taille_element` | image | Dilatation puis érosion |

### 4.1 `afficher(titre, image, largeur_max, hauteur_max)`

```python
h, w = image.shape[:2]
echelle = min(1, largeur_max / w, hauteur_max / h)
if echelle < 1:
    image = cv.resize(image, (int(w * echelle), int(h * echelle)), interpolation=cv.INTER_AREA)
cv.imshow(titre, image)
cv.waitKey(0)
cv.destroyAllWindows()
cv.waitKey(1)
```

- `image.shape[:2]` récupère la hauteur et la largeur.
- `echelle` vaut 1 si l'image tient à l'écran, sinon un facteur de réduction (ex. 0,5). On ne réduit que **la copie affichée** : l'image d'origine n'est pas modifiée.
- `cv.imshow` prépare la fenêtre. `cv.waitKey(0)` la dessine et attend une touche (sans cette ligne, la fenêtre reste vide ou disparaît).
- `cv.destroyAllWindows()` ferme les fenêtres. Le `cv.waitKey(1)` final permet à macOS de les fermer vraiment.

### 4.2 `afficher_etape(titre, image)`

Appelle `afficher` uniquement si la variable globale `AFFICHER_ETAPES` vaut `True`. Mettre `AFFICHER_ETAPES = False` en haut du fichier masque tous les affichages intermédiaires et ne garde que les fenêtres finales (question 15 du TD).

### 4.3 `redimensionner(image, largeur, hauteur)`

```python
return cv.resize(image, (largeur, hauteur), interpolation=cv.INTER_AREA)
```

- Attention à l'ordre : **(largeur, hauteur)**, l'inverse de NumPy.
- `INTER_AREA` donne le meilleur rendu pour réduire une image.

Utilisation : `redimensionner(img, largeur // 2, hauteur // 2)` divise la taille par deux (`//` = division entière, car une taille doit être un entier).

### 4.4 `retourner_verticalement(image)`

```python
return cv.flip(image, 0)
```

| Code de `cv.flip` | Effet |
|---|---|
| `0` | Vertical (haut ↔ bas) |
| `1` | Horizontal (miroir gauche ↔ droite) |
| `-1` | Les deux (rotation de 180°) |

### 4.5 `afficher_histogrammes(image, titre)`

```python
if image.ndim == 2:
    canaux = [(0, "gray", "Niveau de gris")]
else:
    canaux = [(0, "b", "Bleu"), (1, "g", "Vert"), (2, "r", "Rouge")]
for canal, couleur, nom in canaux:
    histogramme = cv.calcHist([image], [canal], None, [256], [0, 256])
    plt.plot(histogramme, color=couleur, label=nom)
```

- `image.ndim` vaut 2 pour une image en gris, 3 pour une image couleur : la fonction s'adapte toute seule.
- L'ordre des canaux est **B, G, R** (canal 0 = bleu).
- Arguments de `cv.calcHist` : `[image]` (dans une liste), `[canal]`, `None` (pas de masque), `[256]` (nombre de barres), `[0, 256]` (plage de valeurs).
- Un histogramme indique, pour chaque intensité de 0 à 255, combien de pixels l'ont.

### 4.6 `copier_image(A, B, dx, dy)`

```python
h, w = A.shape[:2]
if dy + h > B.shape[0] or dx + w > B.shape[1]:
    raise ValueError("L'image A ne rentre pas dans B à cette position")
B[dy:dy + h, dx:dx + w] = A
```

- Vérifie d'abord que A tient dans B à la position demandée, sinon lève une erreur claire.
- `B[dy:dy + h, dx:dx + w] = A` : on sélectionne dans B une zone de la taille de A, décalée de `dy` lignes et `dx` colonnes, et on y copie A d'un seul coup (slicing NumPy).
- Le commentaire dans le code montre l'équivalent avec deux boucles `for` pixel par pixel : même résultat, mais beaucoup plus lent.

### 4.7 `copier_gris_dans_couleur(gris, B, dx, dy)`

```python
for canal in range(3):
    copier_image(gris, B[:, :, canal], dx, dy)
```

Une image en gris a 1 canal, la mosaïque en a 3. On copie donc la même image dans B, G et R. Avec B = G = R, chaque pixel s'affiche en gris. `B[:, :, canal]` est une **vue** sur B : écrire dedans modifie bien B.

### 4.8 `extraire_canal(image, canal)`

```python
h, w = image.shape[:2]
imageCanal = np.zeros([h, w], np.uint8)
imageCanal[:, :] = image[:, :, canal]
return imageCanal
```

Crée une image vide à 1 canal de même taille, puis y copie le canal demandé. Pour une image HSV : `0` = H (teinte), `1` = S (saturation), `2` = V (valeur).

### 4.9 `segmenter_par_intervalle(imageHSV, valeurMinimale, valeurMaximale)`

```python
return cv.inRange(imageHSV, valeurMinimale, valeurMaximale)
```

Renvoie un **masque** : un pixel vaut 255 (blanc) si ses trois valeurs H, S et V sont toutes dans l'intervalle, sinon 0 (noir).

### 4.10 Opérations morphologiques

```python
elementStructurant = np.ones((taille_element, taille_element), np.uint8)
cv.erode(image, elementStructurant)    # érosion
cv.dilate(image, elementStructurant)   # dilatation
```

L'**élément structurant** est un petit carré de 1 qui glisse sur le masque.

| Opération | Définition | Effet sur les zones blanches | Utile pour |
|---|---|---|---|
| Érosion | — | Les rétrécit | Supprimer les petits points blancs |
| Dilatation | — | Les agrandit | Boucher les petits trous noirs |
| Ouverture | érosion → dilatation | Taille de l'objet à peu près conservée | Enlever le bruit blanc autour de l'objet |
| Fermeture | dilatation → érosion | Taille de l'objet à peu près conservée | Boucher les trous noirs dans l'objet |

Plus l'élément structurant est grand (5, 7, 9…), plus l'effet est fort, mais plus on perd de détails.

---

## 5. Déroulé du code, étape par étape

### Partie 1 – Création d'images

| Image | Code | Explication |
|---|---|---|
| Noire 160 × 120 | `np.zeros([120, 160, 3], np.uint8)` | Tous les pixels à 0 |
| Blanche 80 × 60 | `np.full([60, 80, 3], 255, np.uint8)` | Tous les pixels à 255 |
| Verte 30 × 40 | `np.zeros([40, 30, 3], np.uint8)` puis `verte[:] = (0, 255, 0)` | Image noire, puis tous les pixels mis à vert (BGR) |

Les `print(... .shape)` vérifient les dimensions : la hauteur apparaît en premier.

### Partie 2 – Manipulation de `Singe.jpg`

1. **Lecture** : `cv.imread(fichier, cv.IMREAD_COLOR)` charge l'image en BGR. Le `assert img is not None` arrête le programme avec un message clair si le fichier est introuvable (sinon `imread` renvoie `None` sans erreur).
2. **Dimensions** : `hauteur, largeur = img.shape[:2]`.
3. **Redimensionnement** à la moitié avec `redimensionner`.
4. **Retournement vertical** avec `retourner_verticalement`.
5. **Histogrammes** des canaux B, G, R avec `afficher_histogrammes`.
6. **Niveaux de gris** : `cv.cvtColor(img, cv.COLOR_BGR2GRAY)`, puis son histogramme.

### Partie 3 – Mosaïque « Résultat » (Singe)

```python
resultat = np.zeros([3 * hauteur, 3 * largeur, 3], np.uint8)
```

Une grande image noire, 3 fois plus haute et 3 fois plus large que l'originale, découpée en cases de la taille de l'image :

| | Colonne 1 (`dx = 0`) | Colonne 2 (`dx = largeur`) | Colonne 3 (`dx = 2·largeur`) |
|---|---|---|---|
| **Ligne 1** (`dy = 0`) | Originale | Retournée | Niveaux de gris |
| **Ligne 2** (`dy = hauteur`) | Redimensionnée | — | — |

L'image en gris est placée avec `copier_gris_dans_couleur`, car elle n'a qu'un canal.

### Partie 4 – Segmentation HSV de `crochet.jpg`

1. **Lecture** de `crochet.jpg` et nouvelle mosaïque de **2 lignes × 3 colonnes** : `np.zeros([2 * hauteur, 3 * largeur, 3], np.uint8)`.
2. **Case 1** : l'image originale.
3. **Conversion en HSV** : `cv.cvtColor(img, cv.COLOR_BGR2HSV)`.
4. **Affichage direct de l'image HSV** : les couleurs sont fausses, car `imshow` lit toujours du BGR (H est affiché comme du bleu, S comme du vert, V comme du rouge).
5. **Case 2** : l'image HSV reconvertie en BGR (`cv.COLOR_HSV2BGR`). On retrouve l'image d'origine.
6. **Case 3** : l'image retournée horizontalement (`cv.flip(img, 1)`).
7. **Ligne du bas** : les canaux H, S et V, extraits avec `extraire_canal` et placés en gris.
8. **Histogrammes H, S, V** côte à côte (`plt.subplot`). Attention : H n'a que 180 valeurs (`[180]`, `[0, 180]`).

**Pourquoi HSV ?** La couleur est contenue dans **un seul canal (H)**, presque indépendant de l'éclairage. Le fond blanc a une saturation S proche de 0 : imposer **S ≥ 60** l'écarte.

**Intervalles retenus (H, S, V) :**

| Boule | Minimum | Maximum |
|---|---|---|
| Verte | `(40, 60, 40)` | `(85, 255, 255)` |
| Bleue | `(90, 60, 40)` | `(130, 255, 255)` |
| Rouge | `(0, 60, 40)` et `(165, 60, 40)` | `(10, 255, 255)` et `(179, 255, 255)` |

Le rouge se trouve **aux deux extrémités** de l'axe H : on calcule deux masques et on les combine avec `cv.bitwise_or` (OU logique).

Les intervalles verte et bleue sont stockés dans un **dictionnaire** `intervalles`, parcouru avec une boucle `for nom, (vmin, vmax) in intervalles.items()`, ce qui évite de répéter le même code.

### Partie 5 – Réglage interactif (facultatif)

Une fenêtre avec 6 curseurs (`cv.createTrackbar`) : H min/max, S min/max, V min/max.

- La boucle `while True` relit les curseurs (`cv.getTrackbarPos`), recalcule le masque et l'affiche.
- `cv.waitKey(30)` attend 30 ms entre deux images ; `& 0xFF == ord("q")` détecte l'appui sur **q** pour sortir.
- L'intervalle choisi est affiché avec `print` à la sortie.

### Partie 6 – Segmentation finale et morphologie

1. **Segmentation retenue** : la boule verte, `(40, 60, 40)` → `(85, 255, 255)`.
2. **Érosion et dilatation** (taille 5) appliquées séparément.
3. **Influence de la taille** : résultats pour 5, 7 et 9 placés côte à côte avec `np.hstack`.
4. **Ouverture et fermeture** (taille 5).
5. **Comparaison finale** des 4 opérations dans une seule fenêtre :

```python
haut = np.hstack([erosion(...), dilatation(...)])
bas  = np.hstack([ouverture(...), fermeture(...)])
np.vstack([haut, bas])
```

| Érosion | Dilatation |
|---|---|
| **Ouverture** | **Fermeture** |

**Conclusion retenue dans le notebook :** la fermeture, qui bouche les petits trous noirs à l'intérieur de l'objet tout en conservant sa taille.

---

## 6. Erreurs fréquentes et solutions

| Symptôme | Cause | Solution |
|---|---|---|
| `!_src.empty()` ou `NoneType` | Image introuvable | Vérifier le nom, les majuscules et le dossier |
| Image aux mauvaises dimensions | `[h, w]` et `(w, h)` inversés | NumPy : hauteur d'abord ; `resize` : largeur d'abord |
| Couleurs bizarres avec `imshow` | Image HSV affichée directement | Reconvertir avec `cv.COLOR_HSV2BGR` |
| Fenêtre grise, cellule bloquée | `waitKey` manquant, ou clavier pas sur la fenêtre | Cliquer sur la fenêtre avant d'appuyer sur une touche |
| `ValueError` dans `copier_image` | L'image dépasse de la mosaïque | Vérifier `dx`, `dy` et la taille de `resultat` |
| Boule rouge à moitié détectée | Un seul intervalle H | Combiner 0–10 et 165–179 avec `bitwise_or` |
