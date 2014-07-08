Spec.js は、[Device.js][], [Browser.js][] と組み合わせて使用するライブラリです。  
[Spec][]() で生成した [SpecObject][] に対し [Device][]() や [Browser][]() を順番に適用することで、デバイスのハードウェアスペックや、ブラウザで利用可能な機能を判別するための情報を収集することができます。


## Spec

Spec(param:Object = {}):[SpecObject][] は、UserAgent から得られた情報を設定した、新しい SpecObject を返します。

param はデバッグ/テスト用です。以下の情報を与えることで、特定のブラウザの環境をエミュレーションした状態でテストを行えます。

| property          | default |            |
|-------------------|---------|------------|
| param.dpr         | window.devicePixelRatio または 1.0 | 画面の解像度, Retina Display では 2.0 になります  |
| param.touch       | window.maxTouchPoints または 0 | タッチ数 | 
| param.width       | window.screen.width または 0 | 画面の幅 |
| param.height      | window.screen.height または 0 | 画面の高さ |
| param.language    | window.navigator.language または "en" | ブラウザのコンテンツ表示用言語 |
| param.userAgent   | window.navigator.userAgent または "" | ユーザエージェント文字列 |


```js
function Spec(param) { // @arg Object = {} - { dpr, touch, width, height, language, userAgent }
                       // @param.dpr Number = 1.0
                       // @param.touch Integer = 0;
                       // @param.width Integer = 0
                       // @param.height Integer = 0
                       // @param.language String = "en"
                       // @param.userAgent String = ""
                       // @ret SpecObject - { ID, SOC, ... }
                       // @desc Create SpecObject.
//{@dev
    $valid($type(param, "Object|omit"), Spec, "param");
    $valid($keys(param, "dpr|touch|width|height|language|userAgent"), Spec, "param");
//}@dev

    param = param || {};

    var spec   = Spec_create();
    var screen = global["screen"]    || {};
    var nav    = global["navigator"] || {};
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
        _detectOS(spec, ua);      // OS_TYPE, OS_VERSION
        _detectID(spec, ua);      // ID
        _detectBrowser(spec, ua); // BROWSER_NAME, BROWSER_ENGINE, BROWSER_VERSION
    }
    return spec;
}
```

## Spec.create

Spec.create():[SpecObject][] は、デフォルト値が設定された、空の [SpecObject][] を生成し返します。


```js
function Spec_create() {
    // [S] = Set in Spec.js
    // [D] = Set in Device.js
    // [B] = Set in Browser.js
    // [U] = Set by User.
    return {
        // --- DEVICE ---
        "ID":                   "",     // [S,D] Device ID picked up from the UserAgent string. eg: "iPhone 5"
        "ID_CANDIDATE":         [],     // [S,D] Candidate the device ID lists. If cannot be device id determined. ["iPhone 5", "iPhone 5c", "iPhone 5s"]
        "SOC":                  "",     // [D] System on chip name. eg: "MSM8974", "A5X"
        "BRAND":                "",     // [D] Device brand name or device maker name. eg: "Other", "Apple", "Google", "Amazon"...
        "DETECTED":             false,  // [D] Device is described in the catalog.
        "LANGUAGE":             "",     // [S] Browser/Content language. "en", "ja", ...
        "FEATURE":              0,      // [D] A bit pattern that indicates the features and functionality of the device.
        // --- OS ---
        "OS_TYPE":              "",     // [S] The OS type. eg: "Android", "iOS", "Windows Phone", "Windows", "Mac OS X", "Firefox OS", "Fire OS", "Game"
        "OS_VERSION":           "0.0.0",// [S] Detected Current OS version from User Agent string. format "{{Major}},{{Minor}},{{Patch}}"
                                        //     Convert to a floating point number are `parseFloat(spec["OS_VERSION"])`
        "OS_RELEASE_VERSION":   "0.0.0",// [D] The OS version of the device at the release date. format "{{Major}},{{Minor}},{{Patch}}"
        "OS_HIGHEST_VERSION":   "0.0.0",// [D] The OS version of the end of support. format "{{Major}},{{Minor}},{{Patch}}"
        // --- CPU ---
        "CPU_TYPE":             "",     // [D] CPU type. "ARM", "ARM64", "ATOM"
        "CPU_CLOCK":            0.0,    // [D] CPU clock, GHz.
        "CPU_CORES":            0,      // [D] CPU cores. 1(single core), 2(dual core), 4(quad core)
        // --- GPU ---
        "GPU_TYPE":             "",     // [D] GPU type. eg: "Adreno", "Tegra", "PowerVR", "Mali", "Immersion", ...
        "GPU_ID":               "",     // [D] GPU ID. eg: "330"
        // --- MEMORY ---
        "RAM":                  0.0,    // [D] RAM size, MBs.
        // --- DISPLAY ---
        "DISPLAY_DPR":          0.0,    // [S,D] Display Device Pixel Ratio. window.devicePixelRatio value
        "DISPLAY_PPI":          0,      // [D] Display Pixel Per Inch.
        "DISPLAY_SIZE":         0.0,    // [D] Display size, Inches.
        "DISPLAY_LONG":         0,      // [D] Display long edge, pixels.
        "DISPLAY_SHORT":        0,      // [D] Display short edge, pixels.
        "DISPLAY_TOUCH":        0,      // [D] Display multi touch fingers. device catalog value or navigator.maxTouchPoints value
                                        //     see https://code.google.com/p/android/issues/detail?id=11909
        // --- BROWSER ---
        "USER_AGENT":           "",     // [S] navigator.userAgent value or Spec({ userAgent: ... }) value.
        "WEB_VIEW":             false,  // [U] Is WebView flag. This value set by user.
                                        //     Some functions refer to this value, the results will change.
        "BROWSER_NAME":         "",     // [S] Browser name. "Chrome", "Firfox", "Browser", "IE", "Safari", "WebKit"
                                        //     Android Browser -> "Browser"
                                        //     Android WebView -> "Browser"
                                        //     Chrome WebView  -> "Chrome"
                                        //     S Browser       -> "Chrome"
                                        //     Fire Phone      -> "Browser"
                                        //     Kindle          -> "Browser"
        "BROWSER_ENGINE":       "",     // [S] Browser render engine. "Blink", "Trident", "Gecko", "WebKit"
        "BROWSER_VERSION":      "0.0.0" // [S] Browser version from UserAgent String. format: "{{Major}}.{{Minor}}.{{Patch}}"
    };
}
```

## SpecObject

SpecObject はデバイスやブラウザの情報の入れ物です。  
[Spec][](), [Spec.create()](#speccreate), [Device.id][]() が返します。

[Spec][]() が返す SpecObject に対して [Device][]() や [Browser][]() を順番に適用することで、各プロパティに値が設定されます。

デバイスが特定できない場合や、情報が不足している場合は、いくつかのプロパティが未設定の状態(デフォルト値のまま)になります。

```js
var spec = Browser( Device( Spec() ) );

if ( spec.ID === "Nexus 7 (2013)" ) {
    if (spec.BROWSER_ENGINE === "Blink" && parseFloat(spec.BROWSER_VERSION) > 32) {
        // your task
    }
}
```


#### Wellknown Device

以下は、[Spec][](), [Device][](), [Device.id][]() で設定される SpecObject のプロパティの一覧です。
[Spec][]() で UserAgent から抽出したデバイス ID が、Device.js のデバイスカタログに存在しない場合は、設定されるプロパティが少々異なります。[Alternate Device](#alternatedevice) の表を参照してください。

| SpecObject          | Spec() | Device() | Device.id() |
|---------------------|--------|----------|-------------|
| ID                  | YES    | YES      | YES         |
| ID_CANDIDATE        | YES    |          |             |
| SOC                 |        | YES      | YES         |
| BRAND               |        | YES      | YES         |
| DETECTED            |        | true     | true        |
| LANGUAGE            | YES    |          |             |
| FEATURE             |        | YES      | YES         |
| OS_TYPE             | YES    |          | YES         |
| OS_VERSION          | YES    |          | YES         |
| OS_RELEASE_VERSION  |        | YES      | YES         |
| OS_HIGHEST_VERSION  |        | YES      | YES         |
| CPU_TYPE            |        | YES      | YES         |
| CPU_CLOCK           |        | YES      | YES         |
| CPU_CORES           |        | YES      | YES         |
| GPU_TYPE            |        | YES      | YES         |
| GPU_ID              |        | YES      | YES         |
| RAM                 |        | YES      | YES         |
| DISPLAY_DPR         | YES    | YES      | YES         |
| DISPLAY_PPI         |        | YES      | YES         |
| DISPLAY_SIZE        |        | YES      | YES         |
| DISPLAY_LONG        | YES    | YES      | YES         |
| DISPLAY_SHORT       | YES    | YES      | YES         |
| DISPLAY_TOUCH       | YES    | YES      | YES         |
| USER_AGENT          | YES    |          |             |
| WEB_VIEW            |        |          |             |
| BROWSER_NAME        | YES    |          |             |
| BROWSER_ENGINE      | YES    |          |             |
| BROWSER_VERSION     | YES    |          |             |

#### Alternate Device

この表は、デバイスカタログに存在しない未知のデバイスID に対し、[Device][]() や [Device.id][]() を実行した場合の動作を表したものです。  
`(*)` の部分の挙動がことなります。

| SpecObject          | Device() | Device.id() |
|---------------------|-------|-------|
| ID                  | YES   |       |
| ID_CANDIDATE        | YES (*) |       |
| SOC                 | YES   |       |
| BRAND               | YES   |       |
| DETECTED            | false (*) |       |
| LANGUAGE            |       |       |
| FEATURE             | YES   |       |
| OS_TYPE             |       |       |
| OS_VERSION          |       |       |
| OS_RELEASE_VERSION  | YES   |       |
| OS_HIGHEST_VERSION  | YES   |       |
| CPU_TYPE            | YES   |       |
| CPU_CLOCK           | YES   |       |
| CPU_CORES           | YES   |       |
| GPU_TYPE            | YES   |       |
| GPU_ID              | YES   |       |
| RAM                 | YES   |       |
| DISPLAY_DPR         | YES   |       |
| DISPLAY_PPI         | YES   |       |
| DISPLAY_SIZE        | YES   |       |
| DISPLAY_LONG        | YES   |       |
| DISPLAY_SHORT       | YES   |       |
| DISPLAY_TOUCH       | YES   |       |
| USER_AGENT          |       |       |
| WEB_VIEW            |       |       |
| BROWSER_NAME        |       |       |
| BROWSER_ENGINE      |       |       |
| BROWSER_VERSION     |       |       |

## WEB_VIEW

spec.WEB_VIEW が true の場合は、以下の関数で結果が変化します。

| 関数名           | WEB_VIEW = true |
|-----------------|-----------------|
| [Browser.isGoodByeAndroidBrowser](https://github.com/uupaa/Browser.js/wiki/Browser#browserisgoodbyeandroidbrowser)() | 常に false を返します | 



## 関連リンク

- https://github.com/uupaa/Device.js/wiki/Device
- https://github.com/uupaa/Browser.js/wiki/Browser


[SpecObject]: https://github.com/uupaa/Spec.js/wiki/Spec#wiki-specobject
[Spec.js]:  https://github.com/uupaa/Spec.js/wiki/Spec
[Device.js]:  https://github.com/uupaa/Device.js/wiki/Device
[Browser.js]: https://github.com/uupaa/Browser.js/wiki/Browser

[Spec]:  https://github.com/uupaa/Spec.js/wiki/Spec#spec
[Device]:  https://github.com/uupaa/Device.js/wiki/Device
[Device.id]:  https://github.com/uupaa/Device.js/wiki/Device#deviceid
[Browser]: https://github.com/uupaa/Browser.js/wiki/Browser
[代替デバイス]: https://github.com/uupaa/Device.js/wiki/Device#alternatedevice
