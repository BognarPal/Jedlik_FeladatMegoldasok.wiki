## Angular kliens első (alap) beállításai
Mielőtt a kliensről az első kérést indítanánk a back-end felé szükség van néhány újabb modulra, amit az Andular kliens a létrehozás során nem importál.

---
### <u>app.module.ts kiegészítése</u>
Ehhez a *ClientApp/src/app/app.module.ts* állományt kell megnyitni:

```ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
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

A back-enddel történő kommunikációhoz importálni kell a *HttpClientModule* modult, és ha már ezt a fájlt szerkesztjük, akkor érdemes importálni a *FormsModule* modult is. 

Az importálások után az *app.module.ts* tartalma:

```ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule } from '@angular/common/http';
import { FormsModule } from '@angular/forms';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule,
    FormsModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

---
### <u>Bootstrap hozzáadása</u>
Érdemes még a *Bootstrap*-et is hozzáadni a klienshez. ([Részletek](/angular/Angular-csomagkezelés.md))