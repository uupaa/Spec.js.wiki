# API

- [new Spec](#spec) - インスタンスを生成します
- Method
    - [Spec#has](#specprototypehas) - カタログに一致するIDがあるか検索します
    - [Spec#hasApp](#specprototypehasapp) - デバイスにプリインされているアプリケーションを検索します
    - [Spec#hasFeature](#specprototypehasfeature) - デバイスに実装されているFeatueを検索します
- Accessor
    - DEVICE
        - [Spec#DEVICE](#device)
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
2. SpecCatalog をデバイスIDで検索し、デバイス固有の情報を収集します


アクセッサやメソッドを通じて情報を取得できます。

```js
var spec = new Spec();

console.log( spec.DEVICE ); // "Nexus 5
console.log( spec.hasApp("Chrome") ); // Chrome がプリインされていれば true
```

### 未知のデバイスの扱い
デバイスID が SpecCatalog に存在しない場合は、未知のデバイスとして扱います。

未知のデバイスは以下のように扱います

- Android の場合は Nexus 5 の情報を元に、収集できた情報を上書きします
- iOS の場合は iPhone 5 の情報を元に、収集できた情報を上書きします
- Android や iOS 以外のデバイスについては、特にケアしません

### Spec Properties

以下は spec.xxx で取得できる情報の一覧です。

| properties                                          | result value                  | new Spec(iPhone 5) |
|-----------------------------------------------------|-------------------------------|--------------------|
| <a name="DEVICE">DEVICE                             | デバイスごとのユニークなIDです  | "iPhone 5"    |
| <a name="OS">OS                                     | OS 名です | "iOS" | "Android" |
| <a name="OS_VERSION">OS_VERSION                     | OS バージョンです。<br /> "Major.Minor.Patch" からなるSemVerです | "7.0.0" |
| <a name="OS_FIRST_VERSION">OS_FIRST_VERSION         | デバイス発売時の OS バージョンのSemVerです | "6.0.0" |
| <a name="OS_FINAL_VERSION">OS_FINAL_VERSION         | サポート終了時の OS バージョンのSemVerです | "7.1.2" |
| <a name="USER_AGENT">USER_AGENT                     | UserAgent 文字列です | 略 |
| <a name="BROWSER">BROWSER                           | ブラウザ名です | "Safari" |
| <a name="BROWSER_ENGINE">BROWSER_ENGINE             | ブラウザのレンダリングエンジンです | "WebKit" |
| <a name="BROWSER_VERSION">BROWSER_VERSION           | ブラウザのバージョンのSemVerです | "7.0.0" |
| <a name="LANGUAGE">LANGUAGE                         | コンテンツ表示用の言語です | "en" |
| <a name="WEB_VIEW">WEB_VIEW                         | WebView で動作している場合に true になります | false |
| <a name="CHROME_TRIGGER">CHROME_TRIGGER             | ChromeTrigger.js が適用可能な場合に true になります | false |
| <a name="DISPLAY_DPR">DISPLAY_DPR                   | Device Pixel Ratio の値です。<br />Retina デバイスでは 2 以上の値になります | 2 |
| <a name="DISPLAY_INCH">DISPLAY_INCH                 | ディスプレイのサイズです。単位はinchです | 4 |
| <a name="DISPLAY_LONG">DISPLAY_LONG                 | ディスプレイの長辺です。単位はpixelです | 1136 |
| <a name="DISPLAY_SHORT">DISPLAY_SHORT               | ディスプレイの短辺です。単位はpixelです | 640 |
| <a name="MAX_TOUCH_POINTS">MAX_TOUCH_POINTS         | 同時にタッチ可能なポイント数を指定します | 5 |
| <a name="RAM">RAM                                   | デバイスに搭載されているRAM(MB)です | 1024 |
| <a name="SOC">SOC                                   | SoC IDです | "A6" |
| <a name="CPU_CLOCK">CPU_CLOCK                       | CPU クロック(MHz)です | 1.3 |
| <a name="CPU_CORES">CPU_CORES                       | CPU のコア数です | 2 |
| <a name="GPU">GPU                                   | GPU ID です | "SGX543MP3" |
| <a name="GPU_GLFOPS">GPU_GLFOPS                     | GPU スコア(GFlops)です | 21.6 |
| <a name="WEBGL_VERSION">WEBGL_VERSION               | 利用可能な WebGL のバージョン番号です  | 1.0 |
| <a name="MAX_TEXTURE_SIZE">MAX_TEXTURE_SIZE         | GL_MAX_TEXTURE_SIZE の値(pixel)です | 4096 |
| <a name="LOW_END_DEVICE">LOW_END_DEVICE             | ローエンドデバイスで true になります | false |
| <a name="LOW_END_GPU">LOW_END_GPU                   | ローエンドGPUを搭載したデバイスで true になります | false |

### デバイス情報のエミュレーションについて

一部の項目(DISPLAY_DPR, DISPLAY_LONG, DISPLAY_SHORT, USER_AGENT)は、値の設定が可能です。  

USER_AGENT を上書きすると、DISPLAY_DPR, DISPLAY_LONG, DISPLAY_SHORT, USER_AGENT に基づいてデバイス情報の更新を行います。  
この機能により、ブラウザ以外の環境でもブラウザと同様の動作テストが可能になります。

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

Spec#has(ID:IDString):Boolean は、SpecCatalog を検索し、ID が DEVICE/SOC/GPU の何れかに存在する場合に true を返します。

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



