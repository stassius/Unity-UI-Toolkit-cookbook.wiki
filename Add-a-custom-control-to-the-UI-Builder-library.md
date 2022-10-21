When you create a custom class derived from VisualElement, add an empty UxmlFactory and UxmlTraits.
```C#
using UnityEngine.Scripting;
using UnityEngine.UIElements;

public class DerivedVisualElement : VisualElement
{
    #region UXML
    [Preserve]
    public new class UxmlFactory : UxmlFactory<DerivedVisualElement, UxmlTraits> { }

    [Preserve]
    public new class UxmlTraits : VisualElement.UxmlTraits { }
    #endregion

}
```
After that your custom control will appear in the UI Builder in Library/Project/Custom Controls (C#)