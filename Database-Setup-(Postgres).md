## Connection

### Program.cs
In the Program.cs file add
```c#
builder.Services.AddDbContext<AppDbContext>(options => options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));
```

### appsettings.json
```json
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=YourDB;Username=YourUsername;Password=YourPassword"
  },
```