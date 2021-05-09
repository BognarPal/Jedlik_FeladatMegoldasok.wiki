## Projekt létrehozása
Visual Studio 2019

1. *Create new project*
![Project létrehozása](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/CreateProjectAspNetCoreAngular.gif "Project létrehozása")
2. A leírás készítésekor (2021 május 8) a projektben az Angular kliens-nek a 8-as verzió szerepelt, miközben már elérhető volt az Angular hivatalos [oldalán](https://angular.io/) már elérhető volt a 11-es verzió, és as 12-esnek is már több preview és rc kiadása. 

   A fentiek miatt érdemes a projecttel létrejött Angular klienst cserélni. (pontosabban a régit törölni és létrehozni egy újat.) 
3. Angular kliens cseréjéhez törölni kell a *ClientApp* mappát. Ezt követően projekt mappában parancssorból ki kell adni az *ng new Minta* parancssort. (Természetesen a *Minta* szó helyére a saját project nevét kell behelyettesíteni.)

   A parancs hatására létrejön egy könyvtár a project nevével (a példában ez a *Minta* könyvtár), amit át kell nevezni *ClientApp*-ra, ugyarra a névre, ami korábban törlésre került.
4. A fentiek végrehajtása után a projectet Visual Studioban indítva elindul az alkalmazás, aminek a kiszolgálója az *IIS Express* lesz, back-endje ASP .Net Core, front-endje pedig egy Angular kliens. 
5. Az így létrehozott környezet back-end-je még tartalmaz fölösleges kódot (egy időjárás jelentést szimuláló részt), amit érdemes törölni, mielőtt a saját kódunkat elkezdenénk írni. A törlés előtt azért érdemes egy kicsit átnézni a kódot, mert segíthet megérteni a back-end működését.

   Az alábbi fájlokat kell törölni a projektból:
   - WeatherForecast.cs
   - Controllers/WeatherForecastController.cs
   
   

