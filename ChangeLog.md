All notable changes to Global Events are listed on this page.

## [1.0.0] – 2026-11-05

The first release of Global Events.

### Added

- **Global events:** synchronous, allocation-free events defined as structs implementing `IGlobalEvent`.
- **Async global events:** awaitable events built on [UniTask](https://github.com/Cysharp/UniTask), defined as structs implementing `IAsyncGlobalEvent`.
- **Listening API:** `GlobalEvent.AddListener` / `RemoveListener` for global events, and `GlobalEvent.AddAsyncListener` / `RemoveAsyncListener` for async events.
- **Invoking API:** `GlobalEvent.Invoke` for global events, and `GlobalEvent.InvokeAsync` with `CancellationToken` support for async events.
- Installation through the Unity Package Manager using a Git URL.

Tested with Unity **6000.3** and UniTask **2.5.11**. See [[Getting Started]] to install.
