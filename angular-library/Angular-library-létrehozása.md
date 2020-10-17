## Angular library létrehozása
A leírás a bpNgPack projekt létrehozását tartalmazza
***
Projekt létrehozása
```
ng new bpNgPack --createApplication=false
```
Libarary létrehozása
```
cd bpNgPack
ng generate library bpModal
```
Teszt alkalmazás hozzáadása a projekthez
```
ng generate application testapp
```  
***
Szükségem volt a designhoz a Bootstapre, ezért hozzá kellett adni a projekthez.  
bp-modal/src/package.json:
```
{
  "name": "bp-modal",
  "version": "0.0.1",
  "peerDependencies": {
    "@angular/common": "^9.0.7",
    "@angular/core": "^9.0.7",
    "tslib": "^1.10.0"
    "bootstrap": "^4.4.1"
  }
}
```
***
Ahhoz, hogy pl. az *ngIf és *ngFor direktívákat is használni lehssen a bp-modal.module.ts-ben inportálni kell a *BrowserModule*-t:
```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

@NgModule({
  declarations: [
  ],
  imports: [
    BrowserModule
  ],
  exports: []
})
export class BPModalModule { }
```
Ha szervízt is kell exportálni ebből a modulból, akkor a fenti kódban szereplő utolsó sort is módosítani kell:
```
export class BPModalModule {
  static forRoot(): ModuleWithProviders {
    return {
      ngModule: BPModalModule,
      providers: [BPModalService]
    };
  }
 }
```
***
[Vissza a kezdő oldalra](../Home)
***