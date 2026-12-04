# Proyecto Tamalito

An ITAM team project for a fictional tamale and atole shop. Customers place orders through a web storefront, while staff use a Windows desktop app to take orders and manage sales, inventory, and employees according to their role. Both apps share one SQL Server database.

| Workflow | Preview |
| --- | --- |
| Desktop order entry | <img src="docs/screenshots/wpf-order.png" alt="WPF order screen with product tiles, quantities, and an order summary" width="690"> |
| Web storefront | <img src="docs/screenshots/web-home.png" alt="Tamalito web storefront featuring tamales" width="690"> |
| Web cart and confirmation | <img src="docs/screenshots/web-cart.png" alt="Web cart showing four line items and a total of 105" width="690"><br><img src="docs/screenshots/web-confirmation.png" alt="Web page thanking the customer after order confirmation" width="690"> |

Additional views: [Desktop welcome](docs/screenshots/wpf-welcome.png), [desktop sign-in](docs/screenshots/wpf-sign-in.png), [employee menu](docs/screenshots/wpf-employee.png), [desktop order confirmation](docs/screenshots/wpf-confirmation.png), and [web sign-in](docs/screenshots/web-sign-in.png).

## Run locally on Windows

### 1. Install the tools

- **Visual Studio Community** with the **.NET desktop development** and **ASP.NET and web development** workloads. Include **IIS Express** and the **.NET Framework 4.7.2 targeting pack**. If Visual Studio cannot find its reference assemblies, install the corresponding Developer Pack. [Developer Pack guide](https://learn.microsoft.com/en-us/dotnet/framework/install/guide-for-developers)
- **SQL Server 2025 Standard Developer**. Select **Basic** for a local default instance. The verified setup uses `localhost` with Windows Authentication. [SQL Server downloads](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
- **Microsoft ODBC Driver 18 for SQL Server** for the web app. [ODBC driver download](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)
- **SQL Server Management Studio (SSMS)** to initialize and inspect the database. The **SSMS Core Components** installation is sufficient. [SSMS installation guide](https://learn.microsoft.com/en-us/ssms/install/install)

| Visual Studio workloads | SQL Server setup | SSMS setup |
| --- | --- | --- |
| <img src="docs/screenshots/setup-vs-desktop.png" alt="Visual Studio Installer with .NET desktop development selected" width="290"><br>[ASP.NET workload](docs/screenshots/setup-vs-web.png) | <img src="docs/screenshots/setup-sql-server.png" alt="SQL Server Standard Developer installer showing the Basic option" width="290"> | <img src="docs/screenshots/setup-ssms.png" alt="SSMS Installer with only Core Components selected" width="290"> |

### 2. Initialize the shared database

1. Open SSMS and connect to `localhost` using **Windows Authentication**. Keep encryption enabled. If your local development instance presents an untrusted certificate, select **Trust Server Certificate** for that local connection.
2. If `tamalito` does not exist, open [InicializaciónBaseDeDatos.sql](BD_Tamalito/Inicializaci%C3%B3nBaseDeDatos.sql) with **Ctrl+O** and execute the full script with **F5**. It creates the database, tables, relationships, and sample rows. Use a fresh local development database.
3. Check **Messages** for errors, then right-click **Databases → Refresh**. Expand **tamalito → Tables** to see the six application tables.

### 3. Configure both applications

Run this once in PowerShell. It saves the two connection strings as Windows user variables. Both connect to the same local database using Windows credentials. If you installed a named instance, replace `localhost` with your instance address in both strings.

~~~powershell
[Environment]::SetEnvironmentVariable(
    'TAMALITO_SQL_CONNECTION_STRING',
    'Server=localhost;Database=tamalito;Integrated Security=True;Encrypt=True;TrustServerCertificate=True;',
    'User'
)

[Environment]::SetEnvironmentVariable(
    'TAMALITO_ODBC_CONNECTION_STRING',
    'Driver={ODBC Driver 18 for SQL Server};Server=localhost;Database=tamalito;Trusted_Connection=Yes;Encrypt=Yes;TrustServerCertificate=Yes;',
    'User'
)
~~~

You can also set both values through **Edit environment variables for your account → User variables → New**. Restart Visual Studio and stop any existing IIS Express session so the next launch picks up the values. The strings above trust the SQL Server certificate for this local setup.

Before launching either solution, restore NuGet packages in Visual Studio if prompted.

### 4. Launch the WPF desktop app

1. Open [Tamalito.sln](TamalitoWPF/Tamalito.sln) in Visual Studio and press **F5**.
2. Select **Comenzar**. On a fresh seeded database, enter employee ID `1` and sample password `1`.
3. Choose **Tomar Orden**, select products and quantities, and use **Confirmar compra** to save a test order.

### 5. Launch the web storefront

1. Open [tamalitoWeb.sln](TamalitoWEB/tamalitoWeb/tamalitoWeb.sln), select [IIS Express](docs/screenshots/setup-iis-express.png), and press **F5**.
2. The start page is `index.aspx`. Open `https://localhost:44313/index.aspx` using your IIS Express port. In Solution Explorer, right-click `index.aspx` and choose **Set as Start Page** to open it automatically with F5.
3. Register a demo customer using fictional data, then sign in with the assigned numeric ID. Choose quantities, click **Ver Carrito**, and confirm the purchase.

If the site root returns **HTTP 403.14**, open `/index.aspx`. The IIS Express development certificate secures HTTPS between the browser and the web app. SQL Server certificate trust is configured separately in SSMS and in the database connection strings.

### 6. Verify both order flows

In SSMS, inspect `dbo.pedidos` for the new order and `dbo.pedidosProductos` for its product IDs and quantities. Both flows were verified locally on SQL Server 2025. The desktop order was linked to an employee and the web order to a customer.

## Architecture

~~~mermaid
flowchart LR
    Customer["Customer browser"] -->|"HTTP / HTTPS"| IIS["IIS Express"]
    IIS --> Web["TamalitoWEB<br/>ASP.NET Web Forms"]
    Staff["Store staff"] --> Desktop["TamalitoWPF<br/>Windows desktop app"]
    Web -->|"ADO.NET ODBC + Driver 18"| DB[("SQL Server<br/>tamalito")]
    Desktop -->|"ADO.NET SqlClient"| DB
~~~

### Database schema

![Tamalito database schema showing the six tables and their relationships](BD_Tamalito/Diagrama_BD.png)

### Technologies

C# is the language used by both apps. .NET (pronounced “dotnet”) is Microsoft’s platform for running applications and providing libraries for tasks such as working with files and databases. Both apps target .NET Framework 4.7.2, the Windows framework used by this project. Modern .NET evolved from .NET Core. The repository’s dotnet prefix refers to the platform family.

| Technology | Role in this project |
| --- | --- |
| **WPF (Windows Presentation Foundation)** | Builds the Windows desktop interface. XAML defines the windows and controls, Material Design libraries style them, and C# code-behind handles actions such as clicking a button. |
| **ASP.NET Web Forms** | Builds the web storefront. The server runs C# page handlers for requests to the .aspx pages and sends generated HTML to the browser, where CSS and JavaScript handle presentation and interaction. |
| **IIS Express** | Hosts the Web Forms app locally. Visual Studio starts it when you run the web project, and it receives HTTP or HTTPS requests from the browser. |
| **ADO.NET, SqlClient, and ODBC** | ADO.NET provides the data access APIs. WPF uses System.Data.SqlClient to connect to SQL Server. Web Forms uses System.Data.Odbc with Microsoft ODBC Driver 18. ODBC stands for Open Database Connectivity. |
| **SQL Server** | The shared database engine. It stores customers, employees, products, orders, and order line items. |

When an employee confirms a purchase, the WPF button calls C# code that saves the order through SqlClient. On the web, the browser sends the request to IIS Express. Web Forms runs the C# handler, which saves the order through ODBC to the same SQL Server database.

Source directories: [TamalitoWEB](TamalitoWEB/), [TamalitoWPF](TamalitoWPF/), and [BD_Tamalito](BD_Tamalito/).

## Credits

Built for the Desarrollo de Aplicaciones Informáticas course at Instituto Tecnológico Autónomo de México (ITAM) by [Diego Hernández Delgado](https://github.com/DiegoHuesos), [Ángel Zatarain López](https://github.com/angelzatarain), and José Carlos López, with instruction from [Dra. Ana Lidia Franzoni](https://www.linkedin.com/in/ana-lidia-franzoni-5b19429).

## License

[MIT](LICENSE)
