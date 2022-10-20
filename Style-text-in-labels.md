You can use rich text tags in strings in your Label elements.

[Rich text reference.](https://docs.unity3d.com/2023.1/Documentation/Manual/UIE-rich-text-tags.html)

The inline use of styles from your USS file is currently not supported, but you can use a custom stylesheet.

To do this, in your project window: right click, Create/Text/Text StyleSheet

In this asset chose a name and opening/closing tags for the style.

![image](https://user-images.githubusercontent.com/35260274/196959082-f0179dfc-5652-472d-ba28-b4d4846a845f.png)

Next Create/UI Toolkit/Text settings and put your stylesheet there.

![image](https://user-images.githubusercontent.com/35260274/196959354-8c328ad5-6887-423d-b6fa-c833c84a5af2.png)

Put this Text settings asset to the Panel settings asset used in UI Document.
After that you can use this style in your labels like this:
```
<style="H1">Header text</style>
```
