Spec.js は、環境変数 UserAgent からデバイスのハードウェアスペックやブラウザの機能を判別し、収集した情報を [SpecObject][] にまとめます。

## Spec

Spec(param:Object = {}):[SpecObject][] は、デバイスのスペックを収集し SpecObject を返します。

param に指定可能な値は以下の通りです。

| param.*               | 内容                          |
|-----------------------|-------------------------------|
| param.alt = false     | 検出したデバイス [ID][] が<br />デバイスカタログに載っていない場合に、<br />[代替のデバイス ID](#alternate-device-id)を設定します |
| param.dpr = 1.0       | 画面の解像度を指定します。<br /> Retina Display では 2.0 になります |
| param.touch = 0       | 同時にタッチ可能なポイント数を指定します |
| param.width = 0       | ブラウザのコンテンツ領域の幅を指定します。単位はpixelです |
| param.height = 0      | ブラウザのコンテンツ領域の高さを指定します。単位はpixelです |
| param.language = "en" | ブラウザの表示言語を指定します |
| param.userAgent = ""  | ブラウザのユーザエージェントを指定します |


Spec は以下のフェーズで分析を行います。

1. 環境変数を収集し、SpecObject の [LANGUAGE][], [USER_AGENT][], [DISPLAY_DPR][], [DISPLAY_LONG][], [DISPLAY_SHORT][], [DISPLAY_TOUCH][] を設定します
2. UserAgent を分析し、SpecObject の [OS][], [OS_VERSION][] を設定します
3. UserAgent を分析し、SpecObject の [ID][] を設定します。ID はデバイスを一意に特定する文字列になります
4. UserAgent を分析し、SpecObject の [BROWSER_NAME][], [BROWSER_ENGINE][], [BROWSER_VERSION][] を設定します
5. Spec.js に内蔵されているデバイスカタログから ID を検索し、[SOC][], [BRAND][], [FEATURE][], [OS_*_VERSION][], [CPU_*][], [GPU_*][], [RAM][], [DISPLAY_*][] を設定します

参照する環境変数は以下になります。param.* で値が指定されている場合は param の値を優先的に参照します。

| 環境変数                 | param による指定  | デフォルト値 | 意味             |
|--------------------------|-------------------|--------------|------------------|
| window.devicePixelRatio  | param.dpr         | 1.0          | 画面の解像度, Retina Display では 2.0 になります  |
| navigator.maxTouchPoints | param.touch       | 0            | 同時にタッチ可能なポイント数 |
| screen.width             | param.width       | 0            | ブラウザのコンテンツ領域の幅(単位はpixel) |
| screen.height            | param.height      | 0            | ブラウザのコンテンツ領域の高さ(単位はpixel) |
| navigator.language       | param.language    | "en"         | ブラウザの表示言語 |
| navigator.userAgent      | param.userAgent   | ""           | ブラウザのユーザエージェント |

UserAgent のフォーマットが不正な場合や、検出したデバイス[ID][]がデバイスカタログに記載されていない場合は、
収集できる情報が限定的になります。

### Alternate Device ID
param.alt = true を指定している場合は、USER_AGENT から求めた [OS][] と [OS_VERSION][] に応じて以下の代替IDを設定し、情報の収集を続行します。

| OS | OS_VERSION | 代替ID(Alternate ID) |
|-----|-----------|----------------------|
| "iOS" |           | "iPhone 5s"        |
| "Android" | 4.3未満 | "XT1058"         |
| "Android" | 4.3以上 | "Nexus 5"        |
| "Windows Phone" |   | "Lumia 1520"     |


```js
function Spec(param) { // @arg Object = {} - { dpr, touch, width, height, language, userAgent }
                       // @param.alt Boolean = false
                       // @param.dpr Number = 1.0
                       // @param.touch Integer = 0
                       // @param.width Integer = 0
                       // @param.height Integer = 0
                       // @param.language String = "en"
                       // @param.userAgent String = ""
                       // @ret SpecObject - { ID, SOC, ... }
//{@dev
    $valid($type(param, "Object|omit"), Spec, "param");
    $valid($keys(param, "alt|dpr|touch|width|height|language|userAgent"), Spec, "param");
//}@dev

    param = param || {};

    var spec   = Spec_create();
    var screen = global["screen"]    || {};
    var nav    = global["navigator"] || {};
    var alt    = param["alt"]        || false;
    var dpr    = param["dpr"]        || global["devicePixelRatio"] || 1.0;
    var touch  = param["touch"]      || nav["maxTouchPoints"] || 0;
    var width  = param["width"]      || screen["width"]  || 0;
    var height = param["height"]     || screen["height"] || 0;
    var lang   = param["language"]   || nav["language"]  || "en";
    var ua     = param["userAgent"]  || nav["userAgent"] || "";

    spec["LANGUAGE"] = lang.split("-", 1)[0]; // "en-us" -> "en"
    spec["USER_AGENT"] = ua;
    spec["DISPLAY_DPR"] = dpr;
    spec["DISPLAY_LONG"] = Math.max(width, height);
    spec["DISPLAY_SHORT"] = Math.min(width, height);
    spec["DISPLAY_TOUCH"] = touch;

    if (ua) {
        _detectOS(spec, ua);      // OS, OS_VERSION
        _detectID(spec, ua);      // ID
        _detectBrowser(spec, ua); // BROWSER_NAME, BROWSER_ENGINE, BROWSER_VERSION

        var id = spec["ID"];

        if ( Spec_has(id) ) { // cataloged?
            _setDeviceSpec(spec, id);
            spec["DETECTED"] = true;
        } else if (alt) {
            // unknown device -> set alternate device id
            var alt = _getAlternateDeviceID(spec);

            if ( alt && Spec_has(alt) ) {
                _setDeviceSpec(spec, alt);
                spec["ID"] = alt;
                spec["DETECTED"] = false;
                spec["ID_CANDIDATE"] = [id];
            }
        }
    }
    return spec;
}

function _getAlternateDeviceID(spec) {
    var ver = parseFloat(spec["OS_VERSION"]);

    switch (spec["OS"]) {
    case "iOS":           return "iPhone 5s";
    case "Android":       return ver >= 4.3 ? "Nexus 5" : "XT1058";
    case "Windows Phone": return "Lumia 1520";
    }
    return "";
}
```

## Spec.has

Spec.has(id:DeviceIDString):Boolean は、id がデバイスカタログに存在する場合に true を返します。

```js
function Spec_has(id) { // @arg DeviceIDString
                        // @ret Boolean
    return id && id in Spec["catalog"]["device"];
}
```

## Spec.get

Spec.get(id:DeviceIDString):SpecObject|null は、id がデバイスカタログに存在する場合に、デバイスの静的な情報をまとめた SpecObject を返します。

デバイスカタログに存在しない場合は null を返します。

```js
function Spec_get(id) { // @arg DeviceIDString
                        // @ret SpecObject|null
    return Spec_has(id) ? _setDeviceSpec(Spec(), id)
                        : null;
}

function _setDeviceSpec(spec, id) {
    var data    = Spec["catalog"]["device"][id];
    var socid   = _num2str(SOCS, data[1]);
    var socdata = Spec["catalog"]["soc"][socid]; // [TYPE, CPU-CLOCK, CPU-CORES, GPU-TYPE, GPU-ID]

  //spec["ID"]                  = id;
    spec["SOC"]                 = socid;
    spec["BRAND"]               = _num2str(BRANDS, data[0]);
    spec["FEATURE"]             = data[11];
  //spec["LANGUAGE"]
  //spec["DETECTED"]
  //spec["ID_CANDIDATE"]
  //spec["OS"]
  //spec["OS_VERSION"]
    spec["OS_RELEASE_VERSION"]  = _toVersionString(data[2]);
    spec["OS_HIGHEST_VERSION"]  = _toVersionString(data[3]);
    spec["CPU_TYPE"]            = _num2str(CPU_TYPES, socdata[0]);
    spec["CPU_CLOCK"]           = socdata[1];
    spec["CPU_CORES"]           = socdata[2];
    spec["GPU_TYPE"]            = _num2str(GPU_TYPES, socdata[3]);
    spec["GPU_ID"]              = socdata[4];
    spec["RAM"]                 = data[8];
    spec["DISPLAY_DPR"]         = data[7] || spec["DISPLAY_DPR"];
    spec["DISPLAY_PPI"]         = data[6];
    spec["DISPLAY_INCH"]        = data[10];
    spec["DISPLAY_LONG"]        = Math.max(data[4], data[5]) || spec["DISPLAY_LONG"];
    spec["DISPLAY_SHORT"]       = Math.min(data[4], data[5]) || spec["DISPLAY_SHORT"];
    spec["DISPLAY_TOUCH"]       = data[9] || spec["DISPLAY_TOUCH"];
  //spec["USER_AGENT"]
  //spec["WEB_VIEW"]
  //spec["BROWSER_NAME"]
  //spec["BROWSER_ENGINE"]
  //spec["BROWSER_VERSION"]

    return spec;
}
```


## Spec.create

Spec.create():[SpecObject][] は、デフォルト値が設定された状態の [SpecObject][] を返します。


```js
function Spec_createSpecObject() {
    return {
        // --- DEVICE ---
        "ID":                 "",      // Device ID picked up from the UserAgent string. eg: "iPhone 5"
        "SOC":                "",      // System on chip name (UPPER_CASE STRING). eg: "MSM8974", "A5X"
        "BRAND":              "",      // Device brand name or device maker name (UPPER_CASE STRING). eg: "OTHER", "APPLE", "GOOGLE", "AMAZON"...
        "FEATURE":            0,       // A bit pattern that indicates the features and functionality of the device.
        "LANGUAGE":           "",      // Browser/Content language. "en", "ja", ...
        "DETECTED":           false,   // Device is described in the catalog.
        "ID_CANDIDATE":       [],      // Candidate the device ID lists. If cannot be device id determined. ["iPhone 5", "iPhone 5c", "iPhone 5s"]
        // --- OS ---
        "OS":                 "",      // The OS name. eg: "Android", "iOS", "Windows Phone", "Windows", "Mac", "Firefox OS", "Fire OS", "Game"
        "OS_VERSION":         "0.0.0", // Detected Current OS version from User Agent string. format "{{Major}},{{Minor}},{{Patch}}"
                                       // Convert to a floating point number are `parseFloat(spec["OS_VERSION"])`
        "OS_RELEASE_VERSION": "0.0.0", // The OS version of the device at the release date. format "{{Major}},{{Minor}},{{Patch}}"
        "OS_HIGHEST_VERSION": "0.0.0", // The OS version of the end of support. format "{{Major}},{{Minor}},{{Patch}}"
        // --- CPU / GPU / MEMORY ---
        "CPU_TYPE":           "",      // CPU type. "ARM", "ARM64", "ATOM"
        "CPU_CLOCK":          0.0,     // CPU clock, GHz.
        "CPU_CORES":          0,       // CPU cores. 1(single core), 2(dual core), 4(quad core)
        "GPU_TYPE":           "",      // GPU type (UPPER CASE STRING). eg: "ADRENO", "TEGRA", "POWER_VR", "MALI", "IMMERSION", ...
        "GPU_ID":             "",      // GPU ID. eg: "330"
        "RAM":                0.0,     // RAM MBs.
        // --- DISPLAY ---
        "DISPLAY_DPR":        0.0,     // Display Device Pixel Ratio. window.devicePixelRatio value
        "DISPLAY_PPI":        0,       // Display Pixel Per Inch.
        "DISPLAY_INCH":       0.0,     // Display inches.
        "DISPLAY_LONG":       0,       // Display long edge, pixels.
        "DISPLAY_SHORT":      0,       // Display short edge, pixels.
        "DISPLAY_TOUCH":      0,       // Display multi touch fingers. device catalog value or navigator.maxTouchPoints value
                                       // see https://code.google.com/p/android/issues/detail?id=11909
        // --- BROWSER ---
        "USER_AGENT":         "",      // navigator.userAgent value or Spec({ userAgent: ... }) value.
        "WEB_VIEW":           false,   // Is WebView flag. This value set by user.
                                       // Some functions refer to this value, the results will change.
        "BROWSER_NAME":       "",      // Browser name. "Chrome", "Firefox", "Browser", "IE", "Safari", "WebKit"
                                       // Android Browser -> "Browser"
                                       // Android WebView -> "Browser"
                                       // Chrome WebView  -> "Chrome"
                                       // S Browser       -> "Chrome"
                                       // Fire Phone      -> "Browser"
                                       // Kindle          -> "Browser"
        "BROWSER_ENGINE":     "",      // Browser render engine. "Blink", "Trident", "Gecko", "WebKit"
        "BROWSER_VERSION":    "0.0.0"  // Browser version from UserAgent String. format: "{{Major}}.{{Minor}}.{{Patch}}"
    };
}
```

## SpecObject

SpecObject はデバイスやブラウザの情報の入れ物です。


```js
var spec = Browser( Device( Spec() ) );

if ( spec.ID === "Nexus 7 (2013)" ) {
    if (spec.BROWSER_ENGINE === "Blink" && parseFloat(spec.BROWSER_VERSION) > 32) {
        // your task
    }
}
```

## WEB_VIEW

spec.WEB_VIEW が true の場合は、以下の関数で結果が変化します。

| 関数名           | WEB_VIEW = true |
|-----------------|-----------------|
| [Browser.isGoodByeAndroidBrowser](https://github.com/uupaa/Browser.js/wiki/Browser#browserisgoodbyeandroidbrowser)() | 常に false を返します |


## 関連リンク

- https://github.com/uupaa/Browser.js/wiki/Browser

[SpecObject]: https://github.com/uupaa/Spec.js/wiki/Spec#wiki-specobject
[Spec.js]:  https://github.com/uupaa/Spec.js/wiki/Spec
[Browser.js]: https://github.com/uupaa/Browser.js/wiki/Browser

[Spec]:  https://github.com/uupaa/Spec.js/wiki/Spec#spec
[Browser]: https://github.com/uupaa/Browser.js/wiki/Browser

[ID]: #speccreate
[LANGUAGE]: #speccreate
[USER_AGENT]: #speccreate
[DISPLAY_DPR]: #speccreate
[DISPLAY_LONG]: #speccreate
[DISPLAY_SHORT]: #speccreate
[DISPLAY_TOUCH]: #speccreate
[OS]: #speccreate
[OS_VERSION]: #speccreate
[BROWSER_NAME]: #speccreate
[BROWSER_ENGINE]: #speccreate
[BROWSER_VERSION]: #speccreate
[SOC]: #speccreate
[BRAND]: #speccreate
[FEATURE]: #speccreate
[OS_*_VERSION]: #speccreate
[CPU_*]: #speccreate
[GPU_*]: #speccreate
[RAM]: #speccreate
[DISPLAY_*]: #speccreate

