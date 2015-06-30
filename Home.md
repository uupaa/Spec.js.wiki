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
spec.WEBP                       // -> 0xF       (WEBPが利用可能なら1以上の値)
spec.WEB_VIEW                   // -> false     (WebView でページを開いていれば true)
spec.MAX_TOUCH_POINTS           // -> 5         (最大同時タッチ数)
spec.WEBGL_CONTEXT              // -> "webgl"   (WebGL/WebGL2が利用可能か)
spec.CHROME_TRIGGER             // -> false     (ChromeTrigger.jsが利用可能か)
```


## Spec.js は現場が疲弊しないための仕組みを提供します

アクセスログの 10〜15% を占めるのは、ケアできない/ケアする必要の無い **ゴーストデバイス** です。

この、ゴーストデバイスに惑わされ「古いデバイスであっても手厚くサポートし、できるだけ収益を最大化したい」と言うマネージャや経営者がいますが、それは筋の良い考え方ではありません。

- 開発リソースは限られています。リソースは前向きに、新しい事を生み出すために向けるべきです
- 開発者は疲弊します。改善のめどが立たない業務をいつまでもやり続ける事はできません
- 幅広くデバイスをサポートしたいならば、テストや運用のための人を雇用すべきです。できない場合はすっぱりと古いデバイスのサポートを諦めるか、現実的な落とし所を設定するべきです

残念ながら、発売済みの全てのデバイスを均等にケアすることはできないのです。
 
「どこかで線を引きたいが、サービス毎にバラバラで業界にも統一見解がない」と嘆き、迷い、結果としてズルズルと疲労している現場が多くあります。

**ゴーストデバイス** に取り憑かれ、疲弊し「Web は(古くて非力なデバイスが多くて)ダメだ」「Web は死んだ」と言う人もいますが、そういう人にこそ Spec.js を使ってもらいたいと考えています。

Spec.js は、[何をサポートし何をサポートしないかの線を明確に引くための情報](./SupportPolicy) を提供しています。

