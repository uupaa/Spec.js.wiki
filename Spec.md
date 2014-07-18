Spec.js は、デバイスとブラウザの機能の把握するためのライブラリです。モバイルブラウザでは特に使い勝手が高くなるように設計しています。

## Spec.js の設計思想

Spec.js は、同様の環境判別系のライブラリとはかなり設計思想が異なります。  

### Spec.js で解決したかった問題と、実現したかった機能

動的な機能判定には、以下のような問題がありました。

- 動的に機能の有効/無効を判断するコードが増えすぎると初速(ページの表示が)遅くなるので何とかしたい
    - コード量増加に伴う劣化
    - 簡単に黒魔術化するため、メンテナンスビリティの維持が難しい
- ページの表示前に一式を判定してしまうのは無駄
    - ページのフロー/リフローを伴う判定は避けるべき
    - ページ表示に不要なオブジェクトの生成と破棄を行うとペナルティ(GC発生)が課せられてしまう
- PCブラウザでは大した問題ではなくても、モバイル、とくに WebGame の世界では初速はかなり大きな問題になる
- Canvas/WebGL のレンダリング不具合を回避するためには、ハードウェアスペック(GPUモデル)を知る必要がある
- 3G, LTE, NFC, GPS が物理的に利用できるか知りたい
- CPU のコア数と、メモリサイズも知りたい

これらの問題を解決するため、次のように発想しました。

- docomo, au, softbank から販売されたモバイルデバイスの特徴をカタログ化した、デバイスカタログを搭載するのはどうだろう?
- [Can i use](http://caniuse.com/) などのよく知られた(Wellknown)な情報でカバーできる部分については、動的に判別するコードは最小限にできるはず
- 動的判定は最小限に留め、その以外の機能については、必要になる直前に有効/無効を判別できるようにすべき
- DOMContentLoaded前後の一番忙しい時間帯に余計な仕事をブラウザやるべきではない

これらを踏まえ、Spec.js の実装はこのようになっています。

- 与えられた引数(env)や UserAgent の情報を元に、デバイスのハードウェアスペック(GPU, CPU, RAM, DISPLAY), ブラウザの種類, 機能を判別し結果を保持する
- ユーザが更に多くの情報を必要とする場合は、その都度APIを叩いてもらう
- 利用しない判別APIは無駄なので WebModule のコンパイル機能でコードをごっそり削れるようにする
- JavaScript単体では取得不可能なデバイス情報をユーザに開示する
    - モバイルデバイスの RAMサイズに応じたリソースキャッシュ/GCの余裕がどれぐらいあるか、類推できるようにする
    - 利用可能なスレッド数が分かるため、WebWorkers の数を制御できる
    - GPUなどの既知の不具合にピンポイントで対応するコードが記述可能になる
    ```js
    // Android 4.0〜4.3.x の Android Browser で
    // GPU が ADRENO 205 だった場合に
    // Canvas の描画不具合を回避するコードを書く

    var spec = new Spec();
    var osVer = parseFloat(spec.OS_VERSION);

    if (spec.DETECTED) {
        if (spec.OS_TYPE === "Android" && spec.BROWSER_NAME === "Browser") {
            if (osVer >= 4.0 && osVer < 4.4) { 
                if (spec.GPU_TYPE + spec.GPU_ID === "ADRENO205") {
                    // fix canvas bugs.
                }
            }
        }
    }
    ```

Spec.js を使うと、これまでにない実装が可能になります。

## API List

- lib/Spec.js
    - [Spec](#spec)
    - [Spec#hasDeviceID](#specprototypehasdeviceid)
    - [Spec#getSpecObject](#specprototypegetspecobject)
    - [Spec#candevicefeature](#specprototypecandevicefeature)
    - [Spec#dump](#specprototypedump)
    - [Spec#setWebView](#specprototypesetwebview)
    - [Spec#prefix](#specprototyprefix)





## Spec

new Spec(env:Object = {}) は、デバイスのスペックを収集します。  

収集した情報は、Spec の[プロパティ](#spec-public-properties)から直接参照できます。

```js
var spec = new Spec();

console.log( spec.DEVICE_ID ); // デバイスID を表示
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

### Alternate Device ID
発売されて間もないデバイスや、海外で発売されたマイナーなデバイスはデバイスカタログに載っていないため、DEVICE_ID を頼りにデバイスの情報を収集することができません。  
そのような場合に備えて、Spec.js では 代替(Alternate Device) ID の仕組みを提供しています。

代替ID を有効にするには、env.alt = true を指定します。

env.alt = true の場合は、未知のデバイスを見つけた場合でも処理を中断せず、
USER_AGENT から得られた [OS][] と [OS_VERSION][] に応じて、以下の代替ID を DEVICE_ID に設定し情報の収集を続行します。

| OS | OS_VERSION | DEVICE_ID(Alternate Device ID) |
|-----|-----------|----------------------|
| "iOS" |           | "iPhone 5s"        |
| "Android" | 4.3未満 | "XT1058"  (Moto X) |
| "Android" | 4.3以上 | "Nexus 5"        |
| "WPhone" |   | "Lumia 1520"     |

代替ID を利用した場合は、DETECTED が false になります。  
また、UserAgent に DEVICE_ID らしき文字列が見つかった場合は、その文字列を CANDIDATE に設定します。



### Spec Public Properties

Spec インスタンスが直接公開しているプロパティの一覧と、iPhone 5, Nexus Ace(架空のデバイス)での実行例です。

```js
// new Spec(iPhone 5)

var iPhone5 = "Mozilla/5.0 (iPhone; CPU iPhone OS 6_0 like Mac OS X) AppleWebKit/536.26 (KHTML, like Gecko) Version/6.0 Mobile/10A403 Safari/8536.25";
console.log( JSON.stringify( new Spec({ alt: true, USER_AGENT: iPhone5 }).copy(), null, 2 ));
```

```js
// new Spec(Nexus Ace)
//      DEVICE_ID が Nexus 5 になり、 GPU_* と CPU_* などが Nexus 5 のものになります
//      CANDIDATE が ["Nexus Ace"] になり、DETECTED が false になります

var NexusAce = "Mozilla/5.0 (Linux; Android 4.4; Nexus Ace Build/BuildID) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/30.0.0.0 Mobile Safari/537.36";
console.log( JSON.stringify( new Spec({ alt: true, USER_AGENT: NexusAce }).copy(), null, 2 ));
```

| public properties                             |                               | new Spec(iPhone 5) | new Spec(Nexus Ace) |
|-----------------------------------------------|-------------------------------|--------------------|---------------------|
| <a name="DEVICE_ID">DEVICE_ID                 | DeviceごとのユニークなIDです  | "iPhone 5"    | "Nexus 5" |
| <a name="SOC_ID">SOC_ID                       | Soc ID です                   | "A6"          | "MSM8974AA" |
| <a name="BRAND_NAME">BRAND_NAME               | デバイスのブランド/メーカー名です。全て大文字です | "APPLE"   | "GOOGLE" |
| <a name="FEATURE_BITS">FEATURE_BITS           | デバイスに実装されている機能を示すビットパターンです | 0x07 | 0x0f |
| <a name="LANGUAGE">LANGUAGE                   | コンテンツ表示用の言語です | "en" | "ja" |
| <a name="DETECTED">DETECTED                   | DEVICE_ID がデバイスカタログに載っている場合に true になります。<br />false なら DEVICE_ID には 代替ID が設定されています | true | false |
| <a name="CANDIDATE">CANDIDATE                 | DEVICE_ID が一意に特定できない場合に、候補となる DEVICE_ID を格納しています。<br />また代替ID を利用した場合に、UserAgentから見つかった DEVICE_ID らしき文字列が格納される場合があります | ["iPhone 5", "iPhone 5c", "iPhone 5s"] | ["Nexus Ace"] |
| <a name="OS">OS                               | OS 名です | "iOS" | "Android" |
| <a name="OS_VERSION">OS_VERSION               | OS バージョンです。<br /> "Major.Minor.Patch" からなる文字列です | "7.0.0" | "4.4.0" |
| <a name="OS_FIRST_VERSION">OS_FIRST_VERSION   | デバイス発売時の OS バージョンです | "6.0.0" | "4.4.0" |
| <a name="OS_LAST_VERSION">OS_LAST_VERSION     | サポート終了時の OS バージョンです | "7.1.2" | "4.4.3" |
| <a name="RAM">RAM                             | RAMサイズです。単位はMBです | 1024 | 2048 |
| <a name="GPU_ID">GPU_ID                       | GPU ID です                 | "SGX543MP3" | "330" |
| <a name="GPU_TYPE">GPU_TYPE                   | GPU TYPE です。全て大文字です  | "POWER_VR" | "ADRENO" |
| <a name="CPU_TYPE">CPU_TYPE                   | CPU TYPE です。全て大文字です  | "ARM" | "ARM" |
| <a name="CPU_CLOCK">CPU_CLOCK                 | CPU クロック数です。単位は MHz です | 1.3 | 2.2 |
| <a name="CPU_CORES">CPU_CORES                 | CPU のコア数です                    | 2 | 4 |
| <a name="DISPLAY_DPR">DISPLAY_DPR             | Device Pixel Ratio の値です。<br />Retina デバイスでは 2 以上の値になります | 2 | 3 |
| <a name="DISPLAY_PPI">DISPLAY_PPI             | Pixel Per Inch の値です | 326 | 445 |
| <a name="DISPLAY_INCH">DISPLAY_INCH           | ディスプレイのサイズです。単位はinchです | 4 | 5 |
| <a name="DISPLAY_LONG">DISPLAY_LONG           | ディスプレイの長辺です。単位はpixelです | 1136 | 1920 |
| <a name="DISPLAY_SHORT">DISPLAY_SHORT         | ディスプレイの短辺です。単位はpixelです | 640 | 1080 |
| <a name="DISPLAY_TOUCH">DISPLAY_TOUCH         | 同時にタッチ可能なポイント数を指定します | 5 | 5 |
| <a name="WEB_VIEW">WEB_VIEW                   | WebView 動作時に true にします。<br />[setWebView](#specprototypesetwebview)() で値を設定できます | false | false |
| <a name="USER_AGENT">USER_AGENT               | UserAgent 文字列です | 略 | 略 |
| <a name="BROWSER_NAME">BROWSER_NAME           | ブラウザ名です | "Safari" | "Chrome" |
| <a name="BROWSER_ENGINE">BROWSER_ENGINE       | ブラウザのレンダリングエンジンです | "WebKit" | "Blink" |
| <a name="BROWSER_VERSION">BROWSER_VERSION     | ブラウザのバージョンです | "7.0.0" | "30.0.0" |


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
    this["DEVICE_ID"] = "";         // Device ID picked up from the UserAgent string. eg: "iPhone 5"
    this["SOC_ID"] = "";            // System On Chip ID (UPPER_CASE STRING). eg: "MSM8974", "A5X"
    this["BRAND_NAME"] = "";        // Device brand name or device maker name (UPPER_CASE STRING). eg: "OTHER", "APPLE", "GOOGLE", "AMAZON"...
    this["FEATURE_BITS"] = 0;       // A bit pattern that indicates the features and functionality of the device.
    this["LANGUAGE"] = lang;        // Browser/Content language. "en", "ja", ...
    this["DETECTED"] = false;       // Device is described in the catalog.
    this["CANDIDATE"] = [];         // Candidate the device ID lists. If cannot be device id determined. ["iPhone 5", "iPhone 5c", "iPhone 5s"]
    // --- OS ---
    this["OS"] = os;                // The OS name. eg: "Android", "iOS", "WPhone", "Windows", "Mac", "Firefox", "Fire", "Game"
    this["OS_VERSION"] = osVer;     // Detected Current OS version from User Agent string. format "{{Major}},{{Minor}},{{Patch}}"
                                    // Convert to a floating point number are `parseFloat(spec["OS_VERSION"])`
    this["OS_FIRST_VERSION"] = "0.0.0"; // The OS version of the device at the release date. format "{{Major}},{{Minor}},{{Patch}}"
    this["OS_LAST_VERSION"]  = "0.0.0"; // The OS version of the end of support. format "{{Major}},{{Minor}},{{Patch}}"
    // --- MEMORY / GPU / CPU ---
    this["RAM"] = 0.0;              // RAM MBs.
    this["GPU_ID"] = "";            // GPU ID. eg: "330"
    this["GPU_TYPE"] = "";          // GPU type (UPPER CASE STRING). eg: "ADRENO", "TEGRA", "POWER_VR", "MALI", "IMMERSION", ...
    this["CPU_TYPE"] = "";          // CPU type. "ARM", "ARM64", "ATOM"
    this["CPU_CLOCK"] = 0.0;        // CPU clock, GHz.
    this["CPU_CORES"] = 0;          // CPU cores. 1(single core), 2(dual core), 4(quad core)
    // --- DISPLAY ---
    this["DISPLAY_DPR"] = dpr;      // Display Device Pixel Ratio. window.devicePixelRatio value
    this["DISPLAY_PPI"] = 0;        // Display Pixel Per Inch.
    this["DISPLAY_INCH"] = 0.0;     // Display inches.
    this["DISPLAY_LONG"] = long_;   // Display long edge, pixels.
    this["DISPLAY_SHORT"] = short_; // Display short edge, pixels.
    this["DISPLAY_TOUCH"] = touch;  // Display multi touch fingers. device catalog value or navigator.maxTouchPoints value
                                    // see https://code.google.com/p/android/issues/detail?id=11909
    // --- BROWSER ---
    this["WEB_VIEW"] = false;       // Is WebView flag. This value set by user.
    this["USER_AGENT"] = ua;        // navigator.userAgent value or Spec({ userAgent: ... }) value.
                                    // Some functions refer to this value, the results will change.
    this["BROWSER_NAME"] = browserName; // Browser name. "Chrome", "Firefox", "Browser", "IE", "Safari", "WebKit"
                                        // Android Browser -> "Browser"
                                        // Android WebView -> "Browser"
                                        // Chrome WebView  -> "Chrome"
                                        // S Browser       -> "Chrome"
                                        // Fire Phone      -> "Browser"
                                        // Kindle          -> "Browser"
    this["BROWSER_ENGINE"] = browserEngine; // Browser render engine. "Blink", "Trident", "Gecko", "WebKit"
    this["BROWSER_VERSION"] = browserVersion; // Browser version from UserAgent String. format: "{{Major}}.{{Minor}}.{{Patch}}"

    if (ua) {
        var deviceID = _overwriteVagueDeviceID(this, _detectDeviceID(ua, os));

        this["DEVICE_ID"] = deviceID;
        this["CANDIDATE"] = _getCandidateID(deviceID);

        if ( this["hasDeviceID"](deviceID) ) { // wellknown device?
            _setDeviceSpec(this, deviceID);
            this["DETECTED"] = true;
        } else if (alt) { // unknown device -> set alternate device id
            var altDeviceID = _getAlternateDeviceID(os, osVer);

            if ( altDeviceID && this["hasDeviceID"](altDeviceID) ) {
                _setDeviceSpec(this, altDeviceID);
                this["DEVICE_ID"] = altDeviceID;
                this["DETECTED"] = false;
                this["CANDIDATE"] = [deviceID];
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

  //that["DEVICE_ID"]       = deviceID;
    that["SOC_ID"]          = socID;
    that["BRAND_NAME"]      = _num2str(BRAND_NAMES, data[0]);
    that["FEATURE_BITS"]    = data[11];
  //that["LANGUAGE"]
  //that["DETECTED"]
  //that["CANDIDATE"]
  //that["OS"]
  //that["OS_VERSION"]
    that["OS_FIRST_VERSION"]= _toVersionString(data[2]);
    that["OS_LAST_VERSION"] = _toVersionString(data[3]);
    that["RAM"]             = data[8];
    that["GPU_ID"]          = socdata[4];
    that["GPU_TYPE"]        = _num2str(GPU_TYPES, socdata[3]);
    that["CPU_TYPE"]        = _num2str(CPU_TYPES, socdata[0]);
    that["CPU_CLOCK"]       = socdata[1];
    that["CPU_CORES"]       = socdata[2];
    that["DISPLAY_DPR"]     = data[7] || that["DISPLAY_DPR"];
    that["DISPLAY_PPI"]     = data[6];
    that["DISPLAY_INCH"]    = data[10];
    that["DISPLAY_LONG"]    = Math.max(data[4], data[5]) || that["DISPLAY_LONG"];
    that["DISPLAY_SHORT"]   = Math.min(data[4], data[5]) || that["DISPLAY_SHORT"];
    that["DISPLAY_TOUCH"]   = data[9] || that["DISPLAY_TOUCH"];
  //that["WEB_VIEW"]
  //that["USER_AGENT"]
  //that["BROWSER_NAME"]
  //that["BROWSER_ENGINE"]
  //that["BROWSER_VERSION"]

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

    var value = this["FEATURE_BITS"];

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


## Spec.prototype.proxy

Spec#proxy(parent:Object, property:String):Object は、必要に応じてベンダープリフィクスを付与したオブジェクトを返します。  
parent["property"] または parent["ベンダープリフィクス" + "Property"] にアクセス出来ない場合は null を返します。

```js
function Spec_prefix(parent,     // @arg Object - parent Object
                     property) { // @arg String - target property
                                 // @ret Object - parent[property] or parent["webkit" + Property]
                                 // @desc add vendor prefix
//{@dev
    $valid(!$type(parent, "null|undefined"), Spec_prefix, "parent");
    $valid($type(property, "String"),        Spec_prefix, "property");
//}@dev

    if (property in parent) {
        return parent[property];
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
        return parent[prefixed];
    }
    return null;
}
```

ゲームパッドAPI(navigator.getGamepads または navigator.webkitGetGamepads) にアクセスするには、以下のようにします。

```js
var spec = new Spec();
var gamepads = spec.proxy(navigator, "getGamepads");
```


## 関連リンク

- https://github.com/uupaa/Browser.js/wiki/Browser

[Spec.js]:  https://github.com/uupaa/Spec.js/wiki/Spec
[Browser.js]: https://github.com/uupaa/Browser.js/wiki/Browser

[Spec]:  https://github.com/uupaa/Spec.js/wiki/Spec#spec
[Browser]: https://github.com/uupaa/Browser.js/wiki/Browser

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
