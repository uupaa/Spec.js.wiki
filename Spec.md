# Spec.js

Spec.js は、[UserAgent.js][], [Device.js][], [Browser.js][] と連携して動作するライブラリです。  

Mobile WebApplication を構築すると、モバイルデバイスの情報(メモリや CPU のコア数など)が欲しくなりますが、通常の方法では取得できません。

Spec.js, UserAgent.js, Device.js, Browser.js を組み合わせて使うことで、端末のハードウェアスペックや、ブラウザで利用可能な機能の一覧といった貴重な情報を提供します。

# 使い方

1. [Spec](#Spec)() を実行すると、空の [SpecObject][] を生成して返します。
    - この段階の SpecObject には以下の情報が設定されています
    - [BROWSER.USER_AGENT](#BROWSER.USER_AGENT) に navigator.userAgent の情報を設定します
2. [UserAgent][]( SpecObject ) を実行すると、BROWSER.USER_AGENT の情報を元に、以下の情報を設定して返します。
    - [DEVICE.ID](#DEVICE.ID)
    - [OS.TYPE](#OS.TYPE)
    - [OS.VERSION](#OS.VERSION)
3. [Device][]( SpecObject ) を実行すると、[DEVICE.ID](#DEVICE.ID) の情報を元に、以下の情報を設定して返します。
    - [DEVICE](#DEVICE.BRAND)
    - [OS](#OS.TYPE)
    - [CPU](#CPU.TYPE)
    - [GPU](#GPU.TYPE)
    - [INPUT](#INPUT.TOUCH)
    - [MEMORY](#MEMORY.RAM)
    - [DISPLAY](#DISPLAY.PPI)
    - [NETWORK](#NETWORK.3G)
4. [Browser][]( SpecObject ) を実行すると、ブラウザで利用可能な機能を検出し、以下の情報を設定して返します。
    - [BROWSER](#BROWSER)
    - [BROWSER.FUNCTION](#BROWSER.FUNCTION)

```js
var spec = Browser( Device( UserAgent( Spec() ) ) );

console.log( spec.DEVICE.ID ); // "iPhone 5s"
```

```js
var spec = Browser( Device( UserAgent( Spec() ) ) );

if ( spec.DEVICE.ID === "Nexus 7(2013)" ) {
    if (spec.BROWSER.ENGINE === "Blink" &&
        parseFloat(spec.BROWSER.VERSION) > 32 &&
        spec.BROWSER.WEB_VIEW) {
        ;
    }
}
```


<a name="Spec">
# Spec

Spec(override:Object = null):[SpecObject][] は、SpecObject を生成し返します。


```js
function Spec(override) { // @arg Object(= null): { USER_AGENT, DEVICE_INFO }
                          //   override.USER_AGENT - String(= navigator.userAgent): override user agent.
                          //   override.DEVICE_INFO - Object(= null): override device info. { screen, devicePixelRatio, ... }
                          // @ret SpecObject: { DEVICE, OS, CPU, GPU, INPUT,
                          //                    MEMORY, DISPLAY, NETWORK, BROWSER, FUNCTION }
                          // @help: Spec
                          // @desc: Create SpecObject.

    override = override || {};
    var userAgent  = override["USER_AGENT"]  || (global["navigator"] || {})["userAgent"] || "";
    var deviceInfo = override["DEVICE_INFO"] || {};

    return _createSpecObject(userAgent, deviceInfo);
}
```

override には、ブラウザ以外の環境でテストするためのパラメタを指定できます。

| property              | type   | default value       |            |
|-----------------------|--------|---------------------|------------|
| override.USER_AGENT   | String | navigator.userAgent | ユーザエージェント文字列を指定します |
| override.DEVICE_INFO  | Object | {}                  | 環境エミュレート用の情報を指定します |

```js
DEVICE_INFO = {
    screen: {
        width: Number,          // window.screen.width の値を上書きします (UserAgent.js が参照します)
        height: Number          // window.screen.height の値を上書きします (UserAgent.js が参照します)
    },
    devicePixelRatio: Number,   // window.devicePixelRatio の値を上書きします (UserAgent.js が参照します)
    navigator: {
        language: String,       // navigator.language の値を上書きします (Browser.js が参照します)
        browserLanguage: String // navigator.browserLanguage の値を上書きします (Browser.js が参照します)
    }
}
```


<a name="SpecObject">
# SpecObject

SpecObject は [Spec](#Spec)() が返すオブジェクトです。  

## DEVICE

端末の ID や デバイスに関する情報です。

| property                                                        | type    | default value | value     | setter             |
|-----------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="DEVICE.ID">                          DEVICE.ID                | String  | ""            | DEVICE.ID です。<br /> DEVICE.MAYBE が true の場合は、代表的なデバイスの DEVICE.ID を格納しています | [UserAgent][] |
| <a name="DEVICE.MAYBE">                       DEVICE.MAYBE             | Boolean | false         | DEVICE.ID が判別しきれない場合に true になります。 <br />iOS デバイスで true になる可能性があります | [Device][] |
| <a name="DEVICE.BRAND">                       DEVICE.BRAND             | String  | ""            | 端末のブランド名またはメーカー名です。<br />Google, Apple, SONY, Nokia, MicroSoft, Nintendo ... になります。| [Device][] |
| <a name="DEVICE.SOC">                         DEVICE.SOC               | String  | ""            | 端末に搭載されている System on chip(SoC)の型番です。<br /> MSM8974 や A5X といった値になります | [Device][]  |
| <a name="DEVICE.INFO">                        DEVICE.INFO              | Object  | {}            | Spec() の第二引数で指定した override.DEVICE_INFO の値が格納されます | [Spec][] |

## OS

端末の OS に関する情報です。

| property                                                            | type    | default value | value     | setter             |
|---------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="OS.TYPE">                            OS.TYPE                  | String  | ""            | OS種別です。<br /> "Android", "iOS", "Windows Phone", "Windows", "Mac OS X", "Firefox OS", "Game" のいずれかになります | [UserAgent][] |
| <a name="OS.VERSION">                         OS.VERSION               | String  | "0.0.0"       | UserAgent から求めた OS の [バージョン番号](#VERSIONS)です | [UserAgent][] |
| <a name="OS.RELEASE_VERSION">                 OS.RELEASE_VERSION       | String  | "0.0.0"       | デバイスカタログから求めた端末発売時の OS の [バージョン番号](#VERSIONS)です | [Device][] |
| <a name="OS.HIGHEST_VERSION">                 OS.HIGHEST_VERSION       | String  | "0.0.0"       | デバイスカタログから求めた最終アップデートの OS の [バージョン番号](#VERSIONS)です | [Device][] |

## CPU

端末の CPU に関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="CPU.TYPE">                           CPU.TYPE                 | String  | ""            | CPU 種別です。 ARM, ARM64, ATOM のいずれかになります | [Device][] |
| <a name="CPU.CLOCK">                          CPU.CLOCK                | Number  | 0.0           | CPU クロックの値です。単位は GHzです | [Device][] |
| <a name="CPU.CORES">                          CPU.CORES                | Integer | 0             | CPU コア数です。2 がデュアル, 4 はクアッドコアになります | [Device][] |
| <a name="CPU.SIMD">                           CPU.SIMD                 | Boolean | false         | SIMD(NEON) をサポートしている場合に true になります。 <br /> Tegra 2 では false です | [Device][] |

## GPU

端末の GPU に関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="GPU.TYPE">                           GPU.TYPE                 | String  | ""            | GPU 種別です。<br /> "Adreno", "Tegra", "PowerVR", "Mali", "Immersion", ... になります。 <br /> Tegra3 以降は "Tegra" になります | [Device][] |
| <a name="GPU.ID">                             GPU.ID                   | String  | ""            | GPU ID です | [Device][] |

## INPUT

端末のインプットデバイスに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="INPUT.TOUCH">                        INPUT.TOUCH                | Integer | 0             | 同時に認識するタッチポイントの数です。<br />5なら五本の指を同時にトラッキングできます。<br />  [AndroidBrowser 4.0 未満であれば、この値は 0 または 1 になります](https://code.google.com/p/android/issues/detail?id=11909) | [Device][] |

## MEMORY

端末のメモリに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="MEMORY.RAM">                         MEMORY.RAM                  | Integer | 0             | 端末に搭載されている RAM サイズです。単位は MB です | [Device][] |

## DISPLAY

端末のディスプレイに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="DISPLAY.PPI">                        DISPLAY.PPI                  | Integer | 0             | Pixel Per Inch の値です。この値が大きいほど高精細になります | [Device][] |
| <a name="DISPLAY.DPR">                        DISPLAY.DPR                  | Integer | 0             | Device Pixel Ratio (`window.devicePixelRatio`) の値です。 <br />Nexus 7 では近似値になります | [Device][] |
| <a name="DISPLAY.INCH">                       DISPLAY.INCH                 | Number  | 0.0           | ディスプレイサイズです。<br />UIやレイアウトを切り替える指標に使えます | [Device][] |
| <a name="DISPLAY.LONG">                       DISPLAY.LONG                 | Integer | 0             | ディスプレイの長辺の値(long edge)です。単位は Pixel です。 <br />縦または横の大きいほうの値になります | [Device][] |
| <a name="DISPLAY.SHORT">                      DISPLAY.SHORT                | Integer | 0             | ディスプレイの短辺の値(short edge)です。単位は Pixel です。 <br />縦または横の小さいほうの値になります | [Device][] |

## NETWORK

端末で利用できるネットワークに関する情報です。  
端末に機能が存在しても、OFFにされている場合は利用できませんので注意してください。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="NETWORK.GPS">                        NETWORK.GPS          | Boolean | false         | 端末に GPS が搭載されている場合に true になります。GPSが省略された廉価版が混在している場合は false になります | [Device][] |
| <a name="NETWORK.3G">                         NETWORK.3G           | Boolean | false         | 端末に 3G が搭載されている場合に true になります   | [Device][] |
| <a name="NETWORK.LTE">                        NETWORK.LTE          | Boolean | false         | 端末に LTE が搭載されている場合に true になります  | [Device][] |
| <a name="NETWORK.NFC">                        NETWORK.NFC          | Boolean | false         | 端末に NFC が搭載されている場合に true になります  | [Device][] |
| <a name="NETWORK.WIFI">                       NETWORK.WIFI         | Boolean | false         | 端末に WiFi が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.BTLE">                       NETWORK.BTLE         | Boolean | false         | 端末に Bluetooth low energy が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.DIRECT">                     NETWORK.DIRECT       | Boolean | false         | 端末に Wi-Fi Direct が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.CONNECTION.MAX">             CONNECTION.MAX       | Boolean | false         | ブラウザが同時にリクエストできるコネクションの最大値( Max Connection )です | [Browser][] |
| <a name="NETWORK.CONNECTION.HOST">            CONNECTION.HOST      | Boolean | false         | Host毎に同時にリクエストできるコネクションの最大値( Connection per host) です | [Browser][] |



<a name="BROWSER">
## BROWSER

ブラウザの機能に関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="BROWSER.USER_AGENT">                 BROWSER.USER_AGENT           | String  | ""            | navigator.userAgent または override.USER_AGENT の値です | [Spec][] |
| <a name="BROWSER.NAME">                       BROWSER.NAME                 | String  | ""            | ブラウザ名です。<br />Chrome, Chromium, Firfox, AndroidBrowser, IE, Safari, WebKit のいずれかです | [Browser][] |
| <a name="BROWSER.ENGINE">                     BROWSER.ENGINE               | String  | ""            | ブラウザのレンダリングエンジン名です。 <br/>Blink, Trident, Gecko, WebKit のいずれかです | [Browser][] |
| <a name="BROWSER.MOBILE">                     BROWSER.MOBILE               | Boolean | false         | モバイルブラウザで true になります。<br />Android, iOS, Windows Phone で true になります | [Browser][] |
| <a name="BROWSER.LANGUAGE">                   BROWSER.LANGUAGE             | String  | ""            | ブラウザの表示言語です。<br /> en, ja などになります| [Browser][] |
| <a name="BROWSER.VERSION">                    BROWSER.VERSION              | String  | "0.0.0"       | UserAgent から求めた ブラウザの [バージョン番号](#VERSIONS)です | [Browser][] |

<a name="BROWSER.FUNCTION">
### BROWSER.FUNCTION

ブラウザで利用可能な機能の一覧です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="BROWSER.FUNCTION.WEB_AUDIO.READY">   BROWSER.FUNCTION.WEB_AUDIO.READY      | Boolean | false         | WebAudio が利用可能で true になります | [Browser][] |
| <a name="BROWSER.FUNCTION.WEB_AUDIO.FORMAT">  BROWSER.FUNCTION.WEB_AUDIO.FORMAT     | String  | ""            | WebAudio で利用可能なフォーマット("MP4", "MP3", "OGG")の一覧がスペース区切りの文字列で格納されます。<br />例: "MP4 MP3 OGG" | [Browser][] |
| <a name="BROWSER.FUNCTION.AUDIO.READY">       BROWSER.FUNCTION.AUDIO.READY          | Boolean | false         | Audio が利用可能で true になります | [Browser][] |
| <a name="BROWSER.FUNCTION.AUDIO.FORMAT">      BROWSER.FUNCTION.AUDIO.FORMAT         | String  | ""            | Audio で利用可能なフォーマット("MP4", "MP3", "OGG")の一覧がスペース区切りの文字列で格納されます。<br />例: "MP4 MP3 OGG" | [Browser][] |
| <a name="BROWSER.FUNCTION.WEB_STORAGE.READY"> BROWSER.FUNCTION.WEB_STORAGE.READY    | Boolean | false         | WebStorage が利用可能で true になります | [Browser][] |
| <a name="BROWSER.FUNCTION.WEB_SQL.READY">     BROWSER.FUNCTION.WEB_SQL.READY        | Boolean | false         | WebSQL が利用可能で true になります | [Browser][] |

スペックが不明な場合や、情報が不足している箇所は、デフォルト値のままになります。

BROWSER.FUNCTION.* の情報は今後拡充していきます。


## DEVICE.MAYBE

iPhone や iPad などの iOS デバイスは、UserAgent から正しく DEVICE.ID を判別できず、ある程度の絞込しかできません。  
[DEVICE.ID](#DEVICE.ID) を一意に特定できない場合に、 [DEVICE.MAYBE](#DEVICE.MAYBE) の値は true になります。

以下の表は、[DEVICE.MAYBE](#DEVICE.MAYBE) が true になる場合に [DEVICE.ID](#DEVICE.ID) の候補となるデバイスの一覧です。

| DEVICE.MAYBE | DEVICE.ID | 候補となるデバイス |
|-----------|--------------|----------------------------------------------|
| true | "iPad 3"    | Retina 対応の iPad デバイス ( iPad 3, iPad 4, iPad Air, iPad mini retina, 最新の iPad ) |
| true | "iPad 2"    | Retina 非対応の iPad デバイス ( iPad 2, iPad mini ) |
| true | "iPhone 5"  | Retina 対応の iPhone デバイス ( iPhone 5, iPhone 5c, iPhone 5s, 最新の iPhone ) |
| true | "iPhone 4"  | Retina 対応で iPhone 5 より小さいディスプレイのデバイス ( iPhone 4, iPhone 4S ) |
| true | "iPod touch 5" | Retina 対応の iPod デバイス (iPod touch 5, 最新の iPod touch) |

<a name="VERSIONS">
## VERSIONS

[OS.VERSION](#OS.VERSION), [OS.RELEASE_VERSION](#OS.RELEASE_VERSION), [OS.HIGHEST_VERSION](#OS.HIGHEST_VERSION), [BROWSER.VERSION](#BROWSER.VERSION) には、"1.2.3" といったバージョン番号が文字列で格納されています。

"1.2.3" は、Major バージョンが 1, Minor バージョンが 2, Patch バージョンが 3 という意味になります。

バージョン番号を数値(Major.Minor)として取り出す場合は、 parseFloat() を使ってください。

```js
var spec = Device( UserAgent( Spec() ) );

if ( spec.OS.TYPE === "iOS" && parseFloat( spec.OS.VERSION ) === 7.0) { // iOS 7.0
}
```

## 関連リンク

- https://github.com/uupaa/Spec.js/wiki/Spec
- https://github.com/uupaa/UserAgent.js/wiki/UserAgent
- https://github.com/uupaa/Device.js/wiki/Device
- https://github.com/uupaa/Browser.js/wiki/Browser


[SpecObject]: https://github.com/uupaa/Spec.js/wiki/Spec#wiki-specobject
[Spec.js]:  https://github.com/uupaa/Spec.js/wiki/Spec
[UserAgent.js]:  https://github.com/uupaa/UserAgent.js/wiki/UserAgent
[Device.js]:  https://github.com/uupaa/Device.js/wiki/Device
[Browser.js]: https://github.com/uupaa/Browser.js/wiki/Browser

[Spec]:  https://github.com/uupaa/Spec.js/wiki/Spec#Spec
[UserAgent]:  https://github.com/uupaa/UserAgent.js/wiki/UserAgent
[Device]:  https://github.com/uupaa/Device.js/wiki/Device
[Browser]: https://github.com/uupaa/Browser.js/wiki/Browser

