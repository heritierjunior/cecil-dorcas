# IR DORCAS - Projet Cecil (`cecil.phar`) & HomeStore Web (TP Examen)

Application web construite avec le générateur de sites statiques **Cecil (`cecil.phar`)**, combinant un **Portfolio Professionnel** et une **Boutique HomeStore Web**, dédiée à **IR DORCAS**.

## Structure du Projet Cecil
- `cecil.yml` : Configuration principale de Cecil.
- `content/` : Fichiers Markdown du site (`index.md`).
- `layouts/` : Templates Twig (`index.html.twig`, `partials/header.html.twig`, `partials/footer.html.twig`).
- `static/` : Dossier contenant les photos officielles (`PHOTO/`: `Dorcas1.jpeg`, `Dorcas2.jpeg`, `Dorcas3.jpeg`, `Dorcas4.jpeg`) et assets.
- `.nojekyll` : Désactive Jekyll sur GitHub Pages pour servir directement le build Cecil.

## Utilisation de Cecil (`cecil.phar`)

1. Placer l'exécutable `cecil.phar` à la racine du projet (si requis par l'enseignant).
2. **Compiler le site en local** :
   ```bash
   php cecil.phar build
   ```
   *(Les fichiers générés iront dans le dossier de publication).*
3. **Lancer le serveur de développement local** :
   ```bash
   php cecil.phar serve
   ```

## Déploiement sur GitHub Pages
1. Poussez le projet sur votre dépôt GitHub.
2. Dans **Settings > Pages**, pointez sur la branche principale et le dossier de publication.
3. Le site s'affiche parfaitement sans aucune page par défaut Cecil !
