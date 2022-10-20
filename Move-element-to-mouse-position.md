If you want to move a _container to the position of the cursor (for example for a context menu or a tooltip), do this.
If the _container is already filled with content, you don't need to wait for a frame. If you fill it dynamically, it's better to wait for one frame for the layout to recalculate.
This code also shifts the _container so it doesn't get clipped by the edge of the screen.
```C#
        private IEnumerator MoveToMousePosition()
        {
            yield return null;
            Vector2 coords = GetMousePosition(Mouse.current.position.ReadValue());
            if (coords.x > _container.parent.layout.width - _container.layout.width)
                coords.x -= _container.layout.width;
            if (coords.y > _container.parent.layout.height - _container.layout.height)
                coords.y -= _container.layout.height;
            _container.style.position = Position.Absolute;
            _container.style.left = coords.x;
            _container.style.top = coords.y;
        }

// _container's parent should be a fullscreen element
        public Vector2 GetMousePosition(Vector2 mousePosition)
        {
            return new Vector2(mousePosition.x / Screen.width * _container.parent.layout.width, _container.parent.layout.height
                       - _container.parent.layout.height * mousePosition.y / Screen.height);
        }
```