# How-To: Create Web App with Xamarin Studio
In this tutorial we will create fully-functional well-organized REST-based Web Application project called `MyProject`. Nothing supernatural, just follow this step-by-step instruction.

## Environment
* Mac OS Sierra 10.12.2 - target operating system.
* Xamarin Studio Community v6.1.3 (build 19) - IDE for .NET development on Mac/Linux.
* MAMP 4.0.6 (372) - free and convenient local web server based on Apache (includes the latest PHP and MySQL versions).

## Solution Structure

1. At first we should create a new solution. In Xamarin Studio you should choose your project type. Select `Other | .NET | Library`. Call your solution as your entire idea name (`MyProject` for example) and then set your project's name to `MyProject.Domain`). This project will contain services, we'll talk about it later.
2. Right-click on a solution, select `Add | Add Solution Folder`, call it `Data`.
3. Right-click on this folder, select `Add | Add New Project`. Choose type `Other | .NET | Library` and call it `MyProject.Data.Models`. This project will contain .NET-representations of our database tables.
4. Repeat step 3 to add another project but call it `MyProject.Data.DAL` instead. This project will contain Data Access Layer with direct access to our database.
5. Add another project to the entire solution (like in step 2), choose type `Other | ASP.NET | Empty ASP.NET Project`. Then make sure that checkbox `Web API` is **selected** and click `Next`. Unit testing usage is up to you. Call it `MyProject.Web`. This is our future REST server application.

## Projects Configuration

### MyProject.Data.Models
This project is about to containing .NET-representations for our database tables. Also we will add a public interface which can get access to a database.

1. Right-click on `MyProject.Data.Models` and select `Add | New File...`. Select `General | Empty Interface` type and call your interface `IDBAdapter`. Then copy & paste this code into created file:

 ```csharp
	using System;
	using System.Collections.Generic;
	using System.Linq.Expressions;
	
	namespace MyProject.Data.Models
	{
		/// <summary>
		/// Database access adapter interface.
		/// </summary>
		public interface IDBAdapter : IDisposable
		{
			/// <summary>
			/// Gets all records.
			/// </summary>
			/// <returns>The all records.</returns>
			/// <typeparam name="T">Table model type.</typeparam>
			IEnumerable<T> GetAll<T>() where T : class;
	
			/// <summary>
			/// Gets all records which satisfies the given filtering expression.
			/// </summary>
			/// <returns>The filtered records.</returns>
			/// <param name="predicate">Predicate.</param>
			/// <typeparam name="T">Table model type.</typeparam>
			IEnumerable<T> GetWhere<T>(Expression<Func<T, bool>> predicate) where T : class;
	
			/// <summary>
			/// Gets the first record which satisfies the given filtering expression. If no records found then default value will be returned.
			/// </summary>
			/// <returns>The first filtered value or default value, if no records satisfies the filter.</returns>
			/// <param name="predicate">Predicate.</param>
			/// <typeparam name="T">Table model type.</typeparam>
			T GetFirstOrDefault<T>(Expression<Func<T, bool>> predicate) where T : class;
	
			/// <summary>
			/// Insert the specified item into a DB table.
			/// </summary>
			/// <param name="item">Item to insert.</param>
			/// <typeparam name="T">Table model type.</typeparam>
			void Insert<T>(T item) where T : class;
	
			/// <summary>
			/// Update the specified item in a DB table.
			/// </summary>
			/// <param name="item">Item to update.</param>
			/// <typeparam name="T">Table model type.</typeparam>
			void Update<T>(T item) where T : class;
	
			/// <summary>
			/// Delete the specified item.
			/// </summary>
			/// <param name="item">Item to remove.</param>
			/// <typeparam name="T">Table model type.</typeparam>
			void Delete<T>(T item) where T : class;
		}
	}
 ```

2. Then just add the couple of classes that will represent your database's tables. For simplicity I'd recommend to follow these rules:
 * Name of a class should equal your database's table name except C# naming conventions rules. For example if my table inside MySQL database has `translate` name then my representing class should be named as `Translate`.
 * Name of each table's class property should be the same as the table's column name. For example if my table has columns like integer `translate_id` and boolean `is_active` then my class will look like this:

 ```csharp
	namespace MyProject.Data.Models
	{
	 	public sealed class Translate
		{
			public int translate_id { get; set; }
			public bool is_active { get; set; }
		}
	}
 ```
 
It's enough for this project, let's proceed to the next one.

### MyProject.Data.DAL
This project will contain direct database access classes.

1. At first, right-click on `Packages` inside the project and select `Add Packages`. Install the following packages:
 1. Type `linq2db` in a search field, mark checkbox for this package and install it.
 * Install `linq2db.Core` package.
 * Then add `linq` package that is referencing to your database engine (for example, for MySQL install the `LINQ to MySQL` package). This will also automatically install additional ADO.NET driver for your database engine (for MySQL it will be `MySQL.Data`, for example).
* Right-click on `References` inside the project and select `Edit References`. Using search field find the `MyProject.Data.Models` project we've configured a bit earlier and add reference to it. 
* Add two files to our project using the `General | Empty Class` category:
 * `DBConnection` class will contain mapping schema for all of your tables you've described inside the `MyProject.Data.Models` project. Please do not forget to add new mapping code in this class if you add a new tables representations. Mapping code example for our `translate` table is here:
 
 ```csharp
	using LinqToDB.Data;
	using MyProject.Data.Models;
	
	namespace MyProject.Data.DAL
	{
		/// <summary>
		/// Encapsulates database table schemas mapping.
		/// </summary>
		public sealed class DBConnection : DataConnection
		{
			static DBConnection() 
			{
				var fmb = LinqToDB.Mapping.MappingSchema.Default.GetFluentMappingBuilder();
	
				/* Custom column names example:
				 
				   var itemMappingBuilder = fmb.Entity<Item>()
	                   .HasTableName("Item")
	                   .HasIdentity(x => x.Id)
	                   .HasPrimaryKey(x => x.Id);
	               itemMappingBuilder.Property(x => x.Name).HasColumnName("SomeName"); */
	
				// Tables mapping
	
				fmb.Entity<Translate>()
				   .HasTableName("translate") // table name inside a database
				   .HasPrimaryKey(x => x.translate_id) // primary key field
				   .HasIdentity(x => x.translate_id); // identity field
			}
	
			public DBConnection() : base("DBConfig") // this string is important, do not change it
			{
				
			}
		}
	}
 ```
 * `DBAdapter` class will implement our `IDBAdapter` interface declared in the `MyProject.Data.Models` project. Here is the complete code which you can use right out of a box:

 ```csharp
	using System;
	using System.Collections.Generic;
	using System.Linq;
	using System.Linq.Expressions;
	using LinqToDB;
	
	namespace MyProject.Data.DAL
	{
		public class DBAdapter : Models.IDBAdapter
		{
			public IEnumerable<T> GetAll<T>() where T : class
			{
				using (var db = new DBConnection())
				{
					return db.GetTable<T>().ToList();
				}
			}
	
			public T GetFirstOrDefault<T>(Expression<Func<T, bool>> predicate) where T : class
			{
				using (var db = new DBConnection())
				{
					return db.GetTable<T>().FirstOrDefault(predicate);
				}
			}
	
			public IEnumerable<T> GetWhere<T>(Expression<Func<T, bool>> predicate) where T : class
			{
				using (var db = new DBConnection()) 
				{
					return db.GetTable<T>().Where(predicate).ToList();
				}
			}
	
			public void Insert<T>(T item) where T : class
			{
				using (var db = new DBConnection())
				{
					db.Insert(item);
				}
			}
	
			public void Update<T>(T item) where T : class
			{
				using (var db = new DBConnection())
				{
					db.Update(item);
				}
			}
	
			public void Delete<T>(T item) where T : class
			{
				using (var db = new DBConnection())
				{
					db.Delete(item);
				}
			}
	
			#region IDisposable Support
			bool disposedValue; // To detect redundant calls
	
			protected virtual void Dispose(bool disposing)
			{
				if (!disposedValue)
				{
					if (disposing)
					{
						// dispose managed state (managed objects).
					}
					// free unmanaged resources (unmanaged objects) and override a finalizer below.
					// set large fields to null.
					disposedValue = true;
				}
			}
	
			// This code added to correctly implement the disposable pattern.
			public void Dispose()
			{
				// Do not change this code. Put cleanup code in Dispose(bool disposing) above.
				Dispose(true);
				// uncomment the following line if the finalizer is overridden above.
				// GC.SuppressFinalize(this);
			}
			#endregion
		}
	}
 ```
 
And for now this project's configuration is also finished.
 
### MyProject.Domain
This project will contain services implementing the Proxy design pattern. Each of our services is just a proxy between a database and couple of controllers (we will add them in the last project later). For example, you may have such services as `User`, `Shop`, `Mail`, `Utils`, etc. Each of them will group some tables accessing methods to provide specific logic for your controllers and your application. The most simple project in configuring process.

Let's create the new service called `Utils` for accessing our `translate` database table:

* Right-click on `References` inside the project and add reference to the `MyProject.Data.Models` project.
* Add new empty interface called `IUtilsService` and describe it like this:

 ```csharp
	using MyProject.Data.Models;
	
	namespace MyProject.Domain
	{
		public interface IUtilsService
		{
			/// <summary>
			/// Returns "translate" table row content for the specified primary key.
			/// </summary>
			/// <param name="primaryKey">Primary key.</param>
			Translate Translate(int primaryKey);
		}
	}
 ```

* Add new empty class called `UtilsService` implementing the interface we have created a moment ago. Here is the implementation:

 ```csharp
	using MyProject.Data.Models;
	
	namespace MyProject.Domain
	{
		public sealed class UtilsService : IUtilsService
		{
			IDBAdapter _adapter; // database adapter instance
	
			public UtilsService(IDBAdapter adapter) {
				_adapter = adapter;
			}
	
			public Translate Translate(int primaryKey)
			{
				return _adapter.GetFirstOrDefault<Translate>(x => x.translate_id == primaryKey);
			}
		}
	}
 ```

Now we can proceed to the last project.
 
### MyProject.Web
This is our REST-based web server. It will provide our application's functionality to users with using our services which we have created a moment ago.

* At first let's configure references. Add the following ones:
 * `MyProject.Data.Models`
 * `MyProject.Data.DAL`
 * `MyProject.Domain`
* Then configure packages by adding these ones:
 * `SimpleInjector` - dependency injector, we will need it for referencing our services.
 * `SimpleInjector.Integration.WebApi` - injection package specific for the Web Api projects.
* Open the `Web.config` file and add the following code right after the root `<configuration>` opening tag (do not forget to set valid port, username and password inside this code):

 ```csharp
 	...
	<configuration>
		<connectionStrings>
			<!-- This is connection string specific for the MySQL database, 
				 change it for another database if necessary (valid connection 
				 string can be easily found by Google Search) -->
			<add name="DBConfig" connectionString="Server=localhost;Port=YourMAMPDatabasePort;Database=YourDatabaseName;Uid=YourMAMPDatabaseUsername;Pwd=YourMAMPDatabasePassword;" providerName="MySql.Data.MySqlClient" />
		</connectionStrings>
	...
 ```

* Open the `Global.asax/Global.asax.cs` file and configure it like this:
	
	```csharp
	using System.Web;
	using System.Web.Http;
	using Newtonsoft.Json;
	
	namespace MyProject.Web
	{
		public class Global : HttpApplication
		{
			protected void Application_Start()
			{
				var config = GlobalConfiguration.Configuration;
				var json = config.Formatters.JsonFormatter;
				// configure date strings format to ISO-8601
				json.SerializerSettings.DateFormatString = "yyyy-MM-ddTHH:mm:ssZ";
				json.SerializerSettings.DefaultValueHandling = DefaultValueHandling.IgnoreAndPopulate;
				// remove XML formatter to support only JSON requests
				config.Formatters.Remove(config.Formatters.XmlFormatter);
				// finish configuration
				GlobalConfiguration.Configure(WebApiConfig.Register);
			}
		}
	}
	```
	
* Open the `App_Start/WebApiConfig.cs` file. Its `Register` method should contain all dependencies you are planning to use, for our project we should use our services. This class implementation may look like this:

	```csharp
	using System.Web.Http;
	using MyProject.Data.DAL;
	using MyProject.Data.Models;
	using MyProject.Domain;
	using SimpleInjector;
	using SimpleInjector.Integration.WebApi;
	
	namespace MyProject.Web
	{
		public static class WebApiConfig
		{
			public static void Register(HttpConfiguration config)
			{
				// dependency injection
				var container = new Container();
				container.Register<IDBAdapter, DBAdapter>(Lifestyle.Singleton);
				// services list
				container.Register<IUtilsService, UtilsService>(Lifestyle.Singleton);
				// finish injection
				config.DependencyResolver = new SimpleInjectorWebApiDependencyResolver(container);
	
				// Web API routes
				config.MapHttpAttributeRoutes();
			}
		}
	}
	```

Now we can proceed to our API coding by adding requests, responses and controllers. You can organize it according to your wishes and experience. If you want to consider with my variant you can find it below.

And please be sure to make the `MyProject.Web` project as `Default` for running before start testing.

### Organizing Web API
Project structure:

```
/App_GlobalResources
	AppResources.resx
/App_Start
	WebApiConfig.cs
/Controllers
	UtilsController.cs
/Models
	/Base
		/Error
			ErrorData.cs
			ErrorMessage.cs
		/Request
			BaseRequest.cs
			IRequest.cs
		/Response
			BaseResponse.cs
			IResponse.cs
			IResponseData.cs
	/Requests
		TranslateRequest.cs
	/Responses
		TranslateResponseData.cs
```

#### AppResources.resx

```xml
<?xml version="1.0" encoding="utf-8"?>
<root>
	<resheader name="resmimetype">
		<value>text/microsoft-resx</value>
	</resheader>
	<resheader name="version">
		<value>2.0</value>
	</resheader>
	<resheader name="reader">
		<value>System.Resources.ResXResourceReader, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value>
	</resheader>
	<resheader name="writer">
		<value>System.Resources.ResXResourceWriter, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value>
	</resheader>
	<data name="errors.badRequest">
		<value>Bad Request</value>
	</data>
</root>
```

#### UtilsController.cs

```csharp
using System.Web.Http;
using MyProject.Data.Models;
using MyProject.Domain;

namespace MyProject.Web
{
	[RoutePrefix("utils")]
	public class UtilsController : ApiController
	{
		readonly IUtilsService _service;

		public UtilsController(IUtilsService service)
		{
			_service = service;
		}
		
		// [FromUri()] attribute is extremely important here if you don't want to take NullReferenceException!
		[HttpGet]
		[Route("translate")]
		public IResponse Translate([FromUri()] TranslateRequest req)
		{
			if (!BaseRequest.Validate(req))
			{
				return BaseRequest.CreateErrorResponse(ErrorCode.BadRequest);
			}
			Translate t = _service.Translate(req.Tag);
			var data = new TranslateResponseData(t);

			return BaseRequest.CreateSuccessResponse(data);
		}
	}
}
```

#### ErrorData.cs

```csharp
namespace MyProject.Web
{
	public sealed class ErrorData : IResponseData
	{
		public int Code { get; }
		public string Message { get; }

		public ErrorData(ErrorCode code, string message) 
		{
			Code = (int)code;
			Message = message.Trim();
		}
	}
}
```

#### ErrorMessage.cs

```csharp
using System;
using System.Collections.Generic;
using MyProject.Web.App_GlobalResources;

namespace MyProject.Web
{
	public enum ErrorCode
	{
		BadRequest = 400
	}

	public static class ErrorMessage
	{
		public static readonly Dictionary<int, string> Messages;

		static ErrorMessage()
		{
			Messages = new Dictionary<int, string>()
			{
				{(int)ErrorCode.BadRequest, AppResources.errors_badRequest}
			};
		}
	}
}
```

#### BaseRequest.cs

```csharp
namespace MyProject.Web
{
	public abstract class BaseRequest : IRequest
	{
		public abstract bool IsValid();

		public static IResponse CreateSuccessResponse(IResponseData response)
		{
			return new BaseResponse
			{
				Result = response,
				Error = null
			};
		}

		public static IResponse CreateErrorResponse(ErrorCode code)
		{
			var message = ErrorMessage.Messages[(int)code];

			return new BaseResponse
			{
				Result = null,
				Error = new ErrorData(code, message)
			};
		}

		public static bool Validate(IRequest request)
		{
			return (request != null && request.IsValid());
		}
	}
}
```

#### IRequest.cs

```csharp
namespace MyProject.Web
{
	public interface IRequest
	{
		bool IsValid();
	}
}
```

#### BaseResponse.cs

```csharp
namespace MyProject.Web
{
	public class BaseResponse : IResponse
	{
		public ErrorData Error { get; set; }
		public IResponseData Result { get; set; }
	}
}
```

#### IResponse.cs

```csharp
namespace MyProject.Web
{
	public interface IResponse
	{
		IResponseData Result { get; set; }
		ErrorData Error { get; set; }
	}
}
```

#### IResponseData.cs

```csharp
namespace MyProject.Web
{
	public interface IResponseData { }
}
```

#### TranslateRequest.cs

```csharp
namespace MyProject.Web
{
	public class TranslateRequest : BaseRequest
	{
		public int? PrimaryKey { get; set; }

		public override bool IsValid()
		{
			return PrimaryKey != null;
		}
	}
}
```

#### TranslateResponseData.cs

```csharp
using MyProject.Data.Models;

namespace MyProject.Web
{
	public class TranslateResponseData : IResponseData
	{
		public bool IsActive { get; set; }

		public TranslateResponseData(Translate t)
		{
			if (t != null)
			{
				IsActive = t.is_active;
			}
		}
	}
}
```

### Troubleshooting

1. `"Message":"An error has occurred.","ExceptionMessage":"","ExceptionType":"System.TypeLoadException"`

	This may occur only when working on Mac with Xamarin Studio. You need to copy & paste `MySql.Data.dll` to the `Web` project's `bin` folder. Step-by-step:
	* Copy this file: 
	
		`{SOLUTION_ROOT}/packages/MySql.Data.<your_package_version>/lib/<latest_net_version_folder>/MySql.Data.dll`
	
	* Paste it here:
		
		`{SOLUTION_ROOT}/MyProject.Web/bin`
		
2. `"Message":"An error has occurred.","ExceptionMessage":"Unable to connect to any of the specified MySQL hosts."`

	Just check that our MAMP server is active.