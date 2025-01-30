# Composant Angular

## Objectif

Il s'agit du coeur d'une appliation Angular. Il se compose de 3 parties:

* La classe Typescript
* le template HTML
* le CSS

## Exemple

_**app.component.ts**_

```
import {Component} from '@angular/core';

@Component({
  selector: 'app-root',
  template: `
    Hello
  `,
  styles: `
    :host {
      color: blue;
    }
  `,
})
export class AppComponent {}
```

# Interpolation

## Objectif

Comment mettre à jour un composant en utilisant l'interpolation.

## Syntaxe

```
export class AppComponent {
  city = 'San Francisco';
}
```

## Exemple

```
import {Component} from '@angular/core';

@Component({
  selector: 'app-root',
 template: `Hello {{ city }}`,
})
export class AppComponent {

  city = 'San Francisco';
}

```

# Réferencer un composant

## Objectif

Utiliser un composant dans une application à l'aide de son **_selector._**

## Syntaxe

```
template: `<app-user />`,
imports: [UserComponent]
```

## Exemple

```
import {Component} from '@angular/core';

@Component({
  selector: 'app-user',
  template: `
    Username: {{ username }}
  `,
})
export class UserComponent {
  username = 'youngTech';
}

@Component({
  selector: 'app-root',
  template: `<app-user />`,
imports: [UserComponent]
})
export class AppComponent {}
```

# Condition

## Objectif

Décider ce qu'on veut afficher et ce qu'on veut cacher.

## Syntaxe

```
@if([Condition]){}
```

## Exemple

```
@Component({
  selector: 'app-root',
  template: `
  @if(isServerRunning){
    <span>Server is running</span>
  }
  @else{
    <span>Server is not running</span>
  }
 `,
})

export class AppComponent{
  isServerRunning = true;
}

```

# Loop

## Objectif

Boucler sur un tableau de noms par exemple, sans avoir à répérer le code plusieurs fois.

## Syntaxe

```
@for(xx of [variableName]; track xx.[somewhat]){}
```

## Exemple

```
@Component({
  selector: 'app-root',
  template: `
  @for(os of operatingSystems; track os.id){
    <span>{{ os.name }}</span><br>
  }
 `,
})

export class AppComponent{
  operatingSystems = [{id: 'win', name: 'Windows'},{id: 'linux', name: 'Linux'}, {id: 'osx', name:'MacOS'}];
}

```

# Property Binding

## Objectif

Permet de setter dynamiquement un champs dans une vue et le partager entre composants

## Syntaxe

```
<img alt="photo" [src]="imageURL">
```

## Exemple

``` 
@Component({
  selector: 'app-root',
  styleUrls: ['app.component.css'],
  template: `
    <div [contentEditable]="isEditable"></div>
  `,
})

export class AppComponent {
  isEditable = true;
}
```

# Event handling

## Objectif

Action utilisateur => bouton pressé, formulaire envoyé etc. Comment ajouter un évènement ? avec des parenthèses ()

## Syntaxe

```
@Component({
    ...
    template: `<button (click)="greet()">`
})
class AppComponent {
    greet() {
        console.log('Hello, there 👋');
    }
}
```

## Exemple

```
@Component({
    ...
    template: `<button (click)="greet()">`
})
class AppComponent {
    greet() {
        console.log('Hello, there 👋');
    }
}
```

# Communication entre composants @Input (De Parent à enfant(s))

## Objectif

Envoyer des données dans un composant ou d'un composant parent vers un composant enfant avec @Input

## Syntaxe

```
class UserComponent {
  @Input() occupation = '';
}
```

## Exemple

**_user.component.ts_**

```
import {Component, Input} from '@angular/core';

@Component({
  selector: 'app-user',
  template: 
 `
   <p>The user's name is {{name}}</p>
   <p>The user's occupation is {{occupation}}</p>
 `
  ,
})
export class UserComponent {
  @Input() occupation = '';
}

```

**_app.component.ts_**

```
import {Component} from '@angular/core';
import {UserComponent} from './user.component';

@Component({
  selector: 'app-root',
  template: `
     <app-user occupation="Angular Developer" name="Simran"></app-user>
  `,
  imports: [UserComponent],
})
export class AppComponent {}
```

# Communication entre component @Ouput (D'enfant à Parent)

## Objectif

Envoyer des données depuis un enfant vers un parent avec @Output décorator et EventEmmitter.

## Syntaxe

```
@Component({...})
class ChildComponent {
    @Output() incrementCountEvent = new EventEmitter<number>();
}
```

## Exemple

_**child.component.ts**_

```
@Component({...})
class ChildComponent {
    @Output() incrementCountEvent = new EventEmitter<number>();

//Le trigger qui appel l'emiter:
 onClick() {
        this.count++;
        this.incrementCountEvent.emit(this.count);
    }
}
```

# Vues différées

## Objectif

Pour certaines raisons dans une application, vous n'avez pas besoin de tout charger en même temps lorsque la page se charge. Pour cela, il existe plusieurs façon de gérer ces cas.

* @defer (on viewport)
* @placeholder
* @loading (minimum 2s)

### @defer {}

Permet de charger un composant plus lourd plus tard dans la vue, ou de différer des affichages. 
Option (on viewport) appliquera le @loading une fois dans le viewport => interressant par exemple quand on a beaucoup de paragraphes et qu'on scroll vers le bas, dans ce cas, le @loading ne se fera que lorsqu'on aura scrollé tout en bas.

### Syntaxe

```
@defer {
  <comments />
}
```

### @placeholder {}

Permet d'afficher autre chose avant le @defer

### Syntaxe

```
@placeholder {
<p>Future comments</p>
}
```

### @loading {}

Permet d'afficher pendant le chargement quelque chose. option de préciser la durée @loading (minimum 2s)

### Syntaxe

```
@loading {
  <p>Loading comments...</p>
}
```

# Images optimisées

## Objectif

Minimiser l'impact du chargement des images dans une page web à l'aide de NgOptimizedImage

## Syntaxe

```
import { NgOptimizedImage } from '@angular/common';
@Component({
  imports: [NgOptimizedImage],
  ...
})
```

## src => ngSrc

### Rappel

Static => src|ngSrc
Dynamic => [src]|[ngSrc]

## Exemple

```
import { NgOptimizedImage } from '@angular/common';
@Component({
  template: `
    ...
    <li>
      Static Image:
      <img ngSrc="/assets/logo.svg" alt="Angular logo" width="32" height="32" />
    </li>
    <li>
      Dynamic Image:
      <img [ngSrc]="logoUrl" [alt]="logoAlt" width="32" height="32" />
    </li>
    ...
  `,
  imports: [NgOptimizedImage],
})
```

## width/height OU fill

### Rappel

Pour éviter qu'une ngOptimizedImage ne déborde, il faut préciser la longueur (width) et la largeur (height)
On peut aussi contourner ce problème en précisant que l'image doit remplir le conteneur par fill => le parent doit est en position relative, fixed ou absolute.

## Exemple

```
<div class="image-container"> //Container div has 'position: "relative"'
  <img ngSrc="www.example.com/image.png" fill />
</div>
```

## Image loader

### Rappel

Fournit une URL pour une image.

## Exemple

```
<img ngSrc="image.png" height="600" width="800" />

providers: [
  provideImgixLoader('https://my.base.url/'),
]
```

# Routing

## Objectif

Quand il y a plusieurs pages, comme souvent c'est le cas, le routing vient à la rescousse pour les performances d'un site.

## Syntaxe

```
import {Routes} from '@angular/router';
export const routes: Routes = [];
```

## Exemple

_**app.routes.ts**_

```
import {Routes} from '@angular/router';
export const routes: Routes = [];
```

_**app.config**_

```
import {ApplicationConfig} from '@angular/core';
import {provideRouter} from '@angular/router';
import {routes} from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes)],
};
```

Ajouter RouterOutlet dans app.component.ts pour utiliser le Routeur:

**_app.component.ts_**

```
import {RouterOutlet} from '@angular/router';
@Component({
  ...
  template: `
    <nav>
      <a href="/">Home</a>
      |
      <a href="/user">User</a>
    </nav>
    <router-outlet />
  `,
  imports: [RouterOutlet],
})
export class AppComponent {}
```

# Definir une route

## Objectif

Dans une application Angular, il y a 2 pages à définir:
* Home page
* User page

## Syntaxe

```
import {Routes} from '@angular/router';
import {HomeComponent} from './home/home.component';
export const routes: Routes = [
  {
    path: '',
    component: HomeComponent,
  },
];
```

Pour les router, il faut ajouter le chemin relatif dans app.routes.ts depuis l'import et les ajouter dans le tableau de routes et en les important:

_**app.routes.ts**_

```
import {Routes} from '@angular/router';
import {HomeComponent} from './home/home.component';
import {UserComponent} from './user/user.component';

export const routes: Routes = [
  {
   path: '',
    title: 'App Home Page',
    component: HomeComponent,
  },
  {
    path: 'user',
    component: UserComponent,
  }
];
```

_**home.component.ts**_

import {Component} from '@angular/core';

@Component({
  selector: 'app-home',
  template: `
    <div>Home Page</div>
  `,
})
export class HomeComponent {}

_**user.component.ts**_

```
import {Component} from '@angular/core';
@Component({
  selector: 'app-user',
  template: `
    <div>User Page</div>
  `,
})
export class UserComponent {}
```

# Lier une route avec RouterLink

## Objectif

Pour des questions de performances, lors du téléchargement des pages du serveur vers le client, ou lors d'un refresh, il convient d'utiliser cette méthode RouterLink.
ça empêche aussi les latences, les "blinking" de page, la page est immédiatement chargée.

## Syntaxe

```
import { RouterLink, RouterOutlet } from '@angular/router';

@Component({
  imports: [RouterLink, RouterOutlet],
})
```

## Exemple

_Remplacer les attributs href pour routerLink_

```
import { RouterLink, RouterOutlet } from '@angular/router';
@Component({
  ...
  template: `
    ...
    <a routerLink="/">Home</a>
    <a routerLink="/user">User</a>
    ...
  `,
  imports: [RouterLink, RouterOutlet],
})
```

# Formulaires

## Objectif

Les formulaires, inutile de revenir sur le besoin... Dans Angular il en existe 2:
* template-driven forms
* reactive forms

## Template-driver forms

**_FormsModule_**: Permet de rendre disponible le data binding dans un formulaire. A importer et à indiquer dans le tableau des imports.
directive ngModel: Permet de binder les valeurs dans un input de formulaire à une propriété d'une classe.

## Exemple

_**user.component.ts**_

```
import {Component} from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-user',
  template: `
    <p>Username: {{ username }}</p>
    <p>{{ username }}'s favorite framework: {{ favoriteFramework }}</p>
<label for="framework">
  Favorite Framework:
  <input id="framework" type="text" [(ngModel)]="favoriteFramework" />
</label>
  `,
  imports: [FormsModule],
})
export class UserComponent {
  username = 'youngTech';
  favoriteFramework = '';
}
```

## Accéder aux valeurs des controles dans un formulaire

### Rappel

Accéder aux données des controles d'un formulaire (inputs) en utilisant l'interpolation {{}}.

**_Voir exemple au dessus avec l'input 'favoriteFramework'._**

### Récupérer la valeur d'un input avec le mot clé 'this' dans une fonction:

```
@Component({
  selector: 'app-user',
  template: `

    <button (click)="showFramework()">Show Framework</button>
  `,

})
export class UserComponent {
  favoriteFramework = '';
  ...
  showFramework() {
    alert(this.favoriteFramework);
  }
}
```

## Reactive forms

### Rappel

Si on souhaite gérer ses formulaire depuis le code plutôt que dans un template, on centralise le tout avec ReactiveFormsModule (@angular/forms).

* _**ReactiveFormsModule**_: Permet d'importer le module de reactive forms
* _**FormControl**_: Classe qui permet de représenter les controles (inputs)
* _**FormGroup**_: Classe qui permet de grouper les controles dans un objet.

## Exemple

_**app.component.ts**_

```
import {Component} from '@angular/core';
import {ReactiveFormsModule, FormControl, FormGroup } from '@angular/forms';

@Component({
  selector: 'app-root',
  template: `
    <form>
      <label>
        Name
        <input type="text" formControlName="name" />
      </label>
      <label>
        Email
        <input type="email" formControlName="email" />
      </label>
      <button type="submit">Submit</button>
    </form>
  `,
  imports: [ReactiveFormsModule],
})

export class AppComponent {

  profileForm = new FormGroup({
    name: new FormControl(''),
    email: new FormControl(''),
  });
}
```

# Validation d'un formulaire

## Objectif

Valider les inputs d'un formulaire pour s'assurer que les données rentrées par l'utilisateur sont correctes avec l'import de Validators.

## Exemple

**_app.component.ts_**

```
import {Component} from '@angular/core';
import {FormGroup, FormControl} from '@angular/forms';
import {ReactiveFormsModule, Validators} from '@angular/forms';

@Component({
  selector: 'app-root',
  template: `
    <form [formGroup]="profileForm">
      <input type="text" formControlName="name" name="name" />
      <input type="email" formControlName="email" name="email" />
      <button type="submit" [disabled]="!profileForm.valid">Submit</button>
    </form>
  `,
  imports: [ReactiveFormsModule],
})
export class AppComponent {
  profileForm = new FormGroup({
    name: new FormControl('', Validators.required),
    email: new FormControl('', [Validators.required, Validators.email]),
  });
}
```

# Dependancy Injection DI

## Objectif

Créer des services injectables avec @Injectable. DI (Dependancy Injection) c'est le sujet ici. ça permet de fournir des ressources injectables tels que des services à l'aide du décorateur @Injectable.

## Syntaxe

Il faut ajouter le décorateur @Injectable et préciser le scope depuis lequel il s'applique avec providedIn. UserService devient disponible pour toute l'application du coup !

```
@Injectable({
    providedIn: 'root'
})
class UserService {
    // methods to retrieve and return data
}
```

## Exemple

_**car.service.ts**_

```
import {Injectable} from '@angular/core';

@Injectable({
  providedIn:'root'
})
  
export class CarService {
  cars = ['Sunflower GT', 'Flexus Sport', 'Sprout Mach One'];

  getCars(): string[] {
    return this.cars;
  }

  getCar(id: number) {
    return this.cars[id];
  }
}
```

_**app.component.ts**_

```
import {Component, inject} from '@angular/core';
import {CarService} from './car.service';

@Component({
  selector: 'app-root',
  template: '<p> {{ carService.getCars() }} </p>',
})
export class AppComponent {
  carService = inject(CarService);
}
```

# Constructor-based DI

## Objectif

Un autre pattern est disponible pour la DI. Constructor-Based. On précise la ressource dans les paramètres du contructeur d'une classe d'un composant et hop ! les ressources ainsi injectées sont disponibles dans le composant... magique !

## Syntaxe

```
@Component({...})
class PetCarDashboardComponent {
    constructor(private petCareService: PetCareService) {
        ...
    }
}
```

## Exemple

Appel de la fonction getCars() qui renvoi un tableau de string[] dans app.component.ts à l'aide de carService DI dans le contructeur

_**car.service.ts**_

```
import {Injectable} from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class CarService {
  cars = ['Sunflower GT', 'Flexus Sport', 'Sprout Mach One'];

  getCars(): string[] {
    return this.cars;
  }

  getCar(id: number) {
    return this.cars[id];
  }
}
```

_**app.component.ts**_

```
import {Component} from '@angular/core';
import {CarService} from './car.service';

@Component({
  selector: 'app-root',
  template: `
    <p>Car Listing: {{ display }}</p>
  `,
})
export class AppComponent {
  display = '';

  constructor(private carService: CarService) {

    this.display = this.carService.getCars().join(' ⭐️ ');
  }
}
```

# Les Pipes

## Objectif

Fonctions qui transforment les données dans un template. Angular en a des pré fabriquées mais on peut aussi en faire soi-même !
https://angular.dev/guide/templates/pipes

## Syntaxe

Ici on utilise un pipe qui permet de transformer une chaine de charactères minuscules en majuscules avec UpperCasePipe (on utilise uppercase dans le template pour l'appliquer):

```
import {UpperCasePipe} from '@angular/common';
@Component({
    ...
    template: `{{ loudMessage | uppercase }}`,
    imports: [UpperCasePipe],
})
class AppComponent {
    loudMessage = 'we think you are doing great!'
}
```

## Exemple

Même principe mais avec le pipe LowerCase.

_**app.component.ts**_

```
import {Component} from '@angular/core';
import {LowerCasePipe} from '@angular/common';

@Component({
  selector: 'app-root',
  template: `
    {{ username | lowercase }}
  `,
  imports: [LowerCasePipe],
})
export class AppComponent {
  username = 'yOunGTECh';
}
```

# Formatter les données avec les pipes

## Objectif

On peut configuer les Pipes en leurs mettant des options comme suit.

## Syntaxe

On veut par exemple formatter une date avec le pipe DatePipe sous une forme précise:

```
template: `{{ date | date:'medium' }}`;
```

## Exemple

Formattage d'un nombre avec DecimalPipe (ici le format est 3.2-2: {minIntegerDigits}.{minFractionDigits}-{maxFractionDigits})

_**app.component.ts**_

```
import {Component} from '@angular/core';
import {DecimalPipe, DatePipe, CurrencyPipe} from '@angular/common';

@Component({
  selector: 'app-root',
  template: `
    <ul>
      <li>Number with "decimal" {{ num | number:"3.2-2" }}</li>
      <li>Date with "date" {{ birthday | date: 'medium' }}</li>
      <li>Currency with "currency" {{ cost | currency }}</li>
    </ul>
  `,
  imports: [DecimalPipe, DatePipe, CurrencyPipe],
})
export class AppComponent {
  num = 103.1234;
  birthday = new Date(2023, 3, 2);
  cost = 4560.34;
}
```

# Custom Pipe

## Objectif

Créer des Pipes personnalisés pour transformer ses données à sa sauce à l'aide du décorateur @Pipe.

## Syntaxe

```
import {Pipe, PipeTransform} from '@angular/core';
@Pipe({
  name: 'star',
})
export class StarPipe implements PipeTransform {
  transform(value: string): string {
    return `⭐️ ${value} ⭐️`;
  }
}
```

## Exemple

Créer un ReversePip qui inverse les charactères dans une chaine.

_**reverse.pipe.ts**_

```
import {Pipe, PipeTransform} from '@angular/core';

export class ReversePipe implements PipeTransform {
  transform(value: string): string {
    let reverse = '';

    for(let i = value.length -1; i >= 0; i--){
      reverse += value[i];
    }
    
    return reverse;
  }
}
```

_**app.component.ts**_

```
import {Component} from '@angular/core';
import {ReversePipe} from './reverse.pipe';

@Component({
  selector: 'app-root',
  template: `
    Reverse Machine: {{ word | reverse }}
  `,
  imports: [ReversePipe]
})
export class AppComponent {
  word = 'You are a champion';
}
```

_**reverse.pipe.ts**_

```
import {PipeTransform, Component} from '@angular/core';
@Component({
   selector: 'app-reverse',
    standalone: true,
})
  
export class ReversePipe implements PipeTransform {
  transform(value: string): string {
    let reverse = '';

    for(let i = value.length -1; i >= 0; i--){
      reverse += value[i];
    }
    
    return reverse;
  }
}
```