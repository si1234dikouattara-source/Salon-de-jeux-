# 🎮 Salon de jeux

Un salon de mini-jeux jouables directement dans le navigateur, seul ou entre amis. Un seul fichier, aucune installation, aucune dépendance.

## 🕹️ Les jeux

| Jeu | Joueurs |
|---|---|
| ❌⭕ Morpion (contre l’ordi ou à deux) | 1 à 2 |
| 🧠 Memory | 1 |
| 🔢 Plus ou moins | 1 |
| ⚡ Réflexes | 1 |
| 🐍 Snake (3 vitesses, clavier, boutons ou swipe) | 1 |
| 🔴🟡 Puissance 4 | 2 |
| ✊✋✌️ Pierre-feuille-ciseaux | 1 |
| 👆👆 Duel de clics | 2 |
| 🐹 Taupe (3 vitesses) | 1 |
| 🎲 Petits chevaux (Ludo simplifié) | 2 à 4 |

## ✨ Fonctionnalités

- 🎵 Musiques et sons générés dans le navigateur (3 musiques au choix, sons activables)
- 🏆 Meilleurs scores sauvegardés (Snake, Taupe, Réflexes)
- 📱 Adapté au téléphone, avec mode clair et sombre automatique
- ↩️ Le bouton retour du téléphone ramène au menu
- 📦 Un seul fichier : `index.html`

## 🚀 Utilisation

1. Télécharge ou clone le dépôt.
2. Ouvre `index.html` dans ton navigateur.

### Mettre le salon en ligne (GitHub Pages)

1. Va dans **Settings → Pages**.
2. Choisis la branche `main` et le dossier `/ (root)`.
3. Ton salon sera disponible sur `https://TON-PSEUDO.github.io/NOM-DU-DEPOT/`.

## ➕ Ajouter un jeu

1. Ajoute une carte dans la grille du menu : `<button class="card" data-g="monjeu">…</button>`.
2. Ajoute une `<section id="monjeu">` avec le bouton « Retour ».
3. Écris la fonction d’initialisation et appelle-la dans la fonction `on()`.

## 📄 Licence

Libre d’utilisation, de modification et de partage. Amuse-toi bien ! 🎉
