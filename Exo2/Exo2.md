# Exercice 2 — Branching & Merging

## Objectif

Apprendre à manipuler les **branches Git**, à y apporter des modifications, et à les **fusionner** dans la branche principale `main`.

---


## Questions et reponses

### 1. Création du dépôt distant

`gh repo create`

### 2. Clonage du dépôt

`git clone https://github.com/DialloMoahamed/git-learning-2.git`
`cd git-learning-2`

### 3. Création d’une nouvelle branche appelée **myself**

`git checkout -b myself`

### 4. Ajout d’un fichier personnel appelée **about.txt**

```bash
echo "Nom : Mohamed 
Prénom : Attahir
Lieu de naissance : Niamey > about.txt
```

 puis :

`git add about.txt`
`git commit -m "Ajout du fichier about.txt avec mes informations personnelles"`
`git push origin myself`

### 5. Création d’une Pull Request

`gh pr create --base main --head myself --title "Merge myself branch" --body "Ajout de mes infos personnelles"`

### 6. Merge dans la branche main

`gh pr merge`

### 7. Vérification

J'ai vérifié que le fichier `about.txt` est bien présent dans `main`
Et j'ai consulté l’**historique des commits** dans l’onglet **“Commits”**

## Résultat attendu

* Une branche `myself` correctement créée et fusionnée dans `main`
* Le fichier `about.txt` présent dans la branche principale
* L’historique de commits montrant clairement le merge


## Commandes utiliser

* `gh repo create`: Qui permet de crée un repositorie dans le terminale
* `git clone`: Qui permet de cloner un repositorie
* `cd`: Qui permet de changer de répertoire
* `git checkout -b`: Qui permet de crée une nouvelle branche et te placer directement sur la nouvelle branche.
* `echo`: Qui permet de manipuler du texte par exemple (afficher du texte , ecrire du texte dans un fichier...)
* `git add`: Qui permet d' ajoute les modifications sélectionnées (fichiers nouveaux, modifiés ou supprimés) de la copie de travail vers la zone d'index
* `git commit -m "Message"`: Qui permet d'enregistre les changements de la zone d'index dans l'historique de votre dépôt 
* `git push origin branch`: Qui permet de pousser le commit, qui est fait sur une branche locale d'un ordinateur vers un dépôt distant comme GitHub
* `gh pr create`: Qui permet de créer une nouvelle demande de tirage à l'aide de l'interface en ligne de commande GitHub.
* `--base branch principal` : Cet argument spécifie la branche dans laquelle les changements seront fusionnés. Dans ce cas, ce serait la branche principale du projet, nommée "branch principal"
* `--head branch secondaire` : Cet argument spécifie la branche qui contient les changements que vous souhaitez proposer. Ici, il s'agit de la branche nommée "branch secondaire"
* `--title "Un titre"` : Définit le titre de la demande de tirage. Dans l'exemple, le titre sera "Un titre"
* `--body "Ajout de mes infos personnelles"` : Définit le corps du message qui accompagnera la demande de tirage. Ici, il s'agit de la description "Ajout de mes infos personnelles", expliquant la nature des changements
* `gh pr merge` : Qui permet de merger le pull request