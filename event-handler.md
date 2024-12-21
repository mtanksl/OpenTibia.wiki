# Introduction

`Commands` may generate `events`, which can be listened by `Event Handlers`. 

# Example

Let's listen to the `PlayerLoginEventArgs`, which occurs when any player logs in the game.

```cs
public class PlayerLoginScripts : Script
{
    private Guid playerLogin;

    public override void Start()
    {
        playerLogin = Context.Server.EventHandlers.Subscribe<PlayerLoginEventArgs>( (context, e) =>
        {
            Context.Server.Logger.WriteLine(e.Player.Name + " login.", LogLevel.Information);

            return Promise.Completed;
        } );
    }

    public override void Stop()
    {
        Context.Server.EventHandlers.Unsubscribe(playerLogin);
    }
}
```

# Global events

You can listen to some global events and react accordingly, for example, `GlobalRealClockTickEventArgs` is fired every 1 minute. `GlobalTibiaClockTickEventArgs` is fired every 1 in-game minute (2.5 seconds). `GlobalTickEventArgs` is fired every 100 milliseconds (10 times in 1 second) and can be used by NPCs and monsters to update its internal state. `GlobalSpawnEventArgs` is fired every 10 seconds. `GlobalEnvironmentLightEventArgs` is fired every 10 seconds. `GlobalPingEventArgs` is fired every 10 seconds.

Note: There is some time imprecision.