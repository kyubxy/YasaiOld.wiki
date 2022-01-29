Here are some common scenarios you may face whilst using the framework. An effort to better document the code will be done later.

# Toggling fullscreen after initialisation
Although it is possible to fullscreen the application at the start by enabling it in the `GameWindowSettings` object you give to the `Game` constructor, it may not be as obvious to fullscreen the application past this point.

The game class already exposes the OpenTK window object, to enable fullscreen simply modify its `WindowState` property. The following code will do exactly that.

```cs
Window.WindowState = WindowState.FullScreen
```

see [here](https://docs.microsoft.com/en-us/dotnet/api/opentk.windowstate?view=xamarin-ios-sdk-12) for the available window states.

Additionally, the window is also registered as a dependency through the dependency container so you can resolve it at load time and enable fullscreen in most places where load time dependency injection is available.  

```cs
public override void Load(DependencyContainer dependencies)
{
    var window = dependencies.Resolve<GameWindow>();
    window.WindowState = WindowState.Normal
}
```