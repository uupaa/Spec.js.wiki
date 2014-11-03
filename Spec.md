Spec.js は、デバイスとブラウザの機能の把握するためのライブラリです。モバイルブラウザでは特に使い勝手が高くなるように[設計](./Design)しています。

Feature Phone の情報を扱う [FPSpec.js](https://github.com/uupaa/FPSpec.js/wiki/FPSpec)もあります。


## API List

Spec.js の API は、lib/ 以下のファイルに分散した形で存在します。  
不要な機能はコンパイル対象から外す事もできます。

- [lib/Spec.js](https://github.com/uupaa/Spec.js/blob/master/lib/Spec.js)
    - [new Spec](#spec)
    - [Spec#hasDeviceID](#specprototypehasdeviceid)
    - [Spec#getSpecObject](#specprototypegetspecobject)
    - [Spec#candevicefeature](#specprototypecandevicefeature)
    - [Spec#dump](#specprototypedump)
    - [Spec#setWebView](#specprototypesetwebview)
    - [Spec#prefix](#specprototypeprefix)
    - [Spec#getDeviceID](#DEVICE_ID)
    - [Spec#getDeviceRAM](#DEVICE_RAM)
    - [Spec#getDeviceBrand](#DEVICE_BRAND)
    - [Spec#getDeviceFeature](#DEVICE_FEATURE)
    - [Spec#isDeviceDetected](#DEVICE_DETECTED)
    - [Spec#getDeviceCandidate](#DEVICE_CANDIDATE)
    - [Spec#getSoCID](#SOC_ID)
    - [Spec#getOS](#OS)
    - [Spec#getOSVersion](#OS_VERSION)
    - [Spec#getOSReleaseVersion](#OS_RELEASE_VERSION)
    - [Spec#getOSFinalVersion](#OS_FINAL_VERSION)
    - [Spec#getGPUID](#GPU_ID)
    - [Spec#getGPUType](#GPU_TYPE)
    - [Spec#getCPUType](#CPU_TYPE)
    - [Spec#getCPUClock](#CPU_CLOCK)
    - [Spec#getCPUCores](#CPU_CORES)
    - [Spec#getDisplayDPR](#DISPLAY_DPR)
    - [Spec#getDisplayPPI](#DISPLAY_PPI)
    - [Spec#getDisplayInch](#DISPLAY_INCH)
    - [Spec#getDisplayLong](#DISPLAY_LONG)
    - [Spec#getDisplayShort](#DISPLAY_SHORT)
    - [Spec#getDisplayTouch](#DISPLAY_TOUCH)
    - [Spec#isWebView](#WEB_VIEW)
    - [Spec#getUserAgent](#USER_AGENT)
    - [Spec#getBrowserName](#BROWSER_NAME)
    - [Spec#getBrowserEngine](#BROWSER_ENGINE)
    - [Spec#getBrowserVersion](#BROWSER_VERSION)
    - [Spec#getContentLanguage](#CONTENT_LANGUAGE)
    - [Spec#isDeviceBrand](#specprototypeisdevicebrand)
    - [Spec#isOS](#specprototypeisos)
    - [Spec#isGPU](#specprototypeisgpu)
    - [Spec#isBrowser](#specprototypeisbrowser)
    - [Spec#isBrowserEngine](#specprototypeisbrowserengine)
- [lib/Browser.js](https://github.com/uupaa/Spec.js/blob/master/lib/Browser.js)
    - [Spec#isFullScreenEnable](./Browser#specprototypeisfullscreenenable)
    - [Spec#isGoodByeAndroidBrowser](./Browser#specprototypeisgoodbyeandroidbrowser)
    - [Spec#getHardwareConcurrency](./Browser#specprototypegetHardwareConcurrency)
    - [Spec#getMaxConnections](./Browser#specprototypegetMaxConnections)
    - [Spec#getConnectionsPerHost](./Browser#specprototypegetConnectionsPerHost)
    - [Spec#isMobileDevice](./Browser#specprototypeisMobileDevice)
- [lib/Media.js](https://github.com/uupaa/Spec.js/blob/master/lib/Media.js)
    - [Spec#canMedia](./Media#specprototypecanmedia)
    - [Spec#isWebAudioCreateMediaStream](./Media#specprototypeiswebaudiocreatemediastream)
- [lib/Storage.js](https://github.com/uupaa/Spec.js/blob/master/lib/Storage.js)
    - [Spec#isWebStoage](./Storage#specprototypeiswebstorage)
    - [Spec#isWebSQL](./Storage#specprototypeiswebsql)
    - [Spec#isIndexedDB](./Storage#specprototypeisindexeddb)
    - [Spec#isApplicationCache](./Storage#specprototypeisapplicationcache)
    - [Spec#isDiskQuota](./Storage#specprototypeisdiskquota)

## Spec

new Spec(env:Object = {}) は、デバイスのスペックを収集します。  

収集した情報は、getXxx() や isXxx() メソッドを通じて[参照](#specs)できます。

```js
var spec = new Spec();

console.log( spec.getDeviceID() ); // デバイスID を表示
```


env に指定可能な値は以下の通りです。

|                   | 内容           |
|-------------------|----------------|
| env.alt           | true なら、検出した [DEVICE_ID][] が<br />デバイスカタログに載っていない場合に、<br />[代替のデバイス ID](#alternate-device-id)を設定します |
| env.DISPLAY_DPR   | [DISPLAY_DPR][] の値を指定します。<br />省略した場合は window.devicePixelRatio の値か 1.0 を設定します |
| env.DISPLAY_TOUCH | [DISPLAY_TOUCH][] の値を指定します。<br />省略した場合は navigator.maxTouchPoints の値か 0 を設定します |
| env.DISPLAY_LONG  | [DISPLAY_LONG][] の値を指定します。<br />省略した場合は screen.width の値か 0 を設定します |
| env.DISPLAY_SHORT | [DISPLAY_SHORT][] の値を指定します。<br />省略した場合は screen.height の値か 0 を設定します |
| env.LANGUAGE      | [LANGUAGE][] の値を指定します。<br />省略した場合は navigator.language の値か "en" を設定します |
| env.USER_AGENT    | [USER_AGENT][] の値を指定します。<br />省略した場合は navigator.userAgent の値か "" を設定します |

Spec は以下のフェーズで分析を行います。

1. env を評価し、[DISPLAY_DPR][], [DISPLAY_TOUCH][], [DISPLAY_LONG][], [DISPLAY_SHORT][], [LANGUAGE][], [USER_AGENT][] を設定します
2. UserAgent を分析し、[OS][], [OS_VERSION][] を設定します
3. UserAgent を分析し、[DEVICE_ID][] を設定します
4. UserAgent を分析し、[BROWSER_NAME][], [BROWSER_ENGINE][], [BROWSER_VERSION][] を設定します
5. Spec.js に内蔵されているデバイスカタログから DEVICE_ID を検索し、[SOC_ID][], [BRAND_NAME][], [FEATURE_BITS][], [OS_*_VERSION][], [CPU_*][], [GPU_*][], [RAM][], [DISPLAY_*][] を設定します

UserAgent のフォーマットが不正な場合や、検出した[DEVICE_ID][]がデバイスカタログに記載されていない場合は、
収集できる情報が限定的になります。


```js
function Spec(env) { // @arg Object = {} - { alt, DISPLAY_DPR, DISPLAY_TOUCH, DISPLAY_LONG, DISPLAY_SHORT, LANGUAGE, USER_AGENT }
                     // @env.alt Boolean = false - use alternate device id.
                     // @env.DISPLAY_DPR Number = 1.0 - devicePixelRatio
                     // @env.DISPLAY_TOUCH Integer = 0
                     // @env.DISPLAY_LONG Integer = 0
                     // @env.DISPLAY_SHORT Integer = 0
                     // @env.LANGUAGE String = "en" - content language
                     // @env.USER_AGENT String = ""
                     // @desc http://git.io/Spec
//{@dev
    $valid($type(env, "Object|omit"), Spec, "env");
    $valid($keys(env, "alt|DISPLAY_DPR|DISPLAY_TOUCH|DISPLAY_LONG|DISPLAY_SHORT|LANGUAGE|USER_AGENT"), Spec, "env");
//}@dev

    env = env || {};

    var screen = global["screen"]     || {};
    var nav    = global["navigator"]  || {};
    var alt    = env["alt"]           || false;
    var dpr    = env["DISPLAY_DPR"]   || global["devicePixelRatio"] || 1.0;
    var touch  = env["DISPLAY_TOUCH"] || nav["maxTouchPoints"] || 0;
    var width  = env["DISPLAY_LONG"]  || screen["width"]  || 0;
    var height = env["DISPLAY_SHORT"] || screen["height"] || 0;
    var lang   = (env["LANGUAGE"]     || nav["language"]  || "en").split("-", 1)[0]; // "en-us" -> "en"
    var ua     = env["USER_AGENT"]    || nav["userAgent"] || "";
    var long_  = Math.max(width, height);
    var short_ = Math.min(width, height);
    var os     = _detectOS(ua);
    var osVer  = _detectOSVersion(os, ua);
    var browserName = _detectBrowserName(ua);
    var browserEngine = _detectBrowserEngine(browserName);
    var browserVersion = _detectBrowserVersion(browserName, ua);

    // --- DEVICE ---
    this._DEVICE_ID = "";             // Device ID picked up from the UserAgent string. eg: "iPhone 5"
    this._DEVICE_RAM = 0.0;           // RAM MBs.
    this._DEVICE_BRAND = "";          // Device brand name or device maker name (UPPER_CASE STRING). eg: "OTHER", "APPLE", "GOOGLE", "AMAZON"...
    this._DEVICE_FEATURE = 0;         // A bit pattern that indicates the features and functionality of the device.
    this._DEVICE_DETECTED = false;    // Device is described in the catalog.
    this._DEVICE_CANDIDATE = [];      // Candidate the device ID lists. If cannot be device id determined. ["iPhone 5", "iPhone 5c", "iPhone 5s"]
    this._SOC_ID = "";                // System On Chip ID (UPPER_CASE STRING). eg: "MSM8974", "A5X"
    // --- OS ---
    this._OS = os;                    // OS name. eg: "Android", "iOS", "WPhone", "Windows", "Mac", "Firefox", "Fire", "Game"
    this._OS_VERSION = osVer;         // Detected OS version from UserAgent string. format "{{Major}},{{Minor}},{{Patch}}"
                                      // Convert to a floating point number are `parseFloat(spec["OS_VERSION"])`
    this._OS_RELEASE_VERSION="0.0.0"; // OS release version. format "{{Major}},{{Minor}},{{Patch}}"
    this._OS_FINAL_VERSION = "0.0.0"; // OS final version.   format "{{Major}},{{Minor}},{{Patch}}"
    // --- GPU ---
    this._GPU_ID = "";                // GPU ID. eg: "330"
    this._GPU_TYPE = "";              // GPU type (UPPER CASE STRING). eg: "ADRENO", "TEGRA", "POWER_VR", "MALI", "IMMERSION", ...
    // --- CPU ---
    this._CPU_TYPE = "";              // CPU type. "ARM", "ARM64", "ATOM"
    this._CPU_CLOCK = 0.0;            // CPU clock, GHz.
    this._CPU_CORES = 0;              // CPU cores. 1(single core), 2(dual core), 4(quad core)
    // --- DISPLAY ---
    this._DISPLAY_DPR = dpr;          // Display Device Pixel Ratio. window.devicePixelRatio value
    this._DISPLAY_PPI = 0;            // Display Pixel Per Inch.
    this._DISPLAY_INCH = 0.0;         // Display inches.
    this._DISPLAY_LONG = long_;       // Display long edge, pixels.
    this._DISPLAY_SHORT = short_;     // Display short edge, pixels.
    this._DISPLAY_TOUCH = touch;      // Display multi touch fingers. device catalog value or navigator.maxTouchPoints value
                                      // see https://code.google.com/p/android/issues/detail?id=11909
    // --- BROWSER ---
    this._WEB_VIEW = false;           // Is WebView flag. This value set by user.
    this._USER_AGENT = ua;            // navigator.userAgent value or Spec({ userAgent: ... }) value.
                                      // Some functions refer to this value, the results will change.
    this._BROWSER_NAME = browserName; // Browser name. "Chrome", "Firefox", "Browser", "IE", "Safari", "WebKit"
                                      // Android Browser -> "Browser"
                                      // Android WebView -> "Browser"
                                      // Chrome WebView  -> "Chrome"
                                      // S Browser       -> "Chrome"
                                      // Fire Phone      -> "Browser"
                                      // Kindle          -> "Browser"
    this._BROWSER_ENGINE = browserEngine;   // Browser render engine. "Blink", "Trident", "Gecko", "WebKit"
    this._BROWSER_VERSION = browserVersion; // Browser version from UserAgent String. format: "{{Major}}.{{Minor}}.{{Patch}}"
    this._CONTENT_LANGUAGE = lang;    // Browser/Content language. "en", "ja", ...

    if (ua) {
        var deviceID = _overwriteVagueDeviceID(this, _detectDeviceID(ua, os));

        this._DEVICE_ID = deviceID;
        this._DEVICE_CANDIDATE = _getDeviceCandidateID(deviceID);

        if ( this["hasDeviceID"](deviceID) ) { // wellknown device?
            _setDeviceSpec(this, deviceID);
            this._DEVICE_DETECTED = true;
        } else if (alt) { // unknown device -> set alternate device id
            var altDeviceID = _getAlternateDeviceID(os, osVer);

            if ( altDeviceID && this["hasDeviceID"](altDeviceID) ) {
                _setDeviceSpec(this, altDeviceID);
                this._DEVICE_ID = altDeviceID;
                this._DEVICE_DETECTED = false;
                this._DEVICE_CANDIDATE = [deviceID];
            }
        }
    }

    function _getAlternateDeviceID(os, osVer) {
        switch (os) {
        case "iOS":     return "iPhone 5s";
        case "Android": return parseFloat(osVer) >= 4.3 ? "Nexus 5" : "XT1058";
        case "WPhone":  return "Lumia 1520";
        }
        return "";
    }
}

function _setDeviceSpec(that, deviceID) {
    var data    = Spec["catalog"]["device"][deviceID];
    var socID   = _num2str(SOC_IDS, data[1]);
    var socdata = Spec["catalog"]["soc"][socID]; // [TYPE, CPU-CLOCK, CPU-CORES, GPU-TYPE, GPU-ID]

  //that._DEVICE_ID         = deviceID;
    that._DEVICE_RAM        = data[8];
    that._DEVICE_BRAND      = _num2str(DEVICE_BRAND, data[0]);
    that._DEVICE_FEATURE    = data[11];
  //that._DEVICE_DETECTED
  //that._DEVICE_CANDIDATE
    that._SOC_ID            = socID;
  //that._OS
  //that._OS_VERSION
    that._OS_RELEASE_VERSION= _toVersionString(data[2]);
    that._OS_FINAL_VERSION  = _toVersionString(data[3]);
    that._GPU_ID            = socdata[4];
    that._GPU_TYPE          = _num2str(GPU_TYPES, socdata[3]);
    that._CPU_TYPE          = _num2str(CPU_TYPES, socdata[0]);
    that._CPU_CLOCK         = socdata[1];
    that._CPU_CORES         = socdata[2];
    that._DISPLAY_DPR       = data[7] || that["DISPLAY_DPR"];
    that._DISPLAY_PPI       = data[6];
    that._DISPLAY_INCH      = data[10];
    that._DISPLAY_LONG      = Math.max(data[4], data[5]) || that["DISPLAY_LONG"];
    that._DISPLAY_SHORT     = Math.min(data[4], data[5]) || that["DISPLAY_SHORT"];
    that._DISPLAY_TOUCH     = data[9] || that["DISPLAY_TOUCH"];
  //that._WEB_VIEW
  //that._USER_AGENT
  //that._BROWSER_NAME
  //that._BROWSER_ENGINE
  //that._BROWSER_VERSION
  //that._CONTENT_LANGUAGE

    return that;

    function _toVersionString(number) {
        var s = (10000 + number).toString();

        return parseInt(s[1] + s[2], 10) + "." + s[3] + "." + s[4];
    }

    function _num2str(str, num) {
        if (num === OTHER) {
            return "OTHER";
        }
        // "APPLE=2,GOOGLE=3,"
        //  ~~~~~
        var match = new RegExp("(\\w+)=" + num + ",").exec(str);

        return match ? match[1]
                     : "";
    }
}
```


### Alternate Device ID
発売されて間もないデバイスや、海外で発売されたマイナーなデバイスはデバイスカタログに載っていないため、DEVICE_ID を頼りにデバイスの情報を収集することができません。  
そのような場合に備えて、Spec.js では 代替(Alternate Device) ID の仕組みを提供しています。

代替ID を有効にするには、env.alt = true を指定します。

env.alt = true の場合は、未知のデバイスを見つけた場合でも処理を中断せず、
USER_AGENT から得られた [OS][] と [OS_VERSION][] に応じて、以下の代替ID を DEVICE_ID に設定し情報の収集を続行します。

| OS        | OS_VERSION | DEVICE_ID(Alternate Device ID) |
|-----------|------------|---------------------|
| "iOS"     |            | "iPhone 5s"         |
| "Android" |            | "Android One"       |
| "WPhone"  |            | "Lumia 1520"        |

代替ID を利用した場合は、DETECTED が false になります。  
また、UserAgent に DEVICE_ID らしき文字列が見つかった場合は、その文字列を CANDIDATE に設定します。



### Specs

以下は getXxx() や isXxx() メソッドを通じて取得できる値の一覧です。

| methods                                             | result value                  | new Spec(iPhone 5) | new Spec(Nexus Ace) |
|-----------------------------------------------------|-------------------------------|--------------------|---------------------|
| <a name="DEVICE_ID">getDeviceID()                   | デバイスごとのユニークなIDです  | "iPhone 5"    | "Nexus 5" |
| <a name="DEVICE_RAM">getDeviceRAM()                 | デバイスのRAMサイズです。単位はMBです   | 1024 | 2048 |
| <a name="DEVICE_BRAND">getDeviceBrand()             | デバイスのブランド/メーカー名です。全て大文字です | "APPLE"   | "GOOGLE" |
| <a name="DEVICE_FEATURE">getDeviceFeature()         | デバイスに実装されている機能を示すビットパターンです | 0x07 | 0x0f |
| <a name="DEVICE_DETECTED">isDeviceDetected()        | getDeviceID() の返す値がデバイスカタログに載っている場合に true になります。<br />false なら getDeviceID() の返す値には 代替ID が設定されています | true | false |
| <a name="DEVICE_CANDIDATE">getDeviceCandidate()     | getDeviceID() の返す値が一意に特定できない場合に、候補となる DEVICE_ID を格納しています。<br />また代替ID を利用した場合に、UserAgentから見つかった DEVICE_ID らしき文字列が格納される場合があります | ["iPhone 5", "iPhone 5c", "iPhone 5s"] | ["Nexus Ace"] |
| <a name="SOC_ID">getSoCID()                         | Soc IDです                   | "A6"          | "MSM8974AA" |
| <a name="OS">getOS()                                | OS 名です | "iOS" | "Android" |
| <a name="OS_VERSION">getOSVersion()                 | OS バージョンです。<br /> "Major.Minor.Patch" からなる文字列です | "7.0.0" | "4.4.0" |
| <a name="OS_RELEASE_VERSION">getOSReleaseVersion()  | デバイス発売時の OS バージョンです | "6.0.0" | "4.4.0" |
| <a name="OS_FINAL_VERSION">getOSFinalVersion()      | サポート終了時の OS バージョンです | "7.1.2" | "4.4.3" |
| <a name="GPU_ID">getGPUID()                         | GPU ID です                 | "SGX543MP3" | "330" |
| <a name="GPU_TYPE">getGPUType()                     | GPU TYPE です。全て大文字です  | "POWER_VR" | "ADRENO" |
| <a name="CPU_TYPE">getCPUType()                     | CPU TYPE です。全て大文字です  | "ARM" | "ARM" |
| <a name="CPU_CLOCK">getCPUClock()                   | CPU クロック数です。単位は MHz です | 1.3 | 2.2 |
| <a name="CPU_CORES">getCPUCores()                   | CPU のコア数です                    | 2 | 4 |
| <a name="DISPLAY_DPR">getDisplayDPR()               | Device Pixel Ratio の値です。<br />Retina デバイスでは 2 以上の値になります | 2 | 3 |
| <a name="DISPLAY_PPI">getDisplayPPI()               | Pixel Per Inch の値です | 326 | 445 |
| <a name="DISPLAY_INCH">getDisplayInch()             | ディスプレイのサイズです。単位はinchです | 4 | 5 |
| <a name="DISPLAY_LONG">getDisplayLong()             | ディスプレイの長辺です。単位はpixelです | 1136 | 1920 |
| <a name="DISPLAY_SHORT">getDisplayShort()           | ディスプレイの短辺です。単位はpixelです | 640 | 1080 |
| <a name="DISPLAY_TOUCH">getDisplayTouch()           | 同時にタッチ可能なポイント数を指定します | 5 | 5 |
| <a name="WEB_VIEW">isWebView()                      | WebView 動作時に true にします。<br />[setWebView](#specprototypesetwebview)() で値を設定できます | false | false |
| <a name="USER_AGENT">getUserAgent()                 | UserAgent 文字列です | 略 | 略 |
| <a name="BROWSER_NAME">getBrowserName()             | ブラウザ名です | "Safari" | "Chrome" |
| <a name="BROWSER_ENGINE">getBrowserEngine()         | ブラウザのレンダリングエンジンです | "WebKit" | "Blink" |
| <a name="BROWSER_VERSION">getBrowserVersion()       | ブラウザのバージョンです | "7.0.0" | "30.0.0" |
| <a name="CONTENT_LANGUAGE">getContentLanguage()     | コンテンツ表示用の言語です | "en" | "ja" |

以下は、iPhone 5, Nexus Ace(架空のデバイス)での実行例です。

```js
// new Spec(iPhone 5)

var iPhone5 = "Mozilla/5.0 (iPhone; CPU iPhone OS 6_0 like Mac OS X) AppleWebKit/536.26 (KHTML, like Gecko) Version/6.0 Mobile/10A403 Safari/8536.25";
console.log( JSON.stringify( new Spec({ alt: true, USER_AGENT: iPhone5 }).copy(), null, 2 ));
```

```js
// new Spec(Nexus Ace)
//      getDeviceID() の値 が "Android One" になり、 getGPUType() や getCPUType() などの値が Android One のものになります
//      getDeviceCandidate() の値が ["Nexus Ace"] になり、isDeviceDetected() が false になります

var NexusAce = "Mozilla/5.0 (Linux; Android 4.4; Nexus Ace Build/BuildID) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/30.0.0.0 Mobile Safari/537.36";
console.log( JSON.stringify( new Spec({ alt: true, USER_AGENT: NexusAce }).dump(), null, 2 ));
```




## Spec.prototype.hasDeviceID

Spec#hasDeviceID(deviceID:String):Boolean は、deviceID がデバイスカタログに存在する場合に true を返します。

```js
function Spec_hasDeviceID(deviceID) { // @arg String
                                      // @ret Boolean
                                      // @desc device in the device catalog.
//{@dev
    $valid($type(deviceID, "String"), Spec_hasDeviceID, "deviceID");
//}@dev

    return deviceID && deviceID in Spec["catalog"]["device"];
}
```

## Spec.prototype.getSpecObject

Spec#getSpecObject(deviceID:String):Object|null は、デバイスカタログにdeviceIDが存在する場合に、デバイスの静的な情報を反映した Object を返します。

デバイスカタログに deviceID が存在しない場合は null を返します。

Spec#getSpecObject が返す情報はデバイスの静的な情報に限定された不完全なものです。  
完全な情報が必要な場合は [new Spec](#spec)を使用してください。

```js
function Spec_getSpecObject(deviceID, // @arg String
                            env) {    // @arg Object = {}
                                      // @ret Object|null
                                      // @desc get device static information.
//{@dev
    $valid($type(deviceID, "String"), Spec_getSpecObject, "deviceID");
    $valid($type(env, "Object|omit"), Spec_getSpecObject, "env");
//}@dev

    return this["hasDeviceID"](deviceID) ? _setDeviceSpec(new Spec(env), deviceID).dump()
                                         : null;
}
```


## Spec.prototype.canDeviceFeature

Spec#canDeviceFeature(feature:String):Boolean は、デバイスが feature を実装している場合に true を返します。

feature には、"3G", "GPS", "LTE", "NFC" の何れかを指定できます。大文字小文字は区別しません。

```js
function Spec_canDeviceFeature(feature) { // @arg IgnoreCaseString - "3G" or "GPS" or "LTE" or "NFC"
                                          // @ret Boolean
                                          // @desc can feature function.
//{@dev
    $valid($type(feature, "IgnoreCaseString"),     Spec_canDeviceFeature, "feature");
    $valid($some(feature, "3G|GPS|LTE|NFC", true), Spec_canDeviceFeature, "feature");
//}@dev

    var value = this._DEVICE_FEATURE;

    switch ( feature.toUpperCase() ) {
    case "3G":  return !!(value & FE_3G);
    case "GPS": return !!(value & FE_GPS);
    case "LTE": return !!(value & FE_LTE);
    case "NFC": return !!(value & FE_NFC);
    }
    return false;
}
```

## Spec.prototype.dump

Spec#dump():Object は、Spec の[プロパティ](#spec-public-properties) をまとめた Object を返します。

```js
function Spec_dump() { // @ret Object - { DEVICE_ID, SOC_ID, ... BROWSER_VERSION }
                       // @desc dump spec object.
    var result = {}, keys = Object.keys(this);

    for (var i = 0, iz = keys.length; i < iz; ++i) {
        var key = keys[i];

        result[key] = this[key];
    }
    return result;
}
```

## Spec.prototype.setWebView

Spec#setWebView(value:Boolean):this は、[WEB_VIEW][] の値を value に設定します。

```js
function Spec_setWebView(value) { // @arg Boolean
                                  // @ret this
//{@dev
    $valid($type(value, "Boolean"), Spec_setWebView, "value");
//}@dev

    this["WEB_VIEW"] = value;
    return this;
}
```

spec.WEB_VIEW が true の場合は、以下の関数で結果が変化します。

|                 |                 |
|-----------------|-----------------|
| [Browser.isGoodByeAndroidBrowser](https://github.com/uupaa/Browser.js/wiki/Browser#browserisgoodbyeandroidbrowser)() | WEB_VIEW が true の場合は、常に false を返します |


## Spec.prototype.prefix

Spec#prefix(parent:Object, property:String):Object は、必要に応じてベンダープリフィクスを付与したオブジェクトを返します。  
parent["property"] または parent["ベンダープリフィクス" + "Property"] にアクセス出来ない場合は null を返します。

```js
function Spec_prefix(parent,     // @arg Object - parent Object
                     property) { // @arg String - target property
                                 // @ret String - property or vendor + Property
                                 // @desc solve vendor prefix
//{@dev
    $valid(!$type(parent, "null|undefined"), Spec_prefix, "parent");
    $valid($type(property, "String"),        Spec_prefix, "property");
//}@dev

    if (property in parent) {
        return property;
    }
    var prefix = "";

    switch (this["BROWSER_ENGINE"]) {
    case "WebKit":
    case "Blink":   prefix = "webkit"; break;
    case "Gecko":   prefix = "moz"; break;
    case "Trident": prefix = "ms";
    }
    var prefixed = prefix + property[0].toUpperCase() + property.slice(1);

    if (prefixed in parent) {
        return prefixed;
    }
    return property;
}
```

ゲームパッドAPI(navigator.getGamepads または navigator.webkitGetGamepads) にアクセスするには、以下のようにします。

```js
var spec = new Spec();
var gamepadList = navigator[ spec.prefix(navigator, "getGamepads") ]();
```






## Spec.prototype.isDeviceBrand

Spec#isDeviceBrand(name:IgnoreCaseString):Boolean は、name に指定された文字列が
APPLE, GOOGLE, AMAZON, NOKIA, SONY, SHARP, SAMSUNG, LG, HTC のいずれかで、
さらに [DEVICE_BRAND][] と一致する場合に true を返します。

大文字小文字は区別せずに比較します。

```js
function Spec_isDeviceBrand(name) { // @arg IgnoreCaseString - OS name
                           // @ret Boolean
//{@dev
    $valid($type(name, "String"), Spec_isDeviceBrand, "name");
    $valid($some(name, "apple|google|amazon|nokia|sony|sharp|samsung|lg|htc", true), Spec_isDeviceBrand, "name");
//}@dev

    return this._DEVICE_BRAND.toLowerCase() === name.toLowerCase();
}
```


## Spec.prototype.isOS

Spec#isOS(name:IgnoreCaseString):Boolean は、name に指定された文字列が
Android, iOS, WPhone, Windows, Mac, Firefox, Fire, Game のいずれかで、
さらに [OS][] と一致する場合に true を返します。

大文字小文字は区別せずに比較します。


```js
function Spec_isOS(name) { // @arg IgnoreCaseString - OS name
                           // @ret Boolean
//{@dev
    $valid($type(name, "String"), Spec_isOS, "name");
    $valid($some(name, "android|ios|wphone|windows|mac|firefox|fire|game", true), Spec_isOS, "name");
//}@dev

    return this._OS.toLowerCase() === name.toLowerCase();
}
```

## Spec.prototype.isGPU

Spec#isGPU(name:IgnoreCaseString):Boolean は、name に指定された文字列が
[GPU_TYPE][] と [GPU_ID][] を連結した文字列と一致する場合に true を返します。

文字列の途中の空白文字は無視して比較します。
大文字小文字は区別せずに比較します。

```js
function Spec_isGPU(name) { // @arg IgnoreCaseString - GPU Type + GPU ID
                            // @ret Boolean
//{@dev
    $valid($type(name, "String"), Spec_isOS, "name");
//}@dev

    return (this._GPU_TYPE + this._GPU_ID).toLowerCase() === name.replace(/ /g, "").toLowerCase();
}
```

## Spec.prototype.isBrowser

Spec#isBrowser(name:IgnoreCaseString):Boolean は、name に指定された文字列が
Chrome, Firefox, Browser, IE, Safari, Webkit のいずれかで、
さらに、[BROWSER_NAME][] と一致する場合に true を返します。

大文字小文字は区別せずに比較します。

```js
function Spec_isBrowser(name) { // @arg IgnoreCaseString - browser name
                                // @ret Boolean
//{@dev
    $valid($type(name, "String"), Spec_isBrowser, "name");
    $valid($some(name, "chrome|firefox|browser|ie|safari|webKit", true), Spec_isBrowser, "name");
//}@dev

    return this._BROWSER_NAME.toLowerCase() === name.toLowerCase();
}
```


## Spec.prototype.isBrowserEngine

Spec#isBrowserEngine(name:IgnoreCaseString):Boolean は、name に指定された文字列が
Blink, Trident, Gecko, WebKit のいずれかで、
さらに、[BROWSER_ENGINE][] と一致する場合に true を返します。

大文字小文字は区別せずに比較します。

```js
function Spec_isBrowserEngine(name) { // @arg IgnoreCaseString - browser engine name
                                      // @ret Boolean
//{@dev
    $valid($type(name, "String"), Spec_isBrowserEngine, "name");
    $valid($some(name, "blink|trident|gecko|webkit", true), Spec_isBrowserEngine, "name");
//}@dev

    return this._BROWSER_ENGINE.toLowerCase() === name.toLowerCase();
}
```






[Spec.js]:  https://github.com/uupaa/Spec.js/wiki/Spec
[Spec]:  https://github.com/uupaa/Spec.js/wiki/Spec#spec

[DEVICE_ID]: #DEVICE_ID
[LANGUAGE]: #LANGUAGE
[USER_AGENT]: #USER_AGENT
[CANDIDATE]: #CANDIDATE
[DETECTED]: #DETECTED
[DISPLAY_DPR]: #DISPLAY_DPR
[DISPLAY_LONG]: #DISPLAY_LONG
[DISPLAY_SHORT]: #DISPLAY_SHORT
[DISPLAY_TOUCH]: #DISPLAY_TOUCH
[OS]: #OS
[OS_VERSION]: #OS_VERSION
[BROWSER_NAME]: #BROWSER_NAME
[BROWSER_ENGINE]: #BROWSER_ENGINE
[BROWSER_VERSION]: #BROWSER_VERSION
[SOC_ID]: #SOC_ID
[BRAND_NAME]: #BRAND_NAME
[FEATURE_BITS]: #FEATURE_BITS
[OS_*_VERSION]: #OS_FIRST_VERSION
[CPU_*]: #CPU_TYPE
[GPU_*]: #GPU_TYPE
[RAM]: #RAM
[DISPLAY_*]: #DISPLAY_DPR
[WEB_VIEW]: #WEB_VIEW