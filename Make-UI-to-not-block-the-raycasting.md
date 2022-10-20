If you use the new input system and want to create in-game monitors for purely design reasons (like in-game displays from the render texture), you'll find that UI Document is still blocking the raycast, although it renders on the texture.

To stop it doing this you have two options:
1. Switch to the old input system
2. Disable component PanelRaycaster, it will appear inside your EventSystem game object after the EventSystem.Start method is executed. The name of the game object corresponds to the name of PanelSettings you use in the UI Document.