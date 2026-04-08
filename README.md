#  AI Deep Learning Microservice – Fake vs Real Image Detection

##  Description

Ce microservice implémente un modèle de **vision par ordinateur basé sur Deep Learning** pour classifier des images en deux catégories :

* **Fake (générées par IA)**
* **Real (images réelles)**

Le modèle est exposé via une API REST construite avec **FastAPI**, permettant une intégration facile dans une architecture microservices.

---

##  Objectif

* Construire un modèle performant de classification d’images
* Appliquer le **Transfer Learning** avec EfficientNet
* Déployer le modèle comme microservice
* Fournir une API pour prédire à partir d’images

---

##  Architecture du partie DL 

```
dl_service/
│
├── app/
│   ├── main.py          # API FastAPI
│   ├── model.py         # Chargement du modèle
│   ├── inference.py     # Prédiction
│
├── model/
│   └── best_model.pth   # Modèle entraîné
│
├── test_images/         # Images pour test (optionnel)
│
├── requirements.txt
├── Dockerfile
└── README.md
```

---

##  Dataset

* Dataset utilisé : Images Fake vs Real (Kaggle) + des autre dans taille de 684Mo
* Structure :

```
train/
   ├── fake/
   └── real/

valid/
   ├── fake/
   └── real/
```

---

##  Modèle utilisé

* Architecture : **EfficientNet-B3**
* Méthode : **Transfer Learning**
* Fine-tuning des dernières couches
* Dropout pour éviter l’overfitting

---

## Entraînement

* Optimizer : AdamW
* Loss : CrossEntropyLoss
* Scheduler : StepLR
* Epochs : 15
* Batch size : 32
* Learning Rate : 1e-4

---

##  Évaluation

Les métriques utilisées :

* Accuracy
* Precision
* Recall
* F1-score
* Matrice de confusion

---

##  Lancer le projet

### 1. Installer les dépendances

```
pip install -r requirements.txt
```

### 2. Lancer le serveur

```
uvicorn app.main:app --reload
```

---

##  API Endpoints

###  GET /

Vérifier que le service fonctionne

```
http://127.0.0.1:8000/
```

---

###  POST /predict

Prédire une image

#### Exemple avec Swagger :

```
http://127.0.0.1:8000/docs
```

#### Réponse JSON :

```
{
  "prediction": "fake",
  "confidence": 93.5
}
```

---

##  Test du modèle

* Utiliser Swagger UI (`/docs`)
* Upload une image
* Obtenir la prédiction

---

##  Docker (optionnel)

Construire l’image :

```
docker build -t dl-service .
```

Lancer le container :

```
docker run -p 8000:8000 dl-service
```

---

##  Intégration Microservice

Le service reçoit :

* une image depuis le backend

Il retourne :

* un JSON avec la prédiction

---


##  Résultats

* Accuracy : 95%
* Bonne détection Fake / Real
* Modèle prêt pour intégration

---

##  Améliorations futures

* Optimisation du modèle (EfficientNet-B4 / ViT)
* Déploiement cloud (Render / AWS)
* Ajout d’un frontend
* Augmentation des données et dataset

---

##  Conclusion

Ce projet démontre l’utilisation efficace du Deep Learning pour résoudre un problème réel de classification d’images, avec une intégration complète en microservice.

---
