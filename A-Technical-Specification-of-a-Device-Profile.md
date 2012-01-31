= A Technical Specification of a Device Profile =
The following is a profile for a device that can play only MP3 audio, MPEG1/2 video (standard definition) and display JPEG photos. 

This profile is designed to serve as an example and does not represent any specific device, for the purpose of this example we will assume the device identities itself as Zulu and provides this identification in the user agent header of each HTTP request it makes. 

```html

<profile id="<some GUID>"> 
    <friendlyName>Zulu Device</friendlyName> 
    <manufacturerName>Zulu Inc.</manufacturerName> <modelName>The Zulu 1000</modelName> 
	<!-- List of ip addresses corresponding to devices that TVersity should always map to this profile. This is provided as a manual workaround for device models that cannot be auto-detected otherwise and should be set by end users. <devicesIP value="ip1|ip2|ip3..."/> --> 
	
	<!-- The Name of the media server device description document that should be used in conjunction with a player that corresponds to this profile. The default is UPNP_AV_MediaServer_1.0.default.xml, which is available in the TVersity Media Server distribution. If a special document is needed for your device, please create it and submit it to TVersity along with the profile. In such a case please also provide an explanation of the reasons for creating a custom device description document. --> 	
	<deviceDescription name="UPNP_AV_MediaServer_1.0.default.xml"/> 
	
	<!-- The audio/photo/video container id TVersity should use --> The default is 1 for audio, 2 for photo, 3 for video - devices that rely on different values change this. The ability to set these values allow easy bindings of remote control functions to the audio/photo/video navigation menus. A value of "null" will hide that section completely. --> 
	<contentDirectory audio="1" photo="2" video="3"/> 
	
	<!-- When transcoding is needed to which format should we transcode --> 
	<transcodeTarget audio="audio/mpeg" video="video/mpeg" photo="image/jpeg" onlineAudio="audio/mpeg" onlineVideo="video/mpeg" onlinePhoto="image/jpeg"/> 
	<maxVideoInfo width="720" height="576" bitrate="5000000" fps="60"></maxVideoInfo> 
	<minVideoInfo width="0" height="0" bitrate="0" fps="0"></minVideoInfo> 
	<maxImageInfo width="720" height="480"></maxImageInfo> 
	<minImageInfo width="0" height="0"></minImageInfo> 
	<maxAudioInfo sampleRate="48000" bitsperSample="16" nchannels="6" bitrate="1536000"></maxAudioInfo> 
	<minAudioInfo sampleRate="11025" bitsperSample="16" nchannels="1" bitrate="32000"></minAudioInfo> 
	
	<mimetypeList> 
		<mimetype value="audio/mpeg"/>	<!-- MP3 audio format--> 
		<mimetype value="audio/x-mpeg" rename="audio/mpeg"/>	<!-- MP3 audio format--> 
		<mimetype value="audio/mp3" rename="audio/mpeg"/> 		<!-- MP3 audio format--> 
		<mimetype value="audio/x-mp3" rename="audio/mpeg"/>		<!-- MP3 audio format--> 
		<mimetype value="audio/mpeg3" rename="audio/mpeg"/>		<!-- MP3 audio format--> 
		<mimetype value="audio/x-mpeg3" rename="audio/mpeg"/>		<!-- MP3 audio format--> 
		<mimetype value="audio/mpg" rename="audio/mpeg"/>		<!-- MP3 audio format--> 
		<mimetype value="audio/x-mpg" rename="audio/mpeg"/>		<!-- MP3 audio format--> 
		<mimetype value="audio/x-mpegaudio" rename="audio/mpeg"/>		<!-- MP3 audio format--> 
		<mimetype value="image/jpeg"/>		<!-- jpeg image format--> 
		<mimetype value="video/mpeg"/><!-- MPEG (1 or 2 program or transport stream) video format--> 
		<mimetype value="video/mp1s" rename="video/mpeg"/><!-- MPEG1 system stream video format-->	 
		<mimetype value="video/mpeg2" rename="video/mpeg"/><!-- MPEG2 (program or transport stream) video format--> 
		<mimetype value="video/mp2p" rename="video/mpeg"/><!-- MPEG2 program stream (VOB) video format--> 
		<mimetype value="video/dvd" rename="video/mpeg"/><!-- MPEG2 program stream (VOB) video format--> 
		<mimetype value="video/mp2t"/><!-- MPEG2 transport stream video format--> 
	</mimetypeList> 
</profile>
```