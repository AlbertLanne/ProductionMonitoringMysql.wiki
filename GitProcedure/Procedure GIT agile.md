
![](git.jpg)
[[assets/git.jpg]]

# Git procedure.

- Sommaire.
    - Introduction
    - I. Procedure git push
    - II. Crée une branche.
    - III. Fusionner deux branche.
    - IIII. Autre commande utile

## Intro
- Cette procédure nécessite d'avoir GIT et être connecté. Git est un logiciel de versioning. 
Au travers de ce projet nous avons pus utiliser en profondeur cette outil pour coder en équipe
et à distance.

---

## Vocabulaire
- repo : En français c'est un depo (depo git). Qui a un .git dans le dossier.
- push : Permet de push vers le serveur/pull /bootstraper/ merge/fork:

---
## I.  Procedure Git push
| Commande | Effet | Commentaire | 
| -------- | -------- | -------- |
|   git pull   |   recup les modifs   |   Important 80% des pb sont à cause de l'oublie de cette commande   |
|   git status   |   Affiche les fichiers modif   |  important, une modif dans un autre fichiers est vite arriver. |
|   git add -.   |   Ajoute tout les fichiers modifier (dangereux)   |  Mieu vos faire un git add -NomFichier si plusieurs personne travail sur un depo.    |
|   git status   |   Vérifie les fichiers indexé   |  Toujours utile mais pas obligé si c'est un "git add -." ou "git add -A"    |
|   git commit -m "message"   |   Affiche les fichiers ajouté ou pas    |  Important, toujour à faire -m pour message    |
|   git push   |   Pousse les fichier comités   |  Toujours commit avant    |



## II. Crée une branche
| Commande | Effet | Commentaire | 
| -------- | -------- | -------- |
|   git branch -a   |   Affiche toutes les branches (même remote)   |   Toujours être à jour avant et après git pull)   |
|   git checkout -b nomBranch   |   Créer une nouvelle branche   |  -b pour crée une nouvelle branche    |
|   git checkout nomBranch   |   Change vers la nouvelle branche créée   |  ( La commande du 1er push est un peu différente, git affichera la bonne syntaxe)     |

## III. Fusionner deux branche

| Commande | Effet | Commentaire | 
| -------- | -------- | -------- |
| git checkout dev | Change la branche pour dev | La branche à merger est dev par exemple |
| git merge -s ours master | une save ? | être sur dev |
| git checkout master | change vers master | branche qui vas être "écraser" |
| git merge dev | merge "dev" à master | !! suivit d'un push!! |

## IIII. Autre commande utile
| Commande | Effet | Commentaire | 
| -------- | -------- | -------- |
| git reset --hard | Réinitialisation totale de la branche git | Utile |
---

_Auteur Lanne Albert_
