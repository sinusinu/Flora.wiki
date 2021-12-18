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

`(int width, int height) = Gfx.GetClientSize();`<br/>
`int width = Gfx.GetClientWidth();`<br/>
`int height = Gfx.GetClientHeight();`

Gets the size of the window.<br/>
Since SDL2 returns both metrics at the same time, `Width`/`Height` functions work by querying both metrics and simply discarding unwanted value.<br/>
If you want to get both width and height, use `GetClientSize()`.

## SetClientSize

`Gfx.SetClientSize(int width, int height);`<br/>
`Gfx.SetClientWidth(int width);`<br/>
`Gfx.SetClientHeight(int height);`

Sets the size of the window. Does nothing when on fullscreen.<br/>
Same warning as `GetClientSize` ones, use `SetClientSize(int, int)` if you want to set both metrics.

## SetWindowMode

`Gfx.SetWindowMode(WindowMode);`

Sets the window mode. Available modes are:
- `WindowMode.Windowed`
- `WindowMode.Borderless`
- `WindowMode.Exclusive`

## SetView

`Gfx.SetView(View);`

[[Sets the view.|Using View]]

## Begin

`Gfx.Begin();`<br/>

Starts the drawing state.<br/>
All drawing calls(`Clear`, `Draw`...) must be placed in between `Begin` and `End`.

## Clear

`Gfx.Clear();`<br/>
`Gfx.Clear(byte, byte, byte);`<br/>
`Gfx.Clear(float, float, float);`<br/>
`Gfx.Clear(Color);`

Clear the screen.<br/>
Receives optional clear color. If not given, screen will be cleared with current drawing color.

## Draw

`Gfx.Draw(Texture, float, float, float, float, double, float, float, FlipMode);`<br/>
`Gfx.Draw(TextureRegion, float, float, float, float, double, float, float, FlipMode);`

[[Draws the texture.|Drawing Textures]]

## End

`Gfx.End()`

Display drawn screen and finishes drawing state.<br/>
If Vsync is enabled, Syncing will happen on this function.