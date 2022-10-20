If you want to move a visual element to position of a GameObject, do this:
```C#
    public Vector2 ScreenCoordsFromTransform(Transform target, VisualElement rootElement)
    {
       return RuntimePanelUtils.CameraTransformWorldToPanel(rootElement.panel, target.position, Camera.main);
    }
```