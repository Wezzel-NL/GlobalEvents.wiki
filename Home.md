# Global Events

[![[Unity 6000.3+](https://unity.com/)](https://img.shields.io/badge/Unity-6000.3%2B-black?logo=unity)](https://unity.com/)
[![[License: MIT](https://github.com/Wezzel-NL/GlobalEvents/blob/main/LICENSE)](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Wezzel-NL/GlobalEvents/blob/main/LICENSE)

**A low-allocation global event system for Unity.**

Global Events lets you connect classes through a lightweight, event-based architecture. Instead of wiring up direct references between systems, components raise and listen to global events, which keeps your code decoupled, easier to test and easier to extend.

## Features

- **Decoupled architecture** – systems communicate through events instead of direct references.
- **Allocation-free synchronous events** – raising and handling synchronous events produces no garbage, keeping the GC quiet during gameplay.
- **Async support** – async events are built on [[UniTask](https://github.com/Cysharp/UniTask)](https://github.com/Cysharp/UniTask) to keep overhead low. Async code does allocate, so use synchronous events on hot paths where every allocation counts.
- **Simple API** – minimal setup to start sending and receiving events.

## Requirements

- Unity **6000.3** or newer
- [[UniTask](https://github.com/Cysharp/UniTask)](https://github.com/Cysharp/UniTask) **2.5.11** or newer

## Where to go next

### 🚀 New to Global Events?

Head over to **[[Getting Started]]** to install the package and its UniTask dependency, then define your first event.

Once you're set up, these pages cover the two halves of the API:

- **[[Listening Events]]** – subscribe to events, both synchronous and async.
- **[[Invoking Events]]** – raise events from sync or async code.

### 📝 Upgrading or checking what's new?

The **[[Changelog]]** lists every release, including new features, fixes and breaking changes.

## Contributing

Issues and pull requests are welcome. If you find a bug or have a feature request, please [[open an issue](https://github.com/Wezzel-NL/GlobalEvents/issues)](https://github.com/Wezzel-NL/GlobalEvents/issues).

## License

This project is licensed under the [[MIT License](https://github.com/Wezzel-NL/GlobalEvents/blob/main/LICENSE)](https://github.com/Wezzel-NL/GlobalEvents/blob/main/LICENSE).

© WezzelNL