To add an element (or multiple elements) from template and put it to a container do this:
```C#
[SerializeField] private UIDocument _document;
[SerializeField] private VisualTreeAsset _template;
private VisualElement _container

public void Start()
{
    _container = _document.rootVisualElement.Q("container");
}

public void AddFromTemplate()
{
    VisualElement newElement = _template.CloneTree();
// Set up the new element
   _container.Add(newElement);
// If you use some logic based on the layout properties, wait for one frame after that for layour to calculate
}
```