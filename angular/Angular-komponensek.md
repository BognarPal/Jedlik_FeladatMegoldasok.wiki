## Komponensek

Az Angular alkalmazások egyik alapegysége.
### AppComponent
Az "első" komponens, az alkalmazással együtt létrejön. Maga komponens több fájlból jön létre:
- app.component.ts
- app.component.html
- app.component.css
- app.component.spec.ts

Az app.component.ts fájl tartalma:
```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'minta';
}
```
A kiterjesztése már utal arra, hogy ez egy *Typescript* fájl. A fájl definiál egy *AppComponent* nevű osztályt, aminek jelenleg van egy *title* tagváltozója.

Az, hogy ez az osztály egy komponenst definiál a *[@Component](https://angular.io/api/core/Component)* dekorátor utal. Ezen belül három jellemző került megadásra:
- selector: egy "html tag"-et definiál, amivel az adott komponenst be lehet szúrni egy másik komponensbe. A *AppComponent* esetében ez az *[src/index.html](Angular-index-html)* állományban látható:
- [templateUrl](https://angular.io/api/core/Component#templateurl): Annak a *html* kiterjesztésű fájlnak az elérési útja/neve, ami komponens megjelenítését végző html kódot tartalmazza.
- [styleUrls](https://angular.io/api/core/Component#styleurls): egy tömb, amely azoknak a stílusállományoknak az elérési útját tartalmazza, amelyek a komponens megjelenítéséért felelősek. **Fontos**, hogy itt nem kell felsorolni az *[src/styles.css](Angular-styles-css)* állományt, az abban szereplő stílusbeállítások automatikusan minden komponensre érvényesek. Másik fontos tudnivaló, hogy az itt felsorolt stílusállományokban szerepelő beállítások, csak ezen a komponensen lesznek érvényesek.

A *[@Component](https://angular.io/api/core/Component)* dekorátoron belül más jellemzők is megadhatók, ezek közül kettőt emelnék ki:
- [template](https://angular.io/api/core/Component#template): a *templateurl* alternatívájaként használható. Ennél az opciónál meg lehet adni a komponens megjelenítését végző HTML kódot. Megadható több soros kód is, ebben az esetben a **'** karakter helyett a **`** kerektert kell használni a szöveg elején és végén.
- [styles](https://angular.io/api/core/Component#styles): a *styleUrls* alternatívája, egy string tömbben megadhatók a komponensre vonatkozó stílusbeállítások. Pl.:
```ts
styles: [
  'h1 { font-weight: normal; }',
  'h2 { text-align: center; color: blue; } 
]
```

### Új komponens hozzáadása
Komponenst többféleképpen létre lehet hozni, a legegyszerűbben parancssorból az Angular klienst használva:
```
ng generate component <komponens neve>
```
A parancsot lehet egyszerűsíteni: elég a két paraméter első betűjét kiírni:
```
ng g c <komponens neve>
```
A parancshoz további paraméterek használható, melyet az [Angular dokumentációban](https://angular.io/cli/generate#component) meg lehet nézni

A parancs kiadása után az alábbi szöveget kapjuk:
```
CREATE src/app/teszt/teszt.component.html (20 bytes)
CREATE src/app/teszt/teszt.component.spec.ts (621 bytes)
CREATE src/app/teszt/teszt.component.ts (271 bytes)
CREATE src/app/teszt/teszt.component.css (0 bytes)
UPDATE src/app/app.module.ts (657 bytes)
```
Létrejött négy fájl:
- html állomány
- ts állomány
- css állomány
- spec.ts állomány. Ez az alkalmazás automatikus teszteléséhez szükséges, amennyiben az programhoz készülni fog ilyen.

A négy létrejött állományon kívül az üzenet szerint az *app.module.ts* állomány is módosult:
```ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { TesztComponent } from './teszt/teszt.component';

@NgModule({
  declarations: [
    AppComponent,
    TesztComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

A változás ami az állományban történt az az, hogy az angular "bejegyezte" ebbe az állományba az új komponenst (declaration rész, és a komponens importálása). Ennek hiányában nem lehet az új komponenst használni, megjeleníteni.

### Komponens beágyazása

A most létrehozott *teszt.component.ts* állomány tartalma:
```ts
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-teszt',
  templateUrl: './teszt.component.html',
  styleUrls: ['./teszt.component.css']
})
export class TesztComponent implements OnInit {

  constructor() { }

  ngOnInit(): void {
  }

}
```
Ennek alapján az *app-teszt* "tag"-gel lehet használni/megjeleníteni a komponenst.
Minta:
```html
<app-teszt></app-teszt>
```


[Következő - Direktívák](Angular-directives)


