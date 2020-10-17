## Csomagok kezelése
Az [alkalmazás létrehozása](Angular-új-alkalmazás) pontban már szerepelt a *package.json* állomány, amely az alkalmazáshoz szükséges csomagokat tartalmazza, és a benne szereplő információk alapján előállítható a *node_modules* könyvtár tartalma.

**FONTOS**, hogy a *node_modules* könyvtár nem része a forráskódnak. A benne szereplő letöltött csomagoknak szinkronban kell lennie a *package.json* fájl tartalmával. A szinkronizálás (vagy akár a teljes letöltést) az alábbi paranccsal lehet végrehajtani:
```
npm install
```
A parancsot abban a könyvtárban kell kiadni, amelyikben a *package.json* fájl található.

### Új csomag hozzáadása
Új csomag hozzáadásra két lehetőséget mutatnék (a példában a *Bootstrap* kerül hozzáadásra) .

Az első: *package.json* állomány szerkesztésével:

![Bootstrap hozzáadása a package.json-höz](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/AddBootsrapToPackageJson.png "Bootstrap hozzáadása a package.json-höz")

A *package.json* módosításával már nincs meg a szinkron a *node_modules* könyvtár tartalmával ezért le kell futtatni az **npm install** utasítást:

![Csomag sikeres hozzáadása](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/AddedAPackage.png "Csomag sikeres hozzáadása")

A másik lehetőség a közvetlenül parancssorból történő telepítés:
```
npm install font-awesome
```
Az eredmény annyiben különbözik az előzőtől, hogy megjelenik melyik csomagot adta hozzá, és annak melyik verzióját:

![font-awesome csomag telepítve](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/AddedFontAwasome.png "font-awesome csomag telepítve")

Fontos megjegyezni, hogy a parancs a csomagnak nemcsak a *node_modules* könyvtárba történő letöltését végezte el, hanem a *package.json* állományba is bejegyezte az új csomagot:

![font-awesome csomag hozzáadva a package.json-jöz](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/AddedFontAwasomeToPackageJson.png "font-awesome csomag hozzáadva a package.json-jöz")

***Megjegyzés:*** A Bootstrap használtához még a stílusállomány importálásra. [Részletesen...](Angular-styles-css)

***
[Következő - Komponensek](Angular-komponensek)