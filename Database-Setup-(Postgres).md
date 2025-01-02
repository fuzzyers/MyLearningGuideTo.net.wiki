## Connection

### Program.cs
In the Program.cs file add
```c#
builder.Services.AddDbContext<AppDbContext>(options => options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));
```

### appsettings.json

Add the following to your appsettings.json this will allow you to connect to your database

```json
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=YourDB;Username=YourUsername;Password=YourPassword"
  },
```

## Schema

You can program the schema into the app using EntityFrameWorkCore

### Packages
`dotnet tool install --global dotnet-ef`
`dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL`

### Commands
The following command is made to create migration based off of our schema
`dotnet ef migrations add InitialCreate`

The following command will apply the migration to the database
`dotnet ef database update`

### Create a schema

1. Create a new Directory called Data

2. Create a new file called AppDbContext.cs

3. Input this code
```c#
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<User> Users { get; set; } // Example table
}

// This will define the table
public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```
