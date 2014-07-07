## iOS 8.x Changesets

WebKit 538.34.9(iOS 8 beta 1) 〜 WebKit 538.43.0 (iOS 8 beta 3) 相当における主な変化をまとめました

あくまで予想です。Changeset から読み取れる情報であり、検証中のものが多く含まれています。確定情報ではありません。

- 削除された機能
    - ENABLE_CSS_SHADERS が削除されました。合わせて、CSS Custom Filter の機能がリポジトリから削除されました。
    - ENABLE_CSS_VARIABLES が削除されました
        - http://trac.webkit.org/changeset/159842 長期間メンテナンスされていなかった、古い仕様に基づく CSS variables の一連のコードがリポジトリから除去されました
    - ENABLE_DIRECTORY_UPLOAD が削除されました
        - `<input type="file">`
    - ENABLE_FILE_SYSTEM が削除されました
    - ENABLE_IFRAME_SEAMLESS が削除されました
        - `<iframe seamless>`
    - ENABLE_SHADOW_DOM が削除されました(Blink fork)
    - ENABLE_STYLE_SCOPED が削除されました(Blink fork)
        - `<style scoped>`
    - ENABLE_THREADED_HTML_PARSER が削除されました
    - ENABLE_WEB_ANIMATIONS が削除されました(Blink fork)

- 利用可能になった機能
    - CSS JIT on iOS
    - CanvasRenderingContext2D.prototype
        ```js
  // 一部メソッド(setXxx系)は iOS 6 の時点で既に実装済みでした
  "lineDashOffset",
  "webkitLineDashOffset",
  "webkitBackingStorePixelRatio",
  "webkitImageSmoothingEnabled",
  "setLineDash",
  "getLineDash",
  "isPointInStroke",
  "setAlpha",
  "setCompositeOperation",
  "setLineWidth",
  "setLineCap",
  "setLineJoin",
  "setMiterLimit",
  "clearShadow",
  "setStrokeColor",
  "setFillColor",
  "drawImageFromRect",
  "setShadow",
  "webkitPutImageDataHD",
  "webkitGetImageDataHD",
  "drawFocusIfNeeded"
        ```
        
    - ES6
        - Map, WeakMap, Set
        - Destructuring assignment. `var [a, b] = [b, a];
        - [未確認] for of syntax. `for (var value of iterator) { ... }`
        - Spread operators. `fn(...arg)`
        - Array#find
        - Array#fill
        - Array#keys
        - Array#values
        - Array#entries
        - Number#clz
        - Math functions
        - Promises
        - 利用不能な機能
            - let
    - [未検証] http://trac.webkit.org/changeset/155008 Structured clone アルゴリズムが ES6::Map と ES6::Set をサポートしました (WebKit 537.69)
    - [未検証] http://trac.webkit.org/changeset/154992 XHR.responseType = "json" を実装しました (WebKit 537.68)
    - navigator.hardwareConcurrency が実装され iPhone 5 では 3 を返します

        ```js
        var concurrency = navigator.hardwareConcurrency;
        if (concurrency > 0) {
            alert("navigator.hardwareConcurrency = " + concurrency);
        }
        ```

    - [未検証] http://trac.webkit.org/changeset/170075 [iOS][Audio] Background Audio が許可されました
    - [未検証] Web Timing API が実装されました。ENABLE_WEB_TIMING でガードされています
    - [未検証] IndexedDB が実装されました。ENABLE_INDEXED_DATABASE でガードされています
        - Indexed DB のバックエンドは SQLite で実装されています(Blink の IndexedDB のバッエンドは LevelDB で実装されています)
    - [未検証] http://trac.webkit.org/changeset/146764 [Quota] Support Quota API in Workers.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/quota/WorkerNavigatorStorageQuota.idl?rev=146764
        - navigator.webkitTemporaryStorage
        - navigator.webkitTemporaryStorage.queryUsageAndQuota
    - [未検証] http://trac.webkit.org/changeset/166384 Add support for AirPlay picker in WK2 for iOS.
    - [未検証] http://trac.webkit.org/changeset/166268 [iOS] Enable caption support in full screen.
    - [未検証] http://trac.webkit.org/changeset/165651 [Canvas] Path は Path2D にリネームされました
        - [理由](http://lists.w3.org/Archives/Public/public-whatwg-archive/2013Nov/0204.html)
        - Safari, MobileSafari, Chrome は既に Path2D に対応しています。
        - Path2D では new Path2D('M 100,100 h 50 v 50 h 50') のような SVG Path Syntax を使用可能です
        - Chrome には Path2D#addPath, #arc, #arcTo, #bezierCurveTo, #closePath, #elipse, #lineTo, #moveTo, #quadraticCurveTo, #rect が実装済み
        - 2014-06-06 の時点の Safari Nightly では #elipse が実装されていない
        - 参考リンク
            - http://www.rgraph.net/blog/2014/march/an-example-of-html5-canvas-path2d-objects.html
            - http://jsperf.com/canvas-path2d/2
    - [未検証] http://trac.webkit.org/changeset/165455 利用可能なフォント名に "System Font" が追加になりました
        - 使用可能なフォントの[一覧]( http://trac.webkit.org/browser/trunk/Tools/WebKitTestRunner/InjectedBundle/mac/ActivateFonts.mm ) も参照してください
    - http://trac.webkit.org/changeset/163208 window.URL API が実装されました。`new URL("http://user:pass@example.com/path?query#fragment")` が利用できます
    - [未検証] http://trac.webkit.org/changeset/155178 -webkit-filter() で SVG filters をサボートしました `background-image: -webkit-filter(url(image.svg), url(#filter));`
    - [未検証] http://trac.webkit.org/changeset/162582 [CSS] WebSelections (`::selection` 擬似要素) を iOS 上でサポートしました。`::selection` はユーザが選択した部分にルールを適用します
    - http://trac.webkit.org/changeset/154673 DOM3 wheel event を実装しました (WebKit 537.66)
        - HTMLElement.prototype.onwheel
    - [未検証] http://trac.webkit.org/changeset/154133 `-webkit-filter()` を実装しました
    - [未検証] http://trac.webkit.org/changeset/153624 `<img srcset>` をサポートしました [テスト](http://trac.webkit.org/browser/trunk/LayoutTests/fast/hidpi/image-srcset-data-srcset.html?rev=153627)
    - [未検証] http://trac.webkit.org/changeset/152885 WorkerGlobalScope が onoffline/ononline イベントをサポートしました

- 変化した機能
    - [未検証] http://trac.webkit.org/changeset/167951 [JS] String#trim が U+200B (ZERO WIDTH SPACE)を処理しなくなりました
    - [未検証] http://trac.webkit.org/changeset/167020 [Function#bind] が js で実装されました
    - [未検証] http://trac.webkit.org/changeset/164139 C++ で書かれていた Array#every, forEach, filter, map, some を[JavaScript で書き直しました](http://trac.webkit.org/browser/trunk/Source/JavaScriptCore/builtins/Array.prototype.js?rev=164139)
    - [未検証] iOS で `<audio autoplay>` が利用可能になりました
        - http://trac.webkit.org/changeset/166892 [Media][Video][Audio][iOS] MediaDocument should allow autoplay
    - [未検証] http://trac.webkit.org/changeset/155137 canvas#supportsContext は canvas#probablySupportsContext になりました
    - [未検証] http://trac.webkit.org/changeset/155112 WebAudio の精度を向上しました(内部の型が float から double になりました)
    - [未検証] http://trac.webkit.org/changeset/163928 画面外に配置されたGIFはアニメーションを停止します
    - [未検証] http://trac.webkit.org/changeset/153431 REGRESSION(148300) 一時停止状態のGIFアニメーションが再開しない問題を修正しました
    - [未検証] http://trac.webkit.org/changeset/161610 Enable async scrolling for iOS

- 以下の実装が活発です
    - ES6 features
    - bmalloc (2014-04 〜)
    - IndexedDB (2013-03 〜)
    - CSS JIT (2014-04 〜)
    - CSS Region
    - CSS Blending
    - CSS Grid Layout
    - Subpixel rendering
    - Web Replay (2014-03 〜)
    - Web Crypto

- その他
    - http://trac.webkit.org/changeset/153928 WebInspector 上で機能する Canvas profiler の実装を開始しました