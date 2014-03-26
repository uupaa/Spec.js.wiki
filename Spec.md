# Spec.js

Spec.js は、[UserAgent.js][], [Device.js][], [Browser.js][] と連携して動作するライブラリです。  

Mobile WebApplication を構築すると、モバイルデバイスの情報(メモリや CPU のコア数など)が欲しくなりますが、通常の方法では取得できません。

Spec.js, UserAgent.js, Device.js, Browser.js を組み合わせて使うことで、端末のスペックや、ブラウザで利用できる機能の一覧といった貴重な情報を提供します。

# 使い方

1. [Spec](#Spec)() を実行すると、空の [SpecObject][] を生成して返します。
    - この段階の SpecObject には以下の情報が設定されています
    - [BROWSER.USER_AGENT](#BROWSER.USER_AGENT) に navigator.userAgent の情報を設定します
2. [UserAgent][]( SpecObject ) を実行すると、BROWSER.USER_AGENT の情報を元に、以下の情報を設定して返します。
    - [DEVICE.ID](#DEVICE.ID)
    - [OS.TYPE](#OS.TYPE)
    - [OS.VERSION](#OS.VERSION)
3. [Device][]( SpecObject ) を実行すると、[DEVICE.ID](#DEVICE.ID) の情報を元に、以下の情報を設定して返します。
    - [DEVICE.*](#DEVICE.BRAND)
    - [OS.*](#OS.TYPE)
    - [CPU.*](#CPU.TYPE)
    - [GPU.*](#GPU.TYPE)
    - [INPUT.*](#INPUT.TOUCH)
    - [MEMORY.*](#MEMORY.RAM)
    - [DISPLAY.*](#DISPLAY.PPI)
    - [NETWORK.*](#NETWORK.3G)
4. [Browser][]( SpecObject ) を実行すると、ブラウザで利用可能な機能を検出し、以下の情報を設定して返します。
    - [BROWSER.FUNCTION.*](#BROWSER.FUNCTION)

```js
var spec = Browser( Device( UserAgent( Spec() ) ) );

console.log( spec.DEVICE.ID ); // "iPhone 5s"
```

```js
var spec = Browser( Device( UserAgent( Spec() ) ) );

if ( spec.DEVICE.ID === "Nexus 7(2013)" ) {
    if (spec.BROWSER.ENGINE === "Blink" &&
        spec.BROWSER.VERSION > 32 &&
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
                          //                    MEMORY, DISPLAY, NETWORK, BROWSER }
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
| <a name="DEVICE.ID">                          ID                | String  | ""            | DEVICE.ID です。<br /> DEVICE.MAYBE が true の場合は、代表的なデバイスの DEVICE.ID を格納しています | [UserAgent][] |
| <a name="DEVICE.MAYBE">                       MAYBE             | Boolean | false         | DEVICE.ID が判別しきれない場合に true になります。 <br />iOS デバイスで true になる可能性があります | [Device][] |
| <a name="DEVICE.BRAND">                       BRAND             | String  | ""            | 端末のブランド名またはメーカー名です。<br />Google, Apple, SONY, Nokia, MicroSoft, Nintendo ... になります。| [Device][] |
| <a name="DEVICE.SOC">                         SOC               | String  | ""            | 端末に搭載されている System on chip(SoC)の型番です。<br /> MSM8974 や A5X といった値になります | [Device][]  |
| <a name="DEVICE.GPS">                         GPS               | Boolean | false         | GPS搭載端末で true になります。GPSが省略されているデバイスが混在している場合は false になります | [Device][] |
| <a name="DEVICE.INFO">                        INFO              | Object  | {}            | override.DEVICE_INFO の値です | [Spec][] |

## OS

端末の OS に関する情報です。

| property                                                            | type    | default value | value     | setter             |
|---------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="OS.TYPE">                            TYPE                  | String  | ""            | OS種別です。<br /> "Android", "iOS", "Windows Phone", "Windows", "Mac OS X", "Firefox OS", "Game" のいずれかになります | [UserAgent][] |
| <a name="OS.VERSION.MAJOR">                   VERSION.MAJOR         | Integer | 0             | UserAgent から求めた OS の Major バージョン号です | [UserAgent][] |
| <a name="OS.VERSION.MINOR">                   VERSION.MINOR         | Integer | 0             | UserAgent から求めた OS の Minor バージョン番号です | [UserAgent][] |
| <a name="OS.VERSION.PATCH">                   VERSION.PATCH         | Integer | 0             | UserAgent から求めた OS のPatch バージョン番号です | [UserAgent][] |
| <a name="OS.VERSION.PRE.MAJOR">               VERSION.PRE.MAJOR     | Integer | 0             | 端末発売時の OS の Major バージョン番号です | [Device][] |
| <a name="OS.VERSION.PRE.MINOR">               VERSION.PRE.MINOR     | Integer | 0             | 端末発売時の OS の Minor バージョン番号です | [Device][] |
| <a name="OS.VERSION.PRE.PATCH">               VERSION.PRE.PATCH     | Integer | 0             | 端末発売時の OS の Patch バージョン番号です | [Device][] |
| <a name="OS.VERSION.HIGHEST.MAJOR">           VERSION.HIGHEST.MAJOR | Integer | 0             | 最終アップデートの OS の Major バージョン番号です | [Device][] |
| <a name="OS.VERSION.HIGHEST.MINOR">           VERSION.HIGHEST.MINOR | Integer | 0             | 最終アップデートの OS の Minor バージョン番号です | [Device][] |
| <a name="OS.VERSION.HIGHEST.PATCH">           VERSION.HIGHEST.PATCH | Integer | 0             | 最終アップデートの OS の Patch バージョン番号です | [Device][] |

## CPU

端末の CPU に関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="CPU.TYPE">                           TYPE                 | String  | ""            | CPU 種別です。 ARM, ARM64, ATOM のいずれかになります | [Device][] |
| <a name="CPU.CLOCK">                          CLOCK                | Number  | 0.0           | CPU クロックの値です。単位は GHzです | [Device][] |
| <a name="CPU.CORES">                          CORES                | Integer | 0             | CPU コア数です。2 がデュアル, 4 はクアッドコアになります | [Device][] |
| <a name="CPU.SIMD">                           SIMD                 | Boolean | false         | SIMD(NEON) をサポートしている場合に true になります。 <br /> Tegra 2 では false です | [Device][] |

## GPU

端末の GPU に関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="GPU.TYPE">                           TYPE                 | String  | ""            | GPU 種別です。<br /> "Adreno", "Tegra", "PowerVR", "Mali", "Immersion", ... になります。 <br /> Tegra3 以降は "Tegra" になります | [Device][] |
| <a name="GPU.ID">                             ID                   | String  | ""            | GPU ID です | [Device][] |

## INPUT

端末のインプットデバイスに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="INPUT.TOUCH">                        TOUCH                | Boolean | false         | タッチパネル搭載端末で true になります | [Device][] |
| <a name="INPUT.TOUCHES">                      TOUCHES              | Integer | 0             | 同時に認識するタッチポイントの数です。<br />5なら五本の指を同時にトラッキングできます。<br />  [AndroidBrowser 4.0 未満であれば、この値は常に 1 になります](https://code.google.com/p/android/issues/detail?id=11909) | [Device][] |

## MEMORY

端末のメモリに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="MEMORY.RAM">                         RAM                  | Integer | 0             | 端末に搭載されている RAM サイズです。単位は MB です | [Device][] |

## DISPLAY

端末のディスプレイに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="DISPLAY.PPI">                        PPI                  | Integer | 0             | Pixel Per Inch の値です。この値が大きいほど高精細になります | [Device][] |
| <a name="DISPLAY.DPR">                        DPR                  | Integer | 0             | Device Pixel Ratio (`window.devicePixelRatio`) の値です。 <br />Nexus 7 では近似値になります | [Device][] |
| <a name="DISPLAY.INCH">                       INCH                 | Number  | 0.0           | ディスプレイサイズです。<br />UIやレイアウトを切り替える指標に使えます | [Device][] |
| <a name="DISPLAY.LONG">                       LONG                 | Integer | 0             | ディスプレイの長辺の値(long edge)です。単位は Pixel です。 <br />縦または横の大きいほうの値になります | [Device][] |
| <a name="DISPLAY.SHORT">                      SHORT                | Integer | 0             | ディスプレイの短辺の値(short edge)です。単位は Pixel です。 <br />縦または横の小さいほうの値になります | [Device][] |

## NETWORK

端末で利用できるネットワークに関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="NETWORK.3G">                         3G                   | Boolean | false         | 端末に 3G が搭載されている場合に true になります   | [Device][] |
| <a name="NETWORK.LTE">                        LTE                  | Boolean | false         | 端末に LTE が搭載されている場合に true になります  | [Device][] |
| <a name="NETWORK.NFC">                        NFC                  | Boolean | false         | 端末に NFC が搭載されている場合に true になります  | [Device][] |
| <a name="NETWORK.WIFI">                       WIFI                 | Boolean | false         | 端末に WiFi が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.BT">                         BT                   | Boolean | false         | 端末に Bluetooth が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.BTLE">                       BTLE                 | Boolean | false         | 端末に Bluetooth low energy の機能が搭載されている場合に true になります | [Device][] |
| <a name="NETWORK.CONNECTION.MAX">             CONNECTION.MAX       | Boolean | false         | ブラウザが同時にリクエストできるコネクションの最大値( Max Connection )です | [Browser][] |
| <a name="NETWORK.CONNECTION.HOST">            CONNECTION.HOST      | Boolean | false         | Host毎に同時にリクエストできるコネクションの最大値( Connection per host) です | [Browser][] |

## BROWSER

ブラウザの機能に関する情報です。

| property                                                           | type    | default value | value     | setter             |
|--------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="BROWSER.USER_AGENT">                 USER_AGENT           | String  | ""            | override.USER_AGENT または navigator.userAgent の値です | [Spec][] |
| <a name="BROWSER.NAME">                       NAME                 | String  | ""            | ブラウザ名です。<br />Chrome, Chromium(S Browser), Firfox, AndroidBrowser, IE, Safari, WebKit のいずれかです | [Browser][] |
| <a name="BROWSER.ENGINE">                     ENGINE               | String  | ""            | ブラウザのレンダリングエンジン名です。 <br/>Blink, Trident, Gecko, WebKit のいずれかです | [Browser][] |
| <a name="BROWSER.MOBILE">                     MOBILE               | Boolean | false         | モバイルブラウザで true になります。<br />Android or iOS or Windows Phone で true になります | [Browser][] |
| <a name="BROWSER.LANGUAGE">                   LANGUAGE             | String  | ""            | ブラウザの表示言語です。<br /> en, ja などになります| [Browser][] |
| <a name="BROWSER.VERSION.MAJOR">              VERSION.MAJOR        | Integer | 0             | UserAgent から求めた ブラウザの Major バージョン番号です | [Browser][] |
| <a name="BROWSER.VERSION.MINOR">              VERSION.MINOR        | Integer | 0             | UserAgent から求めた ブラウザの Minor バージョン番号です | [Browser][] |
| <a name="BROWSER.VERSION.PATCH">              VERSION.PATCH        | Integer | 0             | UserAgent から求めた ブラウザの Patch バージョン番号です | [Browser][] |

### BROWSER.FUNCTION

ブラウザで利用可能な機能の一覧です。

| property                                                               | type    | default value | value     | setter             |
|------------------------------------------------------------------------|---------|---------------|-----------|--------------------|
| <a name="BROWSER.FUNCTION">                   BROWSER.FUNCTION         |         |        | ブラウザで利用可能な機能の一覧です | [Browser][] |
| <a name="BROWSER.FUNCTION.WEB_AUDIO.READY">   BROWSER.FUNCTION.WEB_AUDIO.READY         | Boolean | false  | WebAudio が利用可能で true になります | [Browser][] |
| <a name="BROWSER.FUNCTION.WEB_AUDIO.FORMAT">  BROWSER.FUNCTION.WEB_AUDIO.FORMAT        | String  | ""     | WebAudio で利用可能なフォーマット("MP4", "MP3", "OGG")の一覧がスペース区切りの文字列で格納されます。<br />例: "MP4 MP3 OGG" | [Browser][] |
| <a name="BROWSER.FUNCTION.AUDIO.READY">       BROWSER.FUNCTION.AUDIO.READY             | Boolean | false  | Audio が利用可能で true になります | [Browser][] |
| <a name="BROWSER.FUNCTION.AUDIO.FORMAT">      BROWSER.FUNCTION.AUDIO.FORMAT            | String  | ""     | Audio で利用可能なフォーマット("MP4", "MP3", "OGG")の一覧がスペース区切りの文字列で格納されます。<br />例: "MP4 MP3 OGG" | [Browser][] |
| <a name="BROWSER.FUNCTION.WEB_STORAGE.READY"> BROWSER.FUNCTION.WEB_STORAGE.READY       | Boolean | false  | WebStorage が利用可能で true になります | [Browser][] |
| <a name="BROWSER.FUNCTION.WEB_SQL.READY">     BROWSER.FUNCTION.WEB_SQL.READY           | Boolean | false  | WebSQL が利用可能で true になります | [Browser][] |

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

## VERSIONS

[OS.VERSION.*.MAJROR](#OS.VERSION), [OS.VERSION.*.MINOR](#OS.VERSION), [OS.VERSION.*.PATCH](#OS.VERSION) からそれぞれのバージョン番号を直接取得することができます。

```js
var spec = Device( UserAgent( Spec() ) );

if (spec.DEVICE.ID === "iPhone 5" && spec.OS.VERSION.MAJOR === 7) { // iPhone 5 iOS 7.* なら…
}
```


<!--
[SpecObject][] の一部の項目には、利便性を高めるために、valueOf 演算子のサポートを付与しています。  
valueOf 演算子は、`==`, `+`, `-`, `>=`, `<=`, `>`, `<` 演算子による比較や式で自動的に呼び出されます。

| 簡略記法が可能な項目 | type | default value | value                       |
|--------------------|--------|---------------|-----------------------------|
| DEVICE             | String | ""            | DEVICE.valueOf() は [DEVICE.ID](#DEVICE.ID) の値を返します |
| OS                 | String | ""            | OS.valueOf() は [OS.TYPE](#OS.TYPE) の値を返します |
| OS.VERSION         | Number | 0.0           | OS.VERSION.valueOf() は UserAgent から求めた [OS.VERSION.MAJOR](#OS.VERSION.MAJOR) と MINORの値です。<br />MAJOR が 4, MINOR が 3 なら、この値は 4.3 になります |
| OS.VERSION.PRE     | Number | 0.0           | OS.VERSION.PRE.valueOf() は 端末発売時の [OS.VERSION.PRE.MAJOR](#OS.VERSION.PRE.MAJOR) と MINORの値です。<br /> MAJOR が 4, MINOR が 3 なら、この値は 4.3 になります |
| OS.VERSION.HIGHEST | Number | 0.0           | OS.VERSION.HIGHEST.valueOf() は 最終アップデートの [OS.VERSION.HIGHEST.MAJOR](#OS.VERSION.HIGHEST) と MINORの値です。<br /> メーカーがその端末を見放していない場合は 0 になります |
| CPU                | String | ""            | CPU.valueOf() は [CPU.TYPE](#CPU.TYPE) の値を返します |
| GPU                | String | ""            | GPU.valueOf() は [GPU.TYPE](#GPU.TYPE) の値を返します |
| BROWSER            | String | ""            | BROWSER.valueOf() は [BROWSER.NAME](#BROWSER.NAME) の値を返します |

暗黙の valueOf() 呼び出しを活用すると、OS のバージョン値などの値を手軽に取得/比較できます。

```js
var spec = Device( UserAgent( Spec() ) );

if (spec.DEVICE.ID === "iPhone 5" && spec.OS.VERSION >= 7.1) { // iPhone 5 iOS 7.1 以上なら…
}

// これも同じ結果になります
if (spec.DEVICE.ID === "iPhone 5" && spec.OS.VERSION.valueOf() >= 7.1) { // iPhone 5 iOS 7.1 以上なら…
}
```

厳密比較演算子(`===`) では valueOf 演算子は呼ばれません、注意してください。これは JavaScript の仕様です。

```js
var spec = Device( UserAgent( Spec() ) );

if (spec.OS === "Android") { // このコードは常に false です。valueOf() は呼ばれません
}

if (spec.OS == "Android") { // === ではなく == で比較すると、暗黙の valueOf() が呼ばれます
}
```
-->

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
