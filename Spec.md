## Namespace

Spec オブジェクトは、WebModule 名前空間以下に配置(`WebModule.Spec`)されています。  

Spec.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
Spec オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## API

- [new Spec](#new-spec) - インスタンスを生成します
- [Spec#has](#specprototypehas) - [SpecCatalog] に一致するIDがあるか検索します
- [Spec#xxx](#specproperties) - デバイススペック情報を取得できます。一部のプロパティは設定もできます

## new Spec

`new Spec()` は、デバイス情報の収集と分析を行い、Spec のインスタンスを返します。

返されるインスタンスを通じてデバイスの情報を取得できます。

```js
var spec = new Spec();

console.log( spec.DEVICE ); // "Nexus 5"
```

デバイス情報の収集と分析は、以下のステップで実施します。

1. `navigator.userAgent` からユーザエージェント情報を取得し `spec.USER_AGENT` に設定します
2. `spec.USER_AGENT` を分解し、`spec.OS` や `spec.BROWSER`, `spec.DEVICE` を判別します
3. [SpecCatalog] を `spec.DEVICE` で検索し、デバイスの静的情報を収集します
4. 収集した情報を総合的に判断し、[Spec properties](#spec-properties) を設定します


## Spec.prototype.has

Spec#has(id:IDString):Boolean は、id が [SpecCatalog] に存在する場合に true を返します。

```js
var spec = new Spec();

spec.has("Nexus 7")    // -> true
spec.has("Adreno 420") // -> true
spec.has("A8X")        // -> true
```

## Spec Properties

デバイス情報の一覧です。

| properties                                                               | result      |                   |
|--------------------------------------------------------------------------|-------------|-------------------|
| <a name="DEVICE">[`spec.DEVICE`](#device)                                | "iPhone 5"  | デバイスID        |
| <a name="SOC">[`spec.SOC`](#soc)                                         | "A6"        | SoC ID            |
| <a name="GPU">[`spec.GPU`](#gpu)                                         | "SGX543MP3" | GPU ID            |
| <a name="RAM">[`spec.RAM`](#ram)                                         | 1024        | デバイスのRAM(MB) |
| <a name="OS">[`spec.OS`](#os)                                            | "iOS"       | OS 名             |
| <a name="OS_VERSION">[`spec.OS_VERSION`](#os_version)                    | "7.0.0"     | OS バージョン(SemVer) |
| <a name="USER_AGENT">[`spec.USER_AGENT`](#user_agent)                    | 略          | UserAgent 文字列  |
| <a name="BROWSER">[`spec.BROWSER`](#browser)                             | "Safari"    | ブラウザ名        |
| <a name="BROWSER_ENGINE">[`spec.BROWSER_ENGINE`](#browser_engine)        | "WebKit"    | レンダリングエンジン |
| <a name="BROWSER_VERSION">[`spec.BROWSER_VERSION`](#browser_version)     | "7.0.0"     | ブラウザのバージョン(SemVer) |
| <a name="LANGUAGE">[`spec.LANGUAGE`](#language)                          | "en"        | コンテンツ表示用の言語 |
| <a name="DISPLAY_DPR">[`spec.DISPLAY_DPR`](#display_dpr)                 | 2           | Device Pixel Ratio の値 |
| <a name="DISPLAY_INCH">[`spec.DISPLAY_INCH`](#display_inch)              | 4           | ディスプレイのサイズ(inch) |
| <a name="DISPLAY_LONG">[`spec.DISPLAY_LONG`](#display_long)              | 1136        | ディスプレイの長辺(pixel) |
| <a name="DISPLAY_SHORT">[`spec.DISPLAY_SHORT`](#display_short)           | 640         | ディスプレイの短辺(pixel) |
| <a name="LEGACY_DEVICE">[`spec.LEGACY_DEVICE`](#legacy_device)           | `[...]`     | レガシーデバイスIDの一覧 |
| <a name="SUPPORT_DEVICE">[`spec.SUPPORT_DEVICE`](#support_device)        | `[...]`     | サポートデバイスIDの一覧 |
| <a name="SLOW_CPU">[`spec.SLOW_CPU`](#slow_cpu)                          | false       | 遅いCPUで true |
| <a name="SLOW_GPU">[`spec.SLOW_GPU`](#slow_gpu)                          | false       | 遅いGPUで true |
| <a name="OLD_DEVICE">[`spec.OLD_DEVICE`](#old_device)                    | false       | 古いデバイスで true |
| <a name="WEBP">[`spec.WEBP`](#webp)                                      | 0xf         | WEBPが利用可能なら1以上の値 |
| <a name="MAX_TOUCH_POINTS">[`spec.MAX_TOUCH_POINTS`](#max_touch_points)  | 5           | 最大同時タッチ数 |
| <a name="WEBGL_CONTEXT">[`spec.WEBGL_CONTEXT`](#webgl_context)           | "webgl"     | WebGL/WebGL2が利用可能か |
| <a name="WEB_VIEW">[`spec.WEB_VIEW`](#web_view)                          | false       | WebView で動作しているなら true |
| <a name="CHROME_TRIGGER">[`spec.CHROME_TRIGGER`](#chrome_trigger)        | false       | ChromeTrigger.js 利用可能なら true |

## DEVICE

`USER_AGENT` から取得したデバイスID です。

[SpecCatalog] に記載されていないデバイスIDは [不明なデバイス](./UnknownDevice)として扱われます。

```js
var spec = new Spec(); // in MacBookPro

spec.DEVICE     // -> ""
spec.USER_AGENT // -> ""Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/43.0.2357.124 Safari/537.36""
```

## SOC

System-on-a-chip の名前です。

```js
var spec = new Spec();

spec.SOC // -> "MSM8255"
```

## GPU

GPU の名前です。

```js
var spec = new Spec();

spec.GPU // -> "ADRENO 320"
```


## RAM

デバイスに搭載されているメモリです。単位はMBです。

```js
var spec = new Spec();

spec.RAM // -> 2048
```

## OS

[`spec.USER_AGENT`](#user_agent) から取得した OS名です。"Android", "iOS", "Windows", "Mac", "Firefox" の何れかになります。

## OS_VERSION

[`spec.USER_AGENT`](#user_agent) から取得した OS_VERSION 文字列(SemVer) です。

```js
var spec = new Spec();

spec.OS_VERSION                // -> "4.4.2"
parseFloat( spec.OS_VERSION )  // -> 4.4
parseInt( spec.OS_VERSION )    // -> 4
```

## USER_AGENT

navigator.userAgent から取得した文字列が設定されています。

`spec.USER_AGENT = ...` で設定もできます。

```js
var spec = new Spec();

spec.USER_AGENT = "Mozilla/5.0 (Linux; Android 4.3; Nexus 7 Build/JWR66N) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/27.0.1453.111 Safari/537.36";
spec.DEVICE // -> "Nexus 7 2nd"

spec.USER_AGENT = "Mozilla/5.0 (Linux; Android 4.4; Nexus 5 Build/BuildID) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/30.0.0.0 Mobile Safari/537.36";
spec.DEVICE // -> "Nexus 5"
```

## BROWSER

[`spec.USER_AGENT`](#user_agent) から取得したブラウザ名です。"Chrome", "Firefox", "AOSP", "IE", "Safari", "WebKit", "Chrome for iOS" の何れかになります。

以下は、ブラウザ名とブラウザの対応表です。


| spec.BROWSER  | Candidate                                     |
|---------------|-----------------------------------------------|
| "Chrome"      | Chrome, Chromium, Chromium WebView, S Browser |
| "Firefox"     | Firefox                                       |
| "AOSP"        | Android Browser, Kindle(silk) browser         |
| "IE"          | Internet Explorer, Edge (Spartan)             |
| "Safari"      | Safari, iOS Mobile Safari                     |
| "WebKit"      | WebKit based browser                          |
| "Chrome for iOS" | Chrome for iOS                             |

AOSP Browser は、Android 4.4 未満に搭載されている WebView ベースの標準ブラウザ(AOSP Stock Browser)です。


## BROWSER_ENGINE

[`spec.BROWSER`](#browser) を元に設定されるブラウザエンジン名です。 "Blink", "Gecko", "Trident", "WebKit" の何れかになります。


| spec.BROWSER  | spec.BROWSER_ENGINE   |
|---------------|-----------------------|
| "Chrome"      | "Blink"               |
| "Firefox"     | "Gecko"               |
| "IE"          | "Trident"             |
| "AOSP"        | "WebKit"              |
| "Safari"      | "WebKit"              |
| "WebKit"      | "WebKit"              |
| "Chrome for iOS" | "WebKit"           |

## BROWSER_VERSION

[`spec.USER_AGENT`](#user_agent) から取得したブラウザのバージョン番号(SemVer) です。

```js
var spec = new Spec();

spec.BROWSER_VERSION                // -> "30.0.0"
parseFloat( spec.BROWSER_VERSION )  // -> 30.0
parseInt( spec.BROWSER_VERSION )    // -> 30
```


## LANGUAGE

コンテンツで使用している言語です。"en" や "ja" などになります


## DISPLAY_DPR

ディスプレイの device pixel ratio の値です。 2.0 以上は Retina Display と呼ばれます。

## DISPLAY_INCH

ディスプレイの対角線の長さです。

## DISPLAY_LONG

ディスプレイの長辺の長さです。単位は pixel です。

## DISPLAY_SHORT

ディスプレイの短辺の長さです。単位は pixel です。

## LEGACY_DEVICE

SLOW_CPU, SLOW_GPU, OLD_DEVICE のいずれかが true になるデバイスのID を列挙し、`[DeviceID, ...]` の配列を返します。

```js
var spec = new Spec();

spec.LEGACY_DEVICE.join(", ");
```

> iPhone 5, iPhone 4S, iPhone 4, iPhone 3GS, iPhone 3G, iPad 4, iPad 3, iPad 2, iPad, iPad mini,
> iPod touch 5, iPod touch 4, iPod touch 3, Android One, Nexus 10, Nexus 7, Nexus 4, Galaxy Nexus, Nexus S, Nexus One,
> ASUS_T00J, ASUS_T00F, ME173X, ME302C, SH-06E, L-01E, L-04E, N-04E, N-05E, SC-01E, SC-02E, SH-01E, SH-01EVW,
> SH-02E, SH-04E, SO-01E, SO-03E, P-02E, F-02E, F-04E, F-05E, HW-01E, HW-03E, dtab01, L-05D, L-06D, L-06DJOJO,
> N-07D, N-08D, SC-06D, SH-06DNERV, SH-07D, SH-09D, SH-10D, SO-04D, SO-05D, P-06D, P-07D, P-08D, F-09D, F-10D,
> F-11D, F-12D, T-02D, L-01D, L-02D, N-01D, N-04D, N-05D, N-06D, SC-01D, SC-02D, SC-03D, SC-04D, SC-05D,
> SH-01D, SH-02D, SH-04D, SH-06D, SO-01D, SO-02D, SO-03D, P-01D, P-02D, P-04D, P-05D, F-01D, F-03D,
> F-05D, F-07D, F-08D, T-01D, SC-02C, SO-01C, SO-02C, SO-03C, SH-12C, SH-13C, N-04C, N-06C, P-07C,
> F-12C, L-04C, L-06C, L-07C, T-01C, SH-03C, SC-01C, SC-02B, SH-10B, SO-01B, HTX21, HTL21, CAL21,
> SHL21, KYL21, FJL21, SOL21, LGL21, PTL21, ISW13F, IS17SH, IS15SH, ISW16SH, URBANO PROGRESSO,
> ISW13HT, IS12S, IS12M, INFOBAR C01, ISW11SC, IS11LG, IS12F, IS14SH, IS11N, ISW11F, ISW11K,
> IS13SH, ISW12HT, ISW11M, EIS01PT, IS11PT, IS11T, IS11CA, INFOBAR A01, IS12SH, IS11SH, IS11S,
> ISW11HT, IS06, IS05, IS04, IS03, IS01, 204HW, SBM204SH, WX04K, SBM203SH, 201F, 201K, DM013SH,
> SBM107SHB, WX06K, SBM107SH, SBM102SH2, SBM106SH, 102P, 101DL, SBM104SH, DM012SH, 101K, SBM103SH,
> 101N, 101P, SBM102SH, DM011SH, SBM101SH, DM010SH, DM009SH, SBM009SHY, SBM007SHK, SBM009SH, 003P,
> SBM007SHJ, SBM007SH, SBM006SH, SBM005SH, 001DL, SBM003SH, 001HT, NW-Z1000Series, Kobo Arc 7,
> KFASWI, KFARWI, KFSOWI, KFJWA, KFJWI, KFTT, KFOT, Lumia 928, Lumia 920, Lumia 822, Lumia 820,
> Lumia 810, Lumia 720, Lumia 625, Lumia 620, Lumia 525, Lumia 520


## SUPPORT_DEVICE

SLOW_CPU, SLOW_GPU, OLD_DEVICE の全てが false  になるデバイスのID を列挙し、`[DeviceID, ...]` の配列を返します。

```js
var spec = new Spec();

spec.SUPPORT_DEVICE.join(", ");
```

> iPhone 6 Plus, iPhone 6, iPhone 5s, iPhone 5c, iPad Air 2, iPad Air, iPad mini 3, iPad mini 2,
> XT1058, Nexus 9, Nexus 7 2nd, Nexus 6, Nexus 5, Mi Pad, Redmi Note, ASUS_T00P, ASUS_Z00AD,
> K017, ME581C, SHIELD Tablet, Nexus Player, SO-03G, SO-04G, SO-05G, SC-04G, SC-05G, SH-03G,
> SH-04G, SH-05G, F-04G, DM-01G, SO-01G, SO-02G, SC-01G, SC-02G, SC-03G, SH-01G, SH-02G, F-02G,
> F-03G, SC-04F, SO-03F, SO-04F, SO-05F, SH-04F, SH-05F, SH-06F, F-05F, F-06F, L-01F, SC-01F,
> SC-02F, SH-01F, SH-01FDQ, SH-02F, SH-03F, SO-01F, SO-02F, F-01F, F-02F, F-03F, F-04F, L-05E,
> N-06E, SC-04E, SO-04E, SO-04EM, SH-07E, SH-08E, P-03E, F-06E, F-07E, F-08E, F-09E, L-02E,
> N-02E, N-03E, SC-03E, SO-02E, F-03E, SCV31, SOV31, SOT31, HTV31, LGV32, SHV32, KYV35, KYV34,
> KYT31, KYV33, SHV31, KYV32, KYL23, SHF32, SHF31, SCT21, LGV31, KYV31, SOL26, SCL24, AST21,
> SOT21, HTL23, KYY24, KYY23, SHL25, SCL23, SOL25, LGL24, SHT22, SHL24, URBANO L02, LGL23,
> SOL24, FJT21, SOL23, SCL22, KYL22, LGL22, SHL23, FJL22, SHL22, KYY21, HTL22, SOL22, SHT21,
> SCL21, 402SO, 404SC, 404KC, 402LG, 403SC, 402SH, 403HW, 401SH, 401SO, 302KC, 305SH, 304SH,
> WX05SH, SBM303SH, DM016SH, 301F, SBM302SH, 101F, WX04SH, EM01F, DM015K, WX10K, 202K, 202F,
> SBM206SH, SBM205SH, DM014SH, SBM200SH, LGL25, VA-10J, KFSAWA, KFSAWI, KFAPWA, KFAPWI, KFTHWA,
> KFTHWI, Lumia 930, Lumia 635, Lumia 630, Lumia 535, Lumia 532, Lumia 530, Lumia 435,
> Lumia Icon, Lumia 1520, Lumia 1320, Lumia 1020, Lumia 925

## SLOW_CPU

遅い CPU を搭載したデバイスで true になります。

この値は `Spec.SETTING.CPU_SPEED_THRESHOLD` と `CPU_CORES_THRESHOLD` で調整できます。

デフォルトでは、1.2GHz 以下で 2Core 以下のCPUで true になります。

[SupportPolicy](./SupportPolicy) を参照してください。

## SLOW_GPU

遅い GPU を搭載したデバイスで true になります。

この値は  `Spec.SETTING.GPU_GFLOPS_THRESHOLD` で調整できます。

デフォルトでは、19GFLOPS 以下のGPUで true になります。

[SupportPolicy](./SupportPolicy) を参照してください。

## OLD_DEVICE

発売から一定時間が経過したデバイスで true になります。

この値は `Spec.SETTING.OLD_DEVICE_THRESHOLD` で調整できます。

デフォルトでは発売から24ヶ月経過したデバイスで true になり、
OS バージョンアップが行われたデバイスは30ヶ月後に true になります。

[SupportPolicy](./SupportPolicy) を参照してください。

## WEBP

デバイスが WebP をサポートしている場合は 0 以上の数値になります。0x0f なら全ての機能が利用できます。


| WEBP  | Support function          |
|-------|---------------------------|
| 0x00  | WebP は利用できません     |
| 0x01  | WebP lossy support        |
| 0x02  | WebP lossless support     |
| 0x04  | WebP alpha support        |
| 0x08  | WebP animation            |

## MAX_TOUCH_POINTS

デバイスの最大同時タッチ数です。1 ならマルチタッチ機能は利用できません

## WEBGL_CONTEXT

WebGL のコンテキストに指定できる文字列が格納されています。

| WEBGL_CONTEXT         |                           |
|-----------------------|---------------------------|
| ""                    | WebGL は利用できません    |
| "webgl"               | WebGL が利用できます      |
| "experimental-webgl"  | WebGL が利用できます      |
| "webgl2"              | WebGL2 が利用できます     |
| "experimental-webgl2" | WebGL2 が利用できます     |

```js
var spec = new Spec();

if (spec.WEBGL_CONTEXT) {
    var canvas = document.createElement("canvas");
    var wgl = canvas.getContext(spec.WEBGL_CONTEXT);
    ...
}
```

## WEB_VIEW

WebView でページを表示している場合に true になります。

動作原理と実行結果は、[こちらのエントリ](https://gist.github.com/uupaa/d9947bb7153a5dcd0d73)を参照してください。

## CHROME_TRIGGER

[ChromeTrigger.js](https://github.com/uupaa/ChromeTrigger.js/wiki) が利用可能な場合に true になります。



[SpecCatalog]: https://github.com/uupaa/Spec.js/blob/master/lib/SpecCatalog.js