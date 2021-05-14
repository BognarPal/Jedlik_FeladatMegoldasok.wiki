## Jogosultságok kezelése
A jogosultság kezelés alapvetően két részre osztható
- autentikáció: hozzáférhet-e a rendszerhez
- autorizáció: milyen funkciókhoz férhet hozzá a bejelentkezett felhasználó.

---
### Authentikáció
A bejelentkezés során a felhasználótól (legyen az ügyfél, vagy dolgozó) e-mail címet és jelszót kér be a program. A kapott adatokat elküldi a szervernek. Ha felhasználó hozzáférhet a rendszerhez, azaz az authentikáció sikeres volt, akkor generál neki egy ún. tokent. A kliens minden további request header-jében el fogja küldeni ezt a tokent a szervernek, ezzel azonosítva a felhasználót.

Az egyik leggyakrabban használt token a [JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token). Ennek elég nagy az irodalma az Interneten, emiatt nem ezt a típust fogom használni, hanem egy sajátot.

A módszer lényege:
- A sikeres e-mail és jelszó ellenőrzés után a back-end generál egy kellően hosszú véletlen karakterekből álló tokent
- Az így generált tokent eltárolja pl.: adatbázisban, néhány további - a biztonságot szolgáló - adattal együtt. (Pl.: kliens IP címe, generálás időbélyegzője)
- Mivel minden reqest során a kliens elküldi a tokent, ezt a back-end ellenőrzi:
   - létezik-e a token
   - ugyanarról az IP címről jött-e a kérés, mint ahonnan a bejelentkezés
   - érvényes-e még a token, azaz nem járt-e még le 
- Sikeres ellenőrzés esetén módosítja a tokenhez tartozó időbélyegzőt, ezzel biztosítva, hogy ha a kliens folyamatosan kommunikál a szerverrel, akkor a token érvényessége ne járon le.
- A token ellenőrzése után a vezérlés "átkerül" a megfelelő függvényhez, ami a reqest-ben szerepelt. Megtörténik a műveletek végrehajtása (pl.: új rendelés rögzítése)
- Mielőtt a respose visszamenne a klienshez, a back-end még annyit "belenyúl", hogy beleírja a válaszba, hogy a token meddig érvényes, ezzel lehetőség nyílik a kliens oldalon egy számláló megjelenítésére, amiből a felhasználó tudja, hogy mennyi tétlenség után fogja a rendszer automatikusan "kidobni".
- Amennyiben a klienstől *kijelentkezés* kérés érkezik a token törlésre kerül. Ebből következik, hogy egy ezzel a tokennel egy eztán következő kérés már érvenytelen lesz.

---
### Authorizáció
Az ASP .Net Core beépített authorizációs rendszerét fogja a program használni. Ennek során szerepek kerülnek definiálásra:
- **customer**: joga lesz:
   - saját adatait módosítani (név, email cím, telefonszám, címek)
   - új rendelést leadni
   - korábbi rendeléseit megnézni
   - még el nem készült rendelést (!!) módosítani, törölni
- **admin**: joga lesz:
   - étlapra új pizzát felvinni, módosítani, törölni
   - árakat kezelni
   - dolgozók adatait, szerepeit kezelni
- **kitchen**: joga lesz:
   - el nem készült rendeléseket listázni
   - elkészült rendelést a futár felé átadni
- **courier**: joga lesz:
    - rendelés teljesítését rögzíteni


---
### Megvalósítás
A megvalósításról kicsit részletesebb cikk [itt](https://dotnetcorecentral.com/blog/authentication-handler-in-asp-net-core/) olvasható. (A cikk alján van link videóra és forráskódra is.)


Ezt a dokumentumot még a tervezési fázisba sorolnám, ezért a konkrét megoldást egy későbbi cikkben írom le.

[Következő - adatbázis létrehozása](ASP-Net-Core-Angular-adatbázis)

