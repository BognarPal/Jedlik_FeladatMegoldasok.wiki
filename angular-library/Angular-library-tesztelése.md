## Angular library tesztelése
A [korábban létrehozott](Angular-library-létrehozása) library tesztelésének lépései
***
Az új modul importálása a teszt alkalmazásba.  
testapp/src/app/app.module.ts
```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { BPModalModule } from 'projects/bp-modal/src/public-api';

import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    BPModalModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
Futtatás:
```
ng serve testapp
```
***
[Vissza a kezdő oldalra](../Home)
***