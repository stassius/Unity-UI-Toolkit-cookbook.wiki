You can save the tooltip message to the existing tooltip field and split the header and the text of the tooltip by some characters ('&&')
Next create a class derived from manipulator:
```C#
using UnityEngine.UIElements;

public class ToolTipManipulator : Manipulator
{
    private VisualElement _element;
    private Label _label;
    private Label _header;
    public ToolTipManipulator(VisualElement root)
    {
// root is a fullscreen element containing a "tooltip" element. Inside "tooltip" there are two labels: "toolheader" for the header and "text" for description
        _element = root.Q("tooltip");
        _label = _element.Q<Label>("text");
        _header = _element.Q<Label>("toolheader");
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
        _header.text = target.tooltip.Split("&&")[0];
        _label.text = target.tooltip.Split("&&")[1];

        _element.style.left = target.worldBound.center.x + target.layout.width / 2 + 10;
// Assume that the screen width is 1920. You can adjust the value here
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
        public static void AddTooltip(VisualElement element, VisualElement rootElement, string header, string description)
        {
            element.tooltip = header + "&&" + description;
            element.AddManipulator(new ToolTipManipulator(rootElement));
        }
```

