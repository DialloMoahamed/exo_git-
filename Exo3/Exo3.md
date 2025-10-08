# Exercice 3 — Gestion des Conflits Durant le Merging

## Objectif

Apprendre à gérer les **conflits Git** lors d’une fusion de branches (merge).
Savoir :

* Identifier un conflit
* Le résoudre manuellement
* Vérifier le résultat final

---

## Étapes de réalisation

### 1. Création du dépôt distant et clonage du dépôt

`gh repo create`
`git clone https://github.com/DialloMoahamed/git-learning-3.git`
`cd git-learning-3`

---

### 2. Création du fichier initial appelée **notes.txt** sur la branche **main**

`echo "Ligne écrite depuis la branche main" > notes.txt`

push et commit :

`git add notes.txt`
`git commit -m "Ajout du fichier notes.txt depuis la branche main"`
`git push origin main`

---

### 3. Création de la branche de test

Création d'une nouvelle branche :

`git checkout -b conflict-test`

Modification de `notes.txt` pour y ajouter :

`echo "Ligne écrite depuis la branche conflict-test" > notes.txt`

Puis :

`git add notes.txt`
`git commit -m "Modification de notes.txt depuis la branche` `conflict-test"`
`git push origin conflict-test`

---

### 4. Modification sur la branche main

Retour sur `main` :

`git checkout main`


Modification de `notes.txt` différemment :

`echo "Ligne écrite depuis la branche main pour la seconde fois" > notes.txt`

Puis :

`git add notes.txt`
`git commit -m "Seconde modification de notes.txt depuis la branche main"`
`git push origin main`

---

### 5. Tentative de merge

J'ai essaié de fusionner la branche `conflict-test` dans `main` :

`git merge conflict-test`

> ⚠️ Git m'a afficher un **message de conflit** car `notes.txt` a été modifié dans les deux branches.

---

### 6. Résolution du conflit

J'ai Ouvère `notes.txt` dans mon éditeur.
J'ai vu quelque chose comme ceci :

```text
<<<<<<< HEAD
Ligne écrite depuis la branche main pour la seconde fois
=======
Ligne écrite depuis la branche conflict-test
>>>>>>> conflict-test
```

J'ai supprimé les marqueurs `<<<<<<<`, `=======`, `>>>>>>>` et garder les deux lignes :

```text
Ligne écrite depuis la branche main pour la seconde fois
Ligne écrite depuis la branche conflict-test
```

---

### 7. Validation du merge résolu

J'ai enregistre le fichier, puis j'ai fais :

`git add notes.txt`
`git commit -m "Résolution du conflit dans notes.txt en gardant les deux lignes"`
`git push origin main`

---

### 8. Vérification sur GitHub

Sur GitHub :

* J'ai ouvère mon dépôt `git-learning-3`
* J'ai consulte le fichier `notes.txt` sur la branche `main`
* J'ai vérifie qu’il contient **les deux lignes** 

---

## Résultat attendu

Le fichier `notes.txt` final doit contenir :

```
Ligne écrite depuis la branche main pour la seconde fois
Ligne écrite depuis la branche conflict-test
```

Et l’historique des commits doit montrer :

* Les commits initiaux
* Le commit de résolution du conflit

---

## Commandes utiliser

* `gh repo create`: Qui permet de crée un repositorie dans le terminale
* `git clone`: Qui permet de cloner un repositorie
* `cd`: Qui permet de changer de répertoire
* `git checkout -b`: Qui permet de crée une nouvelle branche et te placer directement sur la nouvelle branche.
* `git checkout`: permet de naviguer entre les différentes branches d'un dépôt 
* `echo`: Qui permet de manipuler du texte par exemple (afficher du texte , ecrire du texte dans un fichier...)
* `git add`: Qui permet d' ajoute les modifications sélectionnées (fichiers nouveaux, modifiés ou supprimés) de la copie de travail vers la zone d'index
* `git commit -m "Message"`: Qui permet d'enregistre les changements de la zone d'index dans l'historique de votre dépôt 
* `git push origin branch`: Qui permet de pousser le commit, qui est fait sur une branche locale d'un ordinateur vers un dépôt distant comme GitHub
* `git merge`: Qui permet de merger des branche