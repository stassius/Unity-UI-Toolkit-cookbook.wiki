First, create class derived from MouseManipulator like this:
```C#
using System;
using UnityEngine;
using UnityEngine.UIElements;

public class Click : MouseManipulator
{
    private readonly Action _onClick;

    public Click(Action onClick, MouseButton button, EventModifiers modifiers)
    {
        _onClick = onClick;
        activators.Add(new ManipulatorActivationFilter { button = button, modifiers = modifiers });
    }
    protected override void RegisterCallbacksOnTarget()
    {
        target.RegisterCallback<MouseDownEvent>(MouseDown);
    }

    protected override void UnregisterCallbacksFromTarget()
    {
        target.UnregisterCallback<MouseDownEvent>(MouseDown);
    }
    private void MouseDown(MouseDownEvent evt)
    {
        if (CanStartManipulation(evt))
            _onClick.Invoke();
    }
}
```
Now you can catch any mouse click on any element:
```C#
element.AddManipulator(new Click(() => Debug.Log("Right click with shift"), MouseButton.RightMouse, EventModifiers.Shift));
element.AddManipulator(new Click(() => Debug.Log("Left click"), MouseButton.LeftMouse, EventModifiers.None));
element.AddManipulator(new Click(OnMiddleMouseClick, MouseButton.MiddleMouse, EventModifiers.None));
```
Note that you can't reuse the Click object, you have to create a new one for each element even if the properties are the same. At least in the current version there is no multiple assigment option.