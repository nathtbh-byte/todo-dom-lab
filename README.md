

# To-Do List

Une liste de tâches faite en HTML, CSS et JavaScript pur, sans librairie ni framework.

## Démo

https://todo-dom-lab-7ysh.vercel.app/



## Fonctionnalités

- Ajouter une tâche avec le champ et le bouton « Ajouter » (un champ vide est refusé)
- Cocher une tâche pour la barrer, et la décocher
- Supprimer une tâche avec le bouton ✕
- Voir le nombre de tâches restantes
- Supprimer toutes les tâches terminées d'un coup
- Garder les tâches après un rechargement de la page, avec leur état coché (`localStorage`)

## Lancement en local

1. Cloner le dépôt : `git clone https://github.com/nathtbh-byte/todo-dom-lab.git`
2. Ouvrir le dossier `todo-dom-lab`
3. Ouvrir `index.html` dans un navigateur

## Ce que j'ai appris

- Utiliser Git et GitHub : cloner un dépôt, faire des commits avec des messages et les envoyer avec `git push`.
- Qu'une seule lettre change tout : écrire `textcontent` au lieu de `textContent`, ou `"Completed"` au lieu de `"completed"`, ne fait pas planter le programme, mais ça ne marche pas.
- Qu'une fonction ne se lance qu'avec des parenthèses : `saveTodos;` ne fait rien, il faut écrire `saveTodos()`.
- Sauvegarder des données dans le navigateur avec `localStorage` et `JSON`.

## Auteur

Nathan Thibodeau Belvilus