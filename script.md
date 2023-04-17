# Introduction

Before starting the server, all the classes that implement `Script` are loaded. This is when the pipeline order is set.

# Example

Let's attach a new `Command Handler` to the pipeline.

```cs
public class PlayerSayScripts : IScript
{
    public void Start(Server server)
    {
        server.CommandHandlers.Add(new DisplayMagicEffectHandler() );

        // The order is important
    }

    public void Stop(Server server)
    {
            
    }
}
```