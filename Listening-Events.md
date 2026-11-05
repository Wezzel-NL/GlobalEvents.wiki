A listener is a method that runs whenever a specific event is raised. You register it with `GlobalEvent`, and from then on it's called every time that event is [[invoked|Invoking Events]], wherever in your project that happens.

This page uses the events from [[Defining Events]]. If you haven't defined any events yet, start there.

## Listening to global events

### Writing a listener method

A listener for a global event is a method that:

- returns `void`
- takes a single parameter: the event, passed with the **`in`** modifier

```csharp
void OnPlayerDamaged(in PlayerDamagedEvent evt)
{
    Debug.Log($"Player took {evt.Damage} damage at {evt.HitPoint}");
}
```

The `in` modifier passes the event by read-only reference, so the struct isn't copied for every listener. This is part of what keeps synchronous events allocation-free.

Events without parameters work the same way. You just don't read anything from `evt`:

```csharp
void OnGamePaused(in GamePausedEvent evt)
{
    Time.timeScale = 0f;
}
```

### Adding and removing listeners

Register a listener with `GlobalEvent.AddListener<T>()` and unregister it with `GlobalEvent.RemoveListener<T>()`, where `T` is the event type.

In a `MonoBehaviour`, `OnEnable` and `OnDisable` are the natural places for this. The listener is active only while the component is enabled, and it's cleaned up automatically when the object is disabled or destroyed.

```csharp
using UnityEngine;

public class PlayerHealthUI : MonoBehaviour
{
    void OnEnable()
    {
        GlobalEvent.AddListener<PlayerDamagedEvent>(OnPlayerDamaged);
    }

    void OnDisable()
    {
        GlobalEvent.RemoveListener<PlayerDamagedEvent>(OnPlayerDamaged);
    }

    void OnPlayerDamaged(in PlayerDamagedEvent evt)
    {
        Debug.Log($"Player took {evt.Damage} damage at {evt.HitPoint}");
    }
}
```

> [!IMPORTANT]
> Always remove every listener you add. A listener that's never removed keeps being called after its object is gone, which can cause errors and stops the object from being garbage collected.

### Listening to multiple events

One class can listen to as many events as it needs. Add and remove each listener separately:

```csharp
using UnityEngine;

public class PauseMenu : MonoBehaviour
{
    void OnEnable()
    {
        GlobalEvent.AddListener<GamePausedEvent>(OnGamePaused);
        GlobalEvent.AddListener<GameResumedEvent>(OnGameResumed);
    }

    void OnDisable()
    {
        GlobalEvent.RemoveListener<GamePausedEvent>(OnGamePaused);
        GlobalEvent.RemoveListener<GameResumedEvent>(OnGameResumed);
    }

    void OnGamePaused(in GamePausedEvent evt)
    {
        gameObject.SetActive(true);
    }

    void OnGameResumed(in GameResumedEvent evt)
    {
        gameObject.SetActive(false);
    }
}
```

> [!TIP]
> Pass a named method rather than a lambda. `RemoveListener` needs the same method you passed to `AddListener`, and a lambda written twice creates two different delegates, so the listener would never be removed.

## Listening to async global events

Async listeners work **the same way as [global event listeners](#listening-to-global-events)**: you write a listener method, register it when the component is enabled and remove it when it's disabled. Only the listener's signature and the method names change.

### Writing an async listener method

An async listener is a method that:

- is `async` and returns `UniTask`
- takes **two** parameters: the event (passed normally, without `in`) and a `CancellationToken`

```csharp
async UniTask OnLevelLoadRequested(LevelLoadRequestedEvent evt, CancellationToken ct)
{
    Debug.Log($"Loading {evt.SceneName}...");
    await SceneManager.LoadSceneAsync(evt.SceneName).ToUniTask(cancellationToken: ct);
    Debug.Log($"{evt.SceneName} loaded!");
}
```

The `CancellationToken` comes from whoever invoked the event. Pass it to everything you `await` so that your listener stops when the invoker cancels, for example when the invoking object is destroyed.

### Adding and removing async listeners

Use `GlobalEvent.AddAsyncListener<T>()` and `GlobalEvent.RemoveAsyncListener<T>()`:

```csharp
using System;
using System.Threading;
using Cysharp.Threading.Tasks;
using UnityEngine;

public class AutoSaver : MonoBehaviour
{
    void OnEnable()
    {
        GlobalEvent.AddAsyncListener<SaveGameRequestedEvent>(OnSaveGameRequested);
    }

    void OnDisable()
    {
        GlobalEvent.RemoveAsyncListener<SaveGameRequestedEvent>(OnSaveGameRequested);
    }

    async UniTask OnSaveGameRequested(SaveGameRequestedEvent evt, CancellationToken ct)
    {
        Debug.Log("Saving...");
        await UniTask.Delay(TimeSpan.FromSeconds(1), cancellationToken: ct);
        Debug.Log("Save complete!");
    }
}
```

The same rules apply as for global events: remove every listener you add, and pass a named method rather than a lambda.

## Quick reference

| | Global event | Async global event |
| --- | --- | --- |
| Add | `GlobalEvent.AddListener<T>(listener)` | `GlobalEvent.AddAsyncListener<T>(listener)` |
| Remove | `GlobalEvent.RemoveListener<T>(listener)` | `GlobalEvent.RemoveAsyncListener<T>(listener)` |
| Listener signature | `void Name(in T evt)` | `async UniTask Name(T evt, CancellationToken ct)` |

## Next steps

Your listeners are ready. Learn how to trigger them in **[[Invoking Events]]**.
