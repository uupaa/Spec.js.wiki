# API

Spec オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.Spec.xxx` と記述してください。

- [new Spec](#new-spec) - インスタンスを生成します
- [Spec#has](#specprototypehas) - [SpecCatalog] に一致するIDがあるか検索します

## new Spec

`new Spec()` は、デバイスの情報を収集し、Spec のインスタンスを返します。

最初に navigator.userAgent または Spec.USER_AGENT に指定された文字列を分解し、OSやブラウザ,デバイスIDを特定します。  
次に [SpecCatalog] をデバイスIDで検索し、デバイス固有の情報を収集し分析を行います。  
最後に収集した情報からデバイスの特性を判別し spec.xxx プロパティを設定します。


```js
var spec = new Spec();

console.log( spec.DEVICE ); // "Nexus 5"
```

## Spec Properties

以下は spec.xxx から取得できる情報の一覧です。

| properties                                                        | result      |                   |
|-------------------------------------------------------------------|-------------|-------------------|
| <a name="DEVICE">[DEVICE](#device)                                | "iPhone 5"  | デバイスID        |
| <a name="SOC">[SOC](#soc)                                         | "A6"        | SoC ID            |
| <a name="GPU">[GPU](#gpu)                                         | "SGX543MP3" | GPU ID            |
| <a name="RAM">[RAM](#ram)                                         | 1024        | デバイスのRAM(MB) |
| <a name="OS">[OS](#os)                                            | "iOS"       | OS 名             |
| <a name="OS_VERSION">[OS_VERSION](#os_version)                    | "7.0.0"     | OS バージョン(SemVer) |
| <a name="USER_AGENT">[USER_AGENT](#user_agent)                    | 略          | UserAgent 文字列  |
| <a name="BROWSER">[BROWSER](#browser)                             | "Safari"    | ブラウザ名        |
| <a name="BROWSER_ENGINE">[BROWSER_ENGINE](#browser_engine)        | "WebKit"    | レンダリングエンジン |
| <a name="BROWSER_VERSION">[BROWSER_VERSION](#browser_version)     | "7.0.0"     | ブラウザのバージョン(SemVer) |
| <a name="LANGUAGE">[LANGUAGE](#language)                          | "en"        | コンテンツ表示用の言語 |
| <a name="DISPLAY_DPR">[DISPLAY_DPR](#display_dpr)                 | 2           | Device Pixel Ratio の値 |
| <a name="DISPLAY_INCH">[DISPLAY_INCH](#display_inch)              | 4           | ディスプレイのサイズ(inch) |
| <a name="DISPLAY_LONG">[DISPLAY_LONG](#display_long)              | 1136        | ディスプレイの長辺(pixel) |
| <a name="DISPLAY_SHORT">[DISPLAY_SHORT](#display_short)           | 640         | ディスプレイの短辺(pixel) |
| <a name="SLOW_CPU">[SLOW_CPU](#slow_cpu)                          | false       | 遅いCPUで true |
| <a name="SLOW_GPU">[SLOW_GPU](#slow_gpu)                          | false       | 遅いGPUで true |
| <a name="OLD_DEVICE">[OLD_DEVICE](#old_device)                    | false       | 古いデバイスで true |
| <a name="WEBP">[WEBP](#webp)                                      | 0xf         | WEBPが利用可能なら1以上の値 |
| <a name="MAX_TOUCH_POINTS">[MAX_TOUCH_POINTS](#max_touch_points)  | 5           | 最大同時タッチ数 |
| <a name="WEBGL_CONTEXT">[WEBGL_CONTEXT](#webgl_context)           | "webgl"     | WebGL/WebGL2が利用可能か |
| <a name="MAX_TEXTURE_SIZE">[MAX_TEXTURE_SIZE](#max_texture_size)  | 4096        | 最大のテクスチャーサイズ |
| <a name="WEB_VIEW">[WEB_VIEW](#web_view)                          | false       | WebView で動作しているなら true |
| <a name="CHROME_TRIGGER">[CHROME_TRIGGER](#chrome_trigger)        | false       | ChromeTrigger.js 利用可能なら true |

## Spec.prototype.has

Spec#has(ID:IDString):Boolean は、[SpecCatalog] を検索し、ID が DEVICE, SOC, GPU の何れかに存在する場合に true を返します。

```js
var spec = new Spec();

spec.has("Nexus 7")    // -> true
spec.has("Adreno 420") // -> true
```

## BROWSER

spec.BROWSER はブラウザ名です。

"Chrome", "Firefox", "AOSP", "IE", "Safari", "WebKit", "Chrome for iOS" の何れかになります。

以下がブラウザ名とブラウザの対応状況です。

- "Chrome"
    - Chrome, Chromium
    - Chromium WebView
    - S Browser
- "Firefox"
    - Firefox
- "AOSP"
    - AOSP stock browser(Android Browser)
    - Android 4.4 未満の WebView ベースの標準ブラウザ
    - Kindle(silk) browser
- "IE"
    - Internet Explorer
    - Edge (Spartan)
- "Safari"
    - Safari
    - iOS Mobile Safari
- "WebKit"
    - Safari
- "Chrome for iOS"
    - Chrome for iOS



[SpecCatalog]: https://github.com/uupaa/Spec.js/blob/master/lib/SpecCatalog.js

