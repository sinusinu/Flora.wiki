Let's set some configuration on our application!

As you've seen, there is a `ApplicationConfiguration` object that gets fed into `new FloraApplication(core, config)` on `Program.cs`.

`ApplicationConfiguration` contains various launch configurations that your application can use, so you should look into it.

Begin with [Simple Program](https://github.com/sinusinu/Flora/wiki/Simple-Program):

## Program.cs

```cs
using Flora;
using System;

using static Flora.ApplicationConfiguration;

namespace FloraTest {
    class Program {
        static void Main(string[] args) {
            ApplicationConfiguration config = new ApplicationConfiguration();
            config.width = 1280;
            config.height = 720;
            config.windowTitle = "My Awesome Game";
            config.windowFlags = FloraWindowFlags.Shown | FloraWindowFlags.Resizable;
            config.renderFlags = FloraRenderFlags.Accelerated | FloraRenderFlags.Vsync;
            MyCore core = new MyCore();
            new FloraApplication(core, config);
        }
    }
}
```

Currently `ApplicationConfiguration` has 5 variables that can be set.
- `width` and `height` sets the size of window.
- `windowTitle` sets the title of the window.
- `windowFlags` is a bitmask that is used in creating window.
  - `FloraWindowFlags.Shown` makes window visible.
  - `FloraWindowFlags.Hidden` makes window invisible.
  - `FloraWindowFlags.Maximized` makes window maximized at start.
  - `FloraWindowFlags.Minimized` makes window minimized at start. Be aware that `ApplicationCore.Render` will not be called when the window is minimized.
  - `FloraWindowFlags.Resizable` makes window resizable.
  - `FloraWindowFlags.Borderless` makes window borderless.
  - Default value is `FloraWindowFlags.Shown`.
- `renderFlags` is a bitmask that is used in creating renderer.
  - `FloraRenderFlags.Software` makes Flora to use software renderer. Only use when troubleshooting.
  - `FloraRenderFlags.Accelerated` makes Flora to use hardware-accelerated renderer. Use this whenever possible.
  - `FloraRenderFlags.Vsync` makes renderer sync in display refresh rate(a.k.a. V-sync).
  - Default value is `FloraRenderFlags.Accelerated | FloraRenderFlags.Vsync`.