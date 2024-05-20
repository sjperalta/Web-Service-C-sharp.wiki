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

##### **Implementación de Autenticación en Servicios SOAP y REST**

1. **Autenticación en Servicios REST usando JWT:**

   **Configuración en ASP.NET Core:**
   - **Instalar NuGet Package:**
     ```
     dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
     ```
   - **Configurar JWT en `Startup.cs`:**
     ```csharp
     public void ConfigureServices(IServiceCollection services)
     {
         services.AddAuthentication(options =>
         {
             options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
             options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
         })
         .AddJwtBearer(options =>
         {
             options.TokenValidationParameters = new TokenValidationParameters
             {
                 ValidateIssuer = true,
                 ValidateAudience = true,
                 ValidateLifetime = true,
                 ValidateIssuerSigningKey = true,
                 ValidIssuer = Configuration["Jwt:Issuer"],
                 ValidAudience = Configuration["Jwt:Issuer"],
                 IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["Jwt:Key"]))
             };
         });

         services.AddControllers();
     }

     public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
     {
         app.UseRouting();
         app.UseAuthentication();
         app.UseAuthorization();
         app.UseEndpoints(endpoints =>
         {
             endpoints.MapControllers();
         });
     }
     ```

   - **Controlador de Autenticación:**
     ```csharp
     [Route("api/[controller]")]
     [ApiController]
     public class AuthController : ControllerBase
     {
         private readonly IConfiguration _config;

         public AuthController(IConfiguration config)
         {
             _config = config;
         }

         [HttpPost("login")]
         public IActionResult Login([FromBody] UserLogin login)
         {
             var user = Authenticate(login);

             if (user != null)
             {
                 var token = GenerateToken(user);
                 return Ok(new { token });
             }

             return Unauthorized();
         }

         private UserModel Authenticate(UserLogin login)
         {
             // Validar el usuario (esto es solo un ejemplo)
             if (login.Username == "user" && login.Password == "password")
             {
                 return new UserModel { Username = "user" };
             }
             return null;
         }

         private string GenerateToken(UserModel user)
         {
             var securityKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Key"]));
             var credentials = new SigningCredentials(securityKey, SecurityAlgorithms.HmacSha256);

             var token = new JwtSecurityToken(_config["Jwt:Issuer"],
               _config["Jwt:Issuer"],
               null,
               expires: DateTime.Now.AddMinutes(30),
               signingCredentials: credentials);

             return new JwtSecurityTokenHandler().WriteToken(token);
         }
     }

     public class UserLogin
     {
         public string Username { get; set; }
         public string Password { get; set; }
     }

     public class UserModel
     {
         public string Username { get; set; }
     }
     ```

2. **Autenticación en Servicios SOAP:**
   - **Uso de WS-Security para SOAP:**
     - **Configuración del Servicio:**
       ```csharp
       [ServiceContract]
       public interface IMyService
       {
           [OperationContract]
           string MyOperation();
       }

       public class MyService : IMyService
       {
           public string MyOperation()
           {
               return "Hello, authenticated user!";
           }
       }
       ```
     - **Configuración de WS-Security en Web.config:**
       ```xml
       <system.serviceModel>
         <bindings>
           <wsHttpBinding>
             <binding name="secureBinding">
               <security mode="Message">
                 <message clientCredentialType="UserName"/>
               </security>
             </binding>
           </wsHttpBinding>
         </bindings>
         <services>
           <service name="MyNamespace.MyService">
             <endpoint address="" binding="wsHttpBinding" bindingConfiguration="secureBinding" contract="MyNamespace.IMyService">
               <identity>
                 <dns value="localhost"/>
               </identity>
             </endpoint>
           </service>
         </services>
       </system.serviceModel>
       ```

#### **Buenas Prácticas de Seguridad**

1. **Validación de Entradas:**
   - **Descripción:** Siempre valida las entradas del usuario en el lado del servidor para prevenir datos maliciosos.
   - **Ejemplo en ASP.NET Core:**
     ```csharp
     [HttpPost]
     public IActionResult CreateProduct([FromBody] Product product)
     {
         if (!ModelState.IsValid)
         {
             return BadRequest(ModelState);
         }
         // Procesar el producto
         return Ok();
     }
     ```

2. **Protección contra Ataques Comunes:**
   - **SQL Injection:**
     - **Descripción:** Utiliza consultas parametrizadas o Entity Framework para prevenir inyecciones de SQL.
     - **Ejemplo:**
       ```csharp
       var products = dbContext.Products
                               .FromSqlInterpolated($"SELECT * FROM Products WHERE Name = {productName}")
                               .ToList();
       ```

   - **Cross-Site Scripting (XSS):**
     - **Descripción:** Escapa o sanitiza las entradas y salidas para evitar la ejecución de scripts maliciosos.
     - **Ejemplo:**
       ```csharp
       public IActionResult DisplayProduct(string productName)
       {
           var sanitizedProductName = System.Net.WebUtility.HtmlEncode(productName);
           return Content($"Product: {sanitizedProductName}");
       }
       ```

   - **Cross-Site Request Forgery (CSRF):**
     - **Descripción:** Utiliza tokens anti-CSRF para asegurar que las solicitudes provienen de fuentes legítimas.
     - **Configuración en ASP.NET Core:**
       ```csharp
       public void ConfigureServices(IServiceCollection services)
       {
           services.AddControllersWithViews().AddRazorRuntimeCompilation();
           services.AddAntiforgery(options => options.HeaderName = "X-CSRF-TOKEN");
       }

       public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
       {
           app.UseRouting();
           app.UseAuthorization();
           app.UseEndpoints(endpoints =>
           {
               endpoints.MapControllers();
           });
       }
       ```

       ```html
       <form asp-action="SomeAction" method="post">
           <input name="__RequestVerificationToken" type="hidden" value="@Antiforgery.GetTokens(HttpContext).RequestToken" />
           <!-- Otros campos del formulario -->
       </form>
       ```

Este ejemplo proporciona una guía completa sobre la implementación de métodos de autenticación en servicios RESTful y SOAP, así como buenas prácticas para la validación de entradas y la protección contra ataques comunes en Web Services.