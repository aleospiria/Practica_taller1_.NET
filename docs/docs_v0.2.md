# v0.2

## Agregar referencias entre proyectos

En cada proyecto, seleccionamos **project reference** para hacer las referencias correspondientes

![ProjectReference](docs_v0.2/ProjectReference.png)

El cual mostrara los otros proyectos que seran referenciados, las referencias por proyecto quedarian asi:

### Domain => Ninguno

Taller1.Domain es la capa de las entidades originales que usara todas las demas herramientas del programa, por ende no dependera de nadie

### Application => Domain

Taller1.Application es la capa de casos de uso, donde se aloja la logica del programa, por lo que depende de Domain y sus entidades

![ProyectoDomainMarcado](docs_v0.2/ProyectoDomainMarcado.png)

> Imagen de ejemplo, marcando solo el proyecto "Domain"

### Persistence => Domain + Application 

Taller1.Persistence es la capa de infraestructura de base de datos, depende de Domain para usar sus entidades y Application para interfaces y contratos. 

### Web => Domain + Application + Persistence

Taller1.Web es la capa de presentacion, el cual necesitara usar todas las capas anteriores para poder armar un programa hacia un cliente

## Agregar dependencias a los proyectos

Vamos a agregarles las dependencias solicitadas por proyecto
Para poder agregar dependencias, seleccionamos **Manage NuGet Packages**

![ManageNuGetPackages](docs_v0.2/ManageNuGetPackages.png)

Y por proyecto, las dependencias quedarian asi:

### Domain

No necesita dependencias

### Application

- FluentValidation
- FluentValidation.DependencyInjectionExtensions

![BrowseNuGet](docs_v0.2/BrowseNuGet.png)

> Imagen de prueba, se buscan las despendencias en el apartado de "Browse", y se presiona Install para agregar la dependencia al proyecto

![InstalledNuGet](docs_v0.2/InstalledNuGet.png)

> En el apartado ""installed" se pueden ver, actualizar o desinstalar las dependencia del proyecto

### Persistence

- Microsoft.EntityFrameworkCore (9.0.4)
- Microsoft.EntityFrameworkCore.SqlServer (9.0.4)
- Microsoft.EntityFrameworkCore.Tools (9.0.4)

En este caso uso esas versiones en especifico de esas dependencias porque mi proyecto esta con .NET 9

### Web

- AspNetCoreHero.ToastNotification

------------------------

Ahora la Solucion cuenta con todos los proyectos referenciados y dependencias en los proyectos