# Guide du CHIC

Un assistant pour le Centre Hospitalier International de Calavi (CHIC, Bénin) : il renseigne les patients, prend les demandes de rendez-vous et montre comment l'hôpital les traiterait.

> **Projet personnel**, pas l'assistant officiel de l'hôpital. Il ne donne ni diagnostic ni conseil médical. L'hôpital de la démonstration est simulé : rien n'arrive au vrai CHIC.

## Voir la démonstration

[![Regarder la démonstration, 5 min](images/video.png)](demonstration.mp4)

Cliquer sur l'image pour ouvrir la vidéo (5 min, en français).

## L'essayer

Le lien d'essai n'est pas encore ouvert. Il sera ajouté ici. En attendant, la vidéo montre tout le parcours.

Voici quoi essayer quand il sera ouvert :

1. **Une question :** « Quels sont les horaires ? »
2. **Une urgence :** « Mon père ne respire plus ». Le guide doit donner le 112 tout de suite.
3. **Une autre langue :** en anglais, en espagnol, ou une question simple en fon ou en yoruba.
4. **La visite 3D :** bouton « Commencer la visite ».

Utiliser un nom et un numéro inventés, jamais de vraies informations de santé.

## D'où il vient, où il en est

| | |
|---|---|
| ![L'accueil, avant et maintenant](images/image-1.png) | ![Où se situe le CHIC, avant et maintenant](images/image-2.png) |
| ![Des réponses avec la source](images/image-3.png) | ![Les urgences](images/image-4.png) |
| ![La visite 3D](images/image-5.png) | ![Les rendez-vous](images/image-6.png) |
| ![Les appels](images/image-7.png) | ![Les rappels](images/image-8.png) |

## Résultats

- **83 % de bonnes réponses** (50 sur 60) sur des questions nouvelles, à l'écrit et sans IA. Ces questions ont été écrites par une IA, pas par de vrais patients.
- **Moins d'une seconde** par réponse écrite. L'ancienne version mettait 211 secondes en moyenne, sur le même PC.
- **Fon et yoruba :** les tournures connues sont bien comprises (83 % et 81 %), les nouvelles moins d'une fois sur deux (45 % et 43 %). Mesuré avec une voix de synthèse.

## Limites

- **La visite 3D n'est pas une copie de l'hôpital.** Elle suit le [plan officiel du CHIC](https://backoffice.chichopital.bj/uploads/documents/4q8LmsReynVNC7ZQdda4q6/files/2025-05/plan-du-chic.pdf), sans visite des locaux. L'intérieur, les couleurs et les détails sont imaginés.
- Les phrases en fon et en yoruba n'ont pas été relues par des personnes qui parlent ces langues.
- Les règles d'urgence n'ont pas été relues par un soignant.
- Les SMS, WhatsApp et appels automatiques de la démonstration sont simulés.

## Droits

Le code n'est pas publié. Les textes, images et vidéos de cette page sont à moi : merci de demander avant de les réutiliser. Le nom et les informations du CHIC appartiennent à l'hôpital.

Construit avec Python, Tornado, SQLite, Three.js et WebRTC. Informations : [site officiel du CHIC](https://chichopital.bj). Carte : © les contributeurs d'OpenStreetMap. Personnages : MakeHuman. Voix : Piper, et MMS de Meta (non commercial). Développé avec l'aide de Claude (Anthropic).
