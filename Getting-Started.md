This page walks you through adding Global Events to a Unity project.

## Requirements

Global Events has been tested with the following versions:

| Requirement | Tested version |
| --- | --- |
| Unity | **6000.3** |
| [UniTask](https://github.com/Cysharp/UniTask) | **2.5.11** |

Other versions may work, but these are the ones Global Events is verified against. If you run into problems on a different version, try one of the tested versions first.

> [!NOTE]
> Global Events depends on UniTask. Unity does **not** resolve dependencies of Git-based packages automatically, so UniTask must be installed **before** Global Events. If you install Global Events first, you'll see compile errors until UniTask is added.

## Installation

You can install the packages through the **Package Manager** window, or by editing **`manifest.json`** directly. Both give the same result, so pick whichever you prefer.

### Option A: Package Manager

#### 1. Install UniTask

1. In Unity, open **Window → Package Manager**.
2. Click the **+** button in the top-left corner.
3. Choose **Add package from git URL...**
4. Enter the following URL and click **Add**:

   ```
   https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask
   ```

5. Wait for Unity to finish importing and compiling.

> [!TIP]
> If your project already uses UniTask, you can skip to the next step. The tested version is **2.5.11**.

#### 2. Install Global Events

1. In the Package Manager, click **+ → Add package from git URL...** again.
2. Enter the following URL and click **Add**:

   ```
   https://github.com/Wezzel-NL/GlobalEvents.git
   ```

3. Wait for Unity to finish importing and compiling.

### Option B: Edit `manifest.json`

1. Close Unity (or make sure it isn't compiling).
2. Open `Packages/manifest.json` in your project folder.
3. Add both packages to the `dependencies` block:

   ```json
   {
     "dependencies": {
       "com.cysharp.unitask": "https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask",
       "com.wezzelnl.globalevents": "https://github.com/Wezzel-NL/GlobalEvents.git"
     }
   }
   ```

   Keep any other entries that are already in the `dependencies` block. Just add these two lines alongside them.

4. Save the file and return to Unity. The packages are downloaded and imported automatically.

## Verifying the installation

Once Unity has finished compiling:

1. Open **Window → Package Manager** and select **In Project** from the packages dropdown.
2. Check that both **UniTask** and **Global Events** are listed.
3. Check the **Console** for compile errors. If it's clean, you're ready to go.

## Troubleshooting

**Compile errors mentioning `Cysharp` or `UniTask`**
UniTask isn't installed, or your version isn't compatible. Install it as described in [Install UniTask](#1-install-unitask), or switch to the tested version (**2.5.11**).

**"Unable to add package" or Git errors in the Package Manager**
Unity needs [Git](https://git-scm.com/downloads) installed and available on your system `PATH` to install packages from Git URLs. Install Git, restart Unity and the Unity Hub, then try again.

## Next steps

You're all set up. Learn how to use the API:

- **[[Defining Events]]** – define events for your code.
- **[[Listening Events]]** – subscribe to events, both synchronous and async.
- **[[Invoking Events]]** – raise events from sync or async code.
