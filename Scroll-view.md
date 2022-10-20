Automatically scroll down when new text is added:

```C#
// _scroll is a reference to the ScrollView
        private IEnumerator Scroll()
        {
            yield return null;
            if (_scroll != null)
            {
                _scroll.scrollOffset = _scroll.contentContainer.layout.max - _scroll.contentViewport.layout.size;
                if (_scroll.scrollOffset.y < 0) _scroll.scrollOffset = Vector2.zero;
            }
        }
```

Styling a ScrollView.
Change these classes in the .uss file (for vertical slider):
````
# Overall width and margins:
.unity-scroller--vertical 

# Top and bottom buttons:
.unity-scroller--vertical > .unity-scroller__high-button
.unity-scroller--vertical > .unity-scroller__low-button

# Area between the buttons
.unity-scroller--vertical .unity-base-slider__tracker

# Knob
.unity-scroller--vertical .unity-base-slider__dragger

# Background behind the knob
.unity-scroller--vertical > .unity-scroller__slider

````