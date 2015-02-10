In order to use the integration of WebRTC you have to process the following steps which are required for the data transfer / the communication layer. There are two servers required to communicate. The first is the STUN / TURN server so that the clients can communicate even if they are behind a NAT. The second is a signal server which provides a websocket layer so that the client can update data of other clients. For default the public google STUN server is used stun.l.google.com:19302. 

Installing the Signal Server:
* Download and install nodejs (http://nodejs.org)
* Copy the "server.js" and the "dev_config.json" file to the place where you want to start it from (see soures)
* Install socket.io / node-uuid / getconfig - "npm install socket.io@0.9.16 node-uuid@1.2.0 getconfig@0.3.0" (run this command in the same directory which contains the "server.js" and the "dev_config.json")
* Start the signal server with "node server.js"
* The listening port is 8000

Wicket Java Integration:
* Use the WebRTC class to display the video conference
* The video id defined by overriding getLocalVideoId is the one you created the Video media tag with (Important: setOutputMarkupId(true) - for the video tag)
* getRoomName() is used to configure the room name people are able to join to and - this name can be dynamically provided from the wicket application
* Use getSocketIOUrl() to configure the url to the signal server (Example:http://192.168.2.110:8000)

Java:
```java
	final Video video = new Video("video");
	video.setOutputMarkupId(true);
	video.setControls(false);
	this.add(video);
	
	WebRTC webrtc = new WebRTC("webrtc")
	{
		private static final long serialVersionUID = 1L;
	
		@Override
		public String getLocalVideoId()
		{
			return video.getMarkupId();
		}
	
		@Override
		public String getRoomName()
		{
			return "roomname";
		}
	
		@Override
		public String getSocketIOUrl()
		{
			return "http://192.168.2.110:8000";
		}
	};
	webrtc.setVolumeBars(false);
	webrtc.setDebug(false);
	webrtc.setFramesPerSeconds(10);
	webrtc.setMaxWidth(320);
	webrtc.setMaxHeight(240);
	this.add(webrtc);
```

HTML:
<pre>
	&lt;div class="videocontainer"&gt;
		&lt;video wicket:id="video" /&gt;
	&lt;/div&gt;
	&lt;div wicket:id="webrtc"&gt;&lt;/div&gt;
</pre>

To change the look and positions of the videos you can do this via CSS. The classes are:
- videocontainer - the container which holds the video and the volume bar
- video - the video element in the videocontainer
- volumebar - the volume bar

Further information:
* http://www.html5rocks.com/en/tutorials/webrtc/basics/
* https://github.com/andyet/signalmaster
* https://github.com/HenrikJoreteg/SimpleWebRTC
* https://github.com/HenrikJoreteg/webrtc.js

TODO:
* Because of a little issue the remote volume visuals are not shown: https://github.com/HenrikJoreteg/SimpleWebRTC/issues/203 - have to update the libraries if fixed. -- Fixed - that was a fast response of fippo less then 10 minutes - awesome!

Special thanks to:
* Jörn Zaefferer who helped me out with NodeJS. :-)