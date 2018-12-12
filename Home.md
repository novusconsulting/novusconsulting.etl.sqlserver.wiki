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
