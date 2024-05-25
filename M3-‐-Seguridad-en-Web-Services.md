### Módulo 3: Seguridad en Web Services

#### **Autenticación y Autorización**

##### **Métodos de Autenticación**

1. **Autenticación Básica (Basic Authentication):**
   - **Descripción:** Transmite las credenciales de usuario (nombre de usuario y contraseña) codificadas en Base64 en el encabezado HTTP.
   - **Uso:** Fácil de implementar pero menos segura sin HTTPS, ya que las credenciales pueden ser interceptadas.

2. **Token-Based Authentication:**
   - **Descripción:** Después de que un usuario se autentica, se genera un token (como JWT - JSON Web Token) que se envía en cada solicitud subsecuente en el encabezado HTTP.
   - **Uso:** Más seguro y escalable que la autenticación básica, ideal para aplicaciones móviles y SPA (Single Page Applications).

3. **OAuth:**
   - **Descripción:** Un protocolo abierto que permite la autorización segura de terceros para acceder a recursos protegidos sin compartir las credenciales del usuario.
   - **Uso:** Ampliamente utilizado por grandes plataformas (como Google y Facebook) para delegar acceso a recursos.

A partir de .NET 6, el modelo de inicio para aplicaciones ASP.NET Core cambió a un enfoque más simplificado, utilizando solo el archivo `Program.cs` en lugar de `Startup.cs`. Este nuevo modelo de inicio combina la configuración del host y la aplicación en un único lugar, haciendo el código más conciso y fácil de entender.

A continuación, te muestro cómo implementar la autenticación basada en JWT en un proyecto de .NET 6+ utilizando solo el archivo `Program.cs`.

### Paso 1: Crear el Proyecto

Si no tienes un proyecto, puedes crearlo usando el siguiente comando:

```bash
dotnet new webapi -n JwtAuthApi
cd JwtAuthApi
```

### Paso 2: Instalar Paquetes Necesarios

Instala los paquetes necesarios para la autenticación JWT:

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package Microsoft.IdentityModel.Tokens
```

### Paso 3: Configurar el Middleware de Autenticación en `Program.cs`

Configura el middleware de autenticación JWT en el archivo `Program.cs`:

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;

var builder = WebApplication.CreateBuilder(args);

// Agregar servicios al contenedor
var key = Encoding.ASCII.GetBytes("your_secret_key_here"); // Usar una clave secreta segura

builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.RequireHttpsMetadata = false;
    options.SaveToken = true;
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = new SymmetricSecurityKey(key),
        ValidateIssuer = false,
        ValidateAudience = false
    };
});

builder.Services.AddControllers();

var app = builder.Build();

// Configurar el pipeline de la solicitud HTTP
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}

app.UseHttpsRedirection();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();

app.Run();
```

### Paso 4: Crear un Controlador para Autenticación

Crea un controlador para manejar la autenticación y generación de tokens. Agrega un archivo `AuthController.cs` en la carpeta `Controllers`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.IdentityModel.Tokens;
using System;
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;

namespace JwtAuthApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class AuthController : ControllerBase
    {
        [HttpPost("login")]
        public IActionResult Login([FromBody] UserLogin userLogin)
        {
            // Este es un ejemplo simple. En un escenario real, deberías verificar las credenciales contra una base de datos.
            if (userLogin.Username == "test" && userLogin.Password == "password")
            {
                var token = GenerateJwtToken(userLogin.Username);
                return Ok(new { token });
            }

            return Unauthorized();
        }

        private string GenerateJwtToken(string username)
        {
            var key = Encoding.ASCII.GetBytes("your_secret_key_here");
            var tokenHandler = new JwtSecurityTokenHandler();
            var tokenDescriptor = new SecurityTokenDescriptor
            {
                Subject = new ClaimsIdentity(new Claim[]
                {
                    new Claim(ClaimTypes.Name, username)
                }),
                Expires = DateTime.UtcNow.AddHours(1),
                SigningCredentials = new SigningCredentials(new SymmetricSecurityKey(key), SecurityAlgorithms.HmacSha256Signature)
            };
            var token = tokenHandler.CreateToken(tokenDescriptor);
            return tokenHandler.WriteToken(token);
        }
    }

    public class UserLogin
    {
        public string Username { get; set; }
        public string Password { get; set; }
    }
}
```

### Paso 5: Proteger Rutas con [Authorize]

Protege tus controladores o acciones específicas usando el atributo `[Authorize]`. Por ejemplo, crea un controlador `TodoItemsController.cs` para manejar los `TodoItem`:

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;

namespace JwtAuthApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    [Authorize]
    public class TodoItemsController : ControllerBase
    {
        // GET: api/TodoItems
        [HttpGet]
        public ActionResult<IEnumerable<string>> GetTodoItems()
        {
            return new string[] { "Task1", "Task2", "Task3" };
        }
    }
}
```

### Paso 6: Probar la Aplicación

Ejecuta la aplicación:

```bash
dotnet run
```

1. **Generar Token**:
   - Usa una herramienta como Postman para enviar una solicitud POST a `https://localhost:5001/api/Auth/login` con el cuerpo:
     ```json
     {
       "username": "test",
       "password": "password"
     }
     ```
   - Esto devolverá un token JWT.

2. **Acceder a Rutas Protegidas**:
   - Usa el token recibido en el encabezado de autorización para acceder a `https://localhost:5001/api/TodoItems`:
     ```http
     GET /api/TodoItems HTTP/1.1
     Host: localhost:5001
     Authorization: Bearer <your_jwt_token_here>
     ```

Si todo está configurado correctamente, deberías poder acceder a las rutas protegidas con el token JWT.

### Resumen

Este ejemplo cubre la implementación básica de autenticación JWT en un proyecto de .NET Core 6+, utilizando solo el archivo `Program.cs`. Este enfoque simplificado es parte del nuevo modelo de inicio de .NET 6 y posterior, y combina la configuración del host y la aplicación en un solo archivo, haciendo el proceso más directo y fácil de gestionar.