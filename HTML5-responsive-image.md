The responsive picture is used to provide images based on the resolution of the current device / the viewport which is available. 

Example Implementation for picture tag:

Java:
```java
	Picture picture = new Picture("picture");
	
	Source large = new Source("sourcelarge", new PackageResourceReference(this.getClass(), "large.jpg"));
	large.setMedia("(min-width: 650px)");
	picture.addSource(large);
	large.setOutputMarkupId(true);
	
	Source medium = new Source("sourcemedium", new PackageResourceReference(this.getClass(), "medium.jpg"));
	medium.setMedia("(min-width: 465px)");
	picture.addSource(medium);
	
	Image image3 = new Image("image3", new PackageResourceReference(this.getClass(), "small.jpg"));
	picture.addImage(image3);
	
	this.add(picture);
```

HTML:
<pre>
  &lt;picture wicket:id="picture"&gt;
     &lt;source wicket:id="sourcelarge" /&gt;
     &lt;source wicket:id="sourcemedium" /&gt;
     &lt;img wicket:id="image3" /&gt;
  &lt;/picture>
</pre>


Example Implementation of img tag with srcset and xvalues:

Java:
```java
	Image image2 = new Image("image2", 
	new PackageResourceReference(this.getClass(), "small.jpg"), 
	new PackageResourceReference(this.getClass(),"small.jpg"), 
	new PackageResourceReference(this.getClass(), "medium.jpg"), 
	new PackageResourceReference(this.getClass(), "large.jpg"));
	image2.setXValues("320w", "600w", "900w");
	this.add(image2);
```

HTML:
<pre>
	&lt;img wicket:id="image2"/&gt;
</pre>

Example implementation of img tag with overridden getImageResourceReference method:

Java:
```java
	Image image1 = new Image("image1", Model.of("Test")) {
		private static final long serialVersionUID = 1L;
	
		@Override
		protected ResourceReference getImageResourceReference() {
			return new PackageResourceReference(this.getClass(), "small.jpg");
		}
	};
	this.add(image1);
```

HTML:
<pre>
	&lt;img wicket:id="image1"/&gt;
</pre>

The following methods are new to the Wicket's image: setXValues(String... xvalues), setSizes(String... sizes) and the Source's media attribute can be set with setMedia(String media).

The x values are applied to the srcset element the way the values are given to the setXValues method.

<b>Important: In FireFox 33 you have to enable it via flags - about:config &gt; dom.image.picture.enabled;true and dom.image.srcset.enabled;true</b>

Further information: 
* http://responsiveimages.org/
* http://www.w3.org/html/wg/drafts/html/master/embedded-content.html#the-picture-element

~~Implementation in the Wicket core project requested:~~
* ~~https://issues.apache.org/jira/browse/WICKET-5801~~

Integrated:
* The Enumerations of the CORS settings are big, now
* The integration is only for Wicket 7.0.0-M5
* https://github.com/apache/wicket/commit/0880713fa15ee8ce67c8005759312964609f5e7c
* https://github.com/apache/wicket/commit/6b31d4c64b8ee0dd3b513025eebec9ae75ff2893
* https://github.com/apache/wicket/commit/2948a2c16088a83bfad09f5ce1d3febc5f868766
* https://github.com/apache/wicket/commit/6d0eae5f4f8fcfd9e56dc2bf6115feb970d32a82