# Create a "Controllers" directory

File HelloController.cs

## Get Request

```c#
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class HelloController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok("Hello world from the first controller");
    }
}
```

[ApiController]
This will mark this class as an Api Controller

[Route("api/[controller]")]
This sets the route to api/hello
The [controller] variable injests the file name e.g HelloController.cs it will then drop all of the string including and past Controller this will leave us with "hello"

[HttpGet]
Indicates this method is a Get Request

Ok("Hello") 
This will then return a 200 status with the message.

## Post
```c#
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class HelloController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok("Hello world from the first controller");
    }

    [HttpPost]
    public IActionResult Post([FromBody] UserInput input)
    {
        return Ok($"Hello, {input.Name}!");
    }
}

public class UserInput
{
    public string Name { get; set;}
}
```

[HttpPost]
Indicates this method is a Post Request

UserInput

User input defines the json structure