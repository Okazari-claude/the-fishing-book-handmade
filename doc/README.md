# Documentation de The Fishing Book Handmade

Cette documentation suit la méthode [Diátaxis](https://diataxis.fr/), qui sépare quatre types de contenu selon le besoin du lecteur.

| Section | Le lecteur veut… | La page… |
|---|---|---|
| [Tutoriels](tutorials/README.md) | apprendre | le guide pas à pas dans une première réussite |
| [Guides pratiques](how-to/README.md) | accomplir une tâche | donne les étapes vers un but précis |
| [Référence](reference/README.md) | vérifier une information | décrit les faits, sans les commenter |
| [Explications](explanation/README.md) | comprendre | donne le contexte et les raisons |

## Où ranger une page ?

Deux questions suffisent (la « boussole » Diátaxis) :

| Le contenu guide… | et sert… | c'est donc… |
|---|---|---|
| l'action | l'apprentissage | un tutoriel |
| l'action | le travail | un guide pratique |
| la connaissance | le travail | une page de référence |
| la connaissance | l'apprentissage | une explication |

Une page qui répond à deux cases se découpe en deux pages, reliées par un lien.

## Ajouter une page

1. Choisir la section avec la boussole.
2. Copier le modèle correspondant depuis [`_templates/`](_templates/) dans le dossier de la section.
3. Nommer le fichier en minuscules avec des tirets : `ajouter-un-poisson.md`.
4. Ajouter un lien vers la page dans le `README.md` de la section.

> Le fichier `.gdignore` empêche Godot d'importer le contenu de ce dossier.
