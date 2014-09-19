## iOS 8.x Changesets

iOS 8 に盛り込まれる可能性の高い、WebKit 538.34.9(iOS 8 beta 1) 〜 WebKit 600.1.4 (iOS 8 GM Seed) 相当における変化をまとめました。

WebKit の Changeset から読み取れる情報を元に構成されており、検証中のものが多く含まれています。あくまで予想です。

### 追加された機能
- CSS JIT
- [JS] screen.{availHeight, availWidth, height, width} [167481](http://trac.webkit.org/changeset/167481)
- [JS] Element.matches [167584](http://trac.webkit.org/changeset/167584)
- [XHR][JSON] XHR.responseType = "json" [154992](http://trac.webkit.org/changeset/154992)
- [WebWorkers] navigator.hardwareConcurrency
- [未検証][Audio][Background] Enable Background Audio [170075](http://trac.webkit.org/changeset/170075)
- [未検証][Web Timing] Web Timing API
- [IndexedDB] IndexedDB
- [未検証][WebWorkers][Quota] navigator.webkitTemporaryStorage.queryUsageAndQuota [146764](http://trac.webkit.org/changeset/146764)
    - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/quota/WorkerNavigatorStorageQuota.idl?rev=146764
- [未検証][AirPlay] Add support for AirPlay picker in WK2 for iOS. [166384](http://trac.webkit.org/changeset/166384)
- [未検証][Full Screen] Enable caption support in full screen. [166268](http://trac.webkit.org/changeset/166268)
- [未検証][Font] 利用可能なフォント名に "System Font" が追加になりました [165455](http://trac.webkit.org/changeset/165455)
    - [使用可能なフォントの一覧]( http://trac.webkit.org/browser/trunk/Tools/WebKitTestRunner/InjectedBundle/mac/ActivateFonts.mm ) も参照してください
- [Blob][URL] window.URL API が実装されました。`new URL("http://user:pass@example.com/path?query#fragment")` が利用できます。互換機能については [WMURL.js](https://github.com/uupaa/WMURL.js/wiki/WMURL) も参考にしてください [163208](http://trac.webkit.org/changeset/163208)
- [未検証][SVG][Filter] -webkit-filter() で SVG filters をサボートしました `background-image: -webkit-filter(url(image.svg), url(#filter));` [155178](http://trac.webkit.org/changeset/155178)
- [未検証][CSS][Filter] `-webkit-filter()` を実装しました [154133](http://trac.webkit.org/changeset/154133)
- [未検証][CSS] WebSelections (`::selection` 擬似要素) を iOS 上でサポートしました。`::selection` はユーザが選択した部分にルールを適用します [162582](http://trac.webkit.org/changeset/162582)
- [DOM Event] DOM3 wheel event (HTMLElement.prototype.onwheel) を実装しました (WebKit 537.66) [154673](http://trac.webkit.org/changeset/154673)
- [未検証][HTML] `<img srcset>` をサポートしました [153624](http://trac.webkit.org/changeset/153624) [テスト](http://trac.webkit.org/browser/trunk/LayoutTests/fast/hidpi/image-srcset-data-srcset.html?rev=153627)
- [未検証][DOM Event][Offline] WorkerGlobalScope が onoffline/ononline イベントをサポートしました [152885](http://trac.webkit.org/changeset/152885)

### 変更された機能と修正された不具合
- [未検証][Canvas] window.Path は window.Path2D にリネームされました [165651](http://trac.webkit.org/changeset/165651)
    - [spec](http://lists.w3.org/Archives/Public/public-whatwg-archive/2013Nov/0204.html)
    - Safari, Mobile Safari, Chrome は既に Path2D に対応しています。
    - Path2D では new Path2D('M 100,100 h 50 v 50 h 50') のような SVG Path Syntax を使用可能です
    - Chrome には Path2D#addPath, #arc, #arcTo, #bezierCurveTo, #closePath, #elipse, #lineTo, #moveTo, #quadraticCurveTo, #rect が実装済み
    - 2014-06-06 の時点の Safari Nightly では #elipse が実装されていない
    - 参考リンク
        - http://www.rgraph.net/blog/2014/march/an-example-of-html5-canvas-path2d-objects.html
        - http://jsperf.com/canvas-path2d/2
- [未検証][JS][String] String#trim が U+200B (ZERO WIDTH SPACE)を処理しなくなりました [167951](http://trac.webkit.org/changeset/167951)
- [未検証][Function#bind] が js で実装されました [167020](http://trac.webkit.org/changeset/167020)
- [未検証][Array] C++ で書かれていた Array#every, forEach, filter, map, some を[JavaScript で書き直しました](http://trac.webkit.org/browser/trunk/Source/JavaScriptCore/builtins/Array.prototype.js?rev=164139) [164139](http://trac.webkit.org/changeset/164139)
- [未検証][Audio] iOS で `<audio autoplay>` が利用可能になりました. MediaDocument should allow autoplay [166892](http://trac.webkit.org/changeset/166892)
- [未検証][Canvas] canvas#supportsContext は canvas#probablySupportsContext になりました [155137](http://trac.webkit.org/changeset/155137)
- [未検証][WebAudio] WebAudio の精度を向上しました(内部の型が float から double になりました) [155112](http://trac.webkit.org/changeset/155112)
- [未検証][GIF][Render] 画面外に配置されたGIFアニメーションが停止するようになりました [163928](http://trac.webkit.org/changeset/163928)
- [未検証][GIF][Render] 一時停止状態のGIFアニメーションが再開しない問題を修正しました [153431](http://trac.webkit.org/changeset/153431)
- [未検証][Scroll] 非同期スクロールが有効化されました(Enable async scrolling for iOS) [161610](http://trac.webkit.org/changeset/161610)

### 削除された機能
- Blink 由来の以下の機能がリポジトリから削除されました
    - ENABLE_SHADOW_DOM
    - ENABLE_STYLE_SCOPED `<style scoped>`
    - ENABLE_THREADED_HTML_PARSER
    - ENABLE_WEB_ANIMATIONS
- 古い仕様や、メンテナンスされていないなどの理由で、以下の機能がリポジトリから削除されました
    - [ENABLE_CSS_VARIABLES](http://trac.webkit.org/changeset/159842)
        - 古い仕様に基づく CSS variables の一連のコードがリポジトリから除去されました
- ENABLE_CSS_SHADERS, CSS Custom Filter
- ENABLE_DIRECTORY_UPLOAD `<input type="file">`
- ENABLE_FILE_SYSTEM
- ENABLE_IFRAME_SEAMLESS `<iframe seamless>`

### 活発に実装が進んでいる機能
- ES6 features
- bmalloc (2014-04 〜)
- IndexedDB (2013-03 〜)
- CSS JIT (2014-04 〜)
- CSS Region
- CSS Blending
- CSS Grid Layout
- Subpixel rendering (〜2014-08)
- Web Replay (2014-03 〜)
- Web Crypto

### その他
- WebInspector 上で機能する Canvas profiler の実装を開始しました [153928](http://trac.webkit.org/changeset/153928)

### Canvas の変更点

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

## ES6 の実装状況

| Function              | Implement |           |
|-----------------------|-----------|-----------|
| Map                   | YES       |           |
| WeakMap               | YES       |           |
| Set                   | YES       |           |
| WeakSet               |           |           |
| Proxy                 |           |           |
| Destructuring assignment | YES    | `var [a, b] = [b, a]; |
| for of syntax         | ?         |  `for (var value of iterator) { ... }` |
| Spread operators      | ?         | `fn(...arg)` |
| Default arguments     | NO        | `fn(a = 2) { ... }` |
| Array#entries         | YES       |           |
| Array#find            | YES       |           |
| Array#findIndex       | YES       |           |
| Array#fill            | YES       |           |
| Array#keys            | YES       | `for(var v of [1,2,3].keys()) { ... }` |
| Number#clz            | YES       |           |
| Math functions        | YES       |           |
| Promises              | YES       |           |
| const                 | YES       |           |
| let                   |           |           |
| ArrayBuffer.isView    | YES       |           |

[ES6 compatibility table](http://kangax.github.io/compat-table/es6/) も参照してください