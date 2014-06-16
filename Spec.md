# Spec.js

Spec.js は、[Device.js][], [Browser.js][] と連携して動作するライブラリです。  

Mobile WebApplication を構築すると、モバイルデバイスの情報(メモリや CPU のコア数など)が欲しくなりますが、通常の方法では取得できません。

Spec.js, Device.js, Browser.js を組み合わせて使うことで、端末のハードウェアスペックや、ブラウザで利用可能な機能の一覧といった貴重な情報を提供します。

# SpecObject の使い方

1. [Spec](#Spec)() を実行すると、新たに [SpecObject][] を生成し、以下の項目を設定した状態で返します。
    - [BROWSER.USER_AGENT](#BROWSER.USER_AGENT)
    - [DEVICE.INFO](#DEVICE.INFO)
    - [DEVICE.ID](#DEVICE.ID)
    - [OS.TYPE](#OS.TYPE)
    - [OS.VERSION](#OS.VERSION)
2. [Device][]( SpecObject ) を実行すると、[DEVICE.ID](#DEVICE.ID) の情報を元に、以下の情報を設定して返します。
    - [DEVICE](#DEVICE.BRAND)
    - [OS](#OS.TYPE)
    - [CPU](#CPU.TYPE)
    - [GPU](#GPU.TYPE)
    - [INPUT](#INPUT.TOUCH)
    - [MEMORY](#MEMORY.RAM)
    - [DISPLAY](#DISPLAY.PPI)
    - [NETWORK](#NETWORK.3G)
3. [Browser][]( SpecObject ) を実行すると、ブラウザで利用可能な機能を検出し、以下の情報を設定して返します。
    - [BROWSER](#BROWSER)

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


<a name="Spec">
# Spec

Spec(override:Object = null):[SpecObject][] は、SpecObject を生成し返します。


```js
function Spec(override) { // @arg Object = {} - { USER_AGENT, SCREEN_WIDTH, SCREEN_HEIGHT, DEVICE_PIXEL_RATIO }
                          // @override.USER_AGENT String = ""
                          // @override.SCREEN_WIDTH Integer = 0
                          // @override.SCREEN_HEIGHT Integer = 0
                          // @override.DEVICE_PIXEL_RATIO Number = 1
                          // @ret SpecObject - { DEVICE, OS, CPU, GPU, INPUT,
                          //                     MEMORY, DISPLAY, NETWORK, BROWSER }
                          // @desc Create SpecObject.
//{@dev
    $valid($type(override, "Object|omit"), Spec, "override");
    $valid($keys(override, "USER_AGENT,SCREEN_WIDTH,SCREEN_HEIGHT,DEVICE_PIXEL_RATIO"), Spec, "override");
//}@dev

    override = override || {};

    var userAgent        = override["USER_AGENT"] || (global["navigator"] || 0)["userAgent"] || "";
    var screenWidth      = override["SCREEN_WIDTH"] || (global["screen"]  || 0)["width"]     || 0;
    var screenHeight     = override["SCREEN_HEIGHT"] || (global["screen"] || 0)["height"]    || 0;
    var devicePixelRatio = override["DEVICE_PIXEL_RATIO"] || global["devicePixelRatio"]      || 1;
    var deviceInfo = {
            "SCREEN_WIDTH":       screenWidth,
            "SCREEN_HEIGHT":      screenHeight,
            "DEVICE_PIXEL_RATIO": devicePixelRatio
        };

    return _detectDeviceID(
                _detectOSTypeAndVersion(
                    _createSpecObject(userAgent, deviceInfo)));
}
```

override にはブラウザ以外の環境でもテストを可能にするための情報を渡す事が可能になっています。  

| property              | type   | default value       |            |
|-----------------------|--------|---------------------|------------|
| override.USER_AGENT   | String | window.navigator.userAgent または "" | ユーザエージェント文字列 |
| override.SCREEN_WIDTH  | Integer | window.screen.width または 0 | 画面の幅 |
| override.SCREEN_HEIGHT | Integer | window.screen.height または 0 | 画面の高さ |
| override.DEVICE_PIXEL_RATIO | Number | window.devicePixelRatio または 1 | 画面の解像度, Retina Display では 2 になります  |


# SpecObject

SpecObject は [Spec](#Spec)() が返すオブジェクトです。  

## DEVICE

端末の ID や デバイスに関する情報です。

| property                                                        | type    | default value | value     | setter             |
|-----------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="DEVICE.ID">                          DEVICE.ID         | String  | ""            | デバイス固有のIDです。<br /> DEVICE.MAYBE が true の場合は、<br />代表的なデバイスの ID になります | [Spec][] |
| <a name="DEVICE.MAYBE">                       DEVICE.MAYBE      | Boolean | false         | DEVICE.ID が曖昧で判別しきれない場合に true になります | [Device][] |
| <a name="DEVICE.UNKNOWN">                     DEVICE.UNKNOWN    | Boolean | true          | DEVICE.ID が Device.js のカタログに存在しない場合に true になります | [Device][] |
| <a name="DEVICE.BRAND">                       DEVICE.BRAND      | String  | ""            | 端末のブランド名またはメーカー名です。<br />Google, Apple, SONY, Nokia, MicroSoft, Nintendo ... などの値になります。| [Device][] |
| <a name="DEVICE.SOC">                         DEVICE.SOC        | String  | ""            | 端末に搭載されている System on chip(SoC)の型番です。<br /> MSM8974 や A5X といった値になります | [Device][]  |
| <a name="DEVICE.INFO">                        DEVICE.INFO       | Object  | {}            | `{ SCREEN_WIDTH, SCREEN_HEIGHT, DEVICE_PIXEL_RATIO }` | [Spec][] |

### DEVICE.MAYBE

iPhone や iPad などの iOS デバイスは、UserAgent から正しく DEVICE.ID を判別できず、ある程度の絞込しかできません。  
以下の表は、[DEVICE.MAYBE](#DEVICE.MAYBE) が true になる場合の [DEVICE.ID](#DEVICE.ID) の一覧です。

| DEVICE.MAYBE | DEVICE.ID      | 候補となるデバイス |
|--------------|----------------|----------------------------------------------|
| true         | "iPad 3"       | Retina 対応の iPad デバイス ( iPad 3, iPad 4, iPad Air, iPad mini retina, 最新の iPad ) |
| true         | "iPad 2"       | Retina 非対応の iPad デバイス ( iPad 2, iPad mini ) |
| true         | "iPhone 5"     | Retina 対応の iPhone デバイス ( iPhone 5, iPhone 5c, iPhone 5s, 最新の iPhone ) |
| true         | "iPhone 4"     | Retina 対応で iPhone 5 より小さいディスプレイのデバイス ( iPhone 4, iPhone 4S ) |
| true         | "iPod touch 5" | Retina 対応の iPod デバイス (iPod touch 5, 最新の iPod touch) |

## OS

端末の OS に関する情報です。

| property                                                            | type    | default value | value     | setter             |
|---------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="OS.TYPE">                            OS.TYPE               | String  | ""            | OS種別です。<br /> "Android", "iOS", "Windows Phone", "Windows", <br />"Mac OS X", "Firefox OS", "Game" のいずれかになります | [UserAgent][] |
| <a name="OS.VERSION">                         OS.VERSION            | String  | "0.0.0"       | UserAgent から求めた OS の [バージョン番号](#VERSIONS)です | [UserAgent][] |
| <a name="OS.RELEASE_VERSION">                 OS.RELEASE_VERSION    | String  | "0.0.0"       | 端末発売時の [バージョン番号](#VERSIONS)です | [Device][] |
| <a name="OS.HIGHEST_VERSION">                 OS.HIGHEST_VERSION    | String  | "0.0.0"       | 最も大きな(最後の) [バージョン番号](#VERSIONS)です | [Device][] |

<a name="VERSIONS">
### VERSIONS

[OS.VERSION](#OS.VERSION), [OS.RELEASE_VERSION](#OS.RELEASE_VERSION), [OS.HIGHEST_VERSION](#OS.HIGHEST_VERSION), [BROWSER.VERSION](#BROWSER.VERSION) には、"1.2.3" といったバージョン番号が文字列で格納されています。

"1.2.3" は、Major バージョンが 1, Minor バージョンが 2, Patch バージョンが 3 という意味になります。

バージョン番号を数値(Major.Minor)として取り出す場合は、 parseFloat() を使ってください。

```js
var spec = Device( UserAgent( Spec() ) );

if ( spec.OS.TYPE === "iOS" && parseFloat( spec.OS.VERSION ) === 7.0) { // iOS 7.0
}
```

## CPU

端末の CPU に関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="CPU.TYPE">                           CPU.TYPE             | String  | ""            | CPU 種別です。 ARM, ARM64, ATOM のいずれかになります | [Device][] |
| <a name="CPU.CLOCK">                          CPU.CLOCK            | Number  | 0.0           | CPU クロックの値です。単位は GHzです | [Device][] |
| <a name="CPU.CORES">                          CPU.CORES            | Integer | 0             | CPU コア数です。2 がデュアル, 4 はクアッドコアになります | [Device][] |
| <a name="CPU.SIMD">                           CPU.SIMD             | Boolean | false         | SIMD(NEON) をサポートしている場合に true になります。 <br /> Tegra 2 では false です | [Device][] |

## GPU

端末の GPU に関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="GPU.TYPE">                           GPU.TYPE             | String  | ""            | GPU 種別です。<br /> "Adreno", "Tegra", "PowerVR", "Mali", "Immersion", ... になります | [Device][] |
| <a name="GPU.ID">                             GPU.ID               | String  | ""            | GPU ID です | [Device][] |

## INPUT

端末の入力デバイスに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="INPUT.TOUCH">                        INPUT.TOUCH          | Integer | 0             | 同時に認識するタッチポイントの数です。<br />5なら五本の指を同時にトラッキングできます。<br />  [AndroidBrowser 4.0 未満であれば、この値は 0 または 1 になります](https://code.google.com/p/android/issues/detail?id=11909) | [Device][] |

## MEMORY

端末のメモリに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="MEMORY.RAM">                         MEMORY.RAM           | Integer | 0             | 端末に搭載されている RAM サイズです。単位は MB です | [Device][] |

## DISPLAY

端末のディスプレイに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="DISPLAY.PPI">                        DISPLAY.PPI          | Integer | 0             | Pixel Per Inch の値です。この値が大きいほど高精細になります | [Device][] |
| <a name="DISPLAY.DPR">                        DISPLAY.DPR          | Integer | 0             | Device Pixel Ratio (`window.devicePixelRatio`) の値です | [Device][] |
| <a name="DISPLAY.INCH">                       DISPLAY.INCH         | Number  | 0.0           | ディスプレイサイズです | [Device][] |
| <a name="DISPLAY.LONG">                       DISPLAY.LONG         | Integer | 0             | ディスプレイの長辺の値(long edge)です。単位は Pixel です。 <br />縦または横の大きいほうの値になります | [Device][] |
| <a name="DISPLAY.SHORT">                      DISPLAY.SHORT        | Integer | 0             | ディスプレイの短辺の値(short edge)です。単位は Pixel です。 <br />縦または横の小さいほうの値になります | [Device][] |

## NETWORK

端末に搭載されているネットワーク機能に関する情報です。  
端末に機能が存在しても、OFFにされている場合は利用できませんので注意してください。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="NETWORK.GPS">                        NETWORK.GPS          | Boolean | false         | GPS が搭載されている場合に true になります。GPSを省略した廉価版が混在している場合は false になります | [Device][] |
| <a name="NETWORK.3G">                         NETWORK.3G           | Boolean | false         | 3G が搭載されている場合に true になります   | [Device][] |
| <a name="NETWORK.LTE">                        NETWORK.LTE          | Boolean | false         | LTE が搭載されている場合に true になります  | [Device][] |
| <a name="NETWORK.NFC">                        NETWORK.NFC          | Boolean | false         | NFC が搭載されている場合に true になります  | [Device][] |
| <a name="NETWORK.WIFI">                       NETWORK.WIFI         | Boolean | false         | WiFi が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.BTLE">                       NETWORK.BTLE         | Boolean | false         | Bluetooth low energy が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.DIRECT">                     NETWORK.DIRECT       | Boolean | false         | Wi-Fi Direct が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.MAX_CONNECTION">             MAX_CONNECTION       | Boolean | false         | ブラウザが同時にリクエストできるコネクションの最大値です | [Browser][] |
| <a name="NETWORK.CONNECTION_PER_HOST">        CONNECTION_PER_HOST  | Boolean | false         | ホスト毎に同時にリクエストできるコネクションの最大値です | [Browser][] |


<a name="BROWSER">
## BROWSER

ブラウザの機能に関する情報です。

navigator.userAgent が取得できない環境(Node.js) では、Spec({ USER_AGENT: ... }) を指定した状態で SpecObject を作成します。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="BROWSER.USER_AGENT">                 BROWSER.USER_AGENT   | String  | ""            | navigator.userAgent または Spec({ USER_AGENT: ... }) の値です | [Spec][] |
| <a name="BROWSER.NAME">                       BROWSER.NAME         | String  | ""            | ブラウザ名です。<br />Chrome, Chromium, Firfox, AndroidBrowser, IE, Safari, WebKit のいずれかです | [Browser][] |
| <a name="BROWSER.ENGINE">                     BROWSER.ENGINE       | String  | ""            | ブラウザのレンダリングエンジン名です。 <br/>Blink, Trident, Gecko, WebKit のいずれかです | [Browser][] |
| <a name="BROWSER.MOBILE">                     BROWSER.MOBILE       | Boolean | false         | モバイルブラウザで true になります。<br />Android, iOS, Windows Phone で true になります | [Browser][] |
| <a name="BROWSER.LANGUAGE">                   BROWSER.LANGUAGE     | String  | ""            | ブラウザの表示言語です。<br /> en, ja などになります| [Browser][] |
| <a name="BROWSER.VERSION">                    BROWSER.VERSION      | String  | "0.0.0"       | UserAgent から求めた ブラウザの [バージョン番号](#VERSIONS)です | [Browser][] |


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
