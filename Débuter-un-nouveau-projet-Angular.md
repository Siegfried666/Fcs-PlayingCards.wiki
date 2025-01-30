# Component

Un composant est une brique de l'application qui est un élement de l'application qui contient les styles, le rendu et le comportement et les tests liés.

Dans un exemple d'application de jeu de cartes pokemon, on peut diviser le besoin en 3 composants distincts:
* Un composant Card
* Un composant Search bar
* Un composant Page, qui contiendra les Card et la barre de recherche

# Fichiers d'un component

Composant Angular => Classe Typescript à laquel on ajoute une extension app.component qui prend différents paramètres en entrée.
Le premier paramètre est le nom de la balise  qu'on pourra utiliser dans notre HTML

## exemple

```
app-root (nom de la balise)
```

Dans le fichier HTML on fait appel au nom de la balise comme suit:

```
<app-root></app-root>
```

Si on veut juste utiliser un seul fichier Typescript, on peut mettre le rendu HTML et le style CSS dans le TS.

## Cas d'un fichier qui contient TOUT

app.component.ts
```
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: '<h1>Hello World</h1>',
  standalone: false,
  styles: [
  `h1{
      background-color: black;
      color: white;
    }`
  ]
})
export class AppComponent {
}

```

Mais l'interêt de Angular est de pouvoir séparer les différents types de codes dans 3 fichiers distincts.

## Cas de 3 fichiers séparés

app.component.ts
```
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  standalone: false,
  styleUrls: ['./app.component.css']
})
export class AppComponent {
}

```
app.component.html
```
<h1>Hello World</h1>
```
app.component.css
```
h1{
    background-color: black;
    color: white;
}
```
# Création d'un component

Pour générer un composant on a 2 possibilités:

* En ligne de commande dans le terminal (CTRL + ù) taper:
```
ng generate component [NOM_COMPONENT]
```

* En en abrégé:

```
ng g c [NOM_COMPONENT]
```

La génération va créer un dossier à l'interieur du dossier app avec le même nom que [NOM_COMPONENT]

## Exemple

* Génération d'un sous-dossier de app appelé 'components' avec un component appelé 'playing-card' qui contient 4 fichers (ts, html, css, spec)
```
ng g c components/playing-card
```

Si on ne souhaite pas générer un fichier de test (extension .spec) on ajoute à la fin de la commande --skip-tests :
```
ng g c components/playing-card --skip-tests
```

## Utiliser le nouveau composant Playing-Card

A la place du 'Hello World' déclaré dans le rendu HTML de app.component, on va l'utiliser depuis le nouveau composant 'Playing-Card'

playing-card.component.html
```
<h1>Hello World</h1>
```

playing-card.component.css
```
h1{
    background-color: black;
    color: white;
}
```

playing-card.component.ts
```
import { Component } from '@angular/core';

@Component({
  selector: 'app-playing-card',
  templateUrl: './playing-card.component.html',
  styleUrls: ['./playing-card.component.css'],
  standalone: true
})
export class PlayingCardComponent {

}

```

app.module.ts
```
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { PlayingCardComponent } from './components/playing-card/playing-card.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    PlayingCardComponent
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

```
