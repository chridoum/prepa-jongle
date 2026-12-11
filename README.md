# Prépa Jongle

Application web installable (PWA) d'échauffements et d'étirements pensés pour la jonglerie et les flow arts, avec un mode **Highline**.

- **7 séances** : échauffement général, balles & anneaux, poi · staff · buugeng, express ; étirements poignets & avant-bras, épaules-nuque-dos, général.
- **34 exercices** montrés par un personnage animé : vue de face, de profil, ou gros plan sur la main. Chaque exercice est décrit par quelques poses clés dans `js/data.js`.
- **Mode Highline** (bouton en haut de l'accueil) : 5 séances (échauffement complet, renfo équilibre, express, étirements après la ligne, jambes & hanches) et 10 exercices en plus (équilibre sur une jambe, squats et montées sur un pied, fentes, bras levés tenus, psoas, quadriceps, adducteurs…).
- **Lecteur** : préparation, chrono, repos, changement de côté, annonces vocales, bips, pause ; l'écran reste allumé.
- **Historique** et jours d'affilée, **réglages** (voix, bips, durées de préparation et de repos).

Tout reste sur le téléphone : aucune donnée n'est envoyée sur internet.

## Installation sur Android

1. Ouvrir https://chridoum.github.io/prepa-jongle/ dans Chrome.
2. Menu ⋮ → « Installer l'application » (ou « Ajouter à l'écran d'accueil »).

## Technique

HTML, CSS et JavaScript sans dépendance ni étape de compilation. Fonctionnement hors ligne par service worker.
