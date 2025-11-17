# Documentation : Utilisation de Transformers

## 1️⃣ Qu’est-ce que Transformers ?
`transformers` est une bibliothèque open-source de Hugging Face qui permet d’utiliser facilement des modèles d’IA basés sur l’architecture Transformer (BERT, GPT, T5, etc.) pour traiter, analyser et générer du texte, et même travailler avec des données multimodales.

## 2️⃣ Pourquoi l’utiliser ?
- Gain de temps : pas besoin d’entraîner un modèle complet  
- Modèles pré-entraînés : disponibles pour de nombreuses langues et tâches  
- Polyvalent : NLP, classification, génération, reconnaissance d’entités, vision, audio  
- Facile à intégrer : Python, Node.js, navigateur (Web)  

## 3️⃣ Fonctionnement simplifié

[Utilisateur / UI]
│
▼
[Texte / Données]
│
▼
[Tokenizer] → transforme le texte en tokens numériques
│
▼
[Modèle Transformer] → analyse ou génère des résultats
(BERT, GPT, T5…)
│
▼
[Sortie / Résultat]
│
▼
[Affichage / API]