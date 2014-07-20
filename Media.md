## Spec.prototype.canMedia

Spec#canMedia(type:IgnoreCaseString):Boolean は、メディアとコーデックが利用可能か判別し、利用可能な場合は true を返します。  
type に指定可能な文字列は以下の通りです。type は大文字小文字を区別しません。

| type      |            |
|-----------|------------|
| "Audio"   | `<audio>` が利用可能で、<br />MP3, MP4, OGG, WAV の何れかが利用可能か |
| "Video"   | `<video>` が利用可能で、<br />MP4, OGG, WebM の何れかが利用可能か |
| "WebAudio" | WebAudio API が利用可能で、<br />MP3, MP4, OGG, WAV の何れかが利用可能か |
| "MP3"      | MP3 が利用可能か |
| "MP4"      | MP4, HE-AAC, AAC-LE が利用可能か |
| "OGG"      | OGG が利用可能か |
| "WAV"      | Wave が利用可能か |
| "WebM"     | WebM が利用可能か |

```js
function Spec_canMedia(type) { // @arg IgnoreCaseString "audio", "video", "webaudio",
                               //                       "mp3", "mp4", "ogg", "wav", "webm"
                               // @ret Boolean
                               // @desc be capable of...
//{@dev
    $valid($type(type, "IgnoreCaseString"),                                Spec_canMedia, "type");
    $valid($some(type, "audio|video|webaudio|mp3|mp4|ogg|wav|webm", true), Spec_canMedia, "type");
//}@dev

    type = type.toLowerCase();

    _ready.detected || _detectMediaState(this);

    switch (type) {
    case "audio": return _ready[type] && _some(false);
    case "video": return _ready[type] && _some(true);
    case "webaudio": return _ready[type] && _some(false);
    }
    return _ready[type] || false;
}
```

```js
var spec = new Spec();
if ( spec.canMedia("WebAudio") && spec.canMedia("MP4") ) {
    // do task
}
```


## Spec.prototype.isWebAudioCreateMediaStream

Spec#isWebAudioCreateMediaStream():Boolean は、AudioContext#createMediaStreanSource が利用可能な場合に true を返します。

```js
function Spec_isWebAudioCreateMediaStream() { // @ret Boolean - support AudioContext#createMediaStreanSource
    _ready.detected || _detectMediaState(this);

     var AudioContext = global[ that.prefix(global, "AudioContext") ];

     return "createMediaStreamSource" in AudioContext;
}
```


```js
var spec = new Spec();

if ( spec.canMedia("Audio") &&
     spec.canMedia("WebAudio") &&
     spec.isWebAudioCreateMediaStream() ) {
    
}
```