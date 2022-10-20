If you want a child visual element to catch the hover event from its parent element, do this in the .uss:
````
# Set the parent class
.parent
# Set the parent hover animation
.parent:hover
# Set the child class
.child
# Set the child hover animation
.parent:hover .child
````