Implementation of the HTML5 audio and video tags. Here is a little example, the MediaStreamingResourceReference supports Content-Range header handling and range requests.

Java:
```java

	// In Applications init()
	MediaUtils.init();
	
	// First example
	Video video = new Video("video");
	Source source = new Source("source", new MediaStreamingResourceReference(this.getClass(), "big.mp4"));
	video.add(source);
	this.add(video);
	
	// Other Example
	Video video = new Video("video");
	Source source = new Source("source", new MediaStreamingResourceReference(this.getClass(), "VfE_html5.mp4"));
	video.add(source);
	Track track = new Track("track",new PackageResourceReference(this.getClass(), "subtitles.vtt"));
	track.setKind(Kind.subtitles);
	track.setSrclang(Locale.GERMAN);
	track.setDefaultTrack(true);
	video.add(track);
	this.add(video);
```

HTML:
<pre>
	&lt;video wicket:id="video"&gt;
		&lt;source wicket:id="source" /&gt;
	&lt;/video&gt;
	
	Other Example
	&lt;video wicket:id="video"&gt;
		&lt;source wicket:id="source" /&gt;
		&lt;track wicket:id="track" /&gt;
	&lt;/video&gt;
</pre>

Further information:
* http://www.w3schools.com/html/html5_video.asp
* http://www.w3schools.com/html/html5_audio.asp
* http://dev.w3.org/html5/spec-author-view/video.html

Implementation in the Wicket core project requested:

* https://issues.apache.org/jira/browse/WICKET-5819