# Nihel Sliti — Data Engineer

Mon CV en ligne, en français et en anglais : **https://nihel-sliti.github.io/MonCv/**

Je suis ingénieure data à Nantes. Je conçois, automatise et optimise des pipelines de données et des architectures cloud (GCP, Azure), et je recherche un poste de Data Engineer.

## Ce que contient le dépôt

- **`index.html`** — le CV : compétences, expériences (Orange, Orange Innovation, TEK-UP, GoMyCode, ISS-4U, IRESA), formation, certifications (PCAP, AI-900, DP-600), projets, récompenses et bénévolat.
- **`CV-Nihel-Sliti.pdf`** — le même CV en PDF, téléchargeable depuis la page.
- **`index-revise.html`** et **`reflexes.html`** — mes fiches de révision pour la certification DP-600 (détail plus bas).
- **`nihel.jpeg`**, **`pcap-badge.png`**, **`Azure-badge.png`** — la photo et les badges affichés sur le CV.
- **`q1.webp`, `q5.webp`…** — les schémas récapitulatifs du test 1 : `qN.webp` s'affiche dans la correction de la question N (`qN-1.webp` pour un deuxième schéma).

Le bouton **FR / EN** bascule tout le contenu d'une langue à l'autre. Le choix de langue et de thème (clair ou sombre) reste en mémoire dans le `localStorage` du navigateur : rien n'est envoyé nulle part, et rien ne suit d'un appareil à l'autre.

Le site est entièrement statique, sans dépendance ni build. Les seules ressources externes sont les polices Google Fonts ; les pages restent lisibles sans elles.

## Révision DP-600

J'ai obtenu la certification **DP-600 (Microsoft Certified: Fabric Analytics Engineer Associate)** en décembre 2026 ([voir le badge](https://learn.microsoft.com/api/credentials/share/fr-fr/nihelsiliti-0323/4BBD96CC4024609F?sharingId=1C0460FA1BC1FA43)). `index-revise.html` rassemble les 206 questions d'entraînement qui m'ont servi à la préparer, avec la correction de chaque option, en français et en anglais :

| Test | Domaine | Questions |
|---|---|---|
| 1 | Planifier, implémenter et gérer une solution | 47 |
| 2 | Préparer et servir les données | 82 |
| 3 | Implémenter et gérer des modèles sémantiques | 39 |
| 4 | Explorer et analyser les données | 19 |
| ★ | Études de cas Contoso et Litware | 19 |

Les dix-neuf questions qui s'appuient sur les études de cas Contoso et Litware ont leur propre onglet, avec le dossier complet ; les tests par domaine n'en contiennent aucune. Chaque test a un chronomètre, affiché à côté des questions, qui démarre à la première réponse. Vingt questions portent la mention **contestée**, parce que leur corrigé diverge selon les sources ; les deux raisonnements sont alors exposés.

`reflexes.html` liste les formulations d'énoncé qui reviennent à l'examen et le réflexe à avoir face à chacune.

Les énoncés viennent de recueils d'examen dont les corrigés ne s'accordent pas toujours. Vérifiez toujours contre [Microsoft Learn](https://learn.microsoft.com/certifications/exams/dp-600/).

## Déploiement

Le site est publié avec GitHub Pages :

1. *Settings → Pages*
2. **Source** : `Deploy from a branch`
3. **Branch** : `main`, dossier `/ (root)`

Les changements poussés sur `main` sont en ligne après une minute ou deux.
