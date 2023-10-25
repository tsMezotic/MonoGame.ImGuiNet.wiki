At the moment, the package is best downloaded directly and then manually configured as below.

Create a new Monogame Windows Desktop Application. Mine is called ImGuiTest:

![mgdimgui1](https://github.com/Mezo-hx/MonoGame.ImGuiNet/assets/14282301/a3372fa3-8ca5-48ba-89c5-2685f8de6b35)

Download the MonoGame.ImGuiNet project by selecting the <> Code ▼ button in GitHub and then download the project as a zip file:

![mgdimgui2](https://github.com/Mezo-hx/MonoGame.ImGuiNet/assets/14282301/4d68349d-7c17-4c2d-8544-d08e75b79167)

You can technically unzip this anywhere you like, but we’d strongly recommend doing it in your solution folder, like this:

![mgdimgui3](https://github.com/Mezo-hx/MonoGame.ImGuiNet/assets/14282301/4b9e4e21-818a-45d4-b3a3-d07ad1e85cb6)

With the unzipped project inside your test project, right click on the Solution and select Add -> Existing Project…

![mgdimgui4](https://github.com/Mezo-hx/MonoGame.ImGuiNet/assets/14282301/fdbc00a2-1e70-4794-b290-4b717b2a8afc)

And then find and select the .csproj file in the MonoGame.ImgGuiNet project:

![mgdimgui5](https://github.com/Mezo-hx/MonoGame.ImGuiNet/assets/14282301/1175f01b-297f-48f0-814f-8fdb56a7ce74)

Your Solution Explorer shoud show now show both your main game project and the Monogame.ImGuiNet project as follows:

![mgdimgui5b](https://github.com/Mezo-hx/MonoGame.ImGuiNet/assets/14282301/b851de00-d704-46c8-acd5-5b4746db0459)

Now add a project reference to your main game project by right-clicking your game project and then selecting Add -> Project Reference:

![mgdimgui6](https://github.com/Mezo-hx/MonoGame.ImGuiNet/assets/14282301/91266b7c-8f75-4cee-9305-4b1815da0e7b)

Finally select the checkbox that should appear in the entry for MonoGame.ImgGuiNet:

![mgdimgui7](https://github.com/Mezo-hx/MonoGame.ImGuiNet/assets/14282301/2d164290-2094-4484-82f9-a6f82c8eb7cc)

At last we’re [ready to code](SampleImplementation)!