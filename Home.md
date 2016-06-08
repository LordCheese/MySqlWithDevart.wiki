I have used [Devart's dotConnect for Oracle](https://www.devart.com/dotconnect/oracle/), and I have found it to be excellent. Its support for Entity Framework 6 code-first has been very good, and it massively simplified the setup. So, I would like to try it out for MySQL as well. For this sample, I'm using the Devart dotConnect for MySQL Professional trial.

## What you need
- Visual Studio 2013+ (I used Visual Studio 2015 Community)
- Devart dotConnect for MySQL ([download here](https://www.devart.com/dotconnect/mysql/download.html)) 
- Any MySQL server variant (I'm using an instance of [MariaDB](https://mariadb.org/) on Amazon RDS)

# Using dotConnect
To start with, create an ASP.NET 4.5.2+ project):
![Create MySqlWithDevart solution](http://i.imgur.com/YeaRG4R.png?2 "Create MySqlWithDevart solution") 

In the templates section, choose the MVC template. Also set the Authentication type to "No Authentication", and click OK:
![Choose MVC](http://i.imgur.com/YYBpSO1.png?2 "Choose MVC") 

Now that the solution has been created, in the Solution Explorer: right-click on References and go to Add Reference:
![Add reference](http://i.imgur.com/WRr4EBU.png?1 "Add reference") 

In the References menu, add "..\Devart\dotConnect\MySQL\Entity\EF6" items:
![Add EF references](http://i.imgur.com/XoXzUSN.png?1 "Add EF references") 

And the general "..\Devart\DotConnect\MySQL" items:
![Add Devart references](http://i.imgur.com/ChuoUuo.png?1 "Add Devart references") 

Now, we will need to install Entity Framework from NuGet. In the NuGet Package Manager Console in Visual Studio, type in the following to install the latest version of Entity Framework 6:

    Install-Package EntityFramework

Now that Entity Framework is installed, we need to add the Devart MySQL provider. In the web.config file, find the <EntityFramework> section. In the <providers> section, add the following line:

    <provider invariantName="Devart.Data.MySql" type="Devart.Data.MySql.Entity.MySqlEntityProviderServices, Devart.Data.MySql.Entity.EF6" />

Which should look like:
![EF provider](http://i.imgur.com/twLwHeV.png?1 "EF provider") 

Now we can create the DbContext for the connection. Right-click on the Models folder in the Solution Explorer, and click on Add > Add New Item... Choose the "ADO.NET Entity Data Model" template, and enter a name for it:
![New data model](http://i.imgur.com/WtXGBqo.png?1 "New data model") 

Click Add, and you will be taken to the Entity Data Model Wizard. If you're going code-first, you would likely just choose "Empty Code First model", however I like to use the "Code First from database" option even if I'm not importing anything, since it creates the connection string for me:
![Code First from database](http://i.imgur.com/Jzi8dhK.png?2 "Code First from database") 

Click Next, and you will move on to choosing the data connection. Here, click on New Connection...:
![New Connection](http://i.imgur.com/oszlp5S.png?1 "New Connection") 

Choose "MySQL Server" for your data source (you will see "dotConnect for MySQL" in the Data provider window):
![Data source](http://i.imgur.com/eQQJlyn.png?1 "Data source") 

In the connection properties window, add in your connection information and click OK:
![Connection info](http://i.imgur.com/7h6DMod.png?1 "Connection info") 

This will take you back to the "Choose your data connection" screen. You will need to choose between storing sensitive data in the connection string or not. Once you have made a selection, click Next:
![Data connection setup](http://i.imgur.com/nxkHOqd.png?1 "Data connection setup") 

The next screen will ask if you want to import anything from the database. Since we're just doing this to build the connection string, just click on Finish here:
![Database objects](http://i.imgur.com/V6XQ8Zz.png?1 "Database objects") 

This will create our DbContext in the Models folder. Next, we will need to enable migrations for the context. In the Package Manager Console, enter the following command and hit Enter:

    Enable-Migrations

This will enable migrations for the context, and create a Migrations folder in your solution. The Migrations folder will have a file named Configuration.cs, which is where you can specify any configuration items for your migrations connection:
![Configuration.cs](http://i.imgur.com/XZk1YRq.png?1 "Configuration.cs") 

To configure Entity Framework to generate SQL correctly when migrating to the database, we will need to make some changes to Configuration.cs. First, in the usings section, add:

    using Devart.Data.MySql.Entity.Migrations;

Next, in the constructor, add:

    this.SetSqlGenerator(MySqlConnectionInfo.InvariantName, new MySqlEntityMigrationSqlGenerator());

### Creating the entities
Now that Entity Framework is set up to use the Devart connector, it's time to create the entities and create a migration. First, add the following classes to your Models folder in the Solution Explorer:

#### Customer.cs
    using System;
    using System.ComponentModel.DataAnnotations;
    using System.ComponentModel.DataAnnotations.Schema;

    namespace MySqlWithDevart.Models
    {
        [Table("Customers")]
        public partial class Customer
        {
            public int CustomerId { get; set; }

            [Required]
            [StringLength(200)]
            public string CustomerName { get; set; }

            public DateTime CreatedDate { get; set; }
        }
    }

#### Product.cs
    using System;
    using System.ComponentModel.DataAnnotations;
    using System.ComponentModel.DataAnnotations.Schema;

    namespace MySqlWithDevart.Models
    {
        [Table("Products")]
        public class Product
        {
            public int ProductId { get; set; }

            [Required]
            [StringLength(5)]
            public string ProductCode { get; set; }

            [Required]
            [StringLength(150)]
            public string Description { get; set; }

            public DateTime CreatedDate { get; set; }

            public DateTime LastModifiedDate { get; set; }
        }
    }

#### Order.cs
    using System;
    using System.ComponentModel.DataAnnotations;
    using System.ComponentModel.DataAnnotations.Schema;

    namespace MySqlWithDevart.Models
    {
        [Table("Orders")]
        public class Order
        {
            public int OrderId { get; set; }

            [Required]
            public int CustomerId { get; set; }

            public virtual Customer Customer { get; set; }

            public DateTime CreatedDate { get; set; }
        }
    }

#### OrderProduct.cs
    using System;
    using System.ComponentModel.DataAnnotations.Schema;

    namespace MySqlWithDevart.Models
    {
        [Table("OrderProducts")]
        public class OrderProduct
        {
            public int OrderProductId { get; set; }

            public int OrderId { get; set; }
            public virtual Order Order { get; set; }

            public int ProductId { get; set; }
            public virtual Product Product { get; set; }

            public DateTime CreatedDate { get; set; }
        }
    }

Now that the entities for the data model are created, we'll need to add them to the DbContext as virtual DbSets. Add the following four lines to your context class:

    public virtual DbSet<Customer> Customers { get; set; }
    public virtual DbSet<Order> Orders { get; set; }
    public virtual DbSet<Product> Products { get; set; }
    public virtual DbSet<OrderProduct> OrderProducts { get; set; }

So that it looks like:
![DbSets](http://i.imgur.com/crUDvD5.png?1 "DbSets") 

### Creating and applying a migration
Now we can create and apply a code-first migration. Open the Package Manager Console, and enter:

    Add-Migration 'InitialMigration'

You will see a response like:
![Add Migration](http://i.imgur.com/QJzU3B0.png?1 "Add Migration") 

Once you see the message, a .cs file will be created in the Migrations folder that describes the migration:
![Migration folder](http://i.imgur.com/VnMXwpd.png?1 "Migration folder") 

The next step is to apply the migration to the database specified in the connection string. In the Package Manager Console, enter the following command:

    Update-Database

This will run all migrations against the database that the database hasn't received yet (as per what it finds in the __Migrations table):
![Update database](http://i.imgur.com/Tgimh2G.png?1 "Update database") 

Now you can connect to the database with any data tool compatible with MySQL, and you will see your classes migrated as tables in the database:
![Tables](http://i.imgur.com/WARYYzc.png?1 "Tables") 

## Conclusion
So far, I strongly recommend Devart's various connectors for the different database engines. I haven't tried using any of Devart's other functionality, but the basic Entity Framework connector support in dotConnect is excellent and removes many of the setup headaches with other options. 

You can find the documentation for Devart dotConnect for MySQL [here](https://www.devart.com/dotconnect/mysql/docs/). You can find the sample code for this on GitHub [here](https://github.com/LordCheese/MySqlWithDevart/tree/v1.0).