## A létrehozott - most még üres - projekt indítása
Amennyiben a *pizzeria.website* projekt az alapértelmezett a *solution*ben, akkor egy *CTRL-F5* billentyűkombinációval elindul egy böngésző, és megjelenik az Angular kliens alapértelmezett ablaka. A címben egy kis piros rakéta ikon mellett a cím: **pizzeria app is running!**

A fejlesztés során - legyen szó akár a back-endről, akár a front-endről a Visual Studio használható eszköz lehet, azonban én személy szerint jobban szeretem az Angular kilens fejlesztéséhez a Visual Studo Code-ot használni és a klienst parancsorból indítani. Ennek a módszernek van egy hátránya: két webszerver fog futni a gépen. Egyrészt az IIS Express, ami a back-endet szolgálja ki, másrészt (az *ng serve* parancs hatására elinduló) az Angular klienst kiszolgáló szerver. Ez utóbbi jellemzően a 4200-as porton fog figyelni. Miért probléma ez? A válasz a CORS ([Wikipedia](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)).

---
### <u>CORS (Cross-origin resource sharing) engedélyezése a back-enden</u>
Biztonsági szempontból a CORS-t én csak *DEBUG* módban szoktam engedélyezni, és akkor is csak a *localhost:4200*-as címre. Ehhez a *pizzeria.website* projektben található *Startup.cs* fájlt kell szerkeszteni. 

Első lépésben a *ConfigureServices* metódus módosítása:

```cs
    // This method gets called by the runtime. Use this method to add services to the container.
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddControllersWithViews();
        // In production, the Angular files will be served from this directory
        services.AddSpaStaticFiles(configuration =>
        {
            configuration.RootPath = "ClientApp/dist";
        });
    }
```

A CORS-ra vonatkozó résszel kiegészítve:
```cs
    // This method gets called by the runtime. Use this method to add services to the container.
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddControllersWithViews();
        // In production, the Angular files will be served from this directory
        services.AddSpaStaticFiles(configuration =>
        {
            configuration.RootPath = "ClientApp/dist";
        });

#if DEBUG
        //CORS engedélyezése
        services.AddCors(options =>
        {
            options.AddPolicy("EnableCORS", builder =>
            {
                builder.SetIsOriginAllowed(origin => origin.StartsWith("http://localhost:4200"))
                    .AllowAnyMethod()
                    .AllowAnyHeader()
                    .AllowCredentials()
                    .Build();
            });
        });
#endif
    }
```

Második lépésben a *Configure* metódus módosítása. A metódusba be kell illeszteni a *app.UseCors("EnableCORS");* parancsot:
```cs
    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        ...

#if DEBUG
        app.UseCors("EnableCORS");
#endif        
    
        ...
    }
```

Mivel a kliens kiszolgálását nem ugyanaz a szerver végzi, mint a back-end kiszolgálást, ezért *Debug* módban érdemes kikapcsolni a kliens kiszolgálást a back-end web szerverén. Ehhez szintén a *Configure* metódust kell módosítani. A módosítások után a metódus tartalma:
```cs
    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }
        else
        {
            app.UseExceptionHandler("/Error");
            // The default HSTS value is 30 days. You may want to change this for production scenarios, see https://aka.ms/aspnetcore-hsts.
            app.UseHsts();
        }

#if DEBUG
        app.UseCors("EnableCORS");
#endif   
        app.UseHttpsRedirection();
        app.UseStaticFiles();
        if (!env.IsDevelopment())
        {
            app.UseSpaStaticFiles();
        }

        app.UseRouting();

        app.UseEndpoints(endpoints =>
        {
            endpoints.MapControllerRoute(
                name: "default",
                pattern: "{controller}/{action=Index}/{id?}");
        });

#if !DEBUG
        app.UseSpa(spa =>
        {
            // To learn more about options for serving an Angular SPA from ASP.NET Core,
            // see https://go.microsoft.com/fwlink/?linkid=864501

            spa.Options.SourcePath = "ClientApp";

            if (env.IsDevelopment())
            {
                spa.UseAngularCliServer(npmScript: "start");
            }
        });
#endif
    }
```

Még egy szerintem fölösleges dolgot érdemes kikapcsolni: futtatás esetén ne indítson böngészőt a Visual Studio, hiszen "csak" a back-endet kiszolgáló weboldal jelenne meg. A *pizzeria.website* tulajdonságai (jobb gomb - properties) között található a kérdéses beállítás, amit érdemes kikapcsolni:

![Don't launch browser](https://raw.githubusercontent.com/BognarPal/Jedlik_FeladatMegoldasok/master/wikiImages/VisualStudioDontLaunchBrowser.png "Don't launch browser")

[Következő - Folyamatok tervezése](ASP-Net-Core-Angular-üzleti-folyamatok)