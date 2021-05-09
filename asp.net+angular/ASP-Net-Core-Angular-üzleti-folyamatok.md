## Üzleti folyamatok tervezése
A [feladat definiálás](ASP-Net-Core-Angular-Feladat-definíció)a részben meghatározásra kerültek a funckiók, amiket az alkalmazásnak meg kell valósítania. A tervezéshez *interface*-eket fogok használni. Az *interface*-eket a *pizzeria.data* projektben hozom létre, az *interfaces* könyvtáron belül erre a célra létrehozott *models* és *operations* mappákban.

A funkciók között az első volt a jogosultsági rendszer, amelynek a tervezése [ebben](ASP-Net-Core-Angular-Jogosultsag) a dokumentumban található.

---
### Étlap
A következő pont: *"Meg kell valósítani az étlap rögzítését, módosítását, és az árak idősoros nyilvántartását."* Érdemes először tisztázni, mit jelent az *idősoros* kifejezés: az egyes időszokokban (dátumtól-dátumig) érvényes árak nyilvántartását.

Az étlap rögzítéséhez szükség lesz arra, hogy az egyes pizzákról milyen információkat szeretnék tárolni, ehhez az első *interface*-t a *pizzeria.data* projektben hozom létre:
```cs
using System;
using System.Collections.Generic;

namespace pizzeria.data.interfaces.models
{
    public interface IPizza
    {
        int Id { get; set; }
        string Name { get; set; }
        string Description { get; set; }
        List<byte[]> Pictures { get; set; }
        List<IPizzaTag> Tags { get; set; }
        decimal Price(DateTime date);
    }
} }
}
```
Az *IPizzaTag* definicója hiányzik, pótoljuk:
```cs
namespace pizzeria.data.interfaces.models
{
    public interface IPizzaTag
    {
        int Id { get; set; }
        string Name { get; set; }
    }
}
```

Mindkét modellosztályban tettem egy-egy id mezőt, amit - ha szépen akarom csinálni akkor - ki kéne emelni egy újabb *interface*-be, így a kódok a következőképpen alakulnak:
```cs
namespace pizzeria.data.interfaces.models
{
    public interface IEntity
    {
        int Id { get; set; }
    }
}
```
```cs
using System;
using System.Collections.Generic;

namespace pizzeria.data.interfaces.models
{
    public interface IPizza: IEntity
    {
        string Name { get; set; }
        string Description { get; set; }
        List<byte[]> Pictures { get; set; }
        List<IPizzaTag> Tags { get; set; }
        decimal Price(DateTime date);
    }
}
```
```cs
namespace pizzeria.data.interfaces.models
{
    public interface IPizzaTag: IEntity
    {
        string Name { get; set; }
    }
}
```
Jöhetnek a [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) műveletek, ehhez az ún. [repository pattern](https://medium.com/@pererikbergman/repository-design-pattern-e28c0f3e4a30) tervezési mintát használom. Első lépésként létre kell hozni a generikus repositry interface-ét:
```cs
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq.Expressions;

namespace pizzeria.data.interfaces
{
    public interface IGenericRepository<T> where T: class
    {
        List<T> GetAll();
        T GetById(int id);
        List<T> Search(Expression<Func<T, bool>> predicate);
        
        T Add(T entity);        
        T AddRange(IEnumerable<T> entities);
        
        T Update(T entity);
        
        T Remove(T entity);
        T RemoveRange(T entities);
    }
}
```

A pizzákra vonatkozó konkrétabb repository:
```cs
using pizzeria.data.interfaces.models;
using System;
using System.Collections.Generic;

namespace pizzeria.data.interfaces.operations
{
    interface IPizzaRepositry: IGenericRepository<IPizza>
    {
        List<IPizza> GetByTags(IEnumerable<IPizzaTag> tags);
        IPizza UpdatePrice(int pizzaId, DateTime fromDate, decimal newPrice);
        IPizza RemoveLastPrice(int pizzaId);
        List<IPizzaPrice> GetPrices(int pizzaId);
    }
}
```
Látszik, hogy az általános CRUD műveleteken kívül szükség lesz az árakkal kapcsolatos metódusokra is. Az idősoros árak lekérdezésénél ráadásul "bejött" egy új modell:
```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace pizzeria.data.interfaces.models
{
    public interface IPizzaPrice: IEntity
    {
        IPizza Pizza { get; set; }
        DateTime FromDate { get; set; }
        DateTime? ToDate { get; set; }
        decimal Price { get; set; }
    }
}
```
---
### Rendelések
Kezjük itt is modellekkel. A megrendelésben a ki, mit, mikor rendelt információkat szeretném tudni:
```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace pizzeria.data.interfaces.models
{
    public interface IOrder: IEntity
    {        
        ICustomer Customer { get; set; }
        DateTime OrderTimeStamp { get; set; }
        DateTime? CookingStartTimeStamp { get; set; }
        DateTime? DeliveringTimeStamp { get; set; }
        DateTime? DeliveredTimeStamp { get; set; }
        Dictionary<IPizza, int> Pizzas { get; set; }
        string CustomerComment { get; set; }
        IAddress Address { get; set; }
    }
}
```
Minjdárt az első jellemző olyan, aminek a definiálása még nem történt meg. Ráadásul az ügyfél, mint entitás még a jogosultsági rendszerhez is kapcsolódik, ezért a több jellemző:
```cs
using System.Collections.Generic;

namespace pizzeria.data.interfaces.models
{
    public interface ICustomer: IEntity
    {
        string Name { get; set; }
        string Email { get; set; }
        string PasswordHash { get; set; }
        string Phone { get; set; }
        IAddress PrimaryAddress { get; set; }
        List<IAddress> Addresses { get; set; }
        List<IOrder> PreviousOrders { get; set; }
    }
}
```
Mindkét korábbi osztályban szerepel a cím:
```cs
namespace pizzeria.data.interfaces.models
{
    public interface IAddress: IEntity
    {
        string City { get; set; }
        string StreetAndHouseNumber { get; set; }
        string FloorAndDoor { get; set; }
        string Comment { get; set; }
    }
}
```
Nézzük a múveleteket, a CRUD műveletek kívül itt még az időpontok frissítését végző metódusokat is definiálni kell:
```cs
using pizzeria.data.interfaces.models;
using System.Collections.Generic;

namespace pizzeria.data.interfaces.operations
{
    public interface IOrderRepository: IGenericRepository<IOrder>
    {
        List<IOrder> OrdersToBeCooked();
        void StartCooking(IOrder order);
        void StartOfDelivery(IOrder order);
        void Delivered(IOrder order);
    }
}
```
---
Egy gyors ellenőrzés után úgy tűnik, a definiált műveletek segítségével meg lehet oldani az ügyfél által definiált funkciókat.

[Következő - Jogosultsági rendszer kialakítása](ASP-Net-Core-Angular-jogosultsági-rendszer)