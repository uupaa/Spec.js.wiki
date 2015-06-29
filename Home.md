Spec.js はモバイルデバイスの情報を取得可能にするライブラリです。

以下は Spec.js を Nexus 7 (2013) で動かし、デバイススペックを取得する例です。

```js
var spec = new Spec();

spec.DEVICE                     // -> "Nexus 7 2nd"
spec.SOC                        // -> "APQ8064"
spec.OS                         // -> "Android"
spec.GPU                        // -> "ADRENO 320"
spec.RAM                        // -> 2048
spec.OS                         // -> "Android"
spec.OS_VERSION                 // -> "4.3.0"
spec.USER_AGENT                 // -> "Mozilla/5.0 (Linux; Android 4.3; Nexus 7 Build/JSS15Q) ..."
spec.BROWSER                    // -> "Chrome"
spec.BROWSER_ENGINE             // -> "Blink"
spec.BROWSER_VERSION            // -> "29.0.1547"
spec.LANGUAGE                   // -> "ja"
spec.DISPLAY_DPR                // -> 2
spec.DISPLAY_INCH               // -> 7.0
spec.DISPLAY_LONG               // -> 1900
spec.DISPLAY_SHORT              // -> 1200
```

特殊なプロパティも取得できます

```js
spec.SLOW_CPU                   // -> false     (遅いCPUで true)
spec.SLOW_GPU                   // -> false     (遅いGPUで true)
spec.OLD_DEVICE                 // -> false     (古いデバイスで true)
spec.BLE                        // -> true      (BLE READY なら true)
spec.NFC                        // -> true      (NFC READY なら true)
spec.ATOM                       // -> false     (CPUがIntel ATOMなら true)
spec.SIMD                       // -> true      (SIMD/NEONが利用可能なら true)
spec.WEBP                       // -> 0xF       (WEBPが利用可能なら1以上の値)
spec.WEB_VIEW                   // -> false     (WebView でページを開いていれば true)
spec.CPU_MAX_THREADS            // -> 4         (WebWorkerから同時に利用可能なスレッド数)
spec.GPU_MAX_TEXTURE_SIZE       // -> 4096      (GPUがサポートしている最大のテクスチャサイズ)
spec.MAX_TOUCH_POINTS           // -> 5         (最大同時タッチ数)
spec.WEBGL_CONTEXT              // -> "webgl"   (WebGL/WebGL2が利用可能か)
spec.WEBGL_VERSION              // -> "WebGL 1.0 (OpenGL ES 3.0 ...)"
spec.CHROME_TRIGGER             // -> false     (ChromeTrigger.jsが利用可能か)
```


Feature Phone の情報を提供する [FPSpec.js](https://github.com/uupaa/FPSpec.js/wiki/FPSpec)もあります。


