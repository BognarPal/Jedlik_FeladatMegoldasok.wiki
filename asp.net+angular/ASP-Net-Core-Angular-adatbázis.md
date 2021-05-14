## Adatbázis kialakítása
Ebben a dokumentumban - azon kívül, hogy létrehozom az adatbázist - szeretném megmutatni, hogy miért volt szükség ennyi projekt létrehozására.

Tegyük fel, hogy az ügyfél MySql adatbázist szeretne az alkalmazás mögé tenni. Ebben az esetben dolgozhatunk entity frameworkkel (rövidítve: ef), viszont az ef osztályait kizárólag a *pizzeria.service* projektben fogom használni. Mi a helyzet akkor, ha az ügyfél gondol egyet és pl.: MongoDB-re akar váltani? Az adatmodell nem változik, a funkciók nem változnak, tehát az interface-ekhez nem kell hozzányúlni. Ha a back-end controllerjeit jól írom meg, akkor a controllerek sem változnak, kizárólag a service-t kell módosítani. Röviden ez az oka, hogy érdemes a rétegeket külön választani.

---
### Modell osztályok
A korábban létrehozott interface-eket megvalósító osztályokat első körben szintén a *pizzeria.data* projektben hoztam létre, de később kierült, hogy nem volt jó ötlet. Végül az osztályok a *pizzeria.service* projekbe került a számukra létrehozott *models* nevű mappába.

Ahhoz, hogy a *pizzeria.service* projekt lássa az interface-eket, hozzá kell adni a referenciákhoz a *pizzeria.data* projektet.

Egy hasznos Visual Studio beállítás az interface-ek implementálásához: [StackOverflow](https://stackoverflow.com/questions/17703277/how-can-i-make-implementation-of-an-interface-produce-an-auto-property-instead-o#answer-45230422).

**PizzaTag** osztály:
```cs
using pizzeria.data.interfaces.models;
using System.ComponentModel.DataAnnotations;

namespace pizzeria.service.models
{
    public class PizzaTag : IPizzaTag
    {
        [Key]
        public int Id { get; set ; }
        [StringLength(50)]
        [Required]
        //TODO: Egyediség biztosítása
        public string Name { get;  set; }
    }
}
```
A kód már tartalmaz olyan elemeket, amik a később létrehozandó adatbázishoz tartalmaznak információt (pl.: a név hossza). 

**Pizza** osztály:
```cs
using pizzeria.data.interfaces.models;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;

namespace pizzeria.service.models
{
    public class Pizza: IPizza
    {
        [Key]
        public int Id { get; set; }
        [StringLength(100)]
        [Required]
        //TODO: Egyediség biztosítása
        public string Name { get; set; }
        [StringLength(1500)]
        public string Description { get; set; }
        [NotMapped]
        public List<byte[]> Pictures { get; set; }
        [NotMapped]
        public List<IPizzaTag> Tags { get; set; }
    }
}
```
A fenti két osztékyib kívül egy új osztályra is szükség volt, ami a **PizzaPizzaTag** nevet kapta. Az elnevezés nem túl szerecsés, de nem jutott jobb eszembe:
```cs
using pizzeria.data.interfaces.models;
using System.ComponentModel.DataAnnotations;

namespace pizzeria.service.models
{
    public class PizzaPizzaTag: IEntity
    {
        [Key]
        public int Id { get; set; }
        [Required]
        public Pizza Pizza { get; set; }
        [Required]
        public PizzaTag PizzaTag { get; set; }
    }
}
```
**PizzaPicture**:
```cs
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Text;

namespace pizzeria.service.models
{
    public class PizzaPicture
    {
        [Key]
        public int Id { get; set; }
        [Required]
        public Pizza Pizza { get; set; }
        [Required]
        public byte[] Picture { get; set; }
    }
}
```
**PizzaPrice** osztály:
```cs
using pizzeria.data.interfaces.models;
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace pizzeria.service.models
{
    public class PizzaPrice : IPizzaPrice
    {
        public int Id { get; set; }
        [NotMapped]
        // TODO: Foreign key definiálása
        public IPizza Pizza { get; set; }
        public DateTime FromDate { get; set; }
        public DateTime? ToDate { get; set; }
        public decimal Price { get; set; }
    }
}
```

**Role** osztály:
```cs
using pizzeria.data.interfaces.models;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Text;

namespace pizzeria.data.models
{
    public class Role : IRole
    {
        [Key]
        public int Id { get; set; }
        [Required]
        [StringLength(30)]
        //TODO: egyediség bizosítása
        public string Name { get; set; }
    }
}
```

**User** osztály, amiben szintén szerepel egy *NotMapped* attributummal jelölt jellemző:
```cs
using pizzeria.data.interfaces.models;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;

namespace pizzeria.service.models
{
    public abstract class User : IUser
    {
        [Key]
        public int Id { get; set; }
        [Required]
        [StringLength(100)]
        public string Name { get; set; }
        [Required]
        [StringLength(150)]
        //TODO: Egyediség biztosítása
        public string Email { get; set; }
        [Required]
        [StringLength(300)]
        public string PasswordHash { get; set; }
        [Required]
        [StringLength(50)]
        public string Phone { get; set; }
        [NotMapped]
        public List<IRole> Roles {get; set;}
    }
}
```
**UserRole** osztály:
```cs
using pizzeria.data.interfaces.models;
using System.ComponentModel.DataAnnotations;

namespace pizzeria.service.models
{
    public class UserRole: IEntity
    {
        [Key]
        public int Id { get; set; }
        [Required]
        public User User { get; set; }
        [Required]
        public Role Role { get; set; }
    }
}
```

**Employee** osztály:
```cs
using pizzeria.data.interfaces.models;

namespace pizzeria.service.models
{
    public class Employee : User, IEmployee
    {
    }
}
```

**Customer** osztály (ebben is van két *NotMapped* jellemző):
```cs
using pizzeria.data.interfaces.models;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;

namespace pizzeria.service.models
{
    public class Customer : User, ICustomer
    {
        [NotMapped]
        public IAddress PrimaryAddress { get; set; }
        [NotMapped]
        public List<IAddress> Addresses { get; set; }
        [NotMapped]
        public List<IOrder> PreviousOrders { get; set; }

        public Customer()
        {
            Roles = new List<IRole> { new Role() { Name = "customer" } };
        }
    }
}
```

**Address** osztály:
```cs
using pizzeria.data.interfaces.models;
using System.ComponentModel.DataAnnotations;

namespace pizzeria.service.models
{
    public class Address : IAddress
    {
        [Key]
        public int Id { get; set; }
        [Required]
        [StringLength(100)]
        public string City { get; set; }
        [Required]
        [StringLength(100)]
        public string StreetAndHouseNumber { get; set; }
        [StringLength(100)]
        public string FloorAndDoor { get; set; }
        [StringLength(500)]
        public string Comment { get; set; }
    }
}
```

**CustomerAddress** osztály:
```cs
using pizzeria.data.interfaces.models;
using System.ComponentModel.DataAnnotations;

namespace pizzeria.service.models
{
    public class CustomerAddress: IEntity
    {
        [Key]
        public int Id { get; set; }
        [Required]
        public Customer Customer { get; set; }
        [Required]
        public Address Address { get; set; }
        public bool IsPrimary { get; set; }
    }
}
```

**Order** osztály:
```cs
using pizzeria.data.interfaces.models;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;

namespace pizzeria.service.models
{
    public class Order : IOrder
    {
        [Key]
        public int Id { get; set; }
        [NotMapped]
        //TODO: Foreign key biztosítása
        public ICustomer Customer { get; set; }
        public DateTime OrderTimeStamp { get; set; }
        public DateTime? CookingStartTimeStamp { get; set; }
        public DateTime? DeliveringTimeStamp { get; set; }
        public DateTime? DeliveredTimeStamp { get; set; }
        [NotMapped]
        public Dictionary<IPizza, int> Pizzas { get; set; }
        [StringLength(1500)]
        public string CustomerComment { get; set; }
        [NotMapped]
        //TODO: Foreign key biztosítása
        public IAddress Address { get; set; }
    }    
}
```

---
### Entity framework 
Az adatbázis MySql (MariaDb) lesz az alkalmazás mögött. Ehhez a *pizzeria.service* projecthez hozzá kell adni 3 Nuget csomagot:
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.Tools
- Pomelo.EntityFrameworkCore.MySql

Az alábbi kis videón az látszik, hogy csak a második és harmadik csomagot adtam hozzá, ennek az az oka, hogy a *Pomelo.EntityFrameworkCore.MySql* csomag "hozza magával" a *Microsoft.EntityFrameworkCore* csomagot is.

A másik ami esetleg kérdéses lehet, hogy miért adtam meg konkrét verziószámokat? A válasz a projekt létrehozásakor dőlt el: a projekteket 3.1-es .Net Core verzióval hoztam létre, miközben már elérhető volt az 5-ös verzió is, valamint a 6-asnak is volt már RC verziója. Ha nem adtam volna meg verziószámot a nuget csomagoknál, akkor az 5-ös verzióhoz tartozó package-eket töltötte volna le.

![EF Nuget csomagok hozzáadása](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/PizzeriaAddEfNugetPackages.gif "EF Nuget csomagok hozzáadása")

A *pizzeria.service* projektben létrehozom a *DbContext* osztályt:
```cs
using Microsoft.EntityFrameworkCore;
using pizzeria.service.models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace pizzeria.service
{
    public class ApplicationDbContext: DbContext
    {
        DbSet<Pizza> Pizzas { get; set; }
        DbSet<Customer> Customers { get; set; }
        DbSet<Order> Orders { get; set; }
        DbSet<OrderDetail> OrderDetails { get; set; }
        DbSet<Employee> Employees { get; set; }
        DbSet<PizzaPizzaTag> PizzaPizzaTags { get; set; }
        DbSet<CustomerAddress> CustomerAddresses { get; set; }
        DbSet<UserRole> userRoles { get; set; }

        //TODO: connection string "kivezetése" config állományba
#if DEBUG
        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseMySql("Server=localhost; Database=pizzeria; Uid=root; Pwd=");
        }
#endif

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            //Egyediségek biztosítása
            modelBuilder.Entity<PizzaTag>().HasIndex(p => p.Name).IsUnique();
            modelBuilder.Entity<User>().HasIndex(u => u.Email).IsUnique();
            modelBuilder.Entity<Role>().HasIndex(r => r.Name).IsUnique();

            //1:N kapcsolatok definiálása -> Interface-ek használata miatt van rá szükség
            modelBuilder.Entity<Order>()
                        .HasOne<Customer>(o => (Customer)o.Customer)
                        .WithMany();

            modelBuilder.Entity<Order>()
                        .HasOne<Address>(o => (Address)o.Address)
                        .WithMany();

            modelBuilder.Entity<PizzaPrice>()
                        .HasOne<Pizza>(p => (Pizza)p.Pizza)
                        .WithMany();

            //Kezdő adatok
            modelBuilder.Entity<Role>().HasData(
                new Role() { Id = 1, Name = "admin" },
                new Role() { Id = 2, Name = "customer" },
                new Role() { Id = 3, Name = "kitchen" },
                new Role() { Id = 4, Name = "courier" }
            );
        }
    }
}
```

A következő lépés a migrációs osztály létrehozása az Entity Framework segítségével. Ehhez a *Package Manager Console*-ban a *pizzeria.service* projektben kell lefuttatni a következő parancsot:
```ps
Add-Migration init -StartupProject pizzeria.service
```
A parancsban az *init* a migrációs lépés neve, a *StartupProject* paraméterre pedig azért van szükség, mert enélkül hibaüzenetet adni a parancs.

A parancs eredménye, hogy a *pizzeria.service* projekben létrejön egy *Migrations* mappa, azon belül egy *xxxxx_ini.cs* állomány, ahol az xxxxx egy időbélyeg. Ez a fájl hivatott az adatbázisban a szükséges objektumokat (táblák, kulcsok, rekordok, stb...) létrehozni. Az adatbázis létrehozásához/frissítéséhez az alábbi parancsot kell fittatni a *Package Manager Console*-ban:
```ps
Update-Database -StartupProject pizzeria.service
```
A létrejött adatbázis diagramja:
![Adatbázis diagram](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/PizzaeriaMySqlDiagram2.png "Adatbázis diagram")


Talán van egy furcsaság benne: nincs *Employee* és *Customer* tábla, helyette létrejött egy *User* tábla, amiben szerepel egy *Discriminator* mező, ami arra hivatott, hogy tárolja melyik felhasználó az alkalmazott és melyik az ügyfél.
