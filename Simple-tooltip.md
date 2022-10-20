To add a tooltip on any visualelement, first you need to create a class derived from manipulator:
```C#
using UnityEngine.UIElements;

public class ToolTipManipulator : Manipulator
{
    private VisualElement _element;
    private Label _label;
    private Label _header;
    private string _title;
    private string _description;
// root visual element should contain a "tooltip" element with "toolheader" and "text" labels in it.
    public ToolTipManipulator(VisualElement root, string title, string description)
    {
        _element = root.Q("tooltip");
        _label = _element.Q<Label>("text");
        _header = _element.Q<Label>("toolheader");
        _title = title;
        _description = description;
        _element.style.visibility = Visibility.Hidden;
    }

    protected override void RegisterCallbacksOnTarget()
    {
        target.RegisterCallback<MouseEnterEvent>(MouseIn);
        target.RegisterCallback<MouseOutEvent>(MouseOut);
    }

    protected override void UnregisterCallbacksFromTarget()
    {
        target.UnregisterCallback<MouseEnterEvent>(MouseIn);
        target.UnregisterCallback<MouseOutEvent>(MouseOut);
    }

    private void MouseIn(MouseEnterEvent e)
    {
        _header.text = _title;
        _label.text = _description;
// This will move the tooltip to the left or right edge of the element. Assume the width of the screen is 1920
        _element.style.left = target.worldBound.center.x + target.layout.width / 2 + 10;
        if (target.worldBound.center.x > 1650)
        {
            _element.style.left = target.worldBound.center.x - _element.layout.width - target.layout.width / 2 - 10;
        }
        _element.style.top = target.worldBound.yMin + target.worldBound.height / 2 - _element.layout.height / 2;
        _element.style.visibility = Visibility.Visible;
        _element.BringToFront();
    }

    private void MouseOut(MouseOutEvent e)
    {
        _element.style.visibility = Visibility.Hidden;
    }
}
```

From now on when you want to add a tooltip to any visual element use this:
```C#
       public static void AddTooltip(VisualElement element, VisualElement rootElement, string title, string description)
        {
            element.AddManipulator(new ToolTipManipulator(rootElement, title, description));
        }
```

