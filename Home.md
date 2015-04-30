Spec.js はデバイスの情報を提供するライブラリです。

アクセッサを通じてデバイスの情報を取得できます。以下は Nexus 7 (2013) の例です。

```js
var spec = new Spec();

spec.DEVICE                     // -> "Nexus 7 2nd"
spec.OS                         // -> "Android"
spec.OS_VERSION                 // -> "4.3.0"
spec.OS_FIRST_VERSION           // -> "4.3.0"
spec.OS_FINAL_VERSION           // -> "99.9.9"
spec.USER_AGENT                 // -> "Mozilla/5.0 (Linux; Android 4.3; Nexus 7 Build/JSS15Q) ..."
spec.BROWSER                    // -> "Chrome"
spec.BROWSER_ENGINE             // -> "Blink"
spec.BROWSER_VERSION            // -> "29.0.1547"
spec.LANGUAGE                   // -> "en", "ja", ...
spec.WEB_VIEW                   // -> WebView でページを開いていれば true
spec.CHROME_TRIGGER             // -> false
spec.DISPLAY_DPR                // -> 2
spec.DISPLAY_INCH               // -> 7.0
spec.DISPLAY_LONG               // -> 1900
spec.DISPLAY_SHORT              // -> 1200
spec.MAX_TOUCH_POINTS           // -> 5
spec.RAM                        // -> 2048
spec.SOC                        // -> "APQ8064"
spec.CPU_CLOCK                  // -> 1.5
spec.CPU_CORES                  // -> 8
spec.GPU                        // -> "ADRENO 320"
spec.GPU_GFLOPS                 // -> 21.6
spec.WEBGL_CONTEXT              // -> "webgl"
spec.MAX_TEXTURE_SIZE           // -> 4096
spec.LOW_END_DEVICE             // -> false
spec.LOW_END_GPU                // -> false
```

[Spec#hasFeature](Spec#specprototypehasfeature) で
デバイスに実装されている機能を取得できます。

```js
spec.hasFeature("ARM")          // -> true
spec.hasFeature("NFC")          // -> true
spec.hasFeature("BLE")          // -> true
spec.hasFeature("INTEL")        // -> false
spec.hasFeature("64BIT")        // -> false
```

[Spec#hasApp](Spec#specprototypehasapp) で
デバイスにプリインストールされているブラウザの種類を取得できます。

```js
spec.hasApp("Chrome")           // -> true
spec.hasApp("ChromiumWebView")  // -> false
spec.hasApp("SBrowser")         // -> false
spec.hasApp("AOSP")             // -> false
```

Feature Phone の情報を提供する [FPSpec.js](https://github.com/uupaa/FPSpec.js/wiki/FPSpec)もあります。

