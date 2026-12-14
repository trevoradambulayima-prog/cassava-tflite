# 🌿 Manioc IA — Détection des maladies du manioc

Modèle de vision (réseau de neurones) qui reconnaît les maladies du manioc à partir d'une photo de feuille, exporté en **TensorFlow Lite** pour une application mobile Flutter.

## Classes reconnues

| Code | Maladie |
|---|---|
| `cbb` | Bactériose (Cassava Bacterial Blight) |
| `cbsd` | Striure brune (Cassava Brown Streak Disease) |
| `cgm` | Acarien vert (Cassava Green Mite) |
| `cmd` | Mosaïque (Cassava Mosaic Disease) |
| `healthy` | Feuille saine |

## Approche

- **Données** : dataset iCassava (TFDS `cassava`) : 5 656 images d'entraînement, 1 889 de validation, 1 885 de test.
- **Modèle** : MobileNetV2 pré-entraîné sur ImageNet (transfer learning), avec augmentation de données (rotation, zoom, contraste, retournements) et pondération des classes pour compenser le déséquilibre.
- **Entraînement en 2 phases** : tête de classification seule, puis fine-tuning des dernières couches de MobileNetV2.
- **Prétraitement intégré au modèle** : l'application envoie directement les pixels bruts (0–255) en 224×224.
- **Export** : `cassava.tflite` (quantification float16) + `labels.txt`.

## Résultats actuels

Précision sur le jeu de test : **72,4 %** (première version, des améliorations sont prévues).

## Utilisation

1. Ouvrir `train_cassava.ipynb` dans Google Colab.
2. **Exécution → Modifier le type d'exécution → GPU (T4)**.
3. Exécuter les cellules dans l'ordre : le dataset (~1,3 Go) est téléchargé automatiquement.
4. Les fichiers `cassava.tflite` et `labels.txt` générés sont à copier dans `app/assets/model/` de l'application Flutter.

## Technologies

Python · TensorFlow / Keras · TensorFlow Datasets · TensorFlow Lite · scikit-learn · Google Colab

## Auteur

**Trevor Adam Bulayima** — Ingénieur en Intelligence Artificielle et Réseaux Informatiques, Kinshasa (RDC)
