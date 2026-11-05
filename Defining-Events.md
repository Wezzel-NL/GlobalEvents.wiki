Before you can listen to or raise an event, you need to define it. An event is a small `struct` that describes *what happened* and carries any data that listeners need.

There are two kinds of events:

- **[Global events](#global-events)** – synchronous and allocation-free. Use these by default.
- **[Async global events](#async-global-events)** – awaitable and built on UniTask, for listeners that need to do asynchronous work.

Every event:

- **Must be a `struct`.**
- **Must implement `IGlobalEvent` or `IAsyncGlobalEvent`.**
- **May have parameters, although this is not a requirement**

Because events are structs, raising and handling them doesn't allocate extra heap memory, which keeps the garbage collector quiet during gameplay.

## Global events
 
Global events are normal flavour of event. They are not async and do not allocate heap memory on invocation.

### Example: event with parameters

Use get-only properties for the parameters and set them in a constructor:

```csharp
using UnityEngine;

public struct PlayerDamagedEvent : IGlobalEvent
{
    public int Damage { get; }
    public Vector3 HitPoint { get; }

    public PlayerDamagedEvent(int damage, Vector3 hitPoint)
    {
        Damage = damage;
        HitPoint = hitPoint;
    }
}
```

```csharp
public struct ScoreChangedEvent : IGlobalEvent
{
    public int OldScore { get; }
    public int NewScore { get; }

    public ScoreChangedEvent(int oldScore, int newScore)
    {
        OldScore = oldScore;
        NewScore = newScore;
    }
}
```

### Example: event without parameters

Not every event needs data. Sometimes knowing that something happened is enough. In that case, the event can be an empty struct:

```csharp
public struct GamePausedEvent : IGlobalEvent { }
```

```csharp
public struct GameResumedEvent : IGlobalEvent { }
```

## Async global events

This lets listeners `await` work, such as loading a scene, playing an animation or waiting for a delay, before the event is considered handled.

> [!WARNING]
> Async events **may allocate**, because of the async machinery behind them. UniTask keeps the overhead low, but it's easy to create heap allocations yourself. Use regular [global events](#global-events) on hot paths where every allocation counts, such as code that runs every frame.

### Examples

```csharp
public struct LevelLoadRequestedEvent : IAsyncGlobalEvent
{
    public string SceneName { get; }
    public bool ShowLoadingScreen { get; }

    public LevelLoadRequestedEvent(string sceneName, bool showLoadingScreen)
    {
        SceneName = sceneName;
        ShowLoadingScreen = showLoadingScreen;
    }
}
```

```csharp
public struct SaveGameRequestedEvent : IAsyncGlobalEvent { }
```

## Organizing your events

You can put event definitions wherever you like. Global Events doesn't care which file an event lives in.

**One file for all events.** This is handy for small projects, because every event is in one place:

```csharp
// GameEvents.cs
using UnityEngine;

public struct PlayerDamagedEvent : IGlobalEvent
{
    public int Damage { get; }
    public Vector3 HitPoint { get; }

    public PlayerDamagedEvent(int damage, Vector3 hitPoint)
    {
        Damage = damage;
        HitPoint = hitPoint;
    }
}

public struct GamePausedEvent : IGlobalEvent { }
public struct GameResumedEvent : IGlobalEvent { }

public struct SaveGameRequestedEvent : IAsyncGlobalEvent { }
```

**Multiple files.** This scales better as a project grows. You can use one file per event, or group events by feature:

```
Scripts/
└── Events/
    ├── PlayerEvents.cs     // PlayerDamagedEvent, PlayerDiedEvent, ...
    ├── ScoreEvents.cs      // ScoreChangedEvent, ...
    └── LevelEvents.cs      // LevelLoadRequestedEvent, ...
```

## Next steps

Now that you have some events, learn how to use them:

- **[[Listening Events]]** – subscribe to your events.
- **[[Invoking Events]]** – raise your events.
