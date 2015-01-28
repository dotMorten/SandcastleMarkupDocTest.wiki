Image link using `[[images/pubclass.gif]]` :

[[images/pubclass.gif]] 

Image link using `![](images/pubclass.gif)` :

![](images/pubclass.gif) 

If you check the generated source, the image source uri looks correct, and that uri does actually return the image data. However it returns it as an octet-stream so the browser won't display it, because it doesn't think it's an image. Your content-type header is flat out wrong for wikis. This doesn't happen in non-wiki repos.