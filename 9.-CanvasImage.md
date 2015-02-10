The canvas image allows you to render the image content as base64 encoded content into the html page. (Example: src="data:image/jpeg;base64,......") The benefit is for example, that you could create HTML EMails without external image resources.

Java:
```java
	add(new CanvasImage("canvasImage", 
	new PackageResourceStream(this.getClass(), "myImage.jpg")));
```
HTML:
<pre>
	&lt;img wicket:id="canvasImage" /&gt;
</pre>

Further information:
* http://www.html5rocks.com/en/tutorials/canvas/integrating/