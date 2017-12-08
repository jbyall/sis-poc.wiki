## Database Setup
1. **Find the following files to locate connection strings:**
    - LegacyData -> app.config
    - SIS.Domain -> app.config
    - SIS.Web -> web.config

2. **Update connection strings as needed for your SQL Server instance**
    - LegacyDbContext -> This is the connection to your existing database
        - Change **Data Source** to your SQL server instance
        - Change **Initial Catalog** to the name of your existing database
    - SisDbContext -> This will be the connection to the new (automatically generated) database.
        - Change **Data Source** to you SQL server instance
        - (optional) Change Initial Catalog if you want the database name to be something different (it can be changed at any time).

3. **Running migrations to create the new database**
    - Right click on the SIS.Domain project and choose "Set as StartUp project"
    - Open the Package Manager Console (Tools > NuGet Package Manager > Package Manager Console)
    - Within Package Manager Console set "Default Project" to SIS.Domain
    - Run the following: PM> update-database


## Run the Web Application Locally
1. Right click on the SIS.Web project
2. Select "Set as StartUp project"
3. Start the debugger by either clicking the "Start" button from the top menu, or press F5

## MVC Conventions
1. **Requests to the server are routed to controllers by name.**
Example:
    - URL format -> http://localhost:#####/[contoller]/[action]
    - Sample URL -> http://localhost:57815/Items/HandoutIndex >> routes to ItemsController.HandoutIndex method 
    - Routing configured in App_Start.RouteConfig.cs

2. **Server executes logic in the method and returns a response (typically an HTML view)**
Example:
    - ItemsController.HandoutIndex returns the HandoutIndex.cshtml view (SIS.Web.Views.Items.HandoutIndex.cshtml)
    - View convention examples:
        - Controller = Items, Method = HandoutIndex
        - return View() Response will be HandoutIndex.cshtml (Views >> Items >> HandoutIndex.cshtml)
        - return View(model) Response will be the HandoutIndex.cshtml view (model object used to render view data)
        - return View("Test") Response will be Test.cshtml (Views >> Items >> Test.cshtml)
        - return View("Test", model) Response will be the Test.cshtml view (model object used to render view data)
	
	
3. **Make requests with Ids and query parameters**
+ **Example with Ids:**
    - URL format: http://localhost:#####/[controller]/[action]/[id]
    - Sample URL: http://localhost:57815/Items/Details/10326 >> routes to ItemsController.Details method and provides the id parameter
+ **Example with query parameters:**
    - URL format: http://localhost:#####/[controller]/[action]?[parm=value]
    - Sample URL: http://localhost:57815/Items/HandoutIndex?message=success >> routes to ItemsController.HandoutIndex and provides the message parameter

## Connection String Example
```
<add name="ExampleDbContext" connectionString="Data Source=Example.Server.domain.com;Initial Catalog=SampleDbName;uid=sampleuser;password=password;" providerName="System.Data.SqlClient"/>
```

## Create DB User Scripts in SSMS
Create login via: {server name} >> Security >> Logins (right-click) >> New Login...

```
CREATE LOGIN sampleuser
    WITH PASSWORD = 'password'
GO
```

Create user via: {server name} >> {db  name} >> Security >> Users (right-click) >> New User...
```
CREATE USER sampleuser
    FOR LOGIN sampleuser
GO
```

Add user to the database owner role
```
EXEC sp_addrolemember N'db_datareader', N'sampleuser'
EXEC sp_addrolemember N'db_datawriter', N'sampleuser'
EXEC sp_addrolemember N'db_ddladmin', N'sampleuser'
GO
```

## Learning Resources
1. Comprehensive MVC tutorial with EntityFramework
    - https://app.pluralsight.com/library/courses/mvc4-building
2. EntityFramework tutorials
    - https://app.pluralsight.com/library/courses/entity-framework5-getting-started
    - https://app.pluralsight.com/library/courses/entity-framework-6-getting-started
	

## Publish from Visual Studio 2015
1. Follow the steps provided on [this tutorial](http://www.c-sharpcorner.com/UploadFile/francissvk/how-to-publish-Asp-Net-web-application-using-visual-studio-2/).
2. Copy all contents of the target directory to the IIS server directory
