Automatically scroll down when new text is added:
(_scroll is a reference to the ScrollView)
     >    private IEnumerator Scroll()
>         {
>             yield return null;
>             if (_scroll != null)
>             {
>                 _scroll.scrollOffset = _scroll.contentContainer.layout.max - _scroll.contentViewport.layout.size;
>                 if (_scroll.scrollOffset.y < 0) _scroll.scrollOffset = Vector2.zero;
>             }
>         }