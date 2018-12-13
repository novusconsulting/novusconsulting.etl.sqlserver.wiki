## What is NovusConsulting.Etl.SqlServer?

**NovusConsulting.Etl.SqlServer** is a C# .NET Core class library. It is an implementation of the ETL layer
for the **NovusConsulting.Data** library utilizing Microsoft SQL Server. It contains the following types:

* NovusConsulting.Etl.SqlServer.EtlLayer
* NovusConsulting.Etl.SqlServer.Exporter
* NovusConsulting.Etl.SqlServer.Extraction
* NovusConsulting.Etl.SqlServer.ExtractRequestModel
* NovusConsulting.Etl.SqlServer.ExtractResponseModel

## Where can I get NovusConsulting.Etl.SqlServer?
You can get it via nuget at https://www.nuget.org/packages/NovusConsulting.Etl.SqlServer/

## How do I use NovusConsulting.Etl.SqlServer?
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
### Defining the application settings in your ASP.NET Core application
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
### Injecting the ETL layer in your ASP.NET Core application
```cs
using System;
using System.IO;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace Test.Api
{
    public class Startup
    {
        private IConfiguration _configuration = null;
        private IHostingEnvironment _hostingEnvironment = null;

        public Startup(IConfiguration configuration, IHostingEnvironment hostingEnvironment)
        {
            _configuration = configuration;
            _hostingEnvironment = hostingEnvironment;
        }

        public IConfiguration Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            //Configuration model
            var configuration = new NovusConsulting.Data.Models.ConfigurationModel()
            {
                JwtKey = _configuration["JwtKey"],
                JwtIssuer = _configuration["JwtIssuer"],
                MasterConnectionString = _configuration["MasterConnectionString"],
                EntityFrameworkConnectionString = _configuration["EntityFrameworkConnectionString"],
                SqlConnectionString = _configuration["SqlConnectionString"],
                FilePath = Path.Combine(_hostingEnvironment.WebRootPath, "files") + @"\",
                Olap = _configuration["Olap"],
                Processor = _configuration["Processor"],
                Localization = _configuration["Localization"],
                UseProxy = Convert.ToBoolean(_configuration["UseProxy"]),
                ProxyUrl = _configuration["ProxyUrl"],
                GeneratePostLogs = Convert.ToBoolean(_configuration["GeneratePostLogs"]),
                GeneratePutLogs = Convert.ToBoolean(_configuration["GeneratePutLogs"]),
                GenerateDeleteLogs = Convert.ToBoolean(_configuration["GenerateDeleteLogs"]),
                GenerateGetLogs = Convert.ToBoolean(_configuration["GenerateGetLogs"]),
                AdministrationSchema = _configuration["AdministrationSchema"],
                UseMemoryCache = Convert.ToBoolean(_configuration["UseMemoryCache"]),
                MemoryCacheDuration = Convert.ToInt32(_configuration["MemoryCacheDuration"]),
                FlexmonsterLicenceKey = _configuration["FlexmonsterLicenceKey"]
            };
            //Data layer configuration
            services.AddScoped<NovusConsulting.Data.IDataLayer>(implementation => new Test.Api.Data.DataLayer(new Test.Api.Data.ApplicationDbContext(configuration.EntityFrameworkConnectionString), configuration));
            //ETL layer configuration
            services.AddScoped<NovusConsulting.Data.IEtlLayer>(implementation => new Test.Api.Data.EtlLayer(new Test.Api.Data.DataLayer(new Test.Api.Data.ApplicationDbContext(configuration.EntityFrameworkConnectionString), configuration)));

            services.Configure<CookiePolicyOptions>(options =>
            {
                // This lambda determines whether user consent for non-essential cookies is needed for a given request.
                options.CheckConsentNeeded = context => true;
                options.MinimumSameSitePolicy = SameSiteMode.None;
            });


            services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_2);
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }
            else
            {
                app.UseExceptionHandler("/Home/Error");
            }

            app.UseStaticFiles();
            app.UseCookiePolicy();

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
### Applying the ETL operations in your ASP.NET Core application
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