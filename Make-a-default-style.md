If you want to set a default font or color or anything for your visual elements, add a class called :root to the style.uss
````
:root {
    -unity-font-definition: none;
    color: rgba(210, 210, 210, 255);
    font-size: 14px;
    -unity-font-style: bold;
}
````
This style will be used when no other styles are set up.