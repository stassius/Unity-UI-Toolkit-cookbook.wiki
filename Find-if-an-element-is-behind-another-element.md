For example you want to check if the element is dropped to a particular dropzone.
```C#
// _dropZones is a list of all the dropzone elements in the document
// draggedElement is an element you drag
foreach (VisualElement entry in _dropZones)
{
  if (entry.worldBound.Contains(draggedElement.worldTransform.GetPosition()))
  {
// Do something
  }
}
```