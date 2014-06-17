Spec.js は、[Device.js][], [Browser.js][] と組み合わせて機能するライブラリです。

通常の手段では取得できない端末のハードウェアスペックや、ブラウザで利用可能な機能の一覧といった情報を提供します。

# SpecObject

SpecObject は、 [Spec][]() が生成する Object です。  
[Device][]() や [Browser][]() は [Spec][]() で生成した SpecObject にデータを追加/上書きしていきます。

1. [Spec][]() を実行すると、新たに [SpecObject][] を生成し、以下の項目を設定した状態で返します
    - [DEVICE.INFO](#DEVICE.INFO)
    - [DEVICE.ID](#DEVICE.ID)
    - [OS.TYPE](#OS.TYPE)
    - [OS.VERSION](#OS.VERSION)
    - [BROWSER.NAME](#BROWSER.NAME)
    - [BROWSER.ENGINE](#BROWSER.ENGINE)
    - [BROWSER.MOBILE](#BROWSER.MOBILE)
    - [BROWSER.VERSION](#BROWSER.VERSION)
    - [BROWSER.LANGUAGE](#BROWSER.LANGUAGE)
    - [BROWSER.USER_AGENT](#BROWSER.USER_AGENT)
2. [Device][]( SpecObject ) を実行すると、デバイスの静的な情報が SpecObject に追加されます
    - [DEVICE.*](#DEVICE.BRAND)
    - [OS.*](#OS.TYPE)
    - [CPU.*](#CPU.TYPE)
    - [GPU.*](#GPU.TYPE)
    - [INPUT.*](#INPUT.TOUCH)
    - [MEMORY.*](#MEMORY.RAM)
    - [DISPLAY.*](#DISPLAY.PPI)
    - [NETWORK.*](#NETWORK.3G)
3. [Browser][]( SpecObject ) を実行すると、ブラウザで利用可能な機能についての情報が SpecObject に追加されます
    - [BROWSER.*](#BROWSER)

```js
var spec = Browser( Device( Spec() ) );

console.log( spec.DEVICE.ID ); // "iPhone 5s"
```

```js
var spec = Browser( Device( Spec() ) );

if ( spec.DEVICE.ID === "Nexus 7(2013)" ) {
    if (spec.BROWSER.ENGINE === "Blink" && parseFloat(spec.BROWSER.VERSION) > 32) {
        // your task
    }
}
```


# Spec

Spec(override:Object = {}):[SpecObject][] は、SpecObject を生成し返します。

override はデバッグ用です。ブラウザ以外の環境でテストを行うために必要となる以下の情報を指定します。  

| property                    | default |            |
|-----------------------------|---------|------------|
| override.USER_AGENT         | window.navigator.userAgent または "" | ユーザエージェント文字列 |
| override.SCREEN_WIDTH       | window.screen.width または 0 | 画面の幅 |
| override.SCREEN_HEIGHT      | window.screen.height または 0 | 画面の高さ |
| override.BROWSER_LANGUAGE   | window.navigator.language または "en" | ブラウザのコンテンツ表示用言語 |
| override.DEVICE_PIXEL_RATIO | window.devicePixelRatio または 1.0 | 画面の解像度, Retina Display では 2.0 になります  |


```js
function Spec(override) { // @arg Object = {} - { USER_AGENT, SCREEN_WIDTH, SCREEN_HEIGHT, BROWSER_LANGUAGE, DEVICE_PIXEL_RATIO }
                          // @override.USER_AGENT String = ""
                          // @override.SCREEN_WIDTH Integer = 0
                          // @override.SCREEN_HEIGHT Integer = 0
                          // @override.BROWSER_LANGUAGE String = "en"
                          // @override.DEVICE_PIXEL_RATIO Number = 1
                          // @ret SpecObject - { DEVICE, OS, CPU, GPU, INPUT,
                          //                     MEMORY, DISPLAY, NETWORK, BROWSER }
                          // @desc Create SpecObject.
//{@dev
    $valid($type(override, "Object|omit"), Spec, "override");
    $valid($keys(override, "USER_AGENT,SCREEN_WIDTH,SCREEN_HEIGHT,DEVICE_PIXEL_RATIO,BROWSER_LANGUAGE"), Spec, "override");
//}@dev

    override = override || {};

    var screen           = global["screen"]    || {};
    var navigator        = global["navigator"] || {};
    var userAgent        = override["USER_AGENT"]         || navigator["userAgent"]     || "";
    var screenWidth      = override["SCREEN_WIDTH"]       || screen["width"]            || 0;
    var screenHeight     = override["SCREEN_HEIGHT"]      || screen["height"]           || 0;
    var browserLanguage  = override["BROWSER_LANGUAGE"]   || navigator["language"]      || "en";
    var devicePixelRatio = override["DEVICE_PIXEL_RATIO"] || global["devicePixelRatio"] || 1;
    var deviceInfo = {
            "SCREEN_WIDTH":       screenWidth,
            "SCREEN_HEIGHT":      screenHeight,
            "BROWSER_LANGUAGE":   browserLanguage.split("-", 1)[0], // "en-us" -> "en"
            "DEVICE_PIXEL_RATIO": devicePixelRatio
        };

    var spec = _createSpecObject();

    spec["DEVICE"]["INFO"] = deviceInfo;

    _detectOSTypeAndVersion(spec, userAgent);
    _detectDeviceID(spec, userAgent, deviceInfo);
    _detectBrowser(spec, userAgent, deviceInfo);

    return spec;
}
```

# SpecObject

SpecObject は [Spec](#Spec)() が返すオブジェクトです。  

## spec.DEVICE

端末の ID や デバイスに関する情報です。

| property                                                        | default | value     | setter             |
|-----------------------------------------------------------------|---------|-----------|--------------------|
| <a name="DEVICE.ID">                          DEVICE.ID         | ""      | userAgent の一部または、デバイスを識別するためのIDです。<br /> DEVICE.MAYBE が true の場合は、<br />代表的なデバイスの ID になります | [Spec][] |
| <a name="DEVICE.MAYBE">                       DEVICE.MAYBE      | false   | DEVICE.ID が曖昧で判別しきれない場合に true になります | [Device][] |
| <a name="DEVICE.UNKNOWN">                     DEVICE.UNKNOWN    | true    | DEVICE.ID が Device.js のカタログに存在しない場合に true になります | [Device][] |
| <a name="DEVICE.BRAND">                       DEVICE.BRAND      | ""      | 端末のブランド名またはメーカー名です。<br />Google, Apple, SONY, Nokia, MicroSoft, Nintendo ... などの値になります。| [Device][] |
| <a name="DEVICE.SOC">                         DEVICE.SOC        | ""      | 端末に搭載されている System on chip(SoC)の型番です。<br /> MSM8974 や A5X といった値になります | [Device][]  |
| <a name="DEVICE.INFO">                        DEVICE.INFO       | {}      | { SCREEN_WIDTH, SCREEN_HEIGHT, DEVICE_PIXEL_RATIO } | [Spec][] |

- DEVICE.ID
    - 2012年に発売された Nexus 7 は "Nexus 7" に、2013年に発売された Nexus 7 は "Nexus 7 (2013)" になります

### spec.DEVICE.MAYBE

iPhone や iPad などの iOS デバイスは、UserAgent から正しく DEVICE.ID を判別できず、ある程度の絞込しかできません。  
以下の表は、[DEVICE.MAYBE](#DEVICE.MAYBE) が true になる場合の [DEVICE.ID](#DEVICE.ID) の一覧です。

| DEVICE.ID      | 候補となるデバイス |
|----------------|----------------------------------------------|
| "iPad 3"       | Retina 対応の iPad デバイス <br />( iPad 3, iPad 4, iPad Air, iPad mini retina, 最新の iPad ) |
| "iPad 2"       | Retina 非対応の iPad デバイス <br />( iPad 2, iPad mini ) |
| "iPhone 5"     | Retina 対応の iPhone デバイス <br />( iPhone 5, iPhone 5c, iPhone 5s, 最新の iPhone ) |
| "iPhone 4"     | Retina 対応で iPhone 5 より小さいディスプレイのデバイス <br />( iPhone 4, iPhone 4S ) |
| "iPod touch 5" | Retina 対応の iPod デバイス <br />(iPod touch 5, 最新の iPod touch) |

## spec.OS

端末の OS に関する情報です。

| property                                                            | default | value     | setter             |
|---------------------------------------------------------------------|---------------|-----------|--------------------|
| <a name="OS.TYPE">                            OS.TYPE               | ""      | OS種別です。<br /> "Android", "iOS", "Windows Phone", "Windows", <br />"Mac OS X", "Firefox OS", "Game" のいずれかになります | [Spec][] |
| <a name="OS.VERSION">                         OS.VERSION            | "0.0.0" | UserAgent から求めた OS の [バージョン番号](#VERSIONS)です | [Spec][] |
| <a name="OS.RELEASE_VERSION">                 OS.RELEASE_VERSION    | "0.0.0" | 端末発売時の [バージョン番号](#VERSIONS)です | [Device][] |
| <a name="OS.HIGHEST_VERSION">                 OS.HIGHEST_VERSION    | "0.0.0" | 最も大きな(最後の) [バージョン番号](#VERSIONS)です | [Device][] |

### spec.VERSIONS

[OS.VERSION](#OS.VERSION), [OS.RELEASE_VERSION](#OS.RELEASE_VERSION), [OS.HIGHEST_VERSION](#OS.HIGHEST_VERSION), [BROWSER.VERSION](#BROWSER.VERSION) には、"1.2.3" といったバージョン番号が文字列で格納されています。

"1.2.3" は、Major バージョンが 1, Minor バージョンが 2, Patch バージョンが 3 という意味になります。

バージョン番号を数値(Major.Minor)として取り出す場合は、 parseFloat() を使ってください。

```js
var spec = Device( UserAgent( Spec() ) );

if ( spec.OS.TYPE === "iOS" && parseFloat( spec.OS.VERSION ) === 7.0) { // iOS 7.0
}
```

## spec.CPU

端末の CPU に関する情報です。

| property                                                           | default | value     | setter             |
|--------------------------------------------------------------------|---------|-----------|--------------------|
| <a name="CPU.TYPE">                           CPU.TYPE             | ""      | CPU 種別です。 ARM, ARM64, ATOM のいずれかになります | [Device][] |
| <a name="CPU.CLOCK">                          CPU.CLOCK            | 0.0     | CPU クロックの値です。単位は GHzです | [Device][] |
| <a name="CPU.CORES">                          CPU.CORES            | 0       | CPU コア数です。2 がデュアル, 4 はクアッドコアになります | [Device][] |
| <a name="CPU.SIMD">                           CPU.SIMD             | false   | SIMD(NEON) をサポートしている場合に true になります。 <br /> Tegra 2 では false です | [Device][] |

## spec.GPU

端末の GPU に関する情報です。

| property                                                           | default | value     | setter             |
|--------------------------------------------------------------------|---------|-----------|--------------------|
| <a name="GPU.TYPE">                           GPU.TYPE             | ""      | GPU 種別です。<br /> "Adreno", "Tegra", "PowerVR", "Mali", "Immersion", ... になります | [Device][] |
| <a name="GPU.ID">                             GPU.ID               | ""      | GPU ID です | [Device][] |

## spec.INPUT

端末の入力デバイスに関する情報です。

| property                                                           | default | value     | setter             |
|--------------------------------------------------------------------|---------|-----------|--------------------|
| <a name="INPUT.TOUCH">                        INPUT.TOUCH          | 0       | 同時に認識するタッチポイントの数です。<br />5なら五本の指を同時にトラッキングできます。<br />  [AndroidBrowser 4.0 未満であれば、この値は 0 または 1 になります](https://code.google.com/p/android/issues/detail?id=11909) | [Device][] |

## spec.MEMORY

端末のメモリに関する情報です。

| property                                                           | default | value     | setter             |
|--------------------------------------------------------------------|---------|-----------|--------------------|
| <a name="MEMORY.RAM">                         MEMORY.RAM           | 0       | 端末に搭載されている RAM サイズです。単位は MB です | [Device][] |

## spec.DISPLAY

端末のディスプレイに関する情報です。

| property                                                           | default | value     | setter             |
|--------------------------------------------------------------------|---------|-----------|--------------------|
| <a name="DISPLAY.PPI">                        DISPLAY.PPI          | 0       | Pixel Per Inch の値です。この値が大きいほど高精細になります | [Device][] |
| <a name="DISPLAY.DPR">                        DISPLAY.DPR          | 0       | Device Pixel Ratio (`window.devicePixelRatio`) の値です | [Device][] |
| <a name="DISPLAY.INCH">                       DISPLAY.INCH         | 0.0     | ディスプレイサイズです | [Device][] |
| <a name="DISPLAY.LONG">                       DISPLAY.LONG         | 0       | ディスプレイの長辺の値(long edge)です。単位は Pixel です。 <br />縦または横の大きいほうの値になります | [Device][] |
| <a name="DISPLAY.SHORT">                      DISPLAY.SHORT        | 0       | ディスプレイの短辺の値(short edge)です。単位は Pixel です。 <br />縦または横の小さいほうの値になります | [Device][] |

## spec.NETWORK

端末に搭載されているネットワーク機能に関する情報です。  
端末に機能が存在しても、OFFにされている場合は利用できませんので注意してください。

| property                                                           | default | value     | setter             |
|--------------------------------------------------------------------|---------|-----------|--------------------|
| <a name="NETWORK.GPS">                        NETWORK.GPS          | false   | GPS が搭載されている場合に true になります。GPSを省略した廉価版が混在している場合は false になります | [Device][] |
| <a name="NETWORK.3G">                         NETWORK.3G           | false   | 3G が搭載されている場合に true になります   | [Device][] |
| <a name="NETWORK.LTE">                        NETWORK.LTE          | false   | LTE が搭載されている場合に true になります  | [Device][] |
| <a name="NETWORK.NFC">                        NETWORK.NFC          | false   | NFC が搭載されている場合に true になります  | [Device][] |
| <a name="NETWORK.WIFI">                       NETWORK.WIFI         | false   | WiFi が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.BTLE">                       NETWORK.BTLE         | false   | Bluetooth low energy が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.DIRECT">                     NETWORK.DIRECT       | false   | Wi-Fi Direct が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.MAX_CONNECTION">             MAX_CONNECTION       | false   | ブラウザが同時にリクエストできるコネクションの最大値です | [Browser][] |
| <a name="NETWORK.CONNECTION_PER_HOST">        CONNECTION_PER_HOST  | false   | ホスト毎に同時にリクエストできるコネクションの最大値です | [Browser][] |

## spec.BROWSER

ブラウザの機能に関する情報です。

navigator.userAgent が取得できない環境(Node.js) では、Spec({ USER_AGENT: ... }) を指定した状態で SpecObject を作成します。

| property                                                           | default | value     | setter             |
|--------------------------------------------------------------------|---------|-----------|--------------------|
| <a name="BROWSER.USER_AGENT">                 BROWSER.USER_AGENT   | ""      | navigator.userAgent または Spec({ USER_AGENT: ... }) の値です | [Spec][] |
| <a name="BROWSER.NAME">                       BROWSER.NAME         | ""      | ブラウザ名です。<br />Chrome, ChromiumBased, Firfox, AndroidBrowser, IE, Safari, WebKit, Kindle のいずれかです | [Spec][] |
| <a name="BROWSER.ENGINE">                     BROWSER.ENGINE       | ""      | ブラウザのレンダリングエンジン名です。 <br/>Blink, Trident, Gecko, WebKit のいずれかです | [Spec][] |
| <a name="BROWSER.MOBILE">                     BROWSER.MOBILE       | false   | モバイルブラウザで true になります。<br />Android, iOS, Windows Phone で true になります | [Spec][] |
| <a name="BROWSER.LANGUAGE">                   BROWSER.LANGUAGE     | ""      | ブラウザの表示言語です。<br /> en, ja などになります| [Spec][] |
| <a name="BROWSER.VERSION">                    BROWSER.VERSION      | "0.0.0" | UserAgent から求めた ブラウザの [バージョン番号](#VERSIONS)です | [Spec][] |

Chromium を由来のメーカー独自のブラウザ(S Browser など)は、ChromiumBased に分類しています。

スペックが不明な場合や、情報が不足している箇所は、デフォルト値のままになります。



## 関連リンク

- https://github.com/uupaa/Spec.js/wiki/Spec
- https://github.com/uupaa/Device.js/wiki/Device
- https://github.com/uupaa/Browser.js/wiki/Browser


[SpecObject]: https://github.com/uupaa/Spec.js/wiki/Spec#wiki-specobject
[Spec.js]:  https://github.com/uupaa/Spec.js/wiki/Spec
[Device.js]:  https://github.com/uupaa/Device.js/wiki/Device
[Browser.js]: https://github.com/uupaa/Browser.js/wiki/Browser

[Spec]:  https://github.com/uupaa/Spec.js/wiki/Spec#Spec
[Device]:  https://github.com/uupaa/Device.js/wiki/Device
[Browser]: https://github.com/uupaa/Browser.js/wiki/Browser