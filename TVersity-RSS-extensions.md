# TVersity RSS Extensions
These extensions apply only to RSS 2.0 with media enclosures or Yahoo Media RSS with content elements.

## Background
Unlike a standard podcast catcher, TVersity does not play the enclosed media file on a personal computer, instead it streams the media to a consumer electronic device. Since consumer electronic devices are limited in the media formats they support, TVersity may need to convert the media prior to streaming it. In order to determine whether a conversion is required, TVersity reads the header of media files over the network when parsing the RSS feed.

The header read operation is done using HTTP range requests (if possible) and with a user agent of **TVersity Media Robot**. This allows publishers to distinguish between user initiated requests and robot requests. It also minimizes the bandwidth load on publishers since only the header/footer of files is accessed.

Publishers that wish to avoid header read operation can add to their RSS feeds additional metadata. This document describes this metadata.


## RSS extensions
TVersity adds some attributes to the &lt;enclosure&gt; element and &lt;media:content&gt; element. When using the TVersity extensions, you must add a namespace declaration as the second line in your feed xml, like this:

```html
<rss xmlns:tversity="http://tversity.com/schemas/podcast-1.0.xsd" version="2.0">
```


### enclosures
The [[RSS 2.0 standard|http://cyber.law.harvard.edu/rss/rss.html]] added support for media enclosures, this enabled the podcast revolution to emerge, initially for audio only and later on for video as well. Here is an example of an enclosure element, taken from the standard:

```html
<enclosure url="http://www.scripting.com/mp3s/weatherReportSuite.mp3" length="12216320" type="audio/mpeg" />
```


The Media RSS extensions offers a different element for enclosures (see below), leaving users of RSS 2.0 without the Media RSS extensions without a standardized way to add metadata. TVersity tries to amend that by offering such a way in a consistent manner with the Media RSS extensions.

TVersity adds the following optional attributes:

* 'medium' is the type of object (image | audio | video | document | executable). It is an optional attribute.
* 'bitrate' is the kilobits per second rate of media. It is an optional attribute.
* 'audioBitrate' is the kilobits per second rate of the audio portion of the media. It is an optional attribute.
* 'videoBitrate' is the kilobits per second rate of the video portion of the media. It is an optional attribute.
* 'framerate' is the number of frames per second for the media object. Both a single number or two integers with a ``/`` character between them an be used. It is an optional attribute.
* 'samplingrate' is the number of samples per second taken to create the media object. It is expressed in thousands of samples per second (kHz). It is an optional attribute.
* 'channels' is number of audio channels in the media object. It is an optional attribute.
* 'duration' is the number of seconds the media object plays. It is an optional attribute.
* 'height' is the height of the media object. It is an optional attribute.
* 'width' is the width of the media object. It is an optional attribute.
* 'audioCodec' is the audio codec of the media object. codec codes are defined below. It is an optional attribute.
* 'videoCodec' is the video codec of the media object. codec codes are defined below. It is an optional attribute.
* 'lang' is the primary language encapsulated in the media object. Language codes possible are detailed in RFC 3066. This attribute is used similar to the xml:lang attribute detailed in the XML 1.0 Specification (Third Edition). It is an optional attribute

Here is an example (typical for NTSC DVD MPEG2 video file with surround sound):

    
```html
<enclosure
    url="http://some.domain.com/somevideo.vob"
    length="1000000000"
    type="video/mpeg" 

    tversity:duration="00:26:17.000"
    tversity:bitrate="8448000"

    tversity:width="720"
    tversity:height="480"
    tversity:framerate="30000/1001"
    tversity:videoBitrate="8000000"
    tversity:videoCodec="MPEG2VIDEO"

    tversity:audioBitrate="448000"
    tversity:channels="6"
    tversity:samplingrate="48000"
    tversity:audioCodec="AC3" 
    />
```


### media:content

```html
<media:content 
       url="http://www.foo.com/movie.mov" 
       fileSize="12216320" 
       type="video/quicktime"
       medium="video"
       isDefault="true" 
       expression="full" 
       bitrate="128" 
       framerate="25"
       samplingrate="44.1"
       channels="2"
       duration="185" 
       height="200"
       width="300" 
       lang="en" />
```

### Codec Codes