Spec.js は通常では取得できないデバイスのハードウェアスペックや、ブラウザで利用可能な機能の一覧を提供します。

Spec.js は、[Device.js][], [Browser.js][] と組み合わせて使用します。

# SpecObject

SpecObject は [Spec][]() や [Spec.create()](#speccreate) が生成するデータの入れ物です。  

生成した SpecObject に対して、[Device][]() や [Browser][]() を重ねて使用することで情報を収集します。

1. [Spec][]() で [SpecObject][] を生成します
2. [Device][]() でデバイスの情報を収集します
3. [Browser][]() でブラウザの情報を収集します

```js
var spec = Spec();

console.log( spec.ID ); // "iPhone 5s"
```

```js
var spec = Browser( Device( Spec() ) );

if ( spec.ID === "Nexus 7 (2013)" ) {
    if (spec.BROWSER_ENGINE === "Blink" && parseFloat(spec.BROWSER_VERSION) > 32) {
        // your task
    }
}
```


# Spec

Spec(param:Object = {}):[SpecObject][] は、SpecObject を生成し返します。

param はデバッグ用です。ブラウザ以外の環境でテストを行うために必要となる以下の情報を指定します。  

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
        _detectConnection(spec);  // NETWORK_CONNECTION

        spec["MOBILE"] = /Android|iOS|Windows Phone/.test(spec["OS_TYPE"]);
    }
    return spec;
}
```

# Spec.create

Spec.create():[SpecObject][] は、デフォルト状態の SpecObject を生成し返します。

スペックが不明な場合や、情報が不足している箇所は、デフォルト値のままになります。

```js
function Spec_create() {
    // [S] = Set in Spec.js
    // [D] = Set in Device.js
    // [B] = Set in Browser.js
    // [U] = Set by User.
    return {
        // --- DEVICE ---
        "ID":                   "",     // [S] Device ID picked up from the UserAgent string.
                                        //     デバイスのIDです。
                                        //     2012年に発売された Nexus 7 は "Nexus 7" に、2013年モデルの Nexus 7 は "Nexus 7 (2013)" になります。
        "ID_CANDIDATE":         [],     // [S] Device ID candidate. eg: ["iPhone 5", "iPhone 5c", "iPhone 5s"]
                                        //     デバイスID が特定できない場合に候補のデバイスIDのリストを提示します。
        "SOC":                  "",     // [D] System on chip name. eg: "MSM8974"
                                        //     端末に搭載されている SoC の型番です。MSM8974 や A5X といった値になります。
        "BRAND":                "",     // [D] Brand name or maker name. eg: Google, Apple, SONY, Nokia, MicroSoft, Nintendo...
                                        //     端末のブランド名またはメーカー名です。
        "MOBILE":               false,  // [S] Mobile/Tablet Device. Maybe Android or iOS or Windows Phone
        "DETECTED":             false,  // [D] Device detected.
                                        //     デバイスID が Device.js のカタログに存在し、特定済みの場合に true になります。
        "LANGUAGE":             "",     // [S] Device/Browser language. "en", "ja", ...
                                        //     デバイスの表示言語です
        "FEATURE":              0,      // [D] Device Feature/Function.
                                        //     デバイスの機能や特徴を示すビットパターンです。Device.js で定義されています
        // --- OS ---
        "OS_TYPE":              "",     // [S] OS type. "Android", "iOS", "Windows Phone", "Windows", "Mac OS X", "Firefox OS", "Fire OS", "Game"
                                        //     OS種別です。
        "OS_VERSION":           "0.0.0",// [S] Current OS version.
                                        //     UserAgent から求めた OS のバージョン(Major, Minor, Patch)番号です。
                                        //     Major.Minor を数値として取り出すには、parseFloat(spec["OS_VERSION"]) を使ってください。
        "OS_RELEASE_VERSION":   "0.0.0",// [D] Release OS version.
                                        //     端末発売時のバージョン(Major, Minor, Patch)番号です。
        "OS_HIGHEST_VERSION":   "0.0.0",// [D] Highest OS version.
                                        //     OSの更新が停止したバージョン(Major, Minor, Patch)番号です。
        // --- CPU ---
        "CPU_TYPE":             "",     // [D] CPU type. "ARM", "ARM64", "ATOM"
                                        //     CPU 種別です。
        "CPU_CLOCK":            0.0,    // [D] CPU clock (GHz).
                                        //     CPU クロックの値です。単位は GHzです。
        "CPU_CORES":            0,      // [D] CPU cores. 1(single), 2(dual), 4(quad)
                                        //     CPU コア数です。2 がデュアル, 4 はクアッドコアになります。
//      "CPU_SIMD":             false,  // [D] Enable SIMD (aka ARM-NEON). Tegra 2 is false.
//                                      //     SIMD(NEON) をサポートしている場合に true になります。Tegra 2 では false です。
        // --- GPU ---
        "GPU_TYPE":             "",     // [D] GPU type. eg: "Adreno", "Tegra", "PowerVR", "Mali", "Immersion", ...
                                        //     GPU 種別です。
        "GPU_ID":               "",     // [D] GPU ID. eg: "330"
        // --- MEMORY ---
        "RAM":                  0.0,    // [D] RAM size. eg: 2048 (2GB)
                                        //     端末に搭載されている RAM サイズです。単位は MB です。
        // --- DISPLAY ---
        "DISPLAY_DPR":          0.0,    // [S] Display Device Pixel Ratio.
                                        //     Device Pixel Ratio (`window.devicePixelRatio`) の値です。
        "DISPLAY_PPI":          0,      // [D] Display Pixel Per Inch.
                                        //     Pixel Per Inch の値です。この値が大きいほど高精細になります。
        "DISPLAY_SIZE":         0.0,    // [D] Display size(inch).
        "DISPLAY_LONG":         0,      // [D] Display long edge.
                                        //     ディスプレイの長辺の値(long edge)です。単位は Pixel です。縦または横の大きいほうの値になります。
        "DISPLAY_SHORT":        0,      // [D] Display short edge.
                                        //     ディスプレイの短辺の値(short edge)です。単位は Pixel です。縦または横の小さいほうの値になります。
        "DISPLAY_TOUCH":        0,      // [D] Display touch fingers.
                                        //     同時に認識するタッチポイントの数です。デバイスカタログに記載された値か navigator.maxTouchPoints の値です。
                                        //     5なら五本の指を同時にトラッキングできます。
                                        //     AndroidBrowser 4.0 未満であれば、この値は 0 または 1 になります https://code.google.com/p/android/issues/detail?id=11909
        // --- NETWORK ---
        "NETWORK_GPS":          false,  // [D] Enable GPS
                                        //     デバイスに GPS が搭載されている場合に true になります。GPSを省略した廉価版が混在している場合は false になります。
        "NETWORK_3G":           false,  // [D] Enable 3G.
                                        //     デバイスに 3G が搭載されている場合に true になります。
        "NETWORK_LTE":          false,  // [D] Enable LTE. (4G)
                                        //     デバイスに LTE が搭載されている場合に true になります。
        "NETWORK_NFC":          false,  // [D] Enable NFC.
                                        //     デバイスに NFC が搭載されている場合に true になります。
        "NETWORK_WIFI":         false,  // [D] Enable Wi-Fi.
                                        //     デバイスに WiFi が搭載されている場合に true になります。
        "NETWORK_CONNECTION": {         // [S] Device/Browser
            MAX: 0,                     //     max connections. ホスト毎に同時にリクエストできるコネクションの最大値です
            CPH: 0                      //     connection per host. 同時にリクエストできるコネクションの最大値です
        },
        // --- BROWSER ---
        "USER_AGENT":           "",     // [S] navigator.userAgent string.
                                        //     navigator.userAgent または Spec({ userAgent }) の値です。
        "WEB_VIEW":             false,  // [U] WebView
                                        //     WebView 環境においてユーザが設定する値です。一部の関数がこの値を参照し結果が変化します
        "BROWSER_NAME":         "",     // [S] Browser name. "Chrome", "Firfox", "Browser", "IE", "Safari", "WebKit"
                                        //     ブラウザ名です。
                                        //     Fire Phone と Kindle は "Browser" になります。S Browser は "Chrome" になります。
                                        //     Android WebView は "Browser" に Chrome WebView は "Chrome" になります。
        "BROWSER_ENGINE":       "",     // [S] Browser render engine. "Blink", "Trident", "Gecko", "WebKit"
        "BROWSER_VERSION":      "0.0.0" // [S] Browser Version.
                                        //     UserAgent から求めた ブラウザのバージョン番号(Major, Minor, Patch)番号です
                                        //     Major.Minor を数値として取り出すには、parseFloat(spec["BROWSER_VERSION"]) を使ってください。
    };
}
```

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
[Browser]: https://github.com/uupaa/Browser.js/wiki/Browser