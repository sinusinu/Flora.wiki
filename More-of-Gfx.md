We've seen some `Gfx` functions used to draw `Texture`, setting color, etc.

`Gfx` is a static instance provided by Flora. It provides graphics-related functions.

Let's take a look at the functions of `Gfx`!

## SetColor

`Gfx.SetColor(Color);`<br/>
`Gfx.SetColor(float, float, float, float);`<br/>
`Gfx.SetColor(byte, byte, byte, byte);`

Sets the current drawing color.<br/>
All the textures drawn after this function call will be "tinted" with the color set with this function.<br/>
`float` overload expects value of `0 ~ 1` range, while `byte` overload excepts value of `0 ~ 255` range.

## GetColor

`Color color = Gfx.GetColor();`

Gets the current drawing color.

## GetClientSize

`(int width, int height) = Gfx.GetClientSize();`

Gets the size of the window.

## SetClientSize

`Gfx.SetClientSize(int width, int height);`

Sets the size of the window. Does nothing when on fullscreen.

## SetWindowMode

`Gfx.SetWindowMode(WindowMode);`

Sets the window mode. Available modes are:
- `WindowMode.Windowed`
- `WindowMode.Borderless`
- `WindowMode.Exclusive`

## SetView

`Gfx.SetView(View);`

[[Sets the view.|Using View]]

## TranslateScreenPointToViewPoint

`(int vx, int vy) = Gfx.TranslateScreenPointToViewPoint(sx, sy);`

Translates screen coordinates to view coordinates.<br/>
Mouse events will give you screen coordinates - which might be misreading when using view.<br/>
This function converts screen coordinates to view coordinates of currently active view.

## Begin

`Gfx.Begin();`<br/>
`Gfx.Begin(byte, byte, byte);`<br/>
`Gfx.Begin(float, float, float);`<br/>
`Gfx.Begin(Color);`

Clear the screen and starts drawing state.<br/>
All `Draw` calls must be in between `Begin` and `End`.<br/>
Receives optional clear color. If not given, screen will be cleared with current drawing color.

## Draw

`Gfx.Draw(Texture, float, float, float, float, double, float, float, FlipMode);`<br/>
`Gfx.Draw(TextureRegion, float, float, float, float, double, float, float, FlipMode);`

[[Draws the texture.|Drawing Textures]]

## End

`Gfx.End()`

Display drawn screen and finishes drawing state.<br/>
If Vsync is enabled, Syncing will happen on this function.