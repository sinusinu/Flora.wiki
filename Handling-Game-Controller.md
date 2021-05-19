###### ⚠️ This document is currently incorrect and will be fixed later.

Handling Game Controller is very similar to [[Handling Keyboard and Mouse]].<br/>
`IControllerHandler` can be used to receive controller events.

Let's take a look!

Begin with [[Simple Program]]:

## MyCore.cs

```cs
using Flora;
using Flora.Gfx;
using Flora.Input;
using Flora.Util;
using System;

namespace FloraTest {
    class MyCore : ApplicationCore, IControllerHandler {  // Note the addition of IControllerHandler
        public override void Prepare() {
            Controller.SetControllerHandler(this);
        }

        public override void Pause() {
            
        }

        public override void Resume() {
            
        }

        public override void Resize(int width, int height) {
            
        }

        public override void Render(float delta) {
            Gfx.Begin(0, 0, 0);
            Gfx.End();
        }

        public override void Cleanup() {

        }

        public void OnAxisMotion(int which, ControllerAxis axis, float value) {
            Console.WriteLine("Controller {0} Axis {1} Moved: {2}", which, Enum.GetName(axis), value);
        }

        public void OnButtonDown(int which, ControllerButton button) {
            Console.WriteLine("Controller {0} Button {1} Pressed", which, Enum.GetName(button));
        }

        public void OnButtonUp(int which, ControllerButton button) {
            Console.WriteLine("Controller {0} Button {1} Released", which, Enum.GetName(button));
        }
    }
}
```

Can you see the similarity?

Make `MyCore` inherit `IControllerHandler`, and set it active with `Controller.SetControllerHandler(this)`.

Then Flora will call these `IControllerHandler` functions:
- OnAxisMotion(int which, ControllerAxis axis, float value)
  - Called when the axis is moved.
  - Axis can be one of `LeftX`, `LeftY`, `RightX`, `RightY`, `TriggerLeft`, `TriggerRight`.
  - `value` ranges from `-1` to `1`.
- OnButtonDown(int which, ControllerButton button)
  - Called when the button is pressed.
- OnButtonUp(int which, ControllerButton button)
  - Called when the button is released.

`which` refers to the ID of each controller. For more information, refer to SDL2's joystick instance ID.