## Angular library build-elése, és publikálása
Ha libraryt az npmjs.com-ra kell publikálni, akkor érdemes egyedi nevet adni neki  
testapp/src/package.json
```
{
  "name": "@bognarpal/bp-modal",
  "version": "1.0.0",
  "peerDependencies": {
    "@angular/common": "^9.0.7",
    "@angular/core": "^9.0.7",
    "tslib": "^1.10.0",
    "bootstrap": "^4.4.1"
  }
}
```
Library buildelése és "csomagolása"
```
ng build bpModal --prod
cd dist/bp-modal
npm pack
npm publish --access public
```
***
[Vissza a kezdő oldalra](../Home)
***
