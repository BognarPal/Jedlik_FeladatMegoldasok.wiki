## *package.json* tartalma
A fájl tartalma:
```json
{
  "name": "e-munkalap",
  "version": "0.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "test": "ng test",
    "lint": "ng lint",
    "e2e": "ng e2e"
  },
  "private": true,
  "dependencies": {
    "@angular/animations": "~10.0.5",
    "@angular/common": "~10.0.5",
    "@angular/compiler": "~10.0.5",
    "@angular/core": "~10.0.5",
    "@angular/forms": "~10.0.5",
    "@angular/platform-browser": "~10.0.5",
    "@angular/platform-browser-dynamic": "~10.0.5",
    "@angular/router": "~10.0.5",
    "rxjs": "~6.5.5",
    "tslib": "^2.0.0",
    "zone.js": "~0.10.3"
  },
  "devDependencies": {
    "@angular-devkit/build-angular": "~0.1000.4",
    "@angular/cli": "~10.0.4",
    "@angular/compiler-cli": "~10.0.5",
    "@types/node": "^12.11.1",
    "@types/jasmine": "~3.5.0",
    "@types/jasminewd2": "~2.0.3",
    "codelyzer": "^6.0.0",
    "jasmine-core": "~3.5.0",
    "jasmine-spec-reporter": "~5.0.0",
    "karma": "~5.0.0",
    "karma-chrome-launcher": "~3.1.0",
    "karma-coverage-istanbul-reporter": "~3.0.2",
    "karma-jasmine": "~3.3.0",
    "karma-jasmine-html-reporter": "^1.5.0",
    "protractor": "~7.0.0",
    "ts-node": "~8.3.0",
    "tslint": "~6.1.0",
    "typescript": "~3.9.5"
  }
}
```
Az első két sor az alkalmazás neve és verziószáma. 

Két további nagyobb rész: *dependencies* és *devDependencies*. Mindkettőben npm csomagok vannak felsorolva a verziószámikkal együtt. A leírás készítésének időpontjában az Angular csomagok 10.0.5-ös verziója került telepítésre új alkalmazás létrehozásakor.

A két rész közül az első (*dependencies*) az alkalmazáshoz szükséges csomagok, ezek (és a függőségeik) a *webpack* által összecsomagolásra kerülnek a *vendor.js* állományba, hogy a kliens oldalon a böngésző futtatni tudja a szükséges függvényeket.

A második részben (*devDependencies*) a fejlesztéshez, fordításhoz, teszteléshez szükséges csomagok található. Ezek végén nem kerülnek bele az alkalmazásba, leginkább annak előállításához szükségesek.

A két részben szereplő csomagok (és azok függőségei) az alkalmazás létrehozása során a  ***node_modules*** könyvtárba kerültek letöltésre. Ez a könyvtár NEM RÉSZE az alkalmazásnak, tartalma bármikor letölthető az Internetről a *package.json* állományban szereplő információk alapján.

***
[Vissza](Angular-új-alkalmazás) az új alkalmazás létrehozásához