# Introduction

Every game object (item, monster, npc and player) can have some `Behaviour` attached to it. Behaviour is like Unity's Component. 

# Example

Let the monster talk something every 30 seconds (approximately).

```cs
public class CreatureTalkBehaviour : Behaviour
{
    private string[] sentences;

    public CreatureTalkBehaviour(string[] sentences)
    {
        this.sentences = sentences;
    }

    public override bool IsUnique
    {
        get
        {
            return true;
        }
    }

    private Creature creature;

    private Guid token;

    public override void Start(Server server)
    {
        creature = (Creature)GameObject;

        token = Context.Server.EventHandlers.Subscribe<GlobalCreatureThinkEventArgs>( (context, e) =>
        {
            return Update();
        } );
    }

    private DateTime talkCooldown;

    private Promise Update()
    {
        if (DateTime.UtcNow > talkCooldown)
        {
            var target = Context.Server.GameObjects.GetPlayers()
                .Where(p => creature.Tile.Position.CanHearSay(p.Tile.Position) )
                .FirstOrDefault();

            if (target != null)
            {
                talkCooldown = DateTime.UtcNow.AddSeconds(30);

                return Context.AddCommand(new ShowTextCommand(creature, TalkType.MonsterSay, Context.Server.Randomization.Take(sentences) ) );
            }
            else
            {
                talkCooldown = DateTime.UtcNow.AddSeconds(30);
            }
        }

        return Promise.Completed;
    }

    public override void Stop(Server server)
    {
        Context.Server.EventHandlers.Unsubscribe<GlobalCreatureThinkEventArgs>(token);
    }
}
```