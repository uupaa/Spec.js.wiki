# API

Spec オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.Spec.xxx` と記述してください。




- [new Spec](#spec) - インスタンスを生成します
- Method
    - [Spec#has](#specprototypehas) - [SpecCatalog] に一致するIDがあるか検索します
    - [Spec#hasApp](#specprototypehasapp) - デバイスにプリインされているアプリケーションを検索します
    - [Spec#hasFeature](#specprototypehasfeature) - デバイスに実装されているFeatueを検索します
- Accessor
    - DEVICE
        - [Spec#DEVICE](#user-content-DEVICE)
        - [Spec#LOW_END_DEVICE](#user-content-LOW_END_DEVICE)
        - [Spec#RAM](#user-content-RAM)
    - SOC
        - [Spec#CPU_CLOCK](#user-content-CPU_CLOCK)
        - [Spec#CPU_CORES](#user-content-CPU_CORES)
    - GPU
        - [Spec#GPU](#user-content-GPU)
        - [Spec#GPU_GFLOPS](#user-content-GPU_GFLOPS)
        - [Spec#LOW_END_GPU](#user-content-LOW_END_GPU)
    - WebGL
        - [Spec#WEBGL_CONTEXT](#user-content-WEBGL_CONTEXT)
        - [Spec#MAX_TEXTURE_SIZE](#user-content-MAX_TEXTURE_SIZE)
    - OS
        - [Spec#OS](#user-content-OS)
        - [Spec#OS_VERSION](#user-content-OS_VERSION)
        - [Spec#OS_FIRST_VERSION](#user-content-OS_FIRST_VERSION)
        - [Spec#OS_FINAL_VERSION](#user-content-OS_FINAL_VERSION)
    - BROWSER
        - [Spec#USER_AGENT](#user-content-USER_AGENT)
        - [Spec#BROWSER](#user-content-BROWSER)
        - [Spec#BROWSER_ENGINE](#user-content-BROWSER_ENGINE)
        - [Spec#BROWSER_VERSION](#user-content-BROWSER_VERSION)
        - [Spec#LANGUAGE](#user-content-LANGUAGE)
        - [Spec#WEB_VIEW](#user-content-WEB_VIEW)
        - [Spec#CHROME_TRIGGER](#user-content-CHROME_TRIGGER)
    - DISPLAY
        - [Spec#DISPLAY_DPR](#user-content-DISPLAY_DPR)
        - [Spec#DISPLAY_INCH](#user-content-DISPLAY_INCH)
        - [Spec#DISPLAY_LONG](#user-content-DISPLAY_LONG)
        - [Spec#DISPLAY_SHORT](#user-content-DISPLAY_SHORT)
        - [Spec#MAX_TOUCH_POINTS](#user-content-MAX_TOUCH_POINTS)

## Spec

`var spec = new Spec()` は、デバイスの情報を収集しインスタンスを返します。

1. navigator.userAgent を分解し、OSやブラウザの情報と共にデバイスIDを特定します
2. [SpecCatalog] をデバイスIDで検索し、デバイス固有の情報を収集します


アクセッサやメソッドを通じて情報を取得できます。

```js
var spec = new Spec();

console.log( spec.DEVICE ); // "Nexus 5
console.log( spec.hasApp("Chrome") ); // Chrome がプリインされていれば true
```

### 未知のデバイスの扱い
デバイスID が [SpecCatalog] に存在しない場合は、未知のデバイスとして扱います。

未知のデバイスは以下のように扱います

- Android の場合は Nexus 5 の情報を元に、収集できた情報を上書きします
- iOS の場合は iPhone 5 の情報を元に、収集できた情報を上書きします
- Android や iOS 以外のデバイスについては、特にケアしません

### Spec Properties

以下は spec.xxx で取得できる情報の一覧です。

| properties                                          | result      |                                |
|-----------------------------------------------------|-------------|--------------------------------|
| <a name="DEVICE">DEVICE                             | "iPhone 5"  | デバイスごとのユニークなID     |
| <a name="OS">OS                                     | "iOS"       | OS 名<hr />Android, iOS, Windows, Mac, Firefox, "" のどれか |
| <a name="OS_VERSION">OS_VERSION                     | "7.0.0"     | OS バージョン(SemVer)          |
| <a name="OS_FIRST_VERSION">OS_FIRST_VERSION         | "6.0.0"     | デバイス発売時の OS バージョン(SemVer) |
| <a name="OS_FINAL_VERSION">OS_FINAL_VERSION         | "7.1.2"     | サポート終了時の OS バージョン(SemVer) |
| <a name="USER_AGENT">USER_AGENT                     | 略          | UserAgent 文字列 |
| <a name="BROWSER">BROWSER                           | "Safari"    | ブラウザ名 |
| <a name="BROWSER_ENGINE">BROWSER_ENGINE             | "WebKit"    | ブラウザのレンダリングエンジン<hr />Blink, Trident, Gecko, WebKit, "" のどれか |
| <a name="BROWSER_VERSION">BROWSER_VERSION           | "7.0.0"     | ブラウザのバージョン(SemVer) |
| <a name="LANGUAGE">LANGUAGE                         | "en"        | コンテンツ表示用の言語 |
| <a name="WEB_VIEW">WEB_VIEW                         | false       | WebView でページを開いている場合に true |
| <a name="CHROME_TRIGGER">CHROME_TRIGGER             | false       | ChromeTrigger.js が適用可能な場合に true |
| <a name="DISPLAY_DPR">DISPLAY_DPR                   | 2           | Device Pixel Ratio の値 |
| <a name="DISPLAY_INCH">DISPLAY_INCH                 | 4           | ディスプレイのサイズ(inch) |
| <a name="DISPLAY_LONG">DISPLAY_LONG                 | 1136        | ディスプレイの長辺(pixel) |
| <a name="DISPLAY_SHORT">DISPLAY_SHORT               | 640         | ディスプレイの短辺(pixel) |
| <a name="MAX_TOUCH_POINTS">MAX_TOUCH_POINTS         | 5           | 同時にタッチ可能なポイント数 |
| <a name="RAM">RAM                                   | 1024        | デバイスのRAM(MB) |
| <a name="SOC">SOC                                   | "A6"        | SoC ID     |
| <a name="CPU_CLOCK">CPU_CLOCK                       | 1.3         | CPU クロック(MHz) |
| <a name="CPU_CORES">CPU_CORES                       | 2           | CPU のコア数 |
| <a name="GPU">GPU                                   | "SGX543MP3" | GPU ID |
| <a name="GPU_GFLOPS">GPU_GFLOPS                     | 21.6        | GPU スコア(GFlops) |
| <a name="WEBGL_CONTEXT">WEBGL_CONTEXT               | "webgl"     | 利用可能な WebGL の Context<hr />webgl, webgl2, experimental-webgl, "" のどれか |
| <a name="MAX_TEXTURE_SIZE">MAX_TEXTURE_SIZE         | 4096        | GL_MAX_TEXTURE_SIZE の値(pixel) |
| <a name="LOW_END_DEVICE">LOW_END_DEVICE             | false       | ローエンドデバイスで true |
| <a name="LOW_END_GPU">LOW_END_GPU                   | false       | ローエンドGPUで true |

#### BROWSER について

BROWSER の値は、ベースブラウザを意味しています。

例えば、Android 4.4 以降に搭載されている可能性のある Chromium WebView ベースのブラウザ(標準ブラウザ)や S Browser は、Chromium をベースに改造が施されたブラウザです。これらは "Chrome" に分類しています。

| BROWSER           | 可能性のあるブラウザ |
|-------------------|----------------------|
| "Chrome"          | Chrome<br />Chromium<br />Chromium WebView ベースの標準ブラウザ<br />S Browser |
| "Firefox"         | Firefox              |
| "AOSP"            | AOSP stock browser(Android Browser)<br />Android 4.4未満のWebViewベースの標準ブラウザ<br />Kindle(silk) browser |
| "IE"              | Internet Explorer<br />Spartan |
| "Safari"          | Safari<br />Mobile Safari |
| "WebKit"          | WebKit<br />WebKit ベースブラウザ |
| ""                | 不明なブラウザ        |


### デバイス情報のエミュレーションについて

一部の項目(DISPLAY_DPR, DISPLAY_LONG, DISPLAY_SHORT, USER_AGENT)は、値の設定が可能です。  

USER_AGENT を上書きすると、DISPLAY_DPR, DISPLAY_LONG, DISPLAY_SHORT, USER_AGENT に与えられた情報を元に、デバイス情報の再取得と更新を行います。  
この機能により、デバイスが手元にない状態でも、ある程度の動作テストが可能になります。

```js
function testDeviceiPhone6Plus(test, pass, miss) {
    var spec = new Spec();

    spec.DISPLAY_DPR = 3;
    spec.DISPLAY_LONG = 736;
    spec.DISPLAY_SHORT = 414;
    spec.USER_AGENT = "Mozilla/5.0 (iPhone; CPU iPhone OS 8_0 like Mac OS X) AppleWebKit/536.26 (KHTML, like Gecko) Version/6.0 Mobile/10A403 Safari/8536.25";

    if (spec.DEVICE === "iPhone 6 Plus") {
        test.done(pass());
    } else {
        test.done(miss());
    }
}
```

## Spec.prototype.has

Spec#has(ID:IDString):Boolean は、[SpecCatalog] を検索し、ID が DEVICE, SOC, GPU の何れかに存在する場合に true を返します。

ID は大文字小文字を区別しません。

```js
var spec = new Spec();

spec.has("Nexus 7")    // -> true
spec.has("Adreno 420") // -> true
```


## Spec.prototype.hasApp

Spec#hasApp(name:AppNameString):Boolean は、デバイス出荷時にプリインストールされているアプリの一覧から name に一致するものを探し Boolean 値を返します。

name に指定可能な文字列は以下の通りです。name は大文字小文字を区別しません。

```js
var spec = new Spec();

spec.hasApp("Chrome")           // Chrome がプリインされているなら true
spec.hasApp("ChromiumWebView")  // Android 4.4 以上でChromium ベースのブラウザがプリインされているなら true
spec.hasApp("SBrowser")         // サムスンデバイスで S Browser がプリインされているなら true
spec.hasApp("AOSP")             // Android で AOSP stock browser(Android Browser) がプリインされているなら true
```


## Spec.prototype.hasFeature

Spec#hasFeature(name:FeatureNameString):Boolean 、デバイスが実装している feature の一覧から name に一致するものを検索し Boolean 値を返します。

name に指定可能な文字列は以下の通りです。name は大文字小文字を区別しません。

```js
var spec = new Spec();

spec.hasFeature("ARM")          // ARM なら true
spec.hasFeature("NFC")          // NFCが搭載されているなら true
spec.hasFeature("BLE")          // Bluetooth LE が搭載されているなら true
spec.hasFeature("INTEL")        // Intel ATOM なら false
spec.hasFeature("64BIT")        // ARM64 または ATOM64 なら false
```

[SpecCatalog]: https://github.com/uupaa/Spec.js/blob/master/lib/SpecCatalog.js
