## A feladat
A dokumentáció további lépéseinek bemutatása egy minta projekten keresztül fog történni.
Ehhez először a feladatot kell meghatározni. 

**A feladat egy csak kiszállítással foglalkozó pizzéria rendelési rendszerének elkészítése.**

A "megrendelő" igényei:
- rugalmasan lehessen a kínálatot módosítani (rendelhető pizzák, árak)
- a pizzákról legyen:
   - egy rövid leírás
   - fénykép(ek)
   - lehetőség jelölni, hogy milyen érzékenységű vásárlók fogyaszthatják
- a megrendelés után kapjanak üzenetet a megrendelésről
- egy későbbi verzióban esetleg a kiszállítást is szeretnék nyomon követni.

Vegyük sorba, hogy milyen funkciókat kell a fentiek alapján (az első körben) megvalósítani:
- Szükség van valamilyen jogosultsági rendszerre. 
   - El kell különíteni a pizzéria dolgozóit akik:
      - módosíthatják az étlapot, és az árakat
      - látják a beérkezett megrendeléseket
      - rögzíthetik, hogy mely megrendelések teljesültek
   - Minden ügyfelet regisztrálni kell, akik:
      - rendelést tudnak leadni
      - láthatják a korábbi rendeléseiket
- Meg kell valósítani az étlap rögzítését, módosítását, és az árak idősoros nyilvántartását 
- Szükség lesz "tag"-ekre, amelyet az étlapon szereplő pizzákhoz lehet rendelni. pl.: laktóz érzékenyeknek, csípős, stb...
- Meg kell valósítani a rendelések leadását
- Meg kell valósítani a korábbi rendelések listázást
- A pizzériában ki kell alakítani valamilyen rendszert, ami 
   - jelez, ha új megrendelés érkezik
   - meg lehet jelölni, hogy egy rendelés készítését elkezdték
   - jelölni lehet, hogy egy rendelés elkészült
- A későbbiek folyamán elképzelhető, hogy mobil alkalmazást is kell fejleszteni

A fentiek figyelembe vételével ki kellene alakítani az alkalmazás felépítését, rétegeit. Szükség lesz:
- adatbázisra
- adatelérési rétegre (pl.: Entity Framework)
- az üzleti logikát megvalósító rétegre
- back-end-re, ami a kezeli a beérkező kéréseket (Rest API)
- megjelenítési rétegre, ami lehet
   - weboldal
   - mobil alkalmazás
   - a pizzériában esetleg egy vastag kliens (pl.: WPF) alkalmazás

A fentiekhez - szerintem - az alábbi projekteket kellene létrehozni a *solution*ben:
- **pizzeria.data**: ez a projekt felelne az adatelérésért
- **pizzeria.service**: ebben a rétegben definiálnánk az üzleti logikát
- **pizzeria.website**: ez a projekt felelne a webes megjelenésért (Rest API & Angular)

![Project létrehozása](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/PizzeriaCreateSolution.gif "Project létrehozása")

Néhány további művelet a következő lépés előtt:
- Angular kliens frissítése. ([Részletek](ASP-Net-Core-Angular-Feladat-definíció))
- Az időjárás előrejelzés minta törlése a *pizzeria.website* projektból. ([Részletek](ASP-Net-Core-Angular-Feladat-definíció))
- A *pizzeria.data* projektből a *Class1.cs* fájl törlése
- A *pizzeria* projektből a *Class1.cs* fájl törlése

[Következő - Projekt első indítása](ASP-Net-Core-Angular-projekt-első-indítás)