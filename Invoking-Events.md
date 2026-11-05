Invoking (or *raising*) an event notifies every listener that's registered for that event type. The code that invokes an event doesn't need to know who's listening, or whether anyone is listening at all.

This page uses the events from [[Defining Events]] and the listeners from [[Listening Events]].

## Invoking global events

To invoke a global event, create an instance of the event and pass it to `GlobalEvent.Invoke()`:

```csharp
using UnityEngine;

public class Player : MonoBehaviour
{
    public void TakeDamage(int damage, Vector3 hitPoint)
    {
        var evt = new PlayerDamagedEvent(damage, hitPoint);
        GlobalEvent.Invoke(evt);
    }
}
```

The call is synchronous: every listener runs right away, and `Invoke` returns once they've all finished. Raising and handling global events doesn't allocate, so it's safe to do on hot paths.

### Events without parameters

Events without parameters are invoked the same way. You can also create the event inline:

```csharp
using UnityEngine;

public class PauseController : MonoBehaviour
{
    public void Pause()
    {
        GlobalEvent.Invoke(new GamePausedEvent());
    }

    public void Resume()
    {
        GlobalEvent.Invoke<GameResumedEvent>(new());
    }
}
```

## Invoking async global events

Async events are invoked **the same way as [global events](#invoking-global-events)**: create an instance of the event and pass it to `GlobalEvent`. There are two differences:

- Use **`GlobalEvent.InvokeAsync()`**, which returns a `UniTask`.
- Pass a **`CancellationToken`**. It's handed to every async listener, so they can stop their work when it's cancelled.

How you handle the returned `UniTask` depends on where you invoke the event from.

### From an async method

Inside an `async` method, `await` the call. Execution continues once the listeners have finished:

```csharp
using System.Threading;
using Cysharp.Threading.Tasks;
using UnityEngine;

public class LevelSelect : MonoBehaviour
{
    public async UniTask LoadLevel(string sceneName, CancellationToken ct)
    {
        var evt = new LevelLoadRequestedEvent(sceneName, showLoadingScreen: true);
        await GlobalEvent.InvokeAsync(evt, ct);

        Debug.Log($"{sceneName} is ready to play!");
    }
}
```

### From a synchronous method

In a regular (non-async) method, such as a button callback, you can't `await`. Call `.Forget()` on the returned `UniTask` to start the event without waiting for it:

```csharp
using Cysharp.Threading.Tasks;
using UnityEngine;

public class SaveButton : MonoBehaviour
{
    public void OnClick()
    {
        GlobalEvent.InvokeAsync(new SaveGameRequestedEvent(), destroyCancellationToken).Forget();
    }
}
```

`destroyCancellationToken` is a built-in `MonoBehaviour` property that's cancelled when the object is destroyed. It's a good default when you don't have a token of your own.

> [!WARNING]
> Don't simply ignore the `UniTask` returned by `InvokeAsync`. Either `await` it or call `.Forget()`. Otherwise exceptions thrown by listeners may go unnoticed.

> [!NOTE]
> Invoking an async event always allocates. For events raised very often, such as every frame, prefer a regular [global event](#invoking-global-events).

## Quick reference

| | Global event | Async global event |
| --- | --- | --- |
| From sync code | `GlobalEvent.Invoke(evt)` | `GlobalEvent.InvokeAsync(evt, ct).Forget()` |
| From async code | `GlobalEvent.Invoke(evt)` | `await GlobalEvent.InvokeAsync(evt, ct)` |
| Allocates | No | Yes |

## Next steps

That covers the whole API. See the **[[Changelog]]** for what's new in each release, or head back [[Home]].
