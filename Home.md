## What is NovusConsulting.Etl.SqlServer?

**NovusConsulting.Etl.SqlServer** is a C# .NET Core class library. It is an implementation of the ETL layer
for the **NovusConsulting.Data** library utilizing Microsoft SQL Server.

## Where can I get NovusConsulting.Etl.SqlServer?
You can get it via nuget at https://www.nuget.org/packages/NovusConsulting.Etl.SqlServer/

## How do I use NovusConsulting.Etl.SqlServer?
### Application settings
```json
{
  "JwtKey": "test",
  "JwtIssuer": "http://localhost:5000/",
  "MasterConnectionString": "Persist Security Info=False;Trusted_Connection=True;Database=master;Server=localhost;MultipleActiveResultSets=true;",
  "EntityFrameworkConnectionString": "Server=localhost;Database=Test;Trusted_Connection=True;MultipleActiveResultSets=true;",
  "SqlConnectionString": "Persist Security Info=False;Trusted_Connection=True;Database=Test;Server=localhost;MultipleActiveResultSets=true;",
  "FilePath": "C:\\test\\files\\",
  "Olap": "http://localhost/olap/msmdpump.dll",
  "Processor": "http://localhost/processor/api/v1/process",
  "Localization": "/locales/__lng__.json",
  "UseProxy": "False",
  "ProxyUrl": "http://www.proxy.com",
  "GeneratePostLogs": "True",
  "GeneratePutLogs": "True",
  "GenerateDeleteLogs": "True",
  "GenerateGetLogs": "False",
  "AdministrationSchema": "Test",
  "UseMemoryCache": "True",
  "MemoryCacheDuration": "31557600",
  "FlexmonsterLicenceKey": "Test"
}
```
### Application startup
```cs
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http.Features;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Cors.Internal;
using Microsoft.AspNetCore.ResponseCompression;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.IdentityModel.Tokens;
using Swashbuckle.AspNetCore.Swagger;
using System;
using System.Collections.Generic;
using System.IO;
using System.Reflection;
using System.Text;

namespace Test.Api
{
    public class Startup
    {
        public Startup(IConfiguration configuration, IHostingEnvironment hostingEnvironment)
        {
            Configuration = configuration;
            HostingEnvironment = hostingEnvironment;
        }

        public IConfiguration Configuration { get; }
        public IHostingEnvironment HostingEnvironment { get; set; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            //Configuration model
            var configuration = new NovusConsulting.Data.Models.ConfigurationModel()
            {
                JwtKey = Configuration["JwtKey"],
                JwtIssuer = Configuration["JwtIssuer"],
                MasterConnectionString = Configuration["MasterConnectionString"],
                EntityFrameworkConnectionString = Configuration["EntityFrameworkConnectionString"],
                SqlConnectionString = Configuration["SqlConnectionString"],
                FilePath = Path.Combine(HostingEnvironment.WebRootPath, "files") + @"\",
                Olap = Configuration["Olap"],
                Processor = Configuration["Processor"],
                Localization = Configuration["Localization"],
                UseProxy = Convert.ToBoolean(Configuration["UseProxy"]),
                ProxyUrl = Configuration["ProxyUrl"],
                GeneratePostLogs = Convert.ToBoolean(Configuration["GeneratePostLogs"]),
                GeneratePutLogs = Convert.ToBoolean(Configuration["GeneratePutLogs"]),
                GenerateDeleteLogs = Convert.ToBoolean(Configuration["GenerateDeleteLogs"]),
                GenerateGetLogs = Convert.ToBoolean(Configuration["GenerateGetLogs"]),
                AdministrationSchema = Configuration["AdministrationSchema"],
                UseMemoryCache = Convert.ToBoolean(Configuration["UseMemoryCache"]),
                MemoryCacheDuration = Convert.ToInt32(Configuration["MemoryCacheDuration"]),
                FlexmonsterLicenceKey = Configuration["FlexmonsterLicenceKey"]
            };
            //Data layer configuration
            services.AddScoped<NovusConsulting.Data.IDataLayer>(implementation => new Test.Api.Data.DataLayer(new Test.Api.Data.ApplicationDbContext(configuration.EntityFrameworkConnectionString), configuration));
            //ETL layer configuration
            services.AddScoped<NovusConsulting.Data.IEtlLayer>(implementation => new Test.Api.Data.EtlLayer(new Test.Api.Data.DataLayer(new Test.Api.Data.ApplicationDbContext(configuration.EntityFrameworkConnectionString), configuration)));
            //MVC and json camelcase configuration
            services.AddMvc()
                .AddJsonOptions(options =>
                {
                    options.SerializerSettings.ContractResolver = new Newtonsoft.Json.Serialization.DefaultContractResolver();
                    options.SerializerSettings.DateFormatString = "dd/MM/yyyy HH:mm:ss";
                    options.SerializerSettings.ReferenceLoopHandling = Newtonsoft.Json.ReferenceLoopHandling.Ignore;
                    options.SerializerSettings.Converters.Add(new Newtonsoft.Json.Converters.StringEnumConverter()); //https://gist.github.com/regisdiogo/27f62ef83a804668eb0d9d0f63989e3e
                });
            //https://www.devexpress.com/Support/Center/Question/Details/T537131/fileuploader-causes-the-multipart-body-length-limit-16384-exceeded-error-in-an-asp-net
            services.Configure<FormOptions>(x =>
            {
                x.ValueLengthLimit = int.MaxValue;
                x.MultipartBodyLengthLimit = long.MaxValue;
                x.MemoryBufferThreshold = int.MaxValue;
            });
            //Swagger configuration
            services.AddSwaggerGen(c =>
            {
                c.SwaggerDoc("v1", new Info
                {
                    Version = "v1",
                    Title = "Test API",
                    Description = "Test API.",
                    TermsOfService = "None",
                    Contact = new Contact { Name = "Company", Email = "info@company.com", Url = "http://company.com/" }
                });
                // Set the comments path for the Swagger JSON and UI.
                var xmlFile = $"{Assembly.GetEntryAssembly().GetName().Name}.xml";
                var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
                c.IncludeXmlComments(xmlPath);
                //JWT Authorization https://ppolyzos.com/2017/10/30/add-jwt-bearer-authorization-to-swagger-and-asp-net-core/
                var security = new Dictionary<string, IEnumerable<string>> { { "Bearer", new string[] { } } };
                c.AddSecurityDefinition("Bearer", new ApiKeyScheme
                {
                    Description = "JWT Authorization header using the Bearer scheme. Example: \"Authorization: Bearer {token}\"",
                    Name = "Authorization",
                    In = "header",
                    Type = "apiKey"
                });
                c.AddSecurityRequirement(security);
            });
            //Cookie Authentication https://docs.microsoft.com/en-us/aspnet/core/security/authentication/cookie?view=aspnetcore-2.1&tabs=aspnetcore2x
            services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
                .AddCookie(options =>
                {
                    options.AccessDeniedPath = "/account/unauthorized";
                    options.LoginPath = "/account/login";
                    options.ExpireTimeSpan = TimeSpan.FromHours(24);
                });
            //JWT Authentication https://auth0.com/blog/securing-asp-dot-net-core-2-applications-with-jwts/
            services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
                .AddJwtBearer(options =>
                {
                    options.TokenValidationParameters = new TokenValidationParameters()
                    {
                        ValidateIssuer = true,
                        ValidateAudience = true,
                        ValidateLifetime = true,
                        ValidateIssuerSigningKey = true,
                        ValidIssuer = Configuration["JwtIssuer"],
                        ValidAudience = Configuration["JwtIssuer"],
                        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["JwtKey"]))
                    };
                });
            //CORS configuration https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-2.1
            services.AddCors(options =>
            {
                options.AddPolicy("Cors", builder =>
                {
                    builder.AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod();
                });
            });
            services.Configure<MvcOptions>(options =>
            {
                options.Filters.Add(new CorsAuthorizationFilterFactory("Cors"));
            });
            //Memory Cache configuration => https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory?view=aspnetcore-2.1
            services.AddMemoryCache();
            //Response compression configuration => https://docs.microsoft.com/en-us/aspnet/core/performance/response-compression?view=aspnetcore-2.1
            services.AddResponseCompression();
            services.Configure<GzipCompressionProviderOptions>(options =>
            {
                options.Level = System.IO.Compression.CompressionLevel.Fastest;
            });
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            //Errors configuration
            app.UseDeveloperExceptionPage();
            //Authentication configuration
            app.UseAuthentication();
            //Static files configuration: http://fiyazhasan.me/story-of-file-uploading-in-asp-net-core-part-iii-streaming-files/
            app.UseStaticFiles();
            //Swagger configuration
            app.UseSwagger();
            app.UseSwaggerUI(c =>
            {
                c.RoutePrefix = "api-explorer";
                // Adding the relative path for the virtual directory: https://github.com/domaindrivendev/Swashbuckle/issues/971
                c.SwaggerEndpoint("../swagger/v1/swagger.json", "V1");
            });
            //CORS configuration https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-2.1
            app.UseCors("Cors");
            //Response compression configuration => https://docs.microsoft.com/en-us/aspnet/core/performance/response-compression?view=aspnetcore-2.1
            app.UseResponseCompression();
            //MVC configuration
            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```
### Extending the ETL layer with your own implementation
```cs
using NovusConsulting.Data;

namespace Test.Api.Data
{
    public class EtlLayer : NovusConsulting.Etl.SqlServer.EtlLayer
    {
        public EtlLayer(IDataLayer dataLayer) : base(dataLayer) { }
    }
}
```
### ETL
```cs
using System;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using NovusConsulting.Data.Entities;

namespace Test.Api
{
    public class Program
    {
        public static void Main(string[] args)
        {
            //Seed => https://stackoverflow.com/questions/45885019/asp-net-core-2-get-instance-of-db-context?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa
            var webHost = CreateWebHostBuilder(args).Build();
            var serviceScopeFactory = (IServiceScopeFactory)webHost.Services.GetService(typeof(IServiceScopeFactory));
            using (var scope = serviceScopeFactory.CreateScope())
            {
                try
                {
                    //Seed
                    var services = scope.ServiceProvider;
                    var dataLayer = services.GetRequiredService<NovusConsulting.Data.IDataLayer>();
                    dataLayer.Seed();
                    //ETL Layer
                    var etlLayer = services.GetRequiredService<NovusConsulting.Data.IEtlLayer>();
                    //Schema
                    var schema = new Schema() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, Code = "Test", Name = "Test", Description = "Test", SqlScript = "Test.sql", XmlaScript = "", BackupFile = "Test.bak", DataSetQuery = "SELECT * FROM [Date]" };
                    dataLayer.Add(schema);
                    dataLayer.SaveChanges();
                    etlLayer.DeploySchema(schema.Id);
                    //ETL Process Workflow
                    var etlProcessWorkflow = new EtlProcessWorkflow();
                    etlProcessWorkflow.Id = 0;
                    etlProcessWorkflow.CreatedDateTime = DateTime.Now;
                    etlProcessWorkflow.UpdatedDateTime = DateTime.Now;
                    etlProcessWorkflow.Code = "Test";
                    etlProcessWorkflow.Name = "Test";
                    etlProcessWorkflow.Description = "Test";
                    dataLayer.Add(etlProcessWorkflow);
                    dataLayer.SaveChanges();
                    //ETL Process
                    var etlProcess = new EtlProcess();
                    etlProcess.Id = 0;
                    etlProcess.CreatedDateTime = DateTime.Now;
                    etlProcess.UpdatedDateTime = DateTime.Now;
                    etlProcess.EtlProcessWorkflowId = dataLayer.GetRepository<EtlProcessWorkflow>().GetSingle(x => x.Code == "Test").Id;
                    etlProcess.Code = "Test";
                    etlProcess.Name = "Test";
                    etlProcess.Description = "Test";
                    etlProcess.TableId = dataLayer.GetRepository<Table>().GetSingle(x => x.Code == "Date").Id;
                    //ETL Extraction
                    etlProcess.EtlExtractionCollection.Add(new EtlExtraction() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, Type = "microsoftexcel", File = "date.xlsx", Url = "", ConnectionString = "", Query = "", Body = "", Node = "", Headers = "", RequestType = "", Order = 1 });
                    //ETL Mapping Rule
                    etlProcess.EtlMappingRuleCollection.Add(new EtlMappingRule() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, SourceColumn = "Id", DestinationColumn = "Id", Length = 0, ForeignKeyTable = "", ForeignKeyColumn = "", ForeignKeyComparableColumn = "", ForeignKeyNotFoundHandler = "", Order = 1 });
                    etlProcess.EtlMappingRuleCollection.Add(new EtlMappingRule() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, SourceColumn = "Day", DestinationColumn = "Day", Length = 0, ForeignKeyTable = "", ForeignKeyColumn = "", ForeignKeyComparableColumn = "", ForeignKeyNotFoundHandler = "", Order = 2 });
                    etlProcess.EtlMappingRuleCollection.Add(new EtlMappingRule() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, SourceColumn = "Week", DestinationColumn = "Week", Length = 0, ForeignKeyTable = "", ForeignKeyColumn = "", ForeignKeyComparableColumn = "", ForeignKeyNotFoundHandler = "", Order = 3 });
                    etlProcess.EtlMappingRuleCollection.Add(new EtlMappingRule() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, SourceColumn = "Month", DestinationColumn = "Month", Length = 0, ForeignKeyTable = "", ForeignKeyColumn = "", ForeignKeyComparableColumn = "", ForeignKeyNotFoundHandler = "", Order = 4 });
                    etlProcess.EtlMappingRuleCollection.Add(new EtlMappingRule() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, SourceColumn = "Quarter", DestinationColumn = "Quarter", Length = 0, ForeignKeyTable = "", ForeignKeyColumn = "", ForeignKeyComparableColumn = "", ForeignKeyNotFoundHandler = "", Order = 5 });
                    etlProcess.EtlMappingRuleCollection.Add(new EtlMappingRule() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, SourceColumn = "HalfYear", DestinationColumn = "HalfYear", Length = 0, ForeignKeyTable = "", ForeignKeyColumn = "", ForeignKeyComparableColumn = "", ForeignKeyNotFoundHandler = "", Order = 6 });
                    etlProcess.EtlMappingRuleCollection.Add(new EtlMappingRule() { Id = 0, CreatedDateTime = DateTime.Now, UpdatedDateTime = DateTime.Now, SourceColumn = "Year", DestinationColumn = "Year", Length = 0, ForeignKeyTable = "", ForeignKeyColumn = "", ForeignKeyComparableColumn = "", ForeignKeyNotFoundHandler = "", Order = 7 });
                    //Save changes, load, and clean
                    dataLayer.Add(etlProcess);
                    dataLayer.SaveChanges();
                    etlLayer.Load(etlProcess);
                    etlLayer.CleanSchema(schema.Id);
                }
                catch (Exception exception)
                {
                    var message = string.Format("{0}: {1}", exception.Message, exception.StackTrace);
                    Console.WriteLine(message);
                }
            }
            webHost.Run();
        }

        public static IWebHostBuilder CreateWebHostBuilder(string[] args) => WebHost.CreateDefaultBuilder(args).UseStartup<Startup>();
    }
}
```