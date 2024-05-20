### Módulo 5: Casos Prácticos y Proyectos Finales

#### **Proyecto Integrador: Desarrollo de un Web Service Completo**

##### **Definición del Proyecto**

**Título del Proyecto:**
Servicio Web RESTful para Gestión de Transacciones Financieras

**Descripción:**
Desarrollar un servicio web RESTful utilizando ASP.NET Core que permita gestionar transacciones financieras. El servicio debe incluir funcionalidades de CRUD (Create, Read, Update, Delete) para transacciones y usuarios, con autenticación basada en JWT, versionado de API y despliegue en Azure.

##### **Planificación y Diseño**

1. **Requisitos Funcionales:**
   - Crear, obtener, actualizar y eliminar transacciones.
   - Crear, obtener, actualizar y eliminar usuarios.
   - Autenticación y autorización de usuarios.
   - Reportes financieros básicos (por usuario, por tipo de transacción, etc.).

2. **Requisitos No Funcionales:**
   - Seguridad con JWT.
   - Versionado de API.
   - Documentación de API con Swagger.
   - Pruebas unitarias e integración.
   - Despliegue en Azure.

3. **Modelo de Datos:**
   ```csharp
   public class Transaction
   {
       public int Id { get; set; }
       public decimal Amount { get; set; }
       public string Description { get; set; }
       public DateTime Date { get; set; }
       public string Type { get; set; } // Income, Expense
       public int UserId { get; set; }
   }

   public class User
   {
       public int Id { get; set; }
       public string Username { get; set; }
       public string Password { get; set; }
       public string Email { get; set; }
   }
   ```

4. **Arquitectura de la Solución:**
   - **Capas:** Controladores, Servicios, Repositorios.
   - **Herramientas:** ASP.NET Core, Entity Framework Core, SQL Server, JWT, Swagger, Azure.

##### **Implementación**

1. **Configuración del Proyecto:**
   - Crear un nuevo proyecto en Visual Studio.
   - Añadir paquetes NuGet: `Microsoft.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore.SqlServer`, `Microsoft.AspNetCore.Authentication.JwtBearer`, `Swashbuckle.AspNetCore`, `Microsoft.AspNetCore.Mvc.Versioning`.

2. **Configuración de la Base de Datos:**
   - Configurar Entity Framework Core con SQL Server en `appsettings.json`:
     ```json
     {
       "ConnectionStrings": {
         "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=FinanceDb;Trusted_Connection=True;"
       },
       "Jwt": {
         "Key": "supersecretkey",
         "Issuer": "yourdomain.com"
       },
       "Logging": {
         "LogLevel": {
           "Default": "Information",
           "Microsoft": "Warning",
           "Microsoft.Hosting.Lifetime": "Information"
         }
       },
       "AllowedHosts": "*"
     }
     ```

   - Añadir el contexto de la base de datos:
     ```csharp
     public class FinanceContext : DbContext
     {
         public FinanceContext(DbContextOptions<FinanceContext> options) : base(options) { }

         public DbSet<Transaction> Transactions { get; set; }
         public DbSet<User> Users { get; set; }
     }
     ```

   - Registrar el contexto en `Startup.cs`:
     ```csharp
     public void ConfigureServices(IServiceCollection services)
     {
         services.AddDbContext<FinanceContext>(options =>
             options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));
         services.AddControllers();
         services.AddSwaggerGen();
         services.AddApiVersioning(config =>
         {
             config.DefaultApiVersion = new ApiVersion(1, 0);
             config.AssumeDefaultVersionWhenUnspecified = true;
             config.ReportApiVersions = true;
         });
         services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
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
     }
     ```

3. **Implementación de Controladores y Servicios:**

   - **Controlador de Usuarios:**
     ```csharp
     [Route("api/v1/[controller]")]
     [ApiController]
     public class UsersController : ControllerBase
     {
         private readonly FinanceContext _context;

         public UsersController(FinanceContext context)
         {
             _context = context;
         }

         [HttpPost("register")]
         public async Task<ActionResult<User>> Register(User user)
         {
             _context.Users.Add(user);
             await _context.SaveChangesAsync();
             return CreatedAtAction(nameof(GetUser), new { id = user.Id }, user);
         }

         [HttpPost("login")]
         public IActionResult Login(UserLogin userLogin)
         {
             var user = _context.Users.SingleOrDefault(u => u.Username == userLogin.Username && u.Password == userLogin.Password);
             if (user == null)
             {
                 return Unauthorized();
             }
             var token = GenerateToken(user);
             return Ok(new { token });
         }

         [HttpGet("{id}")]
         public async Task<ActionResult<User>> GetUser(int id)
         {
             var user = await _context.Users.FindAsync(id);
             if (user == null)
             {
                 return NotFound();
             }
             return user;
         }

         private string GenerateToken(User user)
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
     ```

   - **Controlador de Transacciones:**
     ```csharp
     [Route("api/v1/[controller]")]
     [ApiController]
     public class TransactionsController : ControllerBase
     {
         private readonly FinanceContext _context;

         public TransactionsController(FinanceContext context)
         {
             _context = context;
         }

         [HttpGet]
         public async Task<ActionResult<IEnumerable<Transaction>>> GetTransactions()
         {
             return await _context.Transactions.ToListAsync();
         }

         [HttpGet("{id}")]
         public async Task<ActionResult<Transaction>> GetTransaction(int id)
         {
             var transaction = await _context.Transactions.FindAsync(id);
             if (transaction == null)
             {
                 return NotFound();
             }
             return transaction;
         }

         [HttpPost]
         public async Task<ActionResult<Transaction>> PostTransaction(Transaction transaction)
         {
             _context.Transactions.Add(transaction);
             await _context.SaveChangesAsync();
             return CreatedAtAction(nameof(GetTransaction), new { id = transaction.Id }, transaction);
         }

         [HttpPut("{id}")]
         public async Task<IActionResult> PutTransaction(int id, Transaction transaction)
         {
             if (id != transaction.Id)
             {
                 return BadRequest();
             }
             _context.Entry(transaction).State = EntityState.Modified;
             try
             {
                 await _context.SaveChangesAsync();
             }
             catch (DbUpdateConcurrencyException)
             {
                 if (!_context.Transactions.Any(e => e.Id == id))
                 {
                     return NotFound();
                 }
                 else
                 {
                     throw;
                 }
             }
             return NoContent();
         }

         [HttpDelete("{id}")]
         public async Task<IActionResult> DeleteTransaction(int id)
         {
             var transaction = await _context.Transactions.FindAsync(id);
             if (transaction == null)
             {
                 return NotFound();
             }
             _context.Transactions.Remove(transaction);
             await _context.SaveChangesAsync();
             return NoContent();
         }
     }
     ```

4. **Documentación con Swagger:**
   - Añadir Swagger en `Startup.cs`:
     ```csharp
     public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
     {
         if (env.IsDevelopment())
         {
             app.UseDeveloperExceptionPage();
             app.UseSwagger();
             app.UseSwaggerUI(c => c.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1"));
         }
         app.UseRouting();
         app.UseAuthentication();
         app.UseAuthorization();
         app.UseEndpoints(endpoints =>
         {
             endpoints.MapControllers();
         });
     }
     ```

##### **Pruebas y Despliegue**

1. **Pruebas Unitarias e Integración:**
   - Crear pruebas unitarias utilizando xUnit.
   - Implementar pruebas de integración simulando solicitudes HTTP utilizando `WebApplicationFactory`.

2. **Despliegue en Azure:**
   - Configurar y crear una App Service en Azure.
   - Publicar la aplicación desde Visual Studio directamente a Azure.

##### **Revisión y Análisis de Casos de Estudio**

**Análisis de Web Services en Aplicaciones Reales:**

1. **Caso de Estudio 1: PayPal API**
   - **Descripción:** PayPal ofrece una API RESTful para gestionar pagos en línea.
