# Practica taller 1 con .NET

Con el siguiente taller 

[Taller1](docs_v0.1/Entrega-1.pdf)

Se creara un proyecto con acciones SOLID desde 0 en .NET
empezando con la creacion de la solucion y proyectos dentro de la solucion

# V0.1

## Creacion del proyecto

Creamos un Solution, que nos creara una carpeta con la que trabajaremos el taller

## Creacion del solution

Creamos un nuevo proyecto

![CreacionProyecto](docs_v0.1/CreacionProyecto.png)

Y buscamos **Blank solution**

![BlankSolution](docs_v0.1/BlankSolution.png)

Ahora le damos nombre al Solution y buscamos una carpeta en la que se creara la nueva carpeta que tendra toda la estructura y Solution del taller

![UbicacionCarpetaGuardado](docs_v0.1/UbicacionCarpetaGuardado.png)

Y tendriamos la carpeta con el archivo Solution (.sln) creado

![Archivo.sln](docs_v0.1/Archivo.sln.png)

## Creacion de la arquitectura basada en capas

Crearemos 4 proyectos dentro del Solution que tenemos

### Class Library

Los 3 primeros proyectos los creamos como Librerias de clase y les ponemos nombre y la carpeta donde esta el solution (La pone de forma predeterminada):

Taller1.Domain
Taller1.Application
Taller1.Persistence

![ProyectoTaller1.Domain](docs_v0.1/ProyectoTaller1.Domain.png)
> Se cambio el nombre de la carpeta raiz del proyecto, no es otra nueva (aclaracion para evitar confusiones)

Se hace lo mismo con la creacion de **Taller1.Application** y **Taller1.Persistence**

### MVC (Modelo Vista Controlador)

El proyecto que se encargara del UI sera un **ASP.NET Core Web App(Model-View-Controller)** o **mvc**, con nombre:

Taller1.Web

![ProyectoMVC](docs_v0.1/ProyectoMVC.png)

## Visualizacion de la arquitectura

seleccionando el archivo **.sln**, nos lleva al **Solution Explorer**, en el cual vemos como quedaron estructurados todos nuestro proyectos:

<p align="center">
  <img src="docs_v0.1/Arquitectura.png" alt="alt text">
</p>