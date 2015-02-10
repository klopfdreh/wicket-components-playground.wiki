The shapes are currently not working within in FF and IE, but all other browser are supporting shapes. They are used to let inline elements like text move along them - for example around one side of a background picture.

Java:
```java
	add(new ShapeBuilder("shapeleft").shape(new Circle("30%"))
		.transition(new Circle("50%"))
		.useWidth("500px")
		.useHeight("500px"));
	add(new ShapeBuilder("shaperight").shape(new Circle("30%"))
		.transition(new Circle("50%"))
		.useWidth("500px")
		.useHeight("500px")
		.orientation(Orientation.right));
```

HTML:
<pre>
	&lt;div&gt;
		&lt;div wicket:id="shapeleft"&gt;&lt;/div&gt;
		&lt;div wicket:id="shaperight"&gt;&lt;/div&gt;
		... some text...
	&lt;/div&gt;
</pre>

Further information:
* http://www.html5rocks.com/en/tutorials/shapes/getting-started/
* http://dev.w3.org/csswg/css-shapes/

Available in Version 6.19.0 / 7.0.0-M5 of a wicketstuff project. (wicketstuff-jee-web)
Dependency:
<pre>
   &lt;dependency&gt;
      &lt;groupId&gt;org.wicketstuff&lt;/groupId&gt;
      &lt;artifactId&gt;wicketstuff-html5&lt;/artifactId&gt;
      &lt;version&gt;/version/&lt;/version&gt;
   &lt;/dependency&gt;
</pre>