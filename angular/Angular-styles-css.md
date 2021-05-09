## *styles.css* 

Az állomány - ahogy a kiterjesztése is utal rá -  stílusbeállításokat tartalmaz. Fontos róla tudni, hogy ebben az állományban a teljes alkalmazásra vontkozó beállítások szerepelnek.

Szintén ebben a fájlban érdemes importálni a külső (3rd party) stílusfájlokat, mint pl.: a Bootstrap. (A Bootstrap hozzáadsáról a [csomagok kezelése](Angular-csomagkezelés) részben olvashat részletesen)

A Bootstrap importálása és egy stílusosztály definiálása után így néz ki az állomány:
```css
/* You can add global styles to this file, and also import other style files */
@import '../node_modules/bootstrap/dist/css/bootstrap.min.css';

.cursor-pointer {
    cursor: pointer;
}
```


***
[Vissza](Angular-új-alkalmazás) az új alkalmazás létrehozásához