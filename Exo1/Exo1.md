# Exercice 1 — First Repo & Simple Commit

## Objectif

Comprendre les bases de **Git** et **GitHub** :

* Créer un dépôt distant
* Le cloner localement
* Modifier, commiter et pousser des changements
* Consulter l’historique des commits

---

## Questions et reponses

### 1. Création du dépôt distant

`gh repo create`

### 2. Clonage du dépôt

`git clone https://github.com/DialloMoahamed/git-learning-1.git`
`cd git-learning-2`

### 3. Création du fichier README.md

`echo "Mon premier projet Git" > README.md`

### 4. Modification et envoi sur GitHub

`echo "Nom : Mohamed Attahir | Mac N° : 23" >> README.md`

puis :

`git add README.md`
`git commit -m "Ajout de mon nom et du numéro du Mac"`
`git push origin main`

### 5. Vérification

Je suis aller sur **GitHub** et j'ai clique sur l’onglet **“Commits”** pour vérifier que mon historique contient bien :

* Deux commits visibles dans l’historique : 
    * Le commit du premier fichier
    * Le commit de la modification


## Résultat attendu

* Un dépôt GitHub **git-learning-1**
* Un fichier **README.md** contenant :

  Mon premier projet Git
  Nom : Mohamed Attahir | Mac N° : 23


## Commandes utiliser

* `gh repo create`: Qui permet de crée un repositorie dans le terminale
* `git clone`: Qui permet de cloner un repositorie
* `cd`: Qui permet de changer de répertoire
* `echo`: Qui permet de manipuler du texte par exemple (afficher du texte , ecrire du texte dans un fichier...)
* `git add`: Qui permet d' ajoute les modifications sélectionnées (fichiers nouveaux, modifiés ou supprimés) de la copie de travail vers la zone d'index
* `git commit -m "Message"`: Qui permet d'enregistre les changements de la zone d'index dans l'historique de votre dépôt 
* `git push origin branch`: Qui permet de pousser le commit, qui est fait sur une branche locale d'un ordinateur vers un dépôt distant comme GitHub