If you use the new input system and want to create UI for design reasons (like in-game monitors with the render texture), you'll find that UI Document is still blocking the raycasts, although it renders to the texture.

To stop it doing this you have two options:
1. Switch to the old input system
2. Disable component PanelRaycaster. It will appear inside your EventSystem game object after the EventSystem.Start method is executed. The name of the game object corresponds to the name of PanelSettings you use in the UI Document.

Developers plan to add a simple checkbox to prevent UI Document from blocking raycasts in the future versions.