# Arkanoid Processing 

Un jeu de casse-briques rétro inspiré du célèbre classique **Arkanoid**, développé en Java avec l'environnement **Processing**. Ce projet a été réalisé dans le cadre du module *UED 131 - Programmation impérative*.

## Fonctionnalités

* **Gameplay Classique :** Contrôle de la raquette à la souris pour faire rebondir la balle et détruire les briques.
* **Ambiance Rétro :** Design basé sur des textures et intégration d'un arrière-plan en pavage complet.
* **Système de Score :** Affichage du score en temps réel et sauvegarde du *High Score* dans le panneau latéral droit.
* **Boss In-Game :** Intégration graphique d'un boss "Bibou" dessiné de manière procédurale en Processing et enfermé dans sa cage.
* **Audio & Effets Sonores :** Gestion des bruitages pour les rebonds (murs, raquette), l'introduction, le lancement du jeu et le Game Over.

## Technologies utilisées

* **Langage :** Processing (v3 ou v4)
* **Librairie :** `processing.sound.*` pour la gestion des événements sonores.
* **Polices et visuels :** Utilisation de la police rétro `joystix.ttf` et de sprites customisés (`.png`).

## Structure du Projet

Le projet doit être organisé de la manière suivante pour fonctionner correctement dans l'IDE Processing :

```text
Arkanoid_Projet/
├── Arkanoid_Projet.pde    # Fichier de code principal
└── data/                  # Dossier obligatoire pour les ressources
    ├── arkanoid.png
    ├── tile.png
    ├── top.png
    ├── wall1.png
    ├── wall2.png
    ├── cage.png
    ├── joystix.ttf
    ├── intro.mp3
    ├── mur.mp3
    ├── raquette.mp3
    ├── letsgo.mp3
    └── gameover.mp3
