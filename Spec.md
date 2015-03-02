# API

- [new Spec](#spec) - インスタンスを生成します
- Method
    - [Spec#has](#specprototypehas) - [SpecCatalog] に一致するIDがあるか検索します
    - [Spec#hasApp](#specprototypehasapp) - デバイスにプリインされているアプリケーションを検索します
    - [Spec#hasFeature](#specprototypehasfeature) - デバイスに実装されているFeatueを検索します
- Accessor
    - DEVICE
        - [Spec#DEVICE](#user-content-device)
        - [Spec#LOW_END_DEVICE](#low_end_device)
        - [Spec#RAM](#ram)
    - SOC
        - [Spec#CPU_CLOCK](#cpu_clock)
        - [Spec#CPU_CORES](#cpu_cores)
    - GPU
        - [Spec#GPU](#gpu)
        - [Spec#GPU_GFLOPS](#gpu_gflops)
        - [Spec#LOW_END_GPU](#low_end_gpu)
    - WebGL
        - [Spec#WEBGL_VERSION](#webgl_version)
        - [Spec#MAX_TEXTURE_SIZE](#max_texture_size)
    - App
        - [Spec#APP](#app)
    - OS
        - [Spec#OS](#os)
        - [Spec#OS_VERSION](#os_version)
        - [Spec#OS_FIRST_VERSION](#os_first_version)
        - [Spec#OS_FINAL_VERSION](#os_final_version)
    - BROWSER
        - [Spec#USER_AGENT](#user_agent)
        - [Spec#BROWSER](#browser)
        - [Spec#BROWSER_ENGINE](#browser_engine)
        - [Spec#BROWSER_VERSION](#browser_version)
        - [Spec#LANGUAGE](#language)
        - [Spec#WEB_VIEW](#web_view)
        - [Spec#CHROME_TRIGGER](#chrome_trigger)
    - DISPLAY
        - [Spec#DISPLAY_DPR](#display_dpr)
        - [Spec#DISPLAY_INCH](#display_inch)
        - [Spec#DISPLAY_LONG](#display_long)
        - [Spec#DISPLAY_SHORT](#display_short)
        - [Spec#MAX_TOUCH_POINTS](#max_touch_points)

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
| <a name="OS">OS                                     | "iOS"       | OS 名<br />Android, iOS, Windows, Mac, Firefox, "" のどれか |
| <a name="OS_VERSION">OS_VERSION                     | "7.0.0"     | OS バージョン(SemVer)          |
| <a name="OS_FIRST_VERSION">OS_FIRST_VERSION         | "6.0.0"     | デバイス発売時の OS バージョン(SemVer) |
| <a name="OS_FINAL_VERSION">OS_FINAL_VERSION         | "7.1.2"     | サポート終了時の OS バージョン(SemVer) |
| <a name="USER_AGENT">USER_AGENT                     | 略          | UserAgent 文字列 |
| <a name="BROWSER">BROWSER                           | "Safari"    | ブラウザ名<br />Chrome, Firefox, AOSP, IE, Safari, WebKit, "" のどれか<br />Android Browser, WebView, Kindle は AOSP<br />Chromium WebView, SBrowser は Chrome |
| <a name="BROWSER_ENGINE">BROWSER_ENGINE             | "WebKit"    | ブラウザのレンダリングエンジン<br />Blink, Trident, Gecko, WebKit, "" のどれか |
| <a name="BROWSER_VERSION">BROWSER_VERSION           | "7.0.0"     | ブラウザのバージョン(SemVer) |
| <a name="LANGUAGE">LANGUAGE                         | "en"        | コンテンツ表示用の言語 |
| <a name="WEB_VIEW">WEB_VIEW                         | false       | WebView で動作している場合に true |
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
| <a name="GPU_GLFOPS">GPU_GLFOPS                     | 21.6        | GPU スコア(GFlops) |
| <a name="WEBGL_VERSION">WEBGL_VERSION               | 1.0         | 利用可能な WebGL のバージョン番号  |
| <a name="MAX_TEXTURE_SIZE">MAX_TEXTURE_SIZE         | 4096        | GL_MAX_TEXTURE_SIZE の値(pixel) |
| <a name="LOW_END_DEVICE">LOW_END_DEVICE             | false       | ローエンドデバイスで true |
| <a name="LOW_END_GPU">LOW_END_GPU                   | false       | ローエンドGPUで true |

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

spec.hasFeature("ARM")          // -> true
spec.hasFeature("NFC")          // -> true
spec.hasFeature("BLE")          // -> true
spec.hasFeature("INTEL")        // -> false
spec.hasFeature("64BIT")        // -> false
```



[SpecCatalog]: https://github.com/uupaa/Spec.js/blob/master/lib/SpecCatalog.js
