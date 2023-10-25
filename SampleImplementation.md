For this stage, we will duplicate the larger example from the [Dear Imgui readme](https://github.com/ocornut/imgui/blob/master/docs/README.md#usage) so you can see some of the inherent differences in Monogame from the parent project.

If you have not already configured your game for the MonoGame.ImGuiNet project, you should start with the [Project Setup](Project-Setup) page and then come back here.

# Add the Renderer
First, we must add the following 4 sections of code to the basic Game1.cs.

1. Declare a new variable for the ImgGuiRenderer to the class variables of Game1.cs:
```csharp
public class Game1 : Game
{
    private GraphicsDeviceManager _graphics;
    private SpriteBatch _spriteBatch;
    public static ImGuiRenderer GuiRenderer;
```

2. Instance the GuiRenderer in the Initialise method:
```csharp
protected override void Initialize()
{
    GuiRenderer = new ImGuiRenderer(this);

    base.Initialize();
}
```

3. Rebuild the font atlas in the LoadContent method:
```csharp
protected override void LoadContent()
{
    _spriteBatch = new SpriteBatch(GraphicsDevice);

    GuiRenderer.RebuildFontAtlas();
}
```

4. Call the layout methods after base.Draw in the Draw method:
```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

    base.Draw(gameTime);

    GuiRenderer.BeforeLayout(gameTime);

    GuiRenderer.AfterLayout();
}
```

Think of these last two calls in the same way as MonoGame's `_spriteBatch.Begin` and `_spriteBatch.End` All of our actual drawing of Dear ImGui's elements will happen between these two lines.

# Add a test tool
# Populate the tool