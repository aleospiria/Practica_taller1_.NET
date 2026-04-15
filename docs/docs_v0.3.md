# v0.3

## Creacion de carpetas y archivos en cada proyecto

Antes de empezar, borramos el archivo **.cs** que se crean por defecto al hacer un proyecto

Hicimos todo lo esencial para que el proyecto pueda funcionar con las herramientas que nos requieren, ahora se debe crear por cada proyecto, una serie de carpetas y archivos para que nuestro programa empiece a tener logica y flujo propio

Seguir esta estructura:

## En proyecto **Taller1.Domain**, esta la logica de negocio pura, sin depender de nada ni nadie mas:

### - La carpeta **Entities** representa las entidades principales de toda la aplicacion
### - La carpeta **Exceptions** contiene el manejo de errores 

    - Taller1.Domain

        - Entities:
            * Empleado.cs
            * Usuario.cs

        - Exceptions: 
            * BusinessRuleException.cs

<p align="center">
  <img src="docs_v0.3/CarpetasDomain.png" alt="alt text">
</p>


## En proyecto **Taller1.Application**, se encuentra los casos de uso y la logica de aplicacion:

### - La carpeta **contracts** contiene las interfaces para acceso a los datos
### - La carpeta **Exceptions** contiene el manejo de errores a nivel de aplicacion
### - La carpeta **Utilites** contiene la implementacion del mediador MediatR
### - La carpeta **UseCases** contiene la logica especifica de cada funcionalidad dentro de la - aplicacion, como solo necesitamos el CRUD de dos entidades, los casos de uso seria el CRUD de las entidades, y aplicando logica CQRS separando las operaciones de escritura (Dentro de Commands) de la lectura (Dentro de Queries)
### - El archivo **ApplicationServicesRegistry.cs** se encarga de registrar las dependencias para inyeccion de dependencias

    - Taller1.Application:

        - Contracts:
            * IRepository.cs
            * IEmpleadosRepository.cs
            * IUsuariosRepository.cs
            * IUnitOfWork.cs

        - Exceptions:
            * CustomValidationException.cs
            * MediatorException.cs

        - Utilities:
            * IRequest.cs
            * IRequestHandler.cs
            * IMediator.cs
            * SimpleMediator.cs

        - UseCases:
            - Empleados:
                - Commands:
                    * CreateEmpleado.cs
                    * UpdateEmpleado.cs
                    * DeleteEmpleado.cd
                - Queries:
                    * GetEmpleadoById.cs
                    * GetEmpleadosList.cs
            - Usuarios:
                - Commands:
                    * CreateUsuario.cs
                    * UpdateUsuario.cs
                    * DeleteUsuario.cd
                - Queries:
                    * GetUsuarioById.cs
                    * GetUsuariosList.cs

        * ApplicationServicesRegistry.cs

<p align="center">
  <img src="docs_v0.3/CarpetasApplication.png" alt="alt text">
</p>


## En proyecto **Taller1.Persistence**, se encarga de toda la conexion y configuracion de la base de datos:

### - El archivo **DataContext.cs** configura el contexto de la base de datos
### - El archivo **PersistenceServicesRegistry.cs** registra servicios relacionados
### - La carpeta **Configurations** contiene la configuracion de las entidades en la base de datos
### - La carpeta **Repositories** contiene la implementacion de acceso a los datos
### - La carpeta **UnitOfWork** contiene el control de transacciones

    - Taller1.Persistence:

        - Configurations:

            * EmpleadoConfig.cs
            * UsuarioConfig.cs

        - Repositories:

            * Repository.cs
            * EmpleadosRepository.cs
            * UsuariosRepository.cs
        
        - UnitOfWork:

            * EfCoreUnitOfWork.cs

        * DataContext.cs
        * PersistenceServicesRegistry.cs


<p align="center">
  <img src="docs_v0.3/CarpetasPersistence.png" alt="alt text">
</p>


## En proyecto **Taller1.Web**, ya tiene creada varias carpetas, pero no archivos, si la carpeta ya existe, solo cree los archivos dentro, si no hay carpeta, cree la carpeta:

### - La carpeta **Controllers** se encarga de recibir las peticiones del usuario
### - La carpeta **Views** se encarga de la interfaz de usuario
### - La carpeta **DTOs** se encarga de representar a las entidades para transferir datos entre capas
### - La carpeta **Middlewares** se encarga de manejar las excepciones de las peticiones

    - Taller1.Web:

        - Controllers:

            * EmpleadosController.cs
            * UsuariosController.cs

        - DTOs:

            * EmpleadoDto.cs
            * UsuarioDto.cs

        - Middlewares:

            *  ExceptionHandlerMiddleware.cs

        - Views:

            - Empleados:

                * Index.cshtml
                * Create.cshtml
                * Edit.cshtml

            - Usuarios: 

                * Index.cshtml
                * Create.cshtml
                * Edit.cshtml

            - Shared:

                * _Layout.cshtml
                * _ValidationScriptsPartial.cshtml
            
            * _ViewImports.cshtml
            * _ViewStart.cshtml



<p align="center">
  <img src="docs_v0.3/CarpetasWeb.png" alt="alt text">
</p>
