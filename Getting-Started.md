<html><body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<p>This page walks you through adding Global Events to a Unity project.</p>
<h2>Requirements</h2>
<p>Before you begin, make sure your project meets these requirements:</p>

Requirement | Version
-- | --
Unity | 6000.3 or newer
UniTask | 2.5.11 or newer


<blockquote>
<p>[!NOTE]
Global Events depends on UniTask. Unity does <strong>not</strong> resolve dependencies of Git-based packages automatically, so UniTask must be installed <strong>before</strong> Global Events. If you install Global Events first, you'll see compile errors until UniTask is added.</p>
</blockquote>
<h2>Installation</h2>
<p>You can install the packages through the <strong>Package Manager</strong> window, or by editing <strong><code>manifest.json</code></strong> directly. Both give the same result, so pick whichever you prefer.</p>
<h3>Option A: Package Manager</h3>
<h4>1. Install UniTask</h4>
<ol>
<li>
<p>In Unity, open <strong>Window → Package Manager</strong>.</p>
</li>
<li>
<p>Click the <strong>+</strong> button in the top-left corner.</p>
</li>
<li>
<p>Choose <strong>Add package from git URL...</strong></p>
</li>
<li>
<p>Enter the following URL and click <strong>Add</strong>:</p>
<pre><code>https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask
</code></pre>
</li>
<li>
<p>Wait for Unity to finish importing and compiling.</p>
</li>
</ol>
<blockquote>
<p>[!TIP]
If your project already uses UniTask, check that it's version <strong>2.5.11</strong> or newer and skip to the next step.</p>
</blockquote>
<h4>2. Install Global Events</h4>
<ol>
<li>
<p>In the Package Manager, click <strong>+ → Add package from git URL...</strong> again.</p>
</li>
<li>
<p>Enter the following URL and click <strong>Add</strong>:</p>
<pre><code>https://github.com/Wezzel-NL/GlobalEvents.git
</code></pre>
</li>
<li>
<p>Wait for Unity to finish importing and compiling.</p>
</li>
</ol>
<h3>Option B: Edit <code>manifest.json</code></h3>
<ol>
<li>
<p>Close Unity (or make sure it isn't compiling).</p>
</li>
<li>
<p>Open <code>Packages/manifest.json</code> in your project folder.</p>
</li>
<li>
<p>Add both packages to the <code>dependencies</code> block:</p>
<pre><code class="language-json">{
  "dependencies": {
    "com.cysharp.unitask": "https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask",
    "com.wezzelnl.globalevents": "https://github.com/Wezzel-NL/GlobalEvents.git"
  }
}
</code></pre>
<p>Keep any other entries that are already in the <code>dependencies</code> block. Just add these two lines alongside them.</p>
</li>
<li>
<p>Save the file and return to Unity. The packages are downloaded and imported automatically.</p>
</li>
</ol>
<h2>Locking to a specific version</h2>
<p>By default, a Git URL installs the latest commit on the default branch. To keep your project on a known version, append a tag or commit hash to the URL with <code>#</code>:</p>
<pre><code>https://github.com/Wezzel-NL/GlobalEvents.git#1.0.0
</code></pre>
<p>This works in both the Package Manager and <code>manifest.json</code>. See the [[Changelog]] for the available versions.</p>
<h2>Verifying the installation</h2>
<p>Once Unity has finished compiling:</p>
<ol>
<li>Open <strong>Window → Package Manager</strong> and select <strong>In Project</strong> from the packages dropdown.</li>
<li>Check that both <strong>UniTask</strong> and <strong>Global Events</strong> are listed.</li>
<li>Check the <strong>Console</strong> for compile errors. If it's clean, you're ready to go.</li>
</ol>
<h2>Troubleshooting</h2>
<p><strong>Compile errors mentioning <code>Cysharp</code> or <code>UniTask</code></strong>
UniTask isn't installed, or is older than 2.5.11. Install or update it as described in <a href="#1-install-unitask">Install UniTask</a>.</p>
<p><strong>"Unable to add package" or Git errors in the Package Manager</strong>
Unity needs <a href="https://git-scm.com/downloads">Git</a> installed and available on your system <code>PATH</code> to install packages from Git URLs. Install Git, restart Unity and the Unity Hub, then try again.</p>
<h2>Next steps</h2>
<p>You're all set up. Learn how to use the API:</p>
<ul>
<li><strong>[[Listening Events]]</strong> – subscribe to events, both synchronous and async.</li>
<li><strong>[[Invoking Events]]</strong> – raise events from sync or async code.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Getting Started

This page walks you through adding Global Events to a Unity project.

## Requirements

Before you begin, make sure your project meets these requirements:

| Requirement | Version |
| --- | --- |
| Unity | **6000.3** or newer |
| [[UniTask](https://github.com/Cysharp/UniTask)](https://github.com/Cysharp/UniTask) | **2.5.11** or newer |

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
> If your project already uses UniTask, check that it's version **2.5.11** or newer and skip to the next step.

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

## Locking to a specific version

By default, a Git URL installs the latest commit on the default branch. To keep your project on a known version, append a tag or commit hash to the URL with `#`:

```
https://github.com/Wezzel-NL/GlobalEvents.git#1.0.0
```

This works in both the Package Manager and `manifest.json`. See the [[Changelog]] for the available versions.

## Verifying the installation

Once Unity has finished compiling:

1. Open **Window → Package Manager** and select **In Project** from the packages dropdown.
2. Check that both **UniTask** and **Global Events** are listed.
3. Check the **Console** for compile errors. If it's clean, you're ready to go.

## Troubleshooting

**Compile errors mentioning `Cysharp` or `UniTask`**
UniTask isn't installed, or is older than 2.5.11. Install or update it as described in [[Install UniTask](https://github.com/Wezzel-NL/GlobalEvents/wiki/Getting-Started/_edit#1-install-unitask)](#1-install-unitask).

**"Unable to add package" or Git errors in the Package Manager**
Unity needs [[Git](https://git-scm.com/downloads)](https://git-scm.com/downloads) installed and available on your system `PATH` to install packages from Git URLs. Install Git, restart Unity and the Unity Hub, then try again.

## Next steps

You're all set up. Learn how to use the API:

- **[[Listening Events]]** – subscribe to events, both synchronous and async.
- **[[Invoking Events]]** – raise events from sync or async code.