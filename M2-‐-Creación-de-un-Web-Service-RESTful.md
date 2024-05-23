### Crear un API web con ASP.NET Core

#### Introducción

En este tutorial, se creará una API web para administrar una lista de tareas. 

### Configuración del entorno

#### Requisitos previos
- Instale [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Instale un editor de texto, como [Visual Studio Code](https://code.visualstudio.com/)

### Crear una API web

1. **Crear una API web**:
    - Abra la terminal integrada.
    - Cambie de directorio (cd) a la carpeta que contendrá la carpeta del proyecto.
    - Ejecute los siguientes comandos:

      ```sh
      dotnet new webapi -o TodoApi
      cd TodoApi
      dotnet add package Microsoft.EntityFrameworkCore.InMemory
      code -r ../TodoApi
      ```

2. **Confiar en el certificado de desarrollo HTTPS**:
    - Ejecute el siguiente comando:

      ```sh
      dotnet dev-certs https --trust
      ```

      > Nota: Este comando no funciona en Linux. Consulte la documentación de su distribución de Linux para confiar en un certificado.

3. **Ejecutar la aplicación**:
    - Para iniciar la aplicación en el perfil https, ejecute:

      ```sh
      dotnet run --launch-profile https
      ```

### Crear el modelo de datos

1. Cree una carpeta llamada `Models` y agregue un archivo `TodoItem.cs` con el siguiente contenido:

    ```csharp
    namespace TodoApi.Models
    {
        public class TodoItem
        {
            public long Id { get; set; }
            public string Name { get; set; }
            public bool IsComplete { get; set; }
        }
    }
    ```

2. Cree una carpeta llamada `Data` y agregue un archivo `TodoContext.cs` con el siguiente contenido:

    ```csharp
    using Microsoft.EntityFrameworkCore;
    using TodoApi.Models;

    namespace TodoApi.Data
    {
        public class TodoContext : DbContext
        {
            public TodoContext(DbContextOptions<TodoContext> options)
                : base(options)
            {
            }

            public DbSet<TodoItem> TodoItems { get; set; }
        }
    }
    ```

### Crear los controladores

1. Cree una carpeta llamada `Controllers` y agregue un archivo `TodoItemsController.cs` con el siguiente contenido:

    ```csharp
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.EntityFrameworkCore;
    using TodoApi.Data;
    using TodoApi.Models;

    namespace TodoApi.Controllers
    {
        [Route("api/[controller]")]
        [ApiController]
        public class TodoItemsController : ControllerBase
        {
            private readonly TodoContext _context;

            public TodoItemsController(TodoContext context)
            {
                _context = context;
            }

            // Métodos CRUD aquí
        }
    }
    ```

### Ejecutar y probar la API

1. Ejecute la aplicación y navegue a `https://localhost:<puerto>/swagger` para ver y probar los endpoints de la API.

---

Su archivo Program.cs deberia de verse de la siguiente forma:
```
using Microsoft.EntityFrameworkCore;
using TodoApi.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddDbContext<TodoContext>(opt =>
    opt.UseInMemoryDatabase("TodoList"));
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();
```
MVC:
![image](https://github.com/sjperalta/Web-Service-C-/assets/122115892/53d13c87-515f-488f-82b4-761fa8668e18)

### Generar automáticamente un controlador

```
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet tool uninstall -g dotnet-aspnet-codegenerator
dotnet tool install -g dotnet-aspnet-codegenerator
dotnet tool update -g dotnet-aspnet-codegenerator
```

Los comandos anteriores:

- Agregan los paquetes NuGet necesarios para el scaffolding.
- Instalan el motor de scaffolding (dotnet-aspnet-codegenerator) después de desinstalar cualquier versión anterior posible.

```
dotnet aspnet-codegenerator controller -name TodoItemsController -async -api -m TodoItem -dc TodoContext -outDir Controllers
```