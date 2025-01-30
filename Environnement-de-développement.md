
# Installer le setup pour créer un nouveau projet Angular

## Objectif

Mettre en place un environnement pour développer un projet Angular.

### VsCode

installer les packages suivants depuis la barre de recherche VsCode:

* VSCode: https://code.visualstudio.com/
* l'extension Angular (Angular Language Code)
* les snippets (Angular xx snippets)
* eslint
* Auto Import

### NodeJs

Ouvrir le terminal (CTRL + ù)
taper node
console.log("hello"); suivi de ENTER
Normalement on doit voir la ligne "hello" s'afficher.

On peut tester côté serveur si ça fonctionne comme suit (copier/coller le contenu dans nodeJs directement, ça va lancer le serveur automatiquement):

```
const http = require('http');

http.createServer((req, res) => {

	res.writeHead(200, {'Content-type': 'text/plain'});
	res.end('Hello');
	
}).listen(3000, 'localhost');
```

puis ouvrir un explorateur (Chrome) et taper l'URL localhost:3000

On doit voir s'afficher le 'Hello' sur une page web locale ce qui montre que ça fonctionne bien.

# Cli

## Objectif

Mettre en place Angular Cli avec la bonne version

## Exemple

Dans le terminal (CTRL + ù) verifier la version installée:

```
ng version
```

Si la version n'est pas à jour taper:

```
ng update
```

# Créer un nouveau projet Angular

## Objectif

Comment créer un nouveau projet Angular en ligne de commande

## Exécution

* Ouvrir le terminal depuis VsCode.
* Se placer dans le dossier (ou le créer avant s'il n'existe pas encore)
* Créer un nouveau projet (ici on va l'appeler 'playing-cards')

```
ng new playing-cards
```
Répondre aux questions:
* Angular routing: Yes
* Stylesheet: SCSS

Une fois terminé:

* se positionner dans le répertoire
* puis lancer la commande suivante (ça ouvre un autre VsCode si on est déjà dans VsCode):

```
code .
```

* ouvrir un terminale (CTRL + ù)
* taper ng serve (pour lancer l'application)
* ouvrir l'explorateur et taper dans l'URL http://localhost:4200


# Arborescence d'un projet Angular

## Les dossiers et fichiers à la racine

* .angular: contient le cache de l'application lors du build
* .vscode: contient les fichiers de configuration liés à vscode, n'apparait pas si on développe dans un autre IDE
* node_modules: contient les modules liés à l'application. On pourra en rajouter plus tard (bibliothèques)
* src: contient notre code Angular
* .editorconfig: Contient les configurations à l'intention de l'éditeur de code (VsCode ne considère pas ce fichier par défaut et on peut l'ignorer)
   * On peut l'utiliser, dans ce cas il faut installer "EditorConfig for VsCode" qui est une extension, et l'installer
* .gitignore: qui est un fichier lié à GIT et qui concerne les fichiers qui ne doivent pas être poussés sur un repository distant
* angular.json: fichier qui contient la configuration du projet Angular, c'est là qu'on trouve les options de compilation, les chemins vers les fichiers sources etc.
* package.json; fichier qui contient tous les packages npm
* package-lock.json: contient les versions exactes de chaque dépendances, cela permet de s'assurer que lorsqu'on va déployer vers une autre machine, on ait les mêmes versions de dépendances entre les packages pour que l'application tourne dans les mêmes conditions
* README.md: fichier qui vient avec des instructions telles que comment installer un projet Angular, comment le tester etc. En général on supprime son contenu et on le remplace par des informations spécifiques à son projet
* tsconfig.json: fichier qui contient des configurations qui sont utilisées lors de la compilation du code Typescript en Javascript
* tsconfig.app.json: fichier qui hérite du fichier tsconfig.json et y ajoute des configurations spécifiques à la compilation de l'application Angular
* tsconfig.spec.json: fichier qui hérite du fichier tsconfig.json et y ajoute des configurations spécifiques à la compilation des tests de l'application Angular

## Les dossiers et fichiers dans src

* favicon.ico: fichier dans lequel on peut remplacer l'icone de base par sa propre icone
* index.html: fichier dans lequel le module de l'application sera affiché. Angular se charge d'y injecter les balises script et link nécessaires à faire tourner le projet dans le projet
* main.ts: fichier point d'entrée de l'application et qui lance l'affichage du module principal de l'application
* styles.css: fichier qui contient tous les styles globaux de l'application
* assets: Contient les images et les ressources statiques relatives au projet, mais ce dossier a été abandonné au profit d'un dossier qui s'appelle "public"
* app: C'est dans ce dossier qu'on code, on y trouve:
   * app.component.xxx: qui sont les fichiers principaux de l'application composés de 4 fichiers:
      * css: fichier qui contient les styles spécifiques à ce composant
      * html: fichier qui contient le rendu
      * ts: fichier qui contient le comportement
      * spec.ts: fichier qui contient les tests associés
* app.config.ts: fichier dans lequel on configure nos dépendances externes 
* app.routes.ts: fichier qui permet de définir les URLs qu'on va mapper sur des composants (défini ce qu'on affiche à l'écran selon l'adresse accédée)

