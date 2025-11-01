# crop-disease-detection-system-project
crop disease detection system (distributed systems project)
---

##  **Introduction**

L’agriculture moderne fait face à de nombreux défis, notamment la propagation rapide des maladies des cultures, qui peuvent affecter gravement la productivité et la qualité des récoltes. Les agriculteurs, surtout dans les zones rurales, manquent souvent d’outils fiables et rapides pour diagnostiquer les maladies à partir des symptômes visibles sur les feuilles.

Pour répondre à ce besoin, notre projet **Crop Disease Detection System** vise à développer une **application distribuée** capable de détecter automatiquement les maladies des plantes à partir d’images de feuilles.

---

##  **Objectif du projet**

L’objectif principal du projet est de **concevoir un système intelligent et distribué** qui permet à un agriculteur de :

- **Téléverser une image** d’une feuille suspecte via une interface web simple et intuitive.
- **Analyser automatiquement** cette image à l’aide d’un modèle de classification basé sur les **réseaux de neurones convolutifs (CNN)**.
- **Obtenir un diagnostic** rapide indiquant la maladie détectée ainsi qu’une **recommandation de traitement** ou de pesticide adapté.

### **Technologies utilisées :**

- **RPC (Remote Procedure Call)** : pour permettre la communication distante entre les serveurs (prétraitement, classification, et recommandation).
- **Python** (pour le traitement d’image, l’entraînement du modèle CNN et la logique du serveur).
- **Framework Web (Django)** : pour créer l’interface web où l’utilisateur peut télécharger les images.
- **CNN (MobileNet ou EfficientNet)** : pour la détection et la classification des maladies à partir d’images.
- **HTML / CSS / JavaScript** : pour le front-end web.

---

##  **Contexte**

Un **système distribué** est essentiel dans ce projet car le traitement d’images et la classification de maladies végétales nécessitent des **tâches intensives en calcul**. En séparant les composants sur plusieurs serveurs, on bénéficie de plusieurs avantages :

- **Scalabilité** : chaque serveur peut être spécialisé (ex. : un serveur pour le prétraitement d’images, un autre pour la classification CNN, et un dernier pour les recommandations).
- **Performance** : la charge est répartie entre plusieurs machines, ce qui réduit le temps de réponse global.
- **Résilience** : si un serveur tombe en panne, les autres peuvent continuer à fonctionner indépendamment.
- **Évolutivité du système** : il est possible d’ajouter facilement de nouveaux serveurs dédiés à d’autres cultures (maïs, riz, tomate, etc.) sans impacter les serveurs existants.

Les principaux défis rencontrés concernent :

- La **gestion de la communication entre plusieurs machines** à l’aide de **RPC** pour assurer la coordination fluide entre les modules.
- La **synchronisation des données** entre le serveur d’analyse et celui de recommandation.
- La **scalabilité du système** pour supporter un grand nombre d’utilisateurs simultanés.
- L’**optimisation du temps de traitement** pour offrir des résultats rapides même sur des connexions Internet limitées.

---
