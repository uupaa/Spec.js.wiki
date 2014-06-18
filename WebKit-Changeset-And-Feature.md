## WebKit Changeset and feature

このエントリは、[WebKit Changeset](http://trac.webkit.org/) から得られる情報をぎゅっと濃縮したものです。

このエントリを読み解くことにより、将来 Mobile Safari に実装される機能を予想することもある程度可能です。

このドキュメントは随時更新していく予定です。

### iOS, WebKit version table

以下の表は iOS Version, WebKit Version に該当するタグと Changeset の略歴です。

| iOS          | WebKit         | Tag Date      | Changeset                               |
|--------------|----------------|---------------|-----------------------------------------|
|              | 538.41.0       | 2014-06-18    | [latest](http://trac.webkit.org/changeset/169895) |
| iOS 8        | 538.3x.x       | 2014-07-xx    | http://trac.webkit.org/changeset/169xxx |
| iOS 8 β2     | 538.39.2       | 2014-06-18    | http://trac.webkit.org/changeset/169608 (2014/06/05版) |
| iOS 8 β1    | 538.34.9       | 2014-05-19    | http://trac.webkit.org/changeset/169083 |
| iOS 7.1.1    | 537.51.2       | 2013-07-18    | http://trac.webkit.org/changeset/152851 |
| iOS 7 β6    | 537.51.1       | 2013-07-15    | http://trac.webkit.org/changeset/152697 |
| iOS 6.1.4    | 536.26.0       | 2012-07-01    | http://trac.webkit.org/changeset/121654 |

tag が付けられたバージョンを列挙するには、 http://trac.webkit.org/search?q=Versioning を検索してください。


Mobile Safari は iOS のメジャーバージョンアップ(iOS 6 → iOS 7)のタイミングで機能追加が行われ、
マイナーバージョンアップ(iOS 7.0 → iOS 7.1)のタイミングでは、機能追加はほぼ行われません。

iOS デバイスに搭載される Mobile Safari (WebKit)のバージョンは、デバイスが発売されるおよそ2ヶ月前のものになります(iOS 8 なら 2014-07, iOS 9 なら 2015-07 頃のバージョンになります)。

このような状況にあるため、新しく発売される iPhone にどのような機能が実装されるかは、WebKit Changeset を watch することである程度の予測を立てる事ができます。


## コンパイルフラグ(feature define)と、そこから推測される機能について

WebKit では、仕様や実装が安定するまでの間は、試験的な機能をコンパイルフラグを伴った形で実装しています。

コンパイルフラグがOFFになっていると、リポジトリ上では機能が実装されているように見えても、実機では利用できません。  
リリース直前で(不幸にも)不具合が発覚した場合はコンパイルフラグが OFF の状態でリリースされる事があります。

どのようなコンパイルフラグが存在し、その時点で ON なのか OFF なのかは、以下のファイルを調査することで推察が可能です。

- http://trac.webkit.org/browser/trunk/Source/JavaScriptCore/Configurations/FeatureDefines.xcconfig
- http://trac.webkit.org/browser/trunk/Source/WebKit2/Configurations/FeatureDefines.xcconfig
- http://trac.webkit.org/browser/trunk/Source/WebCore/bindings/generic/RuntimeEnabledFeatures.cpp

### コンパイルフラグの追加と削除について

コンパイルフラグは状況に応じて追加と削除が行われます。

- 安定したとみなされた機能のコンパイルフラグは削除されます。以下の表では、(STABLE) と表記してます
- 仕様の消滅や再検討が必要になった機能は削除されます。(REMOVED) と表記しています
- メンテナ不在になると機能が削除される事があります。(NO MAINT) と表記しています
    - WebKit から Blink が fork したタイミングで、幾つかの重要な機能がドロップしています


| feature define                            | 537.51 (iOS 7) | 538.38 (ここ後で更新します) |
|-------------------------------------------|-----------|-----------|
| ENABLE_3D_RENDERING                       | ON        | ON        |
| ENABLE_ACCELERATED_2D_CANVAS              | OFF       | OFF       |
| ENABLE_ACCELERATED_OVERFLOW_SCROLLING     |           | **ON**    |
| ENABLE_AVF_CAPTIONS                       |           | **ON**    |
| ENABLE_BLOB                               | ON        | (STABLE)  |
| ENABLE_CACHE_PARTITIONING                 |           | **ON**    |
| ENABLE_CANVAS_PATH                        | ON        | ON        |
| ENABLE_CANVAS_PROXY                       | OFF       | OFF       |
| ENABLE_CHANNEL_MESSAGING                  | ON        | ON        |
| ENABLE_CSP_NEXT                           |           | OFF       |
| ENABLE_CSS_BOX_DECORATION_BREAK           | ON        | ON        |
| ENABLE_CSS_COMPOSITING                    | ON        | ON        |
| ENABLE_CSS_DEVICE_ADAPTATION              |           | OFF       |
| ENABLE_CSS_EXCLUSIONS                     | ON        | ON        |
| ENABLE_CSS_FILTERS                        | ON        | ON        |
| ENABLE_CSS_GRID_LAYOUT                    |           | **ON**    |
| ENABLE_CSS_IMAGE_ORIENTATION              | OFF       | OFF       |
| ENABLE_CSS_IMAGE_RESOLUTION               | OFF       | OFF       |
| ENABLE_CSS_REGIONS                        | ON        | ON        |
| ENABLE_CSS_SHADERS                        | ON        | (REMOVED) |
| ENABLE_CSS_SHAPES                         | ON        | ON        |
| // ENABLE_CSS_SHAPE_INSIDE                |           |           |
| ENABLE_CSS_STICKY_POSITION                | ON        | (STABLE)  |
| ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED | ON      | ON        |
| ENABLE_CSS_VARIABLES                      | OFF       | (REMOVED) |
| ENABLE_CSS3_CONDITIONAL_RULES             | OFF       | OFF       |
| ENABLE_CSS3_TEXT                          | OFF       | OFF       |
| ENABLE_CSS3_TEXT_LINE_BREAK               | OFF       | OFF       |
| ENABLE_CURSOR_VISIBILITY                  |           | **ON**    |
| ENABLE_CUSTOM_SCHEME_HANDLER              |           | OFF       |
| // ENABLE_DASHBOARD_SUPPORT               |           |           |
| ENABLE_DATALIST_ELEMENT                   | OFF       | OFF       |
| ENABLE_DATA_TRANSFER_ITEMS                |           | OFF       |
| ENABLE_DETAILS_ELEMENT                    |           | **ON**    |
| ENABLE_DEVICE_ORIENTATION                 | ON        | ON        |
| ENABLE_DIRECTORY_UPLOAD                   | OFF       | (REMOVED) |
| ENABLE_DOM4_EVENTS_CONSTRUCTOR            | ON        | ON        |
| // ENABLE_ENCRYPTED_MEDIA                 |           |           |
| // ENABLE_ENCRYPTED_MEDIA_V2              |           |           |
| ENABLE_FILE_SYSTEM                        | OFF       | (REMOVED) |
| ENABLE_FILTERS                            | ON        | ON        |
| ENABLE_FONT_LOAD_EVENTS                   | OFF       | OFF       |
| // ENABLE_FULLSCREEN_API                  |           |           |
| ENABLE_GAMEPAD                            | OFF       | OFF       |
| ENABLE_GEOLOCATION                        | ON        | ON        |
| // ENABLE_HIDDEN_PAGE_DOM_TIMER_THROTTLING |          |           |
| // ENABLE_HIGH_DPI_CANVAS                 | OFF       |           |
| // ENABLE_ICONDATABASE                    |           |           |
| // ENABLE_SERVICE_CONTROLS                |           |           |
| ENABLE_IFRAME_SEAMLESS                    | ON        | (NO MAINT) |
| ENABLE_INDEXED_DATABASE                   | OFF       | **ON**    |
| ENABLE_INDEXED_DATABASE_IN_WORKERS        |           | OFF       |
| // ENABLE_INDIE_UI                        |           | ON        |
| ENABLE_INPUT_SPEECH                       | OFF       | OFF       |
| ENABLE_INPUT_TYPE_COLOR                   | ?         | ?         |
| ENABLE_INPUT_TYPE_COLOR_POPOVER           | ?         | ?         |
| ENABLE_INPUT_TYPE_DATE                    | ON        | ON        |
| ENABLE_INPUT_TYPE_DATETIME_INCOMPLETE     | ON        | **OFF**   |
| ENABLE_INPUT_TYPE_DATETIMELOCAL           | ON        | ON        |
| ENABLE_INPUT_TYPE_MONTH                   | ON        | ON        |
| ENABLE_INPUT_TYPE_TIME                    | ON        | ON        |
| ENABLE_INPUT_TYPE_WEEK                    | ON        | ON        |
| ENABLE_INSPECTOR                          |           | **ON**    |
| ENABLE_IOS_AIRPLAY                        |           | **ON**    |
| ENABLE_IOS_TEXT_AUTOSIZING                |           | **ON**    |
| ENABLE_LEGACY_CSS_VENDOR_PREFIXES         |           | **ON**    |
| ENABLE_LEGACY_NOTIFICATIONS               |           | (NO MAINT) |
| ENABLE_LEGACY_VENDOR_PREFIXES             |           | **ON**    |
| ENABLE_LEGACY_WEB_AUDIO                   |           | **ON**    |
| ENABLE_LETTERPRESS                        |           | **ON**    |
| ENABLE_LINK_PREFETCH                      |           | OFF       |
| ENABLE_MATHML                             |           | **ON**    |
| ENABLE_MEDIA_CONTROLS_SCRIPT              |           | **ON**    |
| ENABLE_MEDIA_SOURCE                       |           | ?         |
| ENABLE_MEDIA_STATISTICS                   |           | OFF       |
| ENABLE_METER_ELEMENT                      | ON        | ?         |
| ENABLE_MHTML                              |           | OFF       |
| ENABLE_MOUSE_CURSOR_SCALE                 |           | ?         |
| ENABLE_NAVIGATOR_CONTENT_UTILS            |           | OFF       |
| ENABLE_NAVIGATOR_HWCONCURRENCY            |           | ON        |
| ENABLE_NOSNIFF                            |           | OFF       |
| ENABLE_JAVASCRIPT_DEBUGGER                | ON        | (STABLE)  |
| ENABLE_NOTIFICATIONS                      | OFF       | ?         |
| ENABLE_PAGE_VISIBILITY_API                | ON        | ON        |
| ENABLE_PDFKIT_PLUGIN                      |           | ?         |
| ENABLE_POINTER_LOCK                       |           | OFF       |
| ENABLE_PROGRESS_ELEMENT                   | ON        | ON        |
| ENABLE_PROMISES                           |           | **ON**    |
| ENABLE_PROXIMITY_EVENTS                   | OFF       | OFF       |
| ENABLE_PUBLIC_SUFFIX_LIST                 |           | ON        |
| [ENABLE_QUOTA](http://www.w3.org/TR/quota-api/)  | OFF       | OFF       |
| ENABLE_REQUEST_ANIMATION_FRAME            | ON        | ON        |
| ENABLE_REMOTE_INSPECTOR                   |           | **ON**    |
| ENABLE_RESOLUTION_MEDIA_QUERY             | OFF       | OFF       |
| ENABLE_SCRIPTED_SPEECH                    | OFF       | OFF       |
| ENABLE_SHADOW_DOM                         | OFF       | (NO MAINT) |
| ENABLE_SHARED_WORKERS                     | OFF       | **ON**    |
| ENABLE_SPEECH_SYNTHESIS                   | OFF       | **ON**    |
| ENABLE_SQL_DATABASE                       | ON        | ON        |
| ENABLE_STYLE_SCOPED                       | OFF       | (NO MAINT) |
| ENABLE_SUBPIXEL_LAYOUT                    | OFF       | **ON**    |
| ENABLE_SUBTLE_CRYPTO                      |           | **ON**    |
| ENABLE_SVG                                | ON        | (STABLE)  |
| ENABLE_SVG_FONTS                          | ON        | ON        |
| ENABLE_TELEPHONE_NUMBER_DETECTION         |           | **ON**    |
| [ENABLE_TEMPLATE_ELEMENT](https://dvcs.w3.org/hg/webcomponents/raw-file/tip/explainer/index.html#template-section) | OFF | **ON** |
| ENABLE_TEXT_AUTOSIZING                    | OFF       | OFF       |
| ENABLE_THREADED_HTML_PARSER               |           | (NO MAINT) |
| ENABLE_TOUCH_EVENTS                       |           | **ON**    |
| ENABLE_TOUCH_ICON_LOADING                 |           | OFF       |
| ENABLE_USERSELECT_ALL                     | ON        | ON        |
| ENABLE_VIDEO                              | ON        | ON        |
| ENABLE_VIDEO_TRACK                        |           | ON        |
| ENABLE_DATACUE_VALUE                      |           | ON        |
| ENABLE_VIEW_MODE_CSS_MEDIA                |           | OFF       |
| ENABLE_WEBGL                              |           | **ON**    |
| ENABLE_WEB_ANIMATIONS                     |           | (NO MAINT) |
| ENABLE_WEB_AUDIO                          | ON        | ON        |
| ENABLE_WEB_REPLAY                         |           | OFF       |
| ENABLE_WEB_SOCKETS                        | ON        | ON        |
| ENABLE_WEB_TIMING                         | OFF       | **ON**    |
| ENABLE_WEBVTT_REGIONS                     |           | **ON**    |
| ENABLE_WORKERS                            | ON        | (STABLE)  |
| ENABLE_XHR_TIMEOUT                        | ON        | ON        |
| ENABLE_XSLT                               |           | **ON**    |
| ENABLE_FTL_JIT                            |           | **ON**    |
| ENABLE_LLINT_C_LOOP                       |           | OFF       |


## WebKit 538.38 による主な変化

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
    - [検証済] http://trac.webkit.org/changeset/163208 window.URL API が実装されました。`new URL("http://user:pass@example.com/path?query#fragment")` が利用できます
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

## WebKit 537.51 (iOS 7 相当における主な変化)

- http://trac.webkit.org/changeset/151951 [DOM] add support `document.currentScript` property
- http://trac.webkit.org/changeset/151914 [WebAudio] WaveTable name has changed to PeriodicWave
- http://trac.webkit.org/changeset/149173 [DOM Event] add support mouseenter, mouseleave events
- http://trac.webkit.org/changeset/149159 [ES6] add support Math.imul
- http://trac.webkit.org/changeset/151298 [Canvas] add support canvas#supportsContext
    - canvas#supportsContext は、後ほど canvas#probablySupportsContext にリネームされます
- http://trac.webkit.org/changeset/151558 [WebAudio] WebAudio にユーザイベントを経由せず noteOn した場合に音が鳴らないように制限を追加(in iOS)
- http://trac.webkit.org/changeset/151248 [WebSQL] 16bit 以上の文字列(サロゲートペア)が利用可能になりました
- http://trac.webkit.org/changeset/151101 [WebAudio] AudioBufferSourceNode の "onended" イベントをサポートしました
- http://trac.webkit.org/changeset/150040 [Canvas] canvar#toDataURL("image/jpeg", quality) をサポートしました(BlackBerry)
- http://trac.webkit.org/changeset/149111 [MimeType] "audio/speex" MimeTypeのサポート
- http://trac.webkit.org/changeset/151565 [BlendMode] [-webkit-background-blend-mode](http://blogs.adobe.com/webplatform/2013/06/24/css-background-blend-modes-are-now-available-in-chrome-canary-and-webkit-nightly/) のサポート
    + 追加されたブレンドモードは normal | multiply | screen | overlay | darken | lighten | color-dodge | color-burn | hard-light | soft-light | difference | exclusion | hue | saturation | color | luminosity
    + PhotoShop で利用可能なブレンドモードが、CSS, SVG, [Canvas globalCompositeOperation](http://dev.w3.org/fxtf/compositing-1/#canvascompositingandblending) に導入されました
    + [CSS Blending 入門](http://www.adobe.com/jp/devnet/html5/articles/css-blending.html)
    + 従来は PhotoShopなどの画像編集ソフトで行なっていたボタン作成作業などがCSSで実現可能になり、デザインロジックがこれからはCSSのコードとして再利用できるようになります
- http://trac.webkit.org/changeset/149698 [Font][Mac] -webkit-system-font をサポートしました
- http://trac.webkit.org/changeset/150776 [CSS Variable] [-webkit-var](http://css3.bradshawenterprises.com/blog/css-variables/) をサポートしました
    - この機能は後ほど削除されます
- http://trac.webkit.org/changeset/150136 [CSS] text-decoration-line: "blink" サポート
- http://trac.webkit.org/changeset/149596 [ShadowDOM] Shadow DOMのサポートを開始しました
    - この機能は後ほど削除されます
- http://trac.webkit.org/changeset/150840 [WebWorker] SharedWorker が利用不能になりました
    - この機能は iOS 8 で復活しました(する予定です)
- http://trac.webkit.org/changeset/147979 [WebNotification] 実装が削除されました
- http://trac.webkit.org/changeset/147513 [css3-text] Rendering -webkit-each-line value for text-indent from css3-text
- http://trac.webkit.org/changeset/147245 [CSS] {min|max}-{width|height}: -webkit-{min|max|fit}-{content|available}
- Canvas#toDataURL("webp");
- Chrome に Web Speech Synthesis が実装されました
- http://trac.webkit.org/changeset/142739 [CSS] @support { ... } が実装されました
- http://trac.webkit.org/changeset/142701 [DOM Event] PageVisibility API が実装されました

## Changeset

iOS 7 以降に含まれている可能性の高い changeset です。重複していたり重要度の低いものは省略しています。  
およそ27000件の Changeset を1000件に濃縮しています。

### JavaScript
- WebKit 538.38
    - http://trac.webkit.org/changeset/169316 [JS] Object.prototype.toString() should use cached strings for null/undefined.
    - http://trac.webkit.org/changeset/169299 [JS][iOS][WK2] REGRESSION (iOS WebKit2): requestAnimationFrame fires more than once between layer tree commits
    - http://trac.webkit.org/changeset/169017 [JS] navigator.hardwareConcurrency
    - http://trac.webkit.org/changeset/167951 [JS] String.prototype.trim removes U+200B from strings.
    - http://trac.webkit.org/changeset/167584 [JS] Add Element.matches, the standard name for webkitMatchesSelector
        - Element.matches
        - Element.webkitMatchesSelector

        ```js
        <span id="lower1">lower 1</span>
        document.querySelector("lower1").webkitMatchesSelector("#lower1")
        ```

    - http://trac.webkit.org/changeset/167481 [JS][iOS][WK2] Implement support for screen.{availHeight, availWidth, height, width} in WebKit2 for iOS.
        - screen.availHeight
        - screen.availWidth
        - screen.height
        - screen.width
    - http://trac.webkit.org/changeset/167272 [JS][Function#bind] `Function.prototype.bind` itself is too slow
    - http://trac.webkit.org/changeset/167249 [JS][Array#concat] `Array.prototype.concat` should allocate output storage only once.
    - http://trac.webkit.org/changeset/167199 [JS][Function#bind] Rewrite `Function.prototype.bind` as a builtin
    - http://trac.webkit.org/changeset/167165 [JS][Function#bind] Rollout - Rewrite `Function.prototype.bind` as a builtin
    - http://trac.webkit.org/changeset/167020 [JS][Function#bind] Rewrite `Function.prototype.bind` as a builtin
    - http://trac.webkit.org/changeset/164924 [JS] Optimized `querySelector(All)` when selector contains #id
    - http://trac.webkit.org/changeset/164835 [JS] Slow cases for function.apply and function.call should not require vm re-entry
    - http://trac.webkit.org/changeset/164819 [JS] `Math.{max, min}()` must not return after first NaN value
    - http://trac.webkit.org/changeset/164738 [JS][Function#apply] `Function.prototype.apply` has a bad time with the spread operator
    - http://trac.webkit.org/changeset/164139 [JS][Array#...] Implement a few more Array prototype functions in JS
    - http://trac.webkit.org/changeset/163960 [JS] Make it possible to implement JS builtins in JS
    - http://trac.webkit.org/changeset/163321 [JS] Simplified name scope creation for function expressions. 3X speedup on js/regress/script-tests/function-with-eval.js.
    - http://trac.webkit.org/changeset/163208 [JS][URL] Implement (most of) URL API
    - http://trac.webkit.org/changeset/163024 [JS] Remove ENABLE(JAVASCRIPT_DEBUGGER) guards
    - http://trac.webkit.org/changeset/159679 [JS] Remove ENABLE_WORKERS
    - http://trac.webkit.org/changeset/158877 [JS] DOMTokenList::add can add duplicated values if arguments had duplicated values
    - http://trac.webkit.org/changeset/158714 [JS] `getComputedStyle(x).lineHeight` is affected by zooming
    - http://trac.webkit.org/changeset/158663 [JS] HTMLCollection should not be NodeList
    - http://trac.webkit.org/changeset/158628 [JS] Implement base64url encoding from RFC 4648
    - http://trac.webkit.org/changeset/154881 [JS] `setAttributeNode()` does not set the new value to an existing attribute if specified attribute is in a different case.
    - http://trac.webkit.org/changeset/154614 [JS] `document.body.scrollTop` & `document.documentElement.scrollTop` differ cross-browser.
    - http://trac.webkit.org/changeset/152859 [JS] Make `atob()` / `btoa()` argument non optional
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152554 [JS] `Range.getClientRects()` not working correctly for partially contained vertically styled text nodes
    - http://trac.webkit.org/changeset/152380 [JS] Guard remaining calls to decodeURIComponent with a try/catch.
    - http://trac.webkit.org/changeset/152005 [JS] getComputedStyle().width wrong after text changed
    - http://trac.webkit.org/changeset/151951 [JS] Add support for `document.currentScript`
    - http://trac.webkit.org/changeset/151877 [JS] `screen.availWidth` always returns width of primary display
    - http://trac.webkit.org/changeset/150883 [JS] `String(new Date(2010,10,1))` is wrong in KRAT, YAKT
    - http://trac.webkit.org/changeset/150659 [JS] We broke `!(0/0)`
    - http://trac.webkit.org/changeset/150469 [JS] dispatchEvent call can execute javascript and blow away endRoot from underneath
    - http://trac.webkit.org/changeset/150015 [JS] `requestAnimationFrame` performance issues
    - http://trac.webkit.org/changeset/149152 [JS] Fix problems with processing negative zero on DFG.
    - http://trac.webkit.org/changeset/146704 [JS] Add runtime setting for hidden page DOM timer throttling and CSS animation suspension
    - http://trac.webkit.org/changeset/145628 [JS][Array#sort] `Array.prototype.sort` should at least try to be PTIME even when the array is in some bizarre mode
    - http://trac.webkit.org/changeset/144647 [JS] `getComputedStyle` not implemented for `-webkit-columns` shorthand
    - http://trac.webkit.org/changeset/144485 [JS] `getComputedStyle` not implemented for `-webkit-column-rule` shorthand

### ES6
- WebKit 538.38
    - http://trac.webkit.org/changeset/169162 [ES6] Array.prototype.find and findIndex should skip holes
    - http://trac.webkit.org/changeset/167797 [ES6] Implement Array.prototype.find()
    - http://trac.webkit.org/changeset/167380 [ES6] Simple ES6 feature: `Array.prototype.fill`
    - http://trac.webkit.org/changeset/167189 [ES6] Math.fround() should be an intrinsic
    - http://trac.webkit.org/changeset/165795 [ES6] Implement Math.hypot
    - http://trac.webkit.org/changeset/165047 [ES6] Implement Number.prototype.clz()
    - http://trac.webkit.org/changeset/160876 [ES6] Implement ArrayBuffer.isView
    - http://trac.webkit.org/changeset/159031 [ES6] Implement Set iterators
    - http://trac.webkit.org/changeset/159008 [ES6] Add Map Iterators
    - http://trac.webkit.org/changeset/158929 [ES6] Map.forEach crashes on deleted values
    - http://trac.webkit.org/changeset/158793 [ES6] Support iteration of the Arguments object. `for (... of arguments)`
    - http://trac.webkit.org/changeset/158401 [ES6] Implement basic ES6 Math functions
    - http://trac.webkit.org/changeset/157545 [ES6] Implement ES6 spread operator. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator
    - http://trac.webkit.org/changeset/156791 [ES6] Implement Array key, value and entries iterators
    - http://trac.webkit.org/changeset/156785 [ES6] [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) Implement prefixed-destructuring assignment. `var [a, b] = [b, a];`
    - http://trac.webkit.org/changeset/156910 [ES6] Support `for-of syntax
    - http://trac.webkit.org/changeset/155473 [ES6] Support WeakMap
    - http://trac.webkit.org/changeset/155008 [ES6] Support structured clone of Map and Set
    - http://trac.webkit.org/changeset/154916 [ES6] Implement ES6 Set class
    - http://trac.webkit.org/changeset/154861 [ES6] Implement ES6 Map object
    - http://trac.webkit.org/changeset/154630 [ES6] Object.defineProperty should be able to create a PropertyDescriptor where m_attributes == 0
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/149159 [ES6] Add support for Math.imul

### Promises
- WebKit 538.38
    - http://trac.webkit.org/changeset/164722 [Promises] ENABLE_PROMISES is improperly specified as ENABLE_PROMISE in Features.pm
    - http://trac.webkit.org/changeset/164396 [Promises] Convert Promise.prototype.catch to be a built-in
    - http://trac.webkit.org/changeset/161365 [Promises] Implement Promise.all()
    - http://trac.webkit.org/changeset/161330 [Promises] Implement Promise.race()
    - http://trac.webkit.org/changeset/161241 [Promises] Update Promises to the → https://github.com/domenic/promises-unwrapping spec
    - http://trac.webkit.org/changeset/158317 [Promises] Add a way to fulfill promises from DOM code
    - http://trac.webkit.org/changeset/154847 [Promises] Add ENABLE guards for Promises
    - http://trac.webkit.org/changeset/154670 [Promises] Revert "Add support for Promises"
    - http://trac.webkit.org/changeset/154629 [Promises] Add support for Promises

### ApplicationCache
- WebKit 538.38
    - http://trac.webkit.org/changeset/169208 [ApplicationCache][iOS][WK2] Application cache is broken
    - http://trac.webkit.org/changeset/166847 [ApplicationCache] REGRESSION (NetworkProcess): Subresources fail to load from AppCache
    - http://trac.webkit.org/changeset/166844 [ApplicationCache] REGRESSION (r163914): Application cache cannot be used in main frame
    - http://trac.webkit.org/changeset/162789 [ApplicationCache] Remove more unnecessary #if PLATFORM(IOS)s in ApplicationCacheStorage.cpp
    - http://trac.webkit.org/changeset/161665 [ApplicationCache]: Possible crash in ApplicationCache::removeResource.
    - http://trac.webkit.org/changeset/158450 [ApplicationCache] Expose setApplicationCacheOriginQuota via window.internals
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151099 [ApplicationCache] Webkit crashes while loading content from Application Cache.
    - http://trac.webkit.org/changeset/149733 [ApplicationCache] Crash when loading link to audio file. Do not access a null pointer frame.

### WebStorage
- WebKit 538.38
    - http://trac.webkit.org/changeset/163212 [LocalStorage] Expose creation and modification times for LocalStorage
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150543 [SessionStorage] Fix crash when closing a page that's trying to access session storage
    - http://trac.webkit.org/changeset/149680 [LocalStorage] Each local storage database should know its origin
    - http://trac.webkit.org/changeset/148716 [LocalStorage] Dispatch local storage events
    - http://trac.webkit.org/changeset/148695 [LocalStorage] Differentiate between creating local storage maps and session storage maps

### WebSQL
- WebKit 538.38
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151248 [WebSQL] forces 16-bit strings
    - http://trac.webkit.org/changeset/144760 [WebSQL] Improve robustness of WebSQL quota management.
    - http://trac.webkit.org/changeset/144006 [WebSQL] Need a more robust WebSQL disk usage computation.

### Quota
- WebKit 538.38
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/146764 [Quota] Support Quota API in Workers.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/quota/WorkerNavigatorStorageQuota.idl?rev=146764
        - navigator.webkitTemporaryStorage
        - navigator.webkitTemporaryStorage.queryUsageAndQuota

### XMLHttpRequest
- WebKit 538.38
    - http://trac.webkit.org/changeset/165229 [XMLHttpRequest] status and statusText throw DOM Exception 11 when the state is UNSENT or OPENED.
    - http://trac.webkit.org/changeset/163915 [XMLHttpRequest] should not send DNT header
    - http://trac.webkit.org/changeset/163444 [XMLHttpRequest] performs too many copies for ArrayBuffer results
    - http://trac.webkit.org/changeset/163022 [XMLHttpRequest] Have XHR.getResponseHeader() return null and XHR.getAllResponseHeader() return the empty string in initial ready states
    - http://trac.webkit.org/changeset/161051 [XMLHttpRequest] status and statusText throw DOM Exception 11 when the state is UNSENT or OPENED.
    - http://trac.webkit.org/changeset/158333 [XMLHttpRequest] XHR.response is null when requesting empty file as arraybuffer
    - http://trac.webkit.org/changeset/154992 [XMLHttpRequest] Support the "json" responseType and JSON response entity in XHR (WebKit 537.68)
    - http://trac.webkit.org/changeset/154800 [XMLHttpRequest] Stop throwing DOM exceptions in internal 'XMLHttpRequest' response getters
    - http://trac.webkit.org/changeset/153553 [XMLHttpRequest] Reuse of XMLHttpRequests causes character corruption in response text
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150938 [XMLHttpRequest] WebKit should expose HSTS APIs to determine whether a host is in the HSTS cache and to reset HSTS policies

### WebSocket
- WebKit 538.38
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150991 [WebSocket] Fix double hash lookup in WebSocket::connect loop
    - http://trac.webkit.org/changeset/148968 [WebSocket] WebSocket: Return type of send() should be void if hybi-10 protocol is chosen

### WebWorker
- WebKit 538.38
    - http://trac.webkit.org/changeset/167436 [Worker] Add INDEXED_DATABASE_IN_WORKERS
    - http://trac.webkit.org/changeset/156277 [Worker] SharedWorkerProcess code is dead
    - http://trac.webkit.org/changeset/152885 [Worker] WorkerGlobalScope should support onoffline/ononline event handlers
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152100 [Worker] Remove [NoInterfaceObject] from WorkerGlobalScope
    - http://trac.webkit.org/changeset/151956 [Worker] Update AbstractWorker, http://trac.webkit.org/changeset/165740and SharedWorker to match the specification
    - http://trac.webkit.org/changeset/151169 [Worker] Automatically generate WorkerContext constructor attributes
    - http://trac.webkit.org/changeset/150664 [Worker] Global constructors exposed in worker environment have wrong attributes
    - http://trac.webkit.org/changeset/146764 [Worker][Quota] Support Quota API in Workers
    - http://trac.webkit.org/changeset/146633 [Worker][Quota][Chromium] Support Quota API in Worker

### Media/Video/Audio
- WebKit 538.38
    - http://trac.webkit.org/changeset/168169 [Media][Video] Pause playback on exit fullscreen when inline playback not allowed.
    - http://trac.webkit.org/changeset/168125 [Media][Video][Audio][iOS] audio and video should automatically play to active external device
    - http://trac.webkit.org/changeset/168075 [Media][Video][iOS] do not pause video when entering background while playing to external device
    - http://trac.webkit.org/changeset/167962 [Media][Video][Mac][iOS] Support caption activation via JS webkitHasClosedCaptions method
        - document.createElement("video").webkitClosedCaptionsVisible
        - document.createElement("video").webkitHasClosedCaptions
    - http://trac.webkit.org/changeset/167750 [Media][Video][MediaStream] Implement MediaStream active attribute
    - http://trac.webkit.org/changeset/167670 [Media][Vidoe][Mac] Begin implementation of video using Media Foundation.
    - http://trac.webkit.org/changeset/167282 [Media][Mac] video.currentTime is sometimes negative.
    - http://trac.webkit.org/changeset/167153 [Media][Video][iOS][WK2] Videos should animate into and out of fullscreen.
    - http://trac.webkit.org/changeset/167057 [Media][iOS] Media controls should resize as the user zooms
    - http://trac.webkit.org/changeset/167044 [Media][Video] Enable fullscreen captions selection
    - http://trac.webkit.org/changeset/166939 [Media][Video][iOS] Consecutive videos in full screen display only black
    - http://trac.webkit.org/changeset/166892 [Media][Video][Audio][iOS] MediaDocument should allow autoplay
    - http://trac.webkit.org/changeset/166423 [Media][Video][Audio] Implement support for SourceBuffer.remove()
    - http://trac.webkit.org/changeset/166268 [Media][iOS] Enable caption support in full screen.
    - http://trac.webkit.org/changeset/166247 [Media][iOS] Playing video does not disable display sleep.
    - http://trac.webkit.org/changeset/164174 [Media] Setting currentTime on HTMLMediaElement with media controller should throw exception.
    - http://trac.webkit.org/changeset/164142 [Media] Add support for specced event handlers to HTMLMediaElement
    - http://trac.webkit.org/changeset/163958 [Media] Update the HTML Media Capture implementation.
    - http://trac.webkit.org/changeset/162145 [Media] Allow MediaSessionManager to restrict inline `<video>` playback
    - http://trac.webkit.org/changeset/161280 [Media][Video][Audio][iOS] Enable JavaScript Media Controls on iOS.
    - http://trac.webkit.org/changeset/159363 [Media] HTMLMediaElement should not throw an exception from setCurrentTime or fastSeek.
    - http://trac.webkit.org/changeset/159208 [Media] Add support for HTMLMediaElement.fastSeek()
    - http://trac.webkit.org/changeset/158870 [Media] Crash in HTMLMediaElement::contextDestroyed
    - http://trac.webkit.org/changeset/158760 [Media] Add "id" attribute to TextTrack
    - http://trac.webkit.org/changeset/158599 [Media][Video] Add a setting to disable video plugin proxy support in HTMLMediaElement.
    - http://trac.webkit.org/changeset/158527 [Media][Video][Audio] Remove HTMLMediaElement.initialTime
    - http://trac.webkit.org/changeset/158112 [Media] Remove HTMLMediaElement.startTime
    - http://trac.webkit.org/changeset/154944 [Media][Audio] Volume slider value should be 0 when audio is muted
    - http://trac.webkit.org/changeset/154921 [Media][Video] with object-fit: cover can spill outside the box
    - http://trac.webkit.org/changeset/153431 [Media] REGRESSION(148300) GIFs not reanimated after resumeActiveDOMObjectAndAnimations
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151684 [Media][Video] element delays document load event for ~ 3 seconds
    - http://trac.webkit.org/changeset/151512 [Media][Video] Allow for toggling fullscreen on `<video>` elements
    - http://trac.webkit.org/changeset/151003 [Media][Video] WebKit's Enter Full Screen for `<video>` elements isn't working
    - http://trac.webkit.org/changeset/150971 [Media] HTMLMediaElement will not unthrottle page when playback stops for nreasons other than user-initiated pause.
    - http://trac.webkit.org/changeset/150651 [Media][Video][Mac] Set the default audio buffer size to a large value for &lt;video&gt; elements.
    - http://trac.webkit.org/changeset/150066 [Media][Video] cannot seek after video finished
    - http://trac.webkit.org/changeset/149237 [Media][Audio][QuickTime] REGRESSION (r147261): Audio controls background not displayed after loading audio file
    - http://trac.webkit.org/changeset/149232 [Media][Video] playback has corruption on the edges of the video
    - http://trac.webkit.org/changeset/149111 [Media][Audio] Add audio/speex MIME type as supported
    - http://trac.webkit.org/changeset/148099 [Media][Video][Audio] Update all float attributes in HTMLMediaElement to double

### WebAudio
- WebKit 538.38
    - http://trac.webkit.org/changeset/167309 [WebAudio] ScriptProcessorNode is garbage collected while still active if unreachable (breaks multiple webaudio test)
    - http://trac.webkit.org/changeset/167131 [WebAudio] "playbackTime" parameter is not present in AudioProcessingEvent Interface as per W3C spec
    - http://trac.webkit.org/changeset/159931 [WebAudio] Fix a crash in the webaudio source provider when the audio track is going away.
    - http://trac.webkit.org/changeset/155112 [WebAudio] Precision updates in WebAudio.
    - http://trac.webkit.org/changeset/152846 [WebAudio] Only the first call to 'stop' method of AudioBufferSourceNode must be entertained.
    - http://trac.webkit.org/changeset/152702 [WebAudio] Add support for WaveShaperNode.oversample
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152489 [WebAudio] Update Exception handling in WebAudio.
    - http://trac.webkit.org/changeset/151914 [WebAudio] WaveTable name has changed to PeriodicWave
    - http://trac.webkit.org/changeset/151606 [WebAudio] REGRESSION (r150651): Web Audio doesn't work at all (silence or squawks) on Mountain Lion
    - http://trac.webkit.org/changeset/151558 [WebAudio] Avoid unwanted thread hops in ScriptProcessorNode when 'onaudioprocess' listener is not set.
    - http://trac.webkit.org/changeset/151302 [WebAudio] Restrict WebAudio from playing when disallowed by page.
    - http://trac.webkit.org/changeset/151301 [WebAudio][iOS] Upstream iOS WebAudio behavior restrictions.
    - http://trac.webkit.org/changeset/151101 [WebAudio] 'onended' event is not received in AudioBufferSourceNode and OscillatorNode.
    - http://trac.webkit.org/changeset/150905 [WebAudio] Support the 'onended' EventListener property for AudioBufferSourceNode and OscillatorNode.
    - http://trac.webkit.org/changeset/150810 [WebAudio] Made AudioNode an EventTarget
    - http://trac.webkit.org/changeset/150663 [WebAudio] Remove custom code for webkitAudioContext global constructor getter
    - http://trac.webkit.org/changeset/149175 [WebAudio] Remove reduplicative addInput() in AnalyserNode.
    - http://trac.webkit.org/changeset/148566 [WebAudio] Repeated use of decodeAudioData() causes leak
    - http://trac.webkit.org/changeset/148170 [WebAudio] Replace ENABLE_LEGACY_WEB_AUDIO preprocessor statements in IDL files with Conditional attribute
    - http://trac.webkit.org/changeset/147491 [WebAudio] Add support for using ARM FFT in WebAudio
    - http://trac.webkit.org/changeset/144720 [WebAudio] Add audio hardware support for multi-channel by implementing AudioDestinationNode.maxChannelCount
    - http://trac.webkit.org/changeset/144402 [WebAudio] Implement the memory report on IPP FFTFrame on Web Audio
    - http://trac.webkit.org/changeset/144235 [WebAudio] Implement channel up-mixing and down-mixing rules

### Graphics(jpeg/png/gif/webp)
- WebKit 538.38
    - http://trac.webkit.org/changeset/163928 [GIF] animations should be suspended when outside of viewport
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150666 [GIF] Animated GIFs don't repaint after TiledCoreAnimationDrawingArea un-suspends painting
    - http://trac.webkit.org/changeset/149033 [JPEG][BlackBerry] Add support for JPEG image quality during encoding.
    - http://trac.webkit.org/changeset/147048 [Webp] Add webp image color profile support

### Canvas
- WebKit 538.38
    - http://trac.webkit.org/changeset/169484 [Canvas] Remove redundant GraphicsContext::drawImage() function.
    - http://trac.webkit.org/changeset/168092 [Canvas] Calling createPattern with a broken image must throw an invalidstate error
    - http://trac.webkit.org/changeset/167451 [Canvas] Remove CANVAS_PATH where possible
    - http://trac.webkit.org/changeset/167248 [Canvas] Optimize Canvas fill and drawImage with SourceIn, DestinationIn, SourceOut, and DestinationAtop using transparencyLayer.
    - http://trac.webkit.org/changeset/167123 [Canvas] Optimize Canvas fill and drawImage with SourceIn, DestinationIn, SourceOut, and DestinationAtop using transparencyLayer.
    - http://trac.webkit.org/changeset/166836 [Canvas] stroke and strokeRect with SourceIn, DestinationIn, SourceOut, DestinationAtop and Copy have errors
    - http://trac.webkit.org/changeset/166746 [Canvas] lineDashOffset does not handle negative numbers correctly
    - http://trac.webkit.org/changeset/166660 [Canvas] Enable the CANVAS_PATH feature for Windows.
    - http://trac.webkit.org/changeset/166246 [Canvas] Implement ImageData constructors and WebWorkers exposure
    - http://trac.webkit.org/changeset/165976 [Canvas] Canvas methods clip/fill/stroke should not except 0 argument
    - http://trac.webkit.org/changeset/165927 [Canvas] Implement isPointInPath and isPointInStroke with Path2D argument
    - http://trac.webkit.org/changeset/165910 [Canvas] Implement method addPath for Path2D. ` new Path2D().addPath(new Path2D())`
    - http://trac.webkit.org/changeset/165651 [Canvas] Refactor Path to Path2D and remove currentPath
    - http://trac.webkit.org/changeset/155596 [Canvas] Canvas fillText and measureText handle ideographic spaces differently
    - http://trac.webkit.org/changeset/155137 [Canvas] Rename supportsContext to probablySupportsContext
    - http://trac.webkit.org/changeset/154819 [Canvas] canvas drawing on itself doesn't work with accelerated canvas
    - http://trac.webkit.org/changeset/154316 [Canvas] Canvas putImageData is not working as expected.  ImageBufferCairo::putImageArray didn't perform pre-multiply in case of zero alpha value.  If the alpha value is not 255, image data should always be pre-multiplied.
    - http://trac.webkit.org/changeset/153961 [Canvas] memory corruption with putImageData and accelerated canvas.
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151298 [Canvas] Expose HTMLCanvasElement supportsContext
    - http://trac.webkit.org/changeset/150137 [Canvas] Remove an overloaded strokeRect in &lt;canvas&gt;
    - http://trac.webkit.org/changeset/150040 [Canvas] toDataURL can return an empty image in some cases
    - http://trac.webkit.org/changeset/149723 [Canvas] Make optional arguments in CanvasRenderingContext2D match the spec.
    - http://trac.webkit.org/changeset/149504 [Canvas] border-radius clipping a canvas does not always clip
    - http://trac.webkit.org/changeset/149261 [Canvas][Mac] Disable canvas backing store scaling (HIGH_DPI_CANVAS)
    - http://trac.webkit.org/changeset/148859 [Canvas] Division by zero in CSSGradientValue::addStops()
    - http://trac.webkit.org/changeset/143505 [Canvas] Enable CANVAS_PATH flag
    - http://trac.webkit.org/changeset/143502 [Canvas][Chromium] Add runtime flag for CanvasPath

### WebGL
- WebKit 538.38
    - http://trac.webkit.org/changeset/168639 [WebGL] Implement EXT_shader_texture_lod in WebGL.
    - http://trac.webkit.org/changeset/167126 [WebGL] need error checking after texture uploads
    - http://trac.webkit.org/changeset/167109 [WebGL] need error checking after texture and buffer uploads in some cases
    - http://trac.webkit.org/changeset/166563 [WebGL] Enable MSAA support for WebGL Canvas
    - http://trac.webkit.org/changeset/164607 [WebGL] Disabled WebGL on WinCairo. WebGL has not worked on WinCairo since [r163079](http://trac.webkit.org/changeset/163079)
    - http://trac.webkit.org/changeset/164468 [WebGL] Remove unused chromium stuff in Extensions3D
    - http://trac.webkit.org/changeset/163646 [WebGL] doesn't update with remotely hosted layers
    - http://trac.webkit.org/changeset/163181 [WebGL] Guard GLContextEGL::platformContext() with USE(3D_GRAPHICS)
    - http://trac.webkit.org/changeset/163127 [WebGL] WebGL load policy should be queried for the top level document.
    - http://trac.webkit.org/changeset/162565 [WebGL] Implement ANGLE_instanced_arrays
    - http://trac.webkit.org/changeset/162085 [WebGL] Validation function for compressed formats incorrect
    - http://trac.webkit.org/changeset/162031 [WebGL] WebGLRenderingContext::validateCompressedTexDimensions improperly calculates values
    - http://trac.webkit.org/changeset/162000 [WebGL] Add support for handling WebGL load policies.
    - http://trac.webkit.org/changeset/161907 [WebGL] Invalid range checking in WebGLRenderingContext::validateTexFuncLevel
    - http://trac.webkit.org/changeset/161789 [WebGL] Revise typed array implementations to match ECMAScript and WebGL Specification
    - http://trac.webkit.org/changeset/161702 [WebGL] Revise typed array implementations to match ECMAScript and WebGL Specification
    - http://trac.webkit.org/changeset/161693 [WebGL] iOS doesn't have `<OpenGL/gl.h>` fix iOS build.
    - http://trac.webkit.org/changeset/161688 [WebGL] Implement OES texture half float linear
    - http://trac.webkit.org/changeset/161684 [WebGL] Correct uniform input validation for texture sampler uniform
    - http://trac.webkit.org/changeset/161274 [WebGL] Revise WebGL DataView test to match ECMAScript Draft Specification
    - http://trac.webkit.org/changeset/160567 [WebGL] Check for global variable precision mismatch between vertex and fragment shaders.
    - http://trac.webkit.org/changeset/160119 [WebGL] Support for texImage2D of type HALF_FLOAT_OES
    - http://trac.webkit.org/changeset/160030 [WebGL] Implement OES texture float linear
    - http://trac.webkit.org/changeset/157843 [WebGL] Implement a software rendering option on Mac
    - http://trac.webkit.org/changeset/157647 [WebGL] Unable to upload <img src="foo.svg"> as WebGL texture
    - http://trac.webkit.org/changeset/157138 [WebGL] Support unprefixed WebGL context creation
    - http://trac.webkit.org/changeset/156352 [WebGL] Implement symbol name hashing for WebGL shaders
    - http://trac.webkit.org/changeset/155409 [WebGL] Allow multithreaded OpenGL contexts
    - http://trac.webkit.org/changeset/155379 [WebGL] Enable WebGL for OS X nightlies
    - http://trac.webkit.org/changeset/155189 [WebGL] WebGL rendering is slow.
    - http://trac.webkit.org/changeset/154793 [WebGL] CoreGraphics can provide greyscale image data
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152531 [WebGL] REGRESSION(r151957): WebGL textures do not show
    - http://trac.webkit.org/changeset/151226 [WebGL] Support using GLContext from multiple threads
    - http://trac.webkit.org/changeset/146820 [WebGL] WEBGL_compressed_texture_pvrtc needs implementation
    - http://trac.webkit.org/changeset/146795 [WebGL] Enabled canvas.getContext("webgl") on Desktop Chrome
    - http://trac.webkit.org/changeset/144535 [WebGL] Support for texImage2D of type HALF_FLOAT_OES with ArrayBufferView.

### HTML
- WebKit 538.38
    - http://trac.webkit.org/changeset/168428 [HTML] Default argument to HTMLTableElement.insertRow() should be -1
    - http://trac.webkit.org/changeset/168390 [HTML] Default argument to HTMLTableRowElement.insertCell() should be -1
    - http://trac.webkit.org/changeset/168365 [HTML] Default argument to HTMLTableSectionElement.insertRow() should be -1
    - http://trac.webkit.org/changeset/168180 [HTML][iOS][WK2] File Upload Support. `<input type="file">`
    - http://trac.webkit.org/changeset/167569 [HTML] Crashes in HTMLFormElement::submit.
    - http://trac.webkit.org/changeset/163427 [HTML] Remove `<iframe seamless>` support.
    - http://trac.webkit.org/changeset/162260 [HTML] Remove ENABLE_THREADED_HTML_PARSER defines everywhere
        - http://trac.webkit.org/changeset/162253 Remove HTMLParserThread
        - http://trac.webkit.org/changeset/162251 Remove files only used by the threaded HTML parser
    - http://trac.webkit.org/changeset/160072 [HTML] bgColor, setBgColor, alinkColor, setAlinkColor, and etc... on HTMLBodyElement are useless
    - http://trac.webkit.org/changeset/159610 [HTML] Hoist `<template>` to head when found between `</head>` and `<body>` for consistency with `<script>`
    - http://trac.webkit.org/changeset/159550 [HTML] Enable HTMLTemplateElement on Mac port
    - http://trac.webkit.org/changeset/156381 [HTML] Remove `<content>`
    - http://trac.webkit.org/changeset/154308 [HTML] `input[type=range]`: Fix a crash by changing input type in 'input' event handler
    - http://trac.webkit.org/changeset/153647 [HTML] `<input type="search">` doesn't correctly handle the "size" attribute
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150102 [HTML] REGRESSION(r147548): Broken comboboxes
    - http://trac.webkit.org/changeset/149151 [HTML] Ignore invalid regular expressions for `input[pattern]`.
    - http://trac.webkit.org/changeset/145772 [HTML] `<template>` EOF should unwind the stack of template insertion modes iteratively

### Render
- WebKit 538.38
    - http://trac.webkit.org/changeset/169300 [Render] [iOS][WK2] The page scale factor randomly resets to initial scale when editing
    - http://trac.webkit.org/changeset/168830 [Render] GIF animations don't restart after scrolling on iOS WebKit1
    - http://trac.webkit.org/changeset/168424 [Render] REGRESSION: Animated GIF inside compositing layer never resumes animation when scrolled back into view
    - http://trac.webkit.org/changeset/167694 [Render] Do not paint border image when the border rect is empty.
    - http://trac.webkit.org/changeset/167598 [Render] REGRESSION ([r160908](http://trac.webkit.org/changeset/160908)): Safari doesn't draw rotated images properly first time
    - http://trac.webkit.org/changeset/167498 [Render] Worse animation performance on pages with 3D transforms
    - http://trac.webkit.org/changeset/167266 [Render] Run filter animations in the UI process with UI-side compositing
    - http://trac.webkit.org/changeset/165918 [Render] REGRESSION(r156316): Scrollbar on a large document is broken
    - http://trac.webkit.org/changeset/165740 [Render] Safari should not render a cell if the `<td>` is empty
    - http://trac.webkit.org/changeset/157056 [Render] Animated images are not restarted when page visibility changes
    - http://trac.webkit.org/changeset/153701 [Render] Background doesn't fully repaint when body has margins.
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151772 [Render] `background-color` and `text-decoration` are not preserved when merging paragraphs
    - http://trac.webkit.org/changeset/151624 [Render] Fixed backgrounds in composited layers not repainted on scrolling
    - http://trac.webkit.org/changeset/151623 [Render] Painting of fixed background images is wrong in composited layers
    - http://trac.webkit.org/changeset/151327 [Render] REGRESSION: Lines jump up and down while typing Chinese or Japanese
    - http://trac.webkit.org/changeset/149918 [Render] REGRESSION (r14568http://trac.webkit.org/changeset/1615910): No box shadow rendered on element with positioned child that obscures it

### CSS
- WebKit 538.38
    - http://trac.webkit.org/changeset/169474 [CSS][Mac] Support `-apple-system-font` on OS X. Guard on both family names: `-apple-system-font` and `-webkit-system-font`
    - http://trac.webkit.org/changeset/169430 [CSS][iOS][WK2] Improve behavior of position:fixed inside accelerated overflow-scroll
    - http://trac.webkit.org/changeset/169408 [CSS][iOS][WK2] Prepare for position:sticky support inside accelerated overflow-scroll with WK2
    - http://trac.webkit.org/changeset/169407 [CSS] vw/vh units used as font/line-height values don't scale with the viewport
    - http://trac.webkit.org/changeset/169223 [CSS][iOS] Enable `-apple-system-` styled elements to respond to system font size changes.
    - http://trac.webkit.org/changeset/169024 [CSS] Input `::selection` pseudo class does not work leading to hidden selection
    - http://trac.webkit.org/changeset/168440 [CSS][iOS] Acclerated `-webkit-overflow-scrolling` broken in WK1
    - http://trac.webkit.org/changeset/168190 [CSS][iOS][WK2] Don't create backing store for `-webkit-overflow-scrolling:touch` that can't scroll
    - http://trac.webkit.org/changeset/168119 [CSS][Render] Don't always make backing store for `-webkit-backface-visibility:hidden`
    - http://trac.webkit.org/changeset/167749 [CSS][iOS][WK2] Missing content inside long `-webkit-overflow-scrolling:touch`
    - http://trac.webkit.org/changeset/167740 [CSS][iOS][WK2] Make `-webkit-overflow-scrolling:touch` work
    - http://trac.webkit.org/changeset/166967 [CSS][SVG] Fix CSS transform handling when zoomed
    - http://trac.webkit.org/changeset/166883 [CSS] Split CSS Selectors pseudo class and pseudo elements
    - http://trac.webkit.org/changeset/166860 [CSS][calc] Rework CSS calc logic, fixing some reference count mistakes in Length
    - http://trac.webkit.org/changeset/164629 [CSS] Switch from prefixed CSS gradient to unprefixed. `-webkit-linear-gradient` → `linear-gradient`
    - http://trac.webkit.org/changeset/164526 [CSS] Inner text element should not use `-webkit-user-modify`
    - http://trac.webkit.org/changeset/164501 [CSS] Disallow the use of `-webkit-user-modify` on shadow pseudo elements
    - http://trac.webkit.org/changeset/164120 [CSS][iOS][WK2] Cannot scroll to the bottom of the page when the keyboard is on the screen
    - http://trac.webkit.org/changeset/164115 [CSS] Implement `text-decoration-skip:auto`
    - http://trac.webkit.org/changeset/164061 [CSS] css3-text Support `-webkit-text-decoration-skip:` objects
    - http://trac.webkit.org/changeset/163919 [CSS][iOS][WK2] Support WebSelections in WK2 on iOS.
    - http://trac.webkit.org/changeset/163916 [CSS] Convert `position:fixed` property to `position:absolute` upon copy
    - http://trac.webkit.org/changeset/163840 [CSS] Update `-webkit-aspect-ratio` property to have constraining keywords. `-webkit-aspect-ratio`
    - http://trac.webkit.org/changeset/163764 [CSS] `-webkit-clip-path` should support fill, stroke, view-box keywords
    - http://trac.webkit.org/changeset/163560 [CSS] Remove `display:run-in` support.
    - http://trac.webkit.org/changeset/163359 [CSS] Remove the CSS `@host` rule.
    - http://trac.webkit.org/changeset/163263 [CSS] Remove StyleScopeResolver
    - http://trac.webkit.org/changeset/163165 [CSS] Fix table sizing when `max-width` is used.
    - http://trac.webkit.org/changeset/163157 [CSS][iOS][WK2] Some fixed position elements disappear in WK2 on iOS
    - http://trac.webkit.org/changeset/162644 [CSS] Remove CSS Custom Filters code and tests
    - http://trac.webkit.org/changeset/162582 [CSS][iOS][WK2] Support WebSelections in WK2 on iOS. `::selection`
    - http://trac.webkit.org/changeset/162213 [CSS] Add rendering support for `-webkit-text-align-last`
    - http://trac.webkit.org/changeset/162207 [CSS] Unprefix `text-emphasis` CSS properties
    - http://trac.webkit.org/changeset/162084 [CSS] Remove the CSS selector profiler.
    - http://trac.webkit.org/changeset/161696 [CSS] `word-spacing` property does not obey percentages
    - http://trac.webkit.org/changeset/161628 [CSS] Add support for blendmode to Core Animation layer. `-webkit-blend-mode: ...`
    - http://trac.webkit.org/changeset/159842 [CSS] Remove feature: CSS variables. The feature is unmaintained and it is getting in the way of refactoring. 
    - http://trac.webkit.org/changeset/159591 [CSS] Implement CSS `-webkit-alt` property (text alternative for generated content pseudo-elements `::before` and `::after`)
    - http://trac.webkit.org/changeset/159030 [CSS] Implement `white-space` property on simple line layout path. `white-space:pre-wrap`
    - http://trac.webkit.org/changeset/158389 [CSS] Move CSS3 text decoration implementation behind ENABLE(CSS3_TEXT_DECORATION)
    - http://trac.webkit.org/changeset/156391 [CSS][Masking] Implement luminance masking
    - http://trac.webkit.org/changeset/155546 [CSS] REGRESSION (143483): `overflow:hidden` doesn't quash big repaints from `text-indent: -9999px`
    - http://trac.webkit.org/changeset/155240 [CSS][Filter][CSS Animation] Interpolate between CSS `filter()` and cached images
    - http://trac.webkit.org/changeset/155179 [CSS][Filter][CSS Animation] Allow string as image reference on `filter()`
    - http://trac.webkit.org/changeset/154909 [CSS][CSS Animation] Animations should use double for key values, not floats (WebKit 537.67)
    - http://trac.webkit.org/changeset/154906 [CSS][Filter][CSS Animation] Image `filter()` function
    - http://trac.webkit.org/changeset/154875 [CSS][Masking] `-webkit-mask-repeat:` space does not work
    - http://trac.webkit.org/changeset/154858 [CSS] Implement `object-fit` CSS property
    - http://trac.webkit.org/changeset/154742 [CSS][Masking] Add `-webkit-mask-source-type` shorthand property.
    - http://trac.webkit.org/changeset/154711 [CSS] 100% cpu usage for `transition: opacity` animation
    - http://trac.webkit.org/changeset/154497 [CSS][HIDPI] Fix srcset's image candidate algorithm when DPR exceeds all candidates
    - http://trac.webkit.org/changeset/154430 [CSS][Filter] Setting `-webkit-filter:` in :active selector causes failure to redraw
    - http://trac.webkit.org/changeset/154375 [CSS][Canvas] Pass an image orientation data to CanvasRenderingContext2D#drawImage()
    - http://trac.webkit.org/changeset/154338 [CSS] Implement CSS3 `text-decoration` shorthand
    - http://trac.webkit.org/changeset/154174 [CSS][Masking] Add `-webkit-mask-source-type` property, with auto, alpha and luminance values
    - http://trac.webkit.org/changeset/154133 [CSS][Filter] `-webkit-filter()` Implement CSS Image filter() function
    - http://trac.webkit.org/changeset/154081 [CSS][Exclusions] Minimal support for using an image to define a shape
    - http://trac.webkit.org/changeset/153624 [CSS][HIDPI] Implement img element's srcset attribute
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152653 [CSS][SVG] Text with `text-overflow:ellipsis` and an SVG font do not render correctly
    - http://trac.webkit.org/changeset/152185 [CSS] `-webkit-line-break: after-white-space` sometimes truncates DOM on copy and paste
    - http://trac.webkit.org/changeset/151622 [CSS] `-webkit-backface-visibility` on a parent element stops `background-position` from updating
    - http://trac.webkit.org/changeset/151565 [CSS] Updating the `-webkit-background-blend-mode` property dynamically does not trigger a redraw of the element.
    - http://trac.webkit.org/changeset/151549 [CSS] Setting `overflow:hidden` on position:absolute does not repaint hidden content
    - http://trac.webkit.org/changeset/151510 [CSS] Skipping `{}`, `()` and `[]` blocks while error recovering in CSS
    - http://trac.webkit.org/changeset/151110 [CSS][Filter] REGRESSION (r143070): Overflow:scroll content does not get clipped properly when the parent box has CSS3 filter on.
    - http://trac.webkit.org/changeset/150941 [CSS] ` -webkit-text-underline-position` should not be inherited
    - http://trac.webkit.org/changeset/150862 [CSS][CSS Animation] Animations do not restart after exiting page cache
    - http://trac.webkit.org/changeset/150776 [CSS][var] `-webkit-var` prefix is case-sensitive
    - http://trac.webkit.org/changeset/150775 [CSS] `drop-shadow` filter with `overflow:hidden` child misbehaves.
    - http://trac.webkit.org/changeset/150631 [CSS] REGRESSION (r150399): Scrollbar missing for all overflow scroll
    - http://trac.webkit.org/changeset/150387 [CSS][Exclusions] Add CSS parsing support for image URI `shape-inside` and `shape-outside` values
    - http://trac.webkit.org/changeset/150239 [CSS][Transition] Regression: Event#stopPropagation() does not halt bubbling for webkitTransitionEnd
    - http://trac.webkit.org/changeset/150207 [CSS][var] CSS Variables are case-sensitive
    - http://trac.webkit.org/changeset/150136 [CSS] text-decoration-line now accepts "blink" as valid value
    - http://trac.webkit.org/changeset/150070 [CSS] Remove `::-webkit-distributed()`
    - http://trac.webkit.org/changeset/150039 [CSS][Flex] Regressions in flexbox layout caused by the flexing optimizations.
    - http://trac.webkit.org/changeset/149740 [CSS][var] Allow blank spaces before colon (:) on CSS variable definition
    - http://trac.webkit.org/changeset/149576 [CSS][CSS Animation] Animations and Transitions should not start when globally suspended
    - http://trac.webkit.org/changeset/149288 [CSS][CSS Animation] Animate clip `rect()` between different Length types
    - http://trac.webkit.org/changeset/149106 [CSS][CSS Animation] CSS parser: Add error recovery while parsing `@-webkit-keyframes` key values.
    - http://trac.webkit.org/changeset/148658 [CSS] Rendering `-webkit-hanging` value for `text-indent` from css3-text
    - http://trac.webkit.org/changeset/148582 [CSS][Exclusions] polygon `shape-inside` layout fails
    - http://trac.webkit.org/changeset/148414 [CSS] Parsing `-webkit-hanging` value for `text-indent` from css3-text
    - http://trac.webkit.org/changeset/148208 [CSS] Use CSS4 `image-rendering` to determing image scaling quality
    - http://trac.webkit.org/changeset/147513 [CSS] Rendering `-webkit-each-line` value for `text-indent` from css3-text
    - http://trac.webkit.org/changeset/147295 [CSS] Text representation of pseudo elements, `::-webkit-distributed`, is wrong in `CSSSelector::selectorText()`.
    - http://trac.webkit.org/changeset/147245 [CSS] `min-width`, `max-width` of `min-content`, `max-content` don't work correctly if width is specified
    - http://trac.webkit.org/changeset/146684 [CSS][Flex] REGRESSION (r146272): layout issues for flex boxes that have `-webkit-flex-wrap:` wrap
    - http://trac.webkit.org/changeset/146622 [CSS][Flex] REGRESSION: `-webkit-box-reflect` does not show on video elements
    - http://trac.webkit.org/changeset/146408 [CSS] Parsing `-webkit-each-line` value for `text-indent` from css3-text
    - http://trac.webkit.org/changeset/146104 [CSS] Add rendering support for `-webkit-text-underline-position`
    - http://trac.webkit.org/changeset/145785 [CSS] Add support for `text-decoration-color`
    - http://trac.webkit.org/changeset/143419 [CSS] 'round' not implemented in `border-image-repeat`
    - http://trac.webkit.org/changeset/142904 [CSS] Support the `ch` unit from css3-values
    - http://trac.webkit.org/changeset/142739 [CSS] Implement css-conditional's CSS.supports(), `@supports`

### CSS JIT
- WebKit 538.38
    - http://trac.webkit.org/changeset/169506 [CSS JIT] move two utility functions out of the properties-matcher section
    - http://trac.webkit.org/changeset/169480 [CSS JIT] Enable css jit by default on arm64.
    - http://trac.webkit.org/changeset/169479 [CSS JIT] Prepare css jit for arm64 and other architectures.
    - http://trac.webkit.org/changeset/169298 [CSS JIT] Apply backtracking optimization to adjacent backtracking
    - http://trac.webkit.org/changeset/169297 [CSS JIT] Make CSS JIT run on ARM64.
    - http://trac.webkit.org/changeset/168606 [CSS JIT] reduce cost of computing backtracking height
    - http://trac.webkit.org/changeset/168236 [CSS JIT] optimize direct / indirect adjacent's traversal backtracking
    - http://trac.webkit.org/changeset/167920 [CSS JIT] backtracking with current / parent element for child
    - http://trac.webkit.org/changeset/167557 [CSS JIT] Make the CSS JIT compile for ARM64
    - http://trac.webkit.org/changeset/167218 [CSS JIT] compile the `:nth-child()` pseudo class
    - http://trac.webkit.org/changeset/166862 [CSS JIT] add support for `:last-child` and `:only-child`
    - http://trac.webkit.org/changeset/166537 [CSS JIT] compile the `:first-child` pseudo class

### Multicolumn
- WebKit 538.38
    - http://trac.webkit.org/changeset/168380 [CSS][Multicolumn] Begin Removal of Old Multi-Column Code.
    - http://trac.webkit.org/changeset/168046 [CSS][Multicolumn] Enable new multi-column mode
    - http://trac.webkit.org/changeset/168024 [CSS][Multicolumn] Region offset not factored in when mapping to local coords
    - http://trac.webkit.org/changeset/167965 [CSS][Multicolumn] Implement support for compositing
    - http://trac.webkit.org/changeset/167910 [CSS][Multicolumn] event.offsetX/offsetY don't work correctly
    - http://trac.webkit.org/changeset/167808 [CSS][Multicolumn] Add support for offsetLeft and offsetTop.
    - http://trac.webkit.org/changeset/167335 [CSS][Multicolumn] Add support for `column-span:all`
    - http://trac.webkit.org/changeset/164649 [CSS][Multicolumn] `-webkit-column-break-inside:avoid` doesn't work

### CSS Shapes
- WebKit 538.38
    - http://trac.webkit.org/changeset/167518 [CSS Shapes] Add parsing support for gradients
    - http://trac.webkit.org/changeset/167132 [CSS Shapes] inset args and radial args should serialize to the simplest form
    - http://trac.webkit.org/changeset/166790 [CSS Shapes] Simplify Polygon implementation
    - http://trac.webkit.org/changeset/161980 [CSS Shapes] Shape images are now `<image>` types, not just URIs
    - http://trac.webkit.org/changeset/158044 [CSS Shapes] CORS-enabled fetch for shape image values
    - http://trac.webkit.org/changeset/154152 [CSS Shapes] Add support for `-webkit-shape-outside:` image values
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152122 [CSS Shapes] New positioning model: basic support for rectangle shape-outside
    - http://trac.webkit.org/changeset/151517 [CSS Shapes] rectangle and inset-rectangle do not properly handle rx and ry
    - http://trac.webkit.org/changeset/150904 [CSS Shapes] Support parsing inset-rectangle shapes

### CSS Regions
- WebKit 538.38
    - http://trac.webkit.org/changeset/168288 [CSS Regions] Elements with overflow:auto are not painted inside regions when following a float
    - http://trac.webkit.org/changeset/167215 [CSS Regions] Hit testing doesn't work in video
    - http://trac.webkit.org/changeset/159337 [CSS Regions] Implement visual overflow for first & last regions
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151777 [CSS Regions] Add new regionOversetChange event
    - http://trac.webkit.org/changeset/151647 [CSS Regions] `::before` and `::after` pseudo-elements are not displayed for regions
    - http://trac.webkit.org/changeset/151570 [CSS Regions][CSS Shapes] Respect bottom positioned shapes and content adjustment inside shapes
    - http://trac.webkit.org/changeset/151555 [CSS Regions] `-webkit-background-clip: text` does not clip the background in regions
    - http://trac.webkit.org/changeset/151554 [CSS Regions] Regions auto-height and absolute positioning bug
    - http://trac.webkit.org/changeset/151309 [CSS Regions] `getBoundingClientRect` wrong for inline content nodes
    - http://trac.webkit.org/changeset/150881 [CSS Regions] Content that has overflow: scroll cannot be scrolled by dragging the scroll thumbs with the mouse
    - http://trac.webkit.org/changeset/150868 [CSS Regions] Mouse over an element does not trigger :hover state for parent when the element is flowed in a region
    - http://trac.webkit.org/changeset/150383 [CSS Regions] Fix offsetLeft / offsetTop for elements inside named flow
    - http://trac.webkit.org/changeset/150375 [CSS Regions][CSS Exclusions] `shape-inside` on regions should respect positioned shapes and overflow
    - http://trac.webkit.org/changeset/149168 [CSS Regions] Hit testing is broken for absolutely positioned regions that have overflow: hidden

### CSS Blending
- WebKit 538.38
    - http://trac.webkit.org/changeset/168314 [CSS Blending] Webkit-blend-mode fails for accelerated parent with overflow:hidden
    - http://trac.webkit.org/changeset/168167 [CSS Blending] Remove support for non-separable blend modes from background-blend-mode
    - http://trac.webkit.org/changeset/167796 [CSS Blending] Incomplete body painting when using blend modes.
    - http://trac.webkit.org/changeset/167448 [CSS Blending] Remove the -webkit- prefix for `mix-blend-mode` and isolation CSS properties
    - http://trac.webkit.org/changeset/164795 [CSS Blending] Parse and implement the `-webkit-isolation` CSS property.
    - http://trac.webkit.org/changeset/164480 [CSS Blending] Refactor `-webkit-blend-mode` to `-webkit-mix-blend-mode`
    - http://trac.webkit.org/changeset/163955 [CSS Blending] Implement the software path of `-webkit-blend-mode` with Core Graphics.
    - http://trac.webkit.org/changeset/163633 [CSS Blending] Unprefix the `-webkit-background-blend-mode` property
    - http://trac.webkit.org/changeset/161965 [CSS Blending] Background layer with `-webkit-cross-fade` doesn't blend when having `-webkit-background-blending` applied.
    - http://trac.webkit.org/changeset/153702 [CSS Blending] Specifying background-image and `background-color` with opaque image doesn't trigger blending. The fix consists of adding a check whether blend mode is set in hasOpaqueImage.
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151566 [CSS Blending][SVG] Enable CSS Background blending for layers with SVGs.
    - http://trac.webkit.org/changeset/151547 [CSS Blending] Gradients don't blend with any of the layers behind.

### CSS Grid Layout
- WebKit 538.38
    - http://trac.webkit.org/changeset/169349 [CSS Grid Layout] Implementation of the "grid" shorthand.
    - http://trac.webkit.org/changeset/168108 [CSS Grid Layout] Clamping the number of repetitions in repeat()
    - http://trac.webkit.org/changeset/167993 [CSS Grid Layout] Enable runtime feature by default
    - http://trac.webkit.org/changeset/167799 [CSS Grid Layout] Implementation of the grid-template shorthand.
    - http://trac.webkit.org/changeset/163888 [CSS Grid Layout][calc] Support calc() breadth size type
    - http://trac.webkit.org/changeset/163547 [CSS Grid Layout] getComputedStyle() is wrong for `grid-definition-{columns|rows}`
    - http://trac.webkit.org/changeset/159808 [CSS Grid Layout] Support `grid-definition-{rows|columns}` repeat() syntax
    - http://trac.webkit.org/changeset/158744 [CSS Grid Layout] Add support for named grid areas
    - http://trac.webkit.org/changeset/157393 [CSS Grid Layout] Implement support for `<flex>`
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152479 [CSS Grid Layout] Rename `grid-{rows|columns}` to `grid-definition-{rows|columns}`
    - http://trac.webkit.org/changeset/146274 [CSS Grid Layout] Add parsing for `grid-auto-{row|column}`

### CSS Custom filter/Shaders
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151784 [CSS Shaders] Add WebCore files for CSS Shaders to CMakeLists.txt
    - http://trac.webkit.org/changeset/151513 [CSS Shaders] Animations and transitions should use validated custom programs
    - http://trac.webkit.org/changeset/149153 [CSS Shaders] Remove the meshType from the CustomFilterOperation
    - http://trac.webkit.org/changeset/148802 [CSS Custom filter] Parse color value for custom() function parameters
    - http://trac.webkit.org/changeset/148581 [CSS Shaders] Add a test with a vertex, fragment shader pair that compiles but don't link

### Subpixel rendering
- WebKit 538.38
    - http://trac.webkit.org/changeset/169515 [Subpixel rendering] Selection gap produces a pixel line overlap on inline boxes.
    - http://trac.webkit.org/changeset/169257 [Subpixel rendering] Make webkit-box-shadow painting subpixel aware.
    - http://trac.webkit.org/changeset/167129 [Subpixel rendering][WK1] Trail of cruft in redraw during animations.
    - http://trac.webkit.org/changeset/163171 [Subpixel rendering] Change RenderBoxModelObject's border functions' signature to support subpixel border painting.
    - http://trac.webkit.org/changeset/163159 [Subpixel rendering] Change drawRect()/drawLine() signature to support subpixel rendering.
    - http://trac.webkit.org/changeset/163156 [Subpixel rendering] Make RoundedRect layout unit aware.
    - http://trac.webkit.org/changeset/162742 [Subpixel rendering] layout Default style of input type=checkbox/radio (0.5ex) adds 1px extra margin on both left and right.
    - http://trac.webkit.org/changeset/162732 [Subpixel rendering] Make PaintInfo layout unit aware.

### Web Replay
- WebKit 538.38
    - http://trac.webkit.org/changeset/167261 [Web Replay] memoize fallback time values for document.lastModified
    - http://trac.webkit.org/changeset/167174 [Web Replay] code generator should consider enclosing class when computing duplicate type names
    - http://trac.webkit.org/changeset/167173 [Web Replay] consolidate decoding macros used in SerializationMethods
    - http://trac.webkit.org/changeset/167157 [Web Replay] memoize nondeterministic attributes of the Navigator interface
    - http://trac.webkit.org/changeset/167140 [Web Replay] CodeGeneratorJS should guard includes of replay-related headers
    - http://trac.webkit.org/changeset/167085 [Web Replay] memoize plugin data for navigator.mimeTypes and navigator.plugins
    - http://trac.webkit.org/changeset/166984 [Web Replay] memoize nondeterministic attributes of the Screen interface
    - http://trac.webkit.org/changeset/166880 [Web Replay] detect possible replay divergence from unexpected DOM event dispatches
    - http://trac.webkit.org/changeset/166856 [Web Replay] add methods to encode a frame's index based on its FrameTree position
    - http://trac.webkit.org/changeset/166851 [Web Replay] Enable WEB_REPLAY for PLATFORM(MAC)
    - http://trac.webkit.org/changeset/166811 [Web Replay] capture and replay wheel events and scroll commands
    - http://trac.webkit.org/changeset/166434 [Web Replay] add page-level setting to bypass the MemoryCache
    - http://trac.webkit.org/changeset/166006 [Web Replay] capture and replay mouse events
    - http://trac.webkit.org/changeset/164986 [Web Replay] upstream input storage, capture/replay machinery, and inspector domain


### DOM
- WebKit 538.38
    - http://trac.webkit.org/changeset/167818 [DOM] Crash applying editing commands from iframe onload event
    - http://trac.webkit.org/changeset/162062 [DOM] DocumentFragment should be constructable.
    - http://trac.webkit.org/changeset/158186 [DOM] Text selected with http://trac.webkit.org/changeset/161591 double-click gets unselected after DOM modification
    - http://trac.webkit.org/changeset/156692 [DOM] Remove support for DOMFileSystem
    - http://trac.webkit.org/changeset/154012 [DOM] NodeList.item() does not behave according to specification
    - http://trac.webkit.org/changeset/153955 [DOM] Define DOM_KEY_LOCATION_* constants on KeyboardEvent
    - http://trac.webkit.org/changeset/153905 [DOM] Add support for KeyboardEvent.location attribute
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151312 [DOM] Frame flattening: crash when child iframe is removed during beforeload.
    - http://trac.webkit.org/changeset/151100 [DOM] `<select>` element's text is clipped when a height is specified along with CSS line-height.
    - http://trac.webkit.org/changeset/151009 [DOM] selectionStart/selectionEnd return "obsolete" values when requested during "input" event
    - http://trac.webkit.org/changeset/150863 [DOM] REGRESSION (r150169): Images from file: URLs display after a delay even though they were preloaded by JavaScript
    - http://trac.webkit.org/changeset/148898 [DOM] Range.getClientRects() should not include rects for partially selected elements
    - http://trac.webkit.org/changeset/148614 [DOM] getAttribute does not behave correctly for mixed-case attributes on HTML elements
    - http://trac.webkit.org/changeset/148597 [DOM] execCommand("RemoveFormat") might remove format after the selection
    - http://trac.webkit.org/changeset/143386 [DOM] Support both MutationObserver and WebKitMutationObserver
    - http://trac.webkit.org/changeset/142701 [DOM][iOS] Enable PAGE_VISIBILITY_API

### DOM Event
- WebKit 538.38
    - http://trac.webkit.org/changeset/169466 [DOM Event][iOS] Need to notify the keyboard about every KeyDown event.
    - http://trac.webkit.org/changeset/168038 [DOM Event][iOS][WK2] Fix Page Visibility on iOS
    - http://trac.webkit.org/changeset/167867 [DOM EVent][Touch] TouchEvent is not handled after releasing any point among touched points.
    - http://trac.webkit.org/changeset/167805 [DOM Event][Touch][iOS] Web process is crashed during dispatching touchEvent created by JS.
    - http://trac.webkit.org/changeset/167698 [DOM Event][Touch][iOS][WK2] Split iOS touch event dispatch for the regular touch event dispatch
    - http://trac.webkit.org/changeset/165089 [DOM Event][iOS][WK2] WKScrollView should be able to cancel touches in content view
    - http://trac.webkit.org/changeset/164871 [DOM Event] MouseEvent.offsetX/Y should just return 0,0 for simulated clicks.
    - http://trac.webkit.org/changeset/164495 [DOM Event] 'mouseenter' mouse compat event not fired when listeners for touch events
    - http://trac.webkit.org/changeset/163558 [DOM Event] Wheel events don't latch to inner scrollable elements
    - http://trac.webkit.org/changeset/162755 [DOM Event] Improve latching behavior for wheel events
    - http://trac.webkit.org/changeset/154673 [DOM Event] Implement DOM3 wheel event
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151815 [DOM Event] Enable DOM4 Events Constructor
    - http://trac.webkit.org/changeset/150861 [DOM Event] Drag to move DOM nodes does not work
    - http://trac.webkit.org/changeset/150695 [DOM Event] Unprefix Page Visibility API
    - http://trac.webkit.org/changeset/149173 [DOM Event] Mouseenter and mouseleave events not supported
    - http://trac.webkit.org/changeset/148088 [DOM Event] Add support for Page Visibility
    - http://trac.webkit.org/changeset/143560 [DOM Event] Mouseup event does not fire on Scroll Bar

### Shadow DOM
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150430 [Shadow DOM] Simplify Shadow DOM distribution code
    - http://trac.webkit.org/changeset/150192 [Shadow DOM] Disable the shadow DOM
    - http://trac.webkit.org/changeset/149786 [Shadow DOM] Disable SHADOW DOM feature in FeatureList.pm
    - http://trac.webkit.org/changeset/149596 [Shadow DOM] Shadow DOM should be disabled at compile time
    - http://trac.webkit.org/changeset/142855 [Shadow DOM] Implements a '::distributed()' pseudo element.

### SVG
- WebKit 538.38
    - http://trac.webkit.org/changeset/169522 [SVG] getBBox() returns (0,0) when width or height is zero.
    - http://trac.webkit.org/changeset/169368 [SVG] Remove special case for transparent SVG root layers
    - http://trac.webkit.org/changeset/169118 [SVG] Only set title on SVG documents
    - http://trac.webkit.org/changeset/168915 [SVG] element may reference arbitrary DOM element before running its insertion logic
    - http://trac.webkit.org/changeset/168674 [SVG] root element accepts background color but fails to repaint it
    - http://trac.webkit.org/changeset/168651 [SVG] `<svg>` with opacity and compositing double-applies its opacity
    - http://trac.webkit.org/changeset/168645 [SVG] outline property is broken and inefficient
    - http://trac.webkit.org/changeset/168358 [SVG][SVG2] Share "on"- event attributes with HTMLElement
    - http://trac.webkit.org/changeset/168350 [SVG] Adapt inline SVG sizing behavior to Firefox and Blink
    - http://trac.webkit.org/changeset/168313 [SVG][SVG2] tabindex support in SVG2
    - http://trac.webkit.org/changeset/164294 [SVG][CSS Blending] Add -webkit-blend-mode support for SVG.
    - http://trac.webkit.org/changeset/163453 [SVG] SVG preserveAspectRatio=none is not honored.
    - http://trac.webkit.org/changeset/163440 [SVG] Remove ENABLE(SVG) guards
    - http://trac.webkit.org/changeset/163286 [SVG] Fix context save/restore mistake spotted in SVGInlineTextBox::paintTextWithShadows
    - http://trac.webkit.org/changeset/162438 [SVG] Fix SVG animations which set rx or ry attributes
    - http://trac.webkit.org/changeset/161964 [SVG] Background-blend-mode doesn't work for an element with an SVG image as background and border-style or padding set.
    - http://trac.webkit.org/changeset/159559 [SVG] Cannot animate "points" attribute for <svg:polygon>
    - http://trac.webkit.org/changeset/156393 [SVG] Support kerning with SVG web fonts
    - http://trac.webkit.org/changeset/155178 [SVG] Support SVG filters on -webkit-filter() function
    - http://trac.webkit.org/changeset/154896 [SVG] SVG error parsing empty path
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152167 [SVG] Introduce SVGGraphicsElement IDL interface
    - http://trac.webkit.org/changeset/152105 [SVG][IOS] crash while navigating with SVG
    - http://trac.webkit.org/changeset/152020 [SVG] Speed up SVG sprites by only painting the source rect in SVGImage::draw
    - http://trac.webkit.org/changeset/151525 [SVG] Fix crashes due to failed ImageBuffer allocation. `SVGImage::drawPatternForContainer()`
    - http://trac.webkit.org/changeset/151265 [SVG] SVG objects are misplaced when SVG root has CSS transform.
    - http://trac.webkit.org/changeset/146515 [SVG] SVG text path referencing parent text infinite loops

### Font
- WebKit 538.38
    - http://trac.webkit.org/changeset/167046 [Font] Remove "System Font" from whitelisted DRT fonts and char width calculations
    - http://trac.webkit.org/changeset/165455 [Font] Add "System Font" to the list of whitelisted DRT fonts
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150897 Share FontGlyphs
    - http://trac.webkit.org/changeset/149698 Support -webkit-system-font on OS X.
    - http://trac.webkit.org/changeset/149102 SVG: Fix viewBox animations on shapes with non-scaling-stroke.

### WebAnimation
- WebKit 538.38
    - http://trac.webkit.org/changeset/166535 [WebAnimation] Remove WEB_ANIMATIONS. (Remove this feature flag until we plan to implement).
    - http://trac.webkit.org/changeset/157479 [WebAnimation] Add ENABLE_WEB_ANIMATIONS flag

### Battery
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/149600 [Battery] Make the WebBatteryManagerProxy a supplement to the WebContext
    - http://trac.webkit.org/changeset/149063 [Battery] API won't return updated battery status until client calls didChangeBatteryStatus

### Vibration
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152070 [Vibration] cannot be canceled during pattern vibration.
    - http://trac.webkit.org/changeset/151727 [Vibration] can be canceled even if page visibility status is hidden

### WebView
- WebKit 538.38
    - http://trac.webkit.org/changeset/164618 Add WebViewGroup
    - http://trac.webkit.org/changeset/163404 Add back/forward related methods to WKWebView
    - http://trac.webkit.org/changeset/162087 Crash when multiple WebView instances have different PrivateBrowsing settings
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/149207 Layer-backed WebViews don't repaint content outside the visible area

### Web Notification
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/147979 [WebNotification][Chromium] Remove HTML Notification.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/notifications/NotificationCenter.idl
            - createNotification
            - checkPermission
            - requestPermission

### UI
- WebKit 538.38
    - iOS 8 β1 ではアドレスバーにIPアドレスを直接入力可能になりました
        - iOS 6 では正しく機能していたのですが、iOS 7 では http://192.168.1.1 の形で入力しないとアクセスできませんでした
    - http://trac.webkit.org/changeset/169245 [iOS][WK2] Add support for minimal-ui viewports
    - http://trac.webkit.org/changeset/167916 [UI][iOS][WK2] Restore the scroll position and scale from the HistoryItem (mostly)
    - http://trac.webkit.org/changeset/167517 [UI] REGRESSION ([r155700](http://trac.webkit.org/changeset/155700)): Pasting an image into content-editable regions is broken.
    - http://trac.webkit.org/changeset/166432 [UI][Mac] Enable async text input implementation
    - http://trac.webkit.org/changeset/166333 [UI] Hook up -webkit-overflow-scrolling:touch for iOS WK2
    - http://trac.webkit.org/changeset/165554 [UI][iOS][WK2] Crash on iPad when displaying a select element with options.
    - http://trac.webkit.org/changeset/165352 [UI][iOS][Wk2] Can't scroll after going back to page in page cache
    - http://trac.webkit.org/changeset/165116 [UI][iOS][WK2] support multi-select and select with groups for iPhone.
    - http://trac.webkit.org/changeset/165022 [UI][iOS][WK2] Text fields don't zoom in when focused
    - http://trac.webkit.org/changeset/163666 [UI][iOS][WK2] View Gestures (Swipe): Support for iOS
    - http://trac.webkit.org/changeset/161610 [UI][iOS] Enable async scrolling for iOS
    - http://trac.webkit.org/changeset/156546 [UI][Mac] Implement the media controls in JavaScript.
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/156257 [UI] iframe and scrollbar with "overflow:auto" should support autoscroll with mousedrag
    - http://trac.webkit.org/changeset/152335 [UI] Don't set z-index: 0 on lots of elements with -webkit-overflow-scrolling: touch
    - http://trac.webkit.org/changeset/152198 [UI] An element with -webkit-user-select: all should be selected on single click
    - http://trac.webkit.org/changeset/148508 [UI] REGRESSION(r148128): window.resizeTo doesn't work from Safari address bar.

### WebCrypto
- WebKit 538.38
    - http://trac.webkit.org/changeset/163025 [WebCrypto] Add a WebCrypto test to verify that BigInteger allows for leading zeroes
    - http://trac.webkit.org/changeset/160455 [WebCrypto] keys should support structured clone
    - http://trac.webkit.org/changeset/159966 [WebCrypto] Support WebCrypto AES-KW
    - http://trac.webkit.org/changeset/159944 [WebCrypto] Add support for WebCrypto RSA-OAEP
    - http://trac.webkit.org/changeset/159578 [WebCrypto] Use std::function callbacks in CryptoAlgorithm instead of JS promises
    - http://trac.webkit.org/changeset/159379 [WebCrypto] no longer uses sequences of ArrayBuffers
    - http://trac.webkit.org/changeset/159310 [WebCrypto] Implement raw format for WebCrypto key export
    - http://trac.webkit.org/changeset/159179 [WebCrypto] Disable WebCrypto on Mountain Lion
    - http://trac.webkit.org/changeset/159068 [WebCrypto] Support WebCrypto KeyPair interface
    - http://trac.webkit.org/changeset/158582 [WebCrypto] Implement generateKey for HMAC and AES-CBC
    - http://trac.webkit.org/changeset/158494 [WebCrypto] Implement remaining SHA variations for WebCrypto
    - http://trac.webkit.org/changeset/158427 [WebCrypto] Add a Mac WebCrypto implementation of HMAC importKey/sign/verify
    - http://trac.webkit.org/changeset/158396 [WebCrypto] Enable WebCrypto on Mac
    - http://trac.webkit.org/changeset/158387 [WebCrypto] Add SHA-1
    - http://trac.webkit.org/changeset/158485 [WebCrypto] Add WebCrypto AES-CBC

### Plugin
- WebKit 538.38
    - http://trac.webkit.org/changeset/168079 [Pligin][Video] Remove ENABLE_PLUGIN_PROXY_FOR_VIDEO
    - http://trac.webkit.org/changeset/167759 [Pligin][Flash][GTK] `wmode='transparent'` for flash plugin doesn't work

### Blink/Chromium/Android
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/167760 [Blink][Chromiun] Remove screenColorProfile(). Only chromium used screenColorProfile() since [r120789](http://trac.webkit.org/changeset/120789).
    - http://trac.webkit.org/changeset/149270 [Blink][Chromium] Remove Chromium code from Tools/BuildSlaveSupport
    - http://trac.webkit.org/changeset/147893 [Blink][Android] Remove the android code from WebCore
    - http://trac.webkit.org/changeset/146724 [Blink][Chromium] Implement Web Speech Synthesis for Chromium
    - http://trac.webkit.org/changeset/146639 [Blink][Chromium] Remove Android platform expectations from Chromium TestExpectations.
    - http://trac.webkit.org/changeset/143735 [Blink][Android] Add support for emulating legacy Android WebView 'setInitialScale' method

### Web Timing
- WebKit 538.38
    - http://trac.webkit.org/changeset/169082 [Web Timing] Collect web timing data on iOS.
    - http://trac.webkit.org/changeset/167377 [Web Timing] Add WEB_TIMING support

### Other

- WebKit 538.38
    - http://trac.webkit.org/changeset/169445 [GTK] Add HighDPI support for non-accelerated compositing contents
    - http://trac.webkit.org/changeset/169380 Remove BLOB guards
    - http://trac.webkit.org/changeset/168839 Remove CSS_STICKY_POSITION guards
    - http://trac.webkit.org/changeset/167872 [EFL] Remove indexedDB's dependency on leveldb and disable indexedDB
    - http://trac.webkit.org/changeset/167786 Rename "IMAGE_CONTROLS" feature to "SERVICE_CONTROLS"
    - http://trac.webkit.org/changeset/167632 [DataCue][Mac] implement WebKitDataCue
        ```js
        window.webkitDataCue
        ```

    - http://trac.webkit.org/changeset/167503 [iOS][WK2] Make window.scroll() and window.scrollBy() work
    - http://trac.webkit.org/changeset/167502 [bmalloc] Added an XSmall line size
    - http://trac.webkit.org/changeset/167488 Remove NETWORK_INFO support
    - http://trac.webkit.org/changeset/167480 origin spoofing possible (HTTP Origin, postMessage event.origin) due to inappropriate URL escape sequence decoding
    - http://trac.webkit.org/changeset/166950 [bmalloc] Added bmalloc to the WebKit workspace.
    - http://trac.webkit.org/changeset/166947 [bmalloc] Build bmalloc on iOS too
    - http://trac.webkit.org/changeset/166893 [bmalloc] Initial commit.
    - http://trac.webkit.org/changeset/166667 Let's benchmark malloc
    - http://trac.webkit.org/changeset/166385 [iOS][WK2] Share network process code between iOS and Mac
    - http://trac.webkit.org/changeset/166384 [iOS] Add support for AirPlay picker in WK2 for iOS.
    - http://trac.webkit.org/changeset/165998 [iOS] asynchronous media callbacks should happen on the web thread
    - http://trac.webkit.org/changeset/165014 [iOS][WK2] Support IOS Accessibility in WK2
    - http://trac.webkit.org/changeset/164807 speechSynthesis.speak of a zero length utterance kills future speech
    - http://trac.webkit.org/changeset/163701 Remove unused ENABLE(REPAINT_THROTTLING) flag.
    - http://trac.webkit.org/changeset/163602 [iOS][WK2] should use accelerated drawing by default, except in the simulator
        - Turn full-page accelerated drawing on for iOS, except the simulator which doesn't support it.
        - Turn canvas accelerated drawing on for all platforms except the iOS simulator, for the same reason.
        - The defaults remain the same for non-iOS platforms.
    - http://trac.webkit.org/changeset/163588 [iOS][WK2] can't access the GPU
    - http://trac.webkit.org/changeset/163483 Remove ENABLE(DIRECTORY_UPLOAD).
    - http://trac.webkit.org/changeset/163440 Remove ENABLE(SVG) guards
    - http://trac.webkit.org/changeset/163079 Remove the ACCELERATED_COMPOSITING flag
    - http://trac.webkit.org/changeset/162839 Remove repaint throttling. Nowadays we throttle layer flushes. This code is unnecessary.
    - http://trac.webkit.org/changeset/162837 Remove repaint throttling. Nowadays we throttle layer flushes. This code is unnecessary.
    - http://trac.webkit.org/changeset/161597 Remove blackberry from WebCore/platform
    - http://trac.webkit.org/changeset/161591 Remove the WebKit layer of the Blackberry port
    - http://trac.webkit.org/changeset/153928 Bootstrap canvas profiler
    - http://trac.webkit.org/changeset/152911 OSX: ePub: Unable to select text in vertical Japanese book
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152529 Workaround for x86 optimizer bug in MSVC 2012.
    - http://trac.webkit.org/changeset/152207 REGRESSION(151586): multipart/x-mixed-replace images are broken
    - http://trac.webkit.org/changeset/151858 GraphicsContext3DNEON.h cannot be found on Windows and does not need to be found.
    - http://trac.webkit.org/changeset/150840 Disable some feature flags.
        + Disabled flags:
            * ENABLE_CSS_COMPOSITING
            * ENABLE_CSS_EXCLUSIONS
            * ENABLE_CSS_SHADERS
            * ENABLE_IFRAME_SEAMLESS
            * ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED
            * ENABLE_SHARED_WORKERS
    - http://trac.webkit.org/changeset/148782 WWDC session videos don’t play at developer.apple.com
    - http://trac.webkit.org/changeset/148757 Remove the OpenVG backend
    - http://trac.webkit.org/changeset/148439 Schedule rendering at regular interval (60fps)
    - http://trac.webkit.org/changeset/147470 [Skia] Enable GPU-accelerated Skia path for FEComposite filter.
    - http://trac.webkit.org/changeset/144043 Implement JIT on Windows 64 bits



コンパイルフラグがOFFになっていると、リポジトリ上では機能が実装されているように見えても、実機では利用できません。  
リリース直前で(不幸にも)不具合が発覚した場合はコンパイルフラグが OFF の状態でリリースされる事があります。

どのようなコンパイルフラグが存在し、その時点で ON なのか OFF なのかは、以下のファイルを調査することで推察が可能です。

- http://trac.webkit.org/browser/trunk/Source/JavaScriptCore/Configurations/FeatureDefines.xcconfig
- http://trac.webkit.org/browser/trunk/Source/WebKit2/Configurations/FeatureDefines.xcconfig
- http://trac.webkit.org/browser/trunk/Source/WebCore/bindings/generic/RuntimeEnabledFeatures.cpp

### コンパイルフラグの追加と削除について

コンパイルフラグは状況に応じて追加と削除が行われます。

- 安定したとみなされた機能のコンパイルフラグは削除されます。以下の表では、(STABLE) と表記してます
- 仕様の消滅や再検討が必要になった機能は削除されます。(REMOVED) と表記しています
- メンテナ不在になると機能が削除される事があります。(NO MAINT) と表記しています
    - WebKit から Blink が fork したタイミングで、幾つかの重要な機能がドロップしています


| feature define                            | 537.51 (iOS 7) | 538.38 |
|-------------------------------------------|-----------|-----------|
| ENABLE_3D_RENDERING                       | ON        | ON        |
| ENABLE_ACCELERATED_2D_CANVAS              | OFF       | OFF       |
| ENABLE_ACCELERATED_OVERFLOW_SCROLLING     |           | **ON**    |
| ENABLE_AVF_CAPTIONS                       |           | **ON**    |
| ENABLE_BLOB                               | ON        | (STABLE)  |
| ENABLE_CACHE_PARTITIONING                 |           | **ON**    |
| ENABLE_CANVAS_PATH                        | ON        | ON        |
| ENABLE_CANVAS_PROXY                       | OFF       | OFF       |
| ENABLE_CHANNEL_MESSAGING                  | ON        | ON        |
| ENABLE_CSP_NEXT                           |           | OFF       |
| ENABLE_CSS_BOX_DECORATION_BREAK           | ON        | ON        |
| ENABLE_CSS_COMPOSITING                    | ON        | ON        |
| ENABLE_CSS_DEVICE_ADAPTATION              |           | OFF       |
| ENABLE_CSS_EXCLUSIONS                     | ON        | ON        |
| ENABLE_CSS_FILTERS                        | ON        | ON        |
| ENABLE_CSS_GRID_LAYOUT                    |           | **ON**    |
| ENABLE_CSS_IMAGE_ORIENTATION              | OFF       | OFF       |
| ENABLE_CSS_IMAGE_RESOLUTION               | OFF       | OFF       |
| ENABLE_CSS_REGIONS                        | ON        | ON        |
| ENABLE_CSS_SHADERS                        | ON        | (REMOVED) |
| ENABLE_CSS_SHAPES                         | ON        | ON        |
| // ENABLE_CSS_SHAPE_INSIDE                |           |           |
| ENABLE_CSS_STICKY_POSITION                | ON        | (STABLE)  |
| ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED | ON      | ON        |
| ENABLE_CSS_VARIABLES                      | OFF       | (REMOVED) |
| ENABLE_CSS3_CONDITIONAL_RULES             | OFF       | OFF       |
| ENABLE_CSS3_TEXT                          | OFF       | OFF       |
| ENABLE_CSS3_TEXT_LINE_BREAK               | OFF       | OFF       |
| ENABLE_CURSOR_VISIBILITY                  |           | **ON**    |
| ENABLE_CUSTOM_SCHEME_HANDLER              |           | OFF       |
| // ENABLE_DASHBOARD_SUPPORT               |           |           |
| ENABLE_DATALIST_ELEMENT                   | OFF       | OFF       |
| ENABLE_DATA_TRANSFER_ITEMS                |           | OFF       |
| ENABLE_DETAILS_ELEMENT                    |           | **ON**    |
| ENABLE_DEVICE_ORIENTATION                 | ON        | ON        |
| ENABLE_DIRECTORY_UPLOAD                   | OFF       | (REMOVED) |
| ENABLE_DOM4_EVENTS_CONSTRUCTOR            | ON        | ON        |
| // ENABLE_ENCRYPTED_MEDIA                 |           |           |
| // ENABLE_ENCRYPTED_MEDIA_V2              |           |           |
| ENABLE_FILE_SYSTEM                        | OFF       | (REMOVED) |
| ENABLE_FILTERS                            | ON        | ON        |
| ENABLE_FONT_LOAD_EVENTS                   | OFF       | OFF       |
| // ENABLE_FULLSCREEN_API                  |           |           |
| ENABLE_GAMEPAD                            | OFF       | OFF       |
| ENABLE_GEOLOCATION                        | ON        | ON        |
| // ENABLE_HIDDEN_PAGE_DOM_TIMER_THROTTLING |          |           |
| // ENABLE_HIGH_DPI_CANVAS                 | OFF       |           |
| // ENABLE_ICONDATABASE                    |           |           |
| // ENABLE_SERVICE_CONTROLS                |           |           |
| ENABLE_IFRAME_SEAMLESS                    | ON        | (NO MAINT) |
| ENABLE_INDEXED_DATABASE                   | OFF       | **ON**    |
| ENABLE_INDEXED_DATABASE_IN_WORKERS        |           | OFF       |
| // ENABLE_INDIE_UI                        |           | ON        |
| ENABLE_INPUT_SPEECH                       | OFF       | OFF       |
| ENABLE_INPUT_TYPE_COLOR                   | ?         | ?         |
| ENABLE_INPUT_TYPE_COLOR_POPOVER           | ?         | ?         |
| ENABLE_INPUT_TYPE_DATE                    | ON        | ON        |
| ENABLE_INPUT_TYPE_DATETIME_INCOMPLETE     | ON        | **OFF**   |
| ENABLE_INPUT_TYPE_DATETIMELOCAL           | ON        | ON        |
| ENABLE_INPUT_TYPE_MONTH                   | ON        | ON        |
| ENABLE_INPUT_TYPE_TIME                    | ON        | ON        |
| ENABLE_INPUT_TYPE_WEEK                    | ON        | ON        |
| ENABLE_INSPECTOR                          |           | **ON**    |
| ENABLE_IOS_AIRPLAY                        |           | **ON**    |
| ENABLE_IOS_TEXT_AUTOSIZING                |           | **ON**    |
| ENABLE_LEGACY_CSS_VENDOR_PREFIXES         |           | **ON**    |
| ENABLE_LEGACY_NOTIFICATIONS               |           | (NO MAINT) |
| ENABLE_LEGACY_VENDOR_PREFIXES             |           | **ON**    |
| ENABLE_LEGACY_WEB_AUDIO                   |           | **ON**    |
| ENABLE_LETTERPRESS                        |           | **ON**    |
| ENABLE_LINK_PREFETCH                      |           | OFF       |
| ENABLE_MATHML                             |           | **ON**    |
| ENABLE_MEDIA_CONTROLS_SCRIPT              |           | **ON**    |
| ENABLE_MEDIA_SOURCE                       |           | ?         |
| ENABLE_MEDIA_STATISTICS                   |           | OFF       |
| ENABLE_METER_ELEMENT                      | ON        | ?         |
| ENABLE_MHTML                              |           | OFF       |
| ENABLE_MOUSE_CURSOR_SCALE                 |           | ?         |
| ENABLE_NAVIGATOR_CONTENT_UTILS            |           | OFF       |
| ENABLE_NAVIGATOR_HWCONCURRENCY            |           | ON        |
| ENABLE_NOSNIFF                            |           | OFF       |
| ENABLE_JAVASCRIPT_DEBUGGER                | ON        | (STABLE)  |
| ENABLE_NOTIFICATIONS                      | OFF       | ?         |
| ENABLE_PAGE_VISIBILITY_API                | ON        | ON        |
| ENABLE_PDFKIT_PLUGIN                      |           | ?         |
| ENABLE_POINTER_LOCK                       |           | OFF       |
| ENABLE_PROGRESS_ELEMENT                   | ON        | ON        |
| ENABLE_PROMISES                           |           | **ON**    |
| ENABLE_PROXIMITY_EVENTS                   | OFF       | OFF       |
| ENABLE_PUBLIC_SUFFIX_LIST                 |           | ON        |
| [ENABLE_QUOTA](http://www.w3.org/TR/quota-api/)  | OFF       | OFF       |
| ENABLE_REQUEST_ANIMATION_FRAME            | ON        | ON        |
| ENABLE_REMOTE_INSPECTOR                   |           | **ON**    |
| ENABLE_RESOLUTION_MEDIA_QUERY             | OFF       | OFF       |
| ENABLE_SCRIPTED_SPEECH                    | OFF       | OFF       |
| ENABLE_SHADOW_DOM                         | OFF       | (NO MAINT) |
| ENABLE_SHARED_WORKERS                     | OFF       | **ON**    |
| ENABLE_SPEECH_SYNTHESIS                   | OFF       | **ON**    |
| ENABLE_SQL_DATABASE                       | ON        | ON        |
| ENABLE_STYLE_SCOPED                       | OFF       | (NO MAINT) |
| ENABLE_SUBPIXEL_LAYOUT                    | OFF       | **ON**    |
| ENABLE_SUBTLE_CRYPTO                      |           | **ON**    |
| ENABLE_SVG                                | ON        | (STABLE)  |
| ENABLE_SVG_FONTS                          | ON        | ON        |
| ENABLE_TELEPHONE_NUMBER_DETECTION         |           | **ON**    |
| [ENABLE_TEMPLATE_ELEMENT](https://dvcs.w3.org/hg/webcomponents/raw-file/tip/explainer/index.html#template-section) | OFF | **ON** |
| ENABLE_TEXT_AUTOSIZING                    | OFF       | OFF       |
| ENABLE_THREADED_HTML_PARSER               |           | (NO MAINT) |
| ENABLE_TOUCH_EVENTS                       |           | **ON**    |
| ENABLE_TOUCH_ICON_LOADING                 |           | OFF       |
| ENABLE_USERSELECT_ALL                     | ON        | ON        |
| ENABLE_VIDEO                              | ON        | ON        |
| ENABLE_VIDEO_TRACK                        |           | ON        |
| ENABLE_DATACUE_VALUE                      |           | ON        |
| ENABLE_VIEW_MODE_CSS_MEDIA                |           | OFF       |
| ENABLE_WEBGL                              |           | **ON**    |
| ENABLE_WEB_ANIMATIONS                     |           | (NO MAINT) |
| ENABLE_WEB_AUDIO                          | ON        | ON        |
| ENABLE_WEB_REPLAY                         |           | OFF       |
| ENABLE_WEB_SOCKETS                        | ON        | ON        |
| ENABLE_WEB_TIMING                         | OFF       | **ON**    |
| ENABLE_WEBVTT_REGIONS                     |           | **ON**    |
| ENABLE_WORKERS                            | ON        | (STABLE)  |
| ENABLE_XHR_TIMEOUT                        | ON        | ON        |
| ENABLE_XSLT                               |           | **ON**    |
| ENABLE_FTL_JIT                            |           | **ON**    |
| ENABLE_LLINT_C_LOOP                       |           | OFF       |


## WebKit 538.38 による主な変化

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
    - ES6
        - Map, WeakMap
        - Set, (WeakSet は未実装のようです)
        - Destructuring assignment. `var [a, b] = [b, a];
        - for of syntax. `for (var value of object) { ... }`
        - Spread operators. `fn(...arg)`
        - Array#find
        - Array#fill
        - Array#keys
        - Array#values
        - Array#entries
        - Number#clz
        - Math functions
        - Promises
    - [未検証] http://trac.webkit.org/changeset/155008 Structured clone アルゴリズムが ES6::Map と ES6::Set をサポートしました (WebKit 537.69)
    - [未検証] http://trac.webkit.org/changeset/154992 XHR.responseType = "json" を実装しました (WebKit 537.68)
    - [未検証] navigator.hardwareConcurrency が実装されました。ENABLE_NAVIGATOR_HWCONCURRENCY でガードされています

        ```js
        var concurrency = navigator.hardwareConcurrency;
        if (concurrency > 0) {
            alert("navigator.hardwareConcurrency = " + concurrency);
        }
        ```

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
    - [検証済] http://trac.webkit.org/changeset/163208 window.URL API が実装されました。`new URL("http://user:pass@example.com/path?query#fragment")` が利用できます
    - [未検証] http://trac.webkit.org/changeset/155178 -webkit-filter() で SVG filters をサボートしました `background-image: -webkit-filter(url(image.svg), url(#filter));`
    - [未検証] http://trac.webkit.org/changeset/162582 [CSS] WebSelections (`::selection` 擬似要素) を iOS 上でサポートしました。`::selection` はユーザが選択した部分にルールを適用します
    - [未検証] http://trac.webkit.org/changeset/154673 DOM3 wheel event を実装しました (WebKit 537.66)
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

## WebKit 537.51 (iOS 7 相当における主な変化)

- http://trac.webkit.org/changeset/151951 [DOM] add support `document.currentScript` property
- http://trac.webkit.org/changeset/151914 [WebAudio] WaveTable name has changed to PeriodicWave
- http://trac.webkit.org/changeset/149173 [DOM Event] add support mouseenter, mouseleave events
- http://trac.webkit.org/changeset/149159 [ES6] add support Math.imul
- http://trac.webkit.org/changeset/151298 [Canvas] add support canvas#supportsContext
    - canvas#supportsContext は、後ほど canvas#probablySupportsContext にリネームされます
- http://trac.webkit.org/changeset/151558 [WebAudio] WebAudio にユーザイベントを経由せず noteOn した場合に音が鳴らないように制限を追加(in iOS)
- http://trac.webkit.org/changeset/151248 [WebSQL] 16bit 以上の文字列(サロゲートペア)が利用可能になりました
- http://trac.webkit.org/changeset/151101 [WebAudio] AudioBufferSourceNode の "onended" イベントをサポートしました
- http://trac.webkit.org/changeset/150040 [Canvas] canvar#toDataURL("image/jpeg", quality) をサポートしました(BlackBerry)
- http://trac.webkit.org/changeset/149111 [MimeType] "audio/speex" MimeTypeのサポート
- http://trac.webkit.org/changeset/151565 [BlendMode] [-webkit-background-blend-mode](http://blogs.adobe.com/webplatform/2013/06/24/css-background-blend-modes-are-now-available-in-chrome-canary-and-webkit-nightly/) のサポート
    + 追加されたブレンドモードは normal | multiply | screen | overlay | darken | lighten | color-dodge | color-burn | hard-light | soft-light | difference | exclusion | hue | saturation | color | luminosity
    + PhotoShop で利用可能なブレンドモードが、CSS, SVG, [Canvas globalCompositeOperation](http://dev.w3.org/fxtf/compositing-1/#canvascompositingandblending) に導入されました
    + [CSS Blending 入門](http://www.adobe.com/jp/devnet/html5/articles/css-blending.html)
    + 従来は PhotoShopなどの画像編集ソフトで行なっていたボタン作成作業などがCSSで実現可能になり、デザインロジックがこれからはCSSのコードとして再利用できるようになります
- http://trac.webkit.org/changeset/149698 [Font][Mac] -webkit-system-font をサポートしました
- http://trac.webkit.org/changeset/150776 [CSS Variable] [-webkit-var](http://css3.bradshawenterprises.com/blog/css-variables/) をサポートしました
    - この機能は後ほど削除されます
- http://trac.webkit.org/changeset/150136 [CSS] text-decoration-line: "blink" サポート
- http://trac.webkit.org/changeset/149596 [ShadowDOM] Shadow DOMのサポートを開始しました
    - この機能は後ほど削除されます
- http://trac.webkit.org/changeset/150840 [WebWorker] SharedWorker が利用不能になりました
    - この機能は iOS 8 で復活しました(する予定です)
- http://trac.webkit.org/changeset/147979 [WebNotification] 実装が削除されました
- http://trac.webkit.org/changeset/147513 [css3-text] Rendering -webkit-each-line value for text-indent from css3-text
- http://trac.webkit.org/changeset/147245 [CSS] {min|max}-{width|height}: -webkit-{min|max|fit}-{content|available}
- Canvas#toDataURL("webp");
- Chrome に Web Speech Synthesis が実装されました
- http://trac.webkit.org/changeset/142739 [CSS] @support { ... } が実装されました
- http://trac.webkit.org/changeset/142701 [DOM Event] PageVisibility API が実装されました

## Changeset

iOS 7 以降に含まれている可能性の高い changeset です。重複していたり重要度の低いものは省略しています。

### JavaScript
- WebKit 538.38
    - http://trac.webkit.org/changeset/169316 [JS] Object.prototype.toString() should use cached strings for null/undefined.
    - http://trac.webkit.org/changeset/169299 [JS][iOS][WK2] REGRESSION (iOS WebKit2): requestAnimationFrame fires more than once between layer tree commits
    - http://trac.webkit.org/changeset/169017 [JS] navigator.hardwareConcurrency
    - http://trac.webkit.org/changeset/167951 [JS] String.prototype.trim removes U+200B from strings.
    - http://trac.webkit.org/changeset/167584 [JS] Add Element.matches, the standard name for webkitMatchesSelector
        - Element.matches
        - Element.webkitMatchesSelector

        ```js
        <span id="lower1">lower 1</span>
        document.querySelector("lower1").webkitMatchesSelector("#lower1")
        ```

    - http://trac.webkit.org/changeset/167481 [JS][iOS][WK2] Implement support for screen.{availHeight, availWidth, height, width} in WebKit2 for iOS.
        - screen.availHeight
        - screen.availWidth
        - screen.height
        - screen.width
    - http://trac.webkit.org/changeset/167272 [JS][Function#bind] `Function.prototype.bind` itself is too slow
    - http://trac.webkit.org/changeset/167249 [JS][Array#concat] `Array.prototype.concat` should allocate output storage only once.
    - http://trac.webkit.org/changeset/167199 [JS][Function#bind] Rewrite `Function.prototype.bind` as a builtin
    - http://trac.webkit.org/changeset/167165 [JS][Function#bind] Rollout - Rewrite `Function.prototype.bind` as a builtin
    - http://trac.webkit.org/changeset/167020 [JS][Function#bind] Rewrite `Function.prototype.bind` as a builtin
    - http://trac.webkit.org/changeset/164924 [JS] Optimized `querySelector(All)` when selector contains #id
    - http://trac.webkit.org/changeset/164835 [JS] Slow cases for function.apply and function.call should not require vm re-entry
    - http://trac.webkit.org/changeset/164819 [JS] `Math.{max, min}()` must not return after first NaN value
    - http://trac.webkit.org/changeset/164738 [JS][Function#apply] `Function.prototype.apply` has a bad time with the spread operator
    - http://trac.webkit.org/changeset/164139 [JS][Array#...] Implement a few more Array prototype functions in JS
    - http://trac.webkit.org/changeset/163960 [JS] Make it possible to implement JS builtins in JS
    - http://trac.webkit.org/changeset/163321 [JS] Simplified name scope creation for function expressions. 3X speedup on js/regress/script-tests/function-with-eval.js.
    - http://trac.webkit.org/changeset/163208 [JS][URL] Implement (most of) URL API
    - http://trac.webkit.org/changeset/163024 [JS] Remove ENABLE(JAVASCRIPT_DEBUGGER) guards
    - http://trac.webkit.org/changeset/159679 [JS] Remove ENABLE_WORKERS
    - http://trac.webkit.org/changeset/158877 [JS] DOMTokenList::add can add duplicated values if arguments had duplicated values
    - http://trac.webkit.org/changeset/158714 [JS] `getComputedStyle(x).lineHeight` is affected by zooming
    - http://trac.webkit.org/changeset/158663 [JS] HTMLCollection should not be NodeList
    - http://trac.webkit.org/changeset/158628 [JS] Implement base64url encoding from RFC 4648
    - http://trac.webkit.org/changeset/154881 [JS] `setAttributeNode()` does not set the new value to an existing attribute if specified attribute is in a different case.
    - http://trac.webkit.org/changeset/154614 [JS] `document.body.scrollTop` & `document.documentElement.scrollTop` differ cross-browser.
    - http://trac.webkit.org/changeset/152859 [JS] Make `atob()` / `btoa()` argument non optional
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152554 [JS] `Range.getClientRects()` not working correctly for partially contained vertically styled text nodes
    - http://trac.webkit.org/changeset/152380 [JS] Guard remaining calls to decodeURIComponent with a try/catch.
    - http://trac.webkit.org/changeset/152005 [JS] getComputedStyle().width wrong after text changed
    - http://trac.webkit.org/changeset/151951 [JS] Add support for `document.currentScript`
    - http://trac.webkit.org/changeset/151877 [JS] `screen.availWidth` always returns width of primary display
    - http://trac.webkit.org/changeset/150883 [JS] `String(new Date(2010,10,1))` is wrong in KRAT, YAKT
    - http://trac.webkit.org/changeset/150659 [JS] We broke `!(0/0)`
    - http://trac.webkit.org/changeset/150469 [JS] dispatchEvent call can execute javascript and blow away endRoot from underneath
    - http://trac.webkit.org/changeset/150015 [JS] `requestAnimationFrame` performance issues
    - http://trac.webkit.org/changeset/149152 [JS] Fix problems with processing negative zero on DFG.
    - http://trac.webkit.org/changeset/146704 [JS] Add runtime setting for hidden page DOM timer throttling and CSS animation suspension
    - http://trac.webkit.org/changeset/145628 [JS][Array#sort] `Array.prototype.sort` should at least try to be PTIME even when the array is in some bizarre mode
    - http://trac.webkit.org/changeset/144647 [JS] `getComputedStyle` not implemented for `-webkit-columns` shorthand
    - http://trac.webkit.org/changeset/144485 [JS] `getComputedStyle` not implemented for `-webkit-column-rule` shorthand

### ES6
- WebKit 538.38
    - http://trac.webkit.org/changeset/169162 [ES6] Array.prototype.find and findIndex should skip holes
    - http://trac.webkit.org/changeset/167797 [ES6] Implement Array.prototype.find()
    - http://trac.webkit.org/changeset/167380 [ES6] Simple ES6 feature: `Array.prototype.fill`
    - http://trac.webkit.org/changeset/167189 [ES6] Math.fround() should be an intrinsic
    - http://trac.webkit.org/changeset/165795 [ES6] Implement Math.hypot
    - http://trac.webkit.org/changeset/165047 [ES6] Implement Number.prototype.clz()
    - http://trac.webkit.org/changeset/160876 [ES6] Implement ArrayBuffer.isView
    - http://trac.webkit.org/changeset/159031 [ES6] Implement Set iterators
    - http://trac.webkit.org/changeset/159008 [ES6] Add Map Iterators
    - http://trac.webkit.org/changeset/158929 [ES6] Map.forEach crashes on deleted values
    - http://trac.webkit.org/changeset/158793 [ES6] Support iteration of the Arguments object. `for (... of arguments)`
    - http://trac.webkit.org/changeset/158401 [ES6] Implement basic ES6 Math functions
    - http://trac.webkit.org/changeset/157545 [ES6] Implement ES6 spread operator. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator
    - http://trac.webkit.org/changeset/156791 [ES6] Implement Array key, value and entries iterators
    - http://trac.webkit.org/changeset/156785 [ES6] [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) Implement prefixed-destructuring assignment. `var [a, b] = [b, a];`
    - http://trac.webkit.org/changeset/156910 [ES6] Support `for-of syntax
    - http://trac.webkit.org/changeset/155473 [ES6] Support WeakMap
    - http://trac.webkit.org/changeset/155008 [ES6] Support structured clone of Map and Set
    - http://trac.webkit.org/changeset/154916 [ES6] Implement ES6 Set class
    - http://trac.webkit.org/changeset/154861 [ES6] Implement ES6 Map object
    - http://trac.webkit.org/changeset/154630 [ES6] Object.defineProperty should be able to create a PropertyDescriptor where m_attributes == 0
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/149159 [ES6] Add support for Math.imul

### Promises
- WebKit 538.38
    - http://trac.webkit.org/changeset/164722 [Promises] ENABLE_PROMISES is improperly specified as ENABLE_PROMISE in Features.pm
    - http://trac.webkit.org/changeset/164396 [Promises] Convert Promise.prototype.catch to be a built-in
    - http://trac.webkit.org/changeset/161365 [Promises] Implement Promise.all()
    - http://trac.webkit.org/changeset/161330 [Promises] Implement Promise.race()
    - http://trac.webkit.org/changeset/161241 [Promises] Update Promises to the → https://github.com/domenic/promises-unwrapping spec
    - http://trac.webkit.org/changeset/158317 [Promises] Add a way to fulfill promises from DOM code
    - http://trac.webkit.org/changeset/154847 [Promises] Add ENABLE guards for Promises
    - http://trac.webkit.org/changeset/154670 [Promises] Revert "Add support for Promises"
    - http://trac.webkit.org/changeset/154629 [Promises] Add support for Promises

### ApplicationCache
- WebKit 538.38
    - http://trac.webkit.org/changeset/169208 [ApplicationCache][iOS][WK2] Application cache is broken
    - http://trac.webkit.org/changeset/166847 [ApplicationCache] REGRESSION (NetworkProcess): Subresources fail to load from AppCache
    - http://trac.webkit.org/changeset/166844 [ApplicationCache] REGRESSION (r163914): Application cache cannot be used in main frame
    - http://trac.webkit.org/changeset/162789 [ApplicationCache] Remove more unnecessary #if PLATFORM(IOS)s in ApplicationCacheStorage.cpp
    - http://trac.webkit.org/changeset/161665 [ApplicationCache]: Possible crash in ApplicationCache::removeResource.
    - http://trac.webkit.org/changeset/158450 [ApplicationCache] Expose setApplicationCacheOriginQuota via window.internals
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151099 [ApplicationCache] Webkit crashes while loading content from Application Cache.
    - http://trac.webkit.org/changeset/149733 [ApplicationCache] Crash when loading link to audio file. Do not access a null pointer frame.

### WebStorage
- WebKit 538.38
    - http://trac.webkit.org/changeset/163212 [LocalStorage] Expose creation and modification times for LocalStorage
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150543 [SessionStorage] Fix crash when closing a page that's trying to access session storage
    - http://trac.webkit.org/changeset/149680 [LocalStorage] Each local storage database should know its origin
    - http://trac.webkit.org/changeset/148716 [LocalStorage] Dispatch local storage events
    - http://trac.webkit.org/changeset/148695 [LocalStorage] Differentiate between creating local storage maps and session storage maps

### WebSQL
- WebKit 538.38
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151248 [WebSQL] forces 16-bit strings
    - http://trac.webkit.org/changeset/144760 [WebSQL] Improve robustness of WebSQL quota management.
    - http://trac.webkit.org/changeset/144006 [WebSQL] Need a more robust WebSQL disk usage computation.

### Quota
- WebKit 538.38
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/146764 [Quota] Support Quota API in Workers.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/quota/WorkerNavigatorStorageQuota.idl?rev=146764
        - navigator.webkitTemporaryStorage
        - navigator.webkitTemporaryStorage.queryUsageAndQuota

### XMLHttpRequest
- WebKit 538.38
    - http://trac.webkit.org/changeset/165229 [XMLHttpRequest] status and statusText throw DOM Exception 11 when the state is UNSENT or OPENED.
    - http://trac.webkit.org/changeset/163915 [XMLHttpRequest] should not send DNT header
    - http://trac.webkit.org/changeset/163444 [XMLHttpRequest] performs too many copies for ArrayBuffer results
    - http://trac.webkit.org/changeset/163022 [XMLHttpRequest] Have XHR.getResponseHeader() return null and XHR.getAllResponseHeader() return the empty string in initial ready states
    - http://trac.webkit.org/changeset/161051 [XMLHttpRequest] status and statusText throw DOM Exception 11 when the state is UNSENT or OPENED.
    - http://trac.webkit.org/changeset/158333 [XMLHttpRequest] XHR.response is null when requesting empty file as arraybuffer
    - http://trac.webkit.org/changeset/154992 [XMLHttpRequest] Support the "json" responseType and JSON response entity in XHR (WebKit 537.68)
    - http://trac.webkit.org/changeset/154800 [XMLHttpRequest] Stop throwing DOM exceptions in internal 'XMLHttpRequest' response getters
    - http://trac.webkit.org/changeset/153553 [XMLHttpRequest] Reuse of XMLHttpRequests causes character corruption in response text
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150938 [XMLHttpRequest] WebKit should expose HSTS APIs to determine whether a host is in the HSTS cache and to reset HSTS policies

### WebSocket
- WebKit 538.38
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150991 [WebSocket] Fix double hash lookup in WebSocket::connect loop
    - http://trac.webkit.org/changeset/148968 [WebSocket] WebSocket: Return type of send() should be void if hybi-10 protocol is chosen

### WebWorker
- WebKit 538.38
    - http://trac.webkit.org/changeset/167436 [Worker] Add INDEXED_DATABASE_IN_WORKERS
    - http://trac.webkit.org/changeset/156277 [Worker] SharedWorkerProcess code is dead
    - http://trac.webkit.org/changeset/152885 [Worker] WorkerGlobalScope should support onoffline/ononline event handlers
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152100 [Worker] Remove [NoInterfaceObject] from WorkerGlobalScope
    - http://trac.webkit.org/changeset/151956 [Worker] Update AbstractWorker, http://trac.webkit.org/changeset/165740and SharedWorker to match the specification
    - http://trac.webkit.org/changeset/151169 [Worker] Automatically generate WorkerContext constructor attributes
    - http://trac.webkit.org/changeset/150664 [Worker] Global constructors exposed in worker environment have wrong attributes
    - http://trac.webkit.org/changeset/146764 [Worker][Quota] Support Quota API in Workers
    - http://trac.webkit.org/changeset/146633 [Worker][Quota][Chromium] Support Quota API in Worker

### Media/Video/Audio
- WebKit 538.38
    - http://trac.webkit.org/changeset/168169 [Media][Video] Pause playback on exit fullscreen when inline playback not allowed.
    - http://trac.webkit.org/changeset/168125 [Media][Video][Audio][iOS] audio and video should automatically play to active external device
    - http://trac.webkit.org/changeset/168075 [Media][Video][iOS] do not pause video when entering background while playing to external device
    - http://trac.webkit.org/changeset/167962 [Media][Video][Mac][iOS] Support caption activation via JS webkitHasClosedCaptions method
        - document.createElement("video").webkitClosedCaptionsVisible
        - document.createElement("video").webkitHasClosedCaptions
    - http://trac.webkit.org/changeset/167750 [Media][Video][MediaStream] Implement MediaStream active attribute
    - http://trac.webkit.org/changeset/167670 [Media][Vidoe][Mac] Begin implementation of video using Media Foundation.
    - http://trac.webkit.org/changeset/167282 [Media][Mac] video.currentTime is sometimes negative.
    - http://trac.webkit.org/changeset/167153 [Media][Video][iOS][WK2] Videos should animate into and out of fullscreen.
    - http://trac.webkit.org/changeset/167057 [Media][iOS] Media controls should resize as the user zooms
    - http://trac.webkit.org/changeset/167044 [Media][Video] Enable fullscreen captions selection
    - http://trac.webkit.org/changeset/166939 [Media][Video][iOS] Consecutive videos in full screen display only black
    - http://trac.webkit.org/changeset/166892 [Media][Video][Audio][iOS] MediaDocument should allow autoplay
    - http://trac.webkit.org/changeset/166423 [Media][Video][Audio] Implement support for SourceBuffer.remove()
    - http://trac.webkit.org/changeset/166268 [Media][iOS] Enable caption support in full screen.
    - http://trac.webkit.org/changeset/166247 [Media][iOS] Playing video does not disable display sleep.
    - http://trac.webkit.org/changeset/164174 [Media] Setting currentTime on HTMLMediaElement with media controller should throw exception.
    - http://trac.webkit.org/changeset/164142 [Media] Add support for specced event handlers to HTMLMediaElement
    - http://trac.webkit.org/changeset/163958 [Media] Update the HTML Media Capture implementation.
    - http://trac.webkit.org/changeset/162145 [Media] Allow MediaSessionManager to restrict inline `<video>` playback
    - http://trac.webkit.org/changeset/161280 [Media][Video][Audio][iOS] Enable JavaScript Media Controls on iOS.
    - http://trac.webkit.org/changeset/159363 [Media] HTMLMediaElement should not throw an exception from setCurrentTime or fastSeek.
    - http://trac.webkit.org/changeset/159208 [Media] Add support for HTMLMediaElement.fastSeek()
    - http://trac.webkit.org/changeset/158870 [Media] Crash in HTMLMediaElement::contextDestroyed
    - http://trac.webkit.org/changeset/158760 [Media] Add "id" attribute to TextTrack
    - http://trac.webkit.org/changeset/158599 [Media][Video] Add a setting to disable video plugin proxy support in HTMLMediaElement.
    - http://trac.webkit.org/changeset/158527 [Media][Video][Audio] Remove HTMLMediaElement.initialTime
    - http://trac.webkit.org/changeset/158112 [Media] Remove HTMLMediaElement.startTime
    - http://trac.webkit.org/changeset/154944 [Media][Audio] Volume slider value should be 0 when audio is muted
    - http://trac.webkit.org/changeset/154921 [Media][Video] with object-fit: cover can spill outside the box
    - http://trac.webkit.org/changeset/153431 [Media] REGRESSION(148300) GIFs not reanimated after resumeActiveDOMObjectAndAnimations
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151684 [Media][Video] element delays document load event for ~ 3 seconds
    - http://trac.webkit.org/changeset/151512 [Media][Video] Allow for toggling fullscreen on `<video>` elements
    - http://trac.webkit.org/changeset/151003 [Media][Video] WebKit's Enter Full Screen for `<video>` elements isn't working
    - http://trac.webkit.org/changeset/150971 [Media] HTMLMediaElement will not unthrottle page when playback stops for nreasons other than user-initiated pause.
    - http://trac.webkit.org/changeset/150651 [Media][Video][Mac] Set the default audio buffer size to a large value for &lt;video&gt; elements.
    - http://trac.webkit.org/changeset/150066 [Media][Video] cannot seek after video finished
    - http://trac.webkit.org/changeset/149237 [Media][Audio][QuickTime] REGRESSION (r147261): Audio controls background not displayed after loading audio file
    - http://trac.webkit.org/changeset/149232 [Media][Video] playback has corruption on the edges of the video
    - http://trac.webkit.org/changeset/149111 [Media][Audio] Add audio/speex MIME type as supported
    - http://trac.webkit.org/changeset/148099 [Media][Video][Audio] Update all float attributes in HTMLMediaElement to double

### WebAudio
- WebKit 538.38
    - http://trac.webkit.org/changeset/167309 [WebAudio] ScriptProcessorNode is garbage collected while still active if unreachable (breaks multiple webaudio test)
    - http://trac.webkit.org/changeset/167131 [WebAudio] "playbackTime" parameter is not present in AudioProcessingEvent Interface as per W3C spec
    - http://trac.webkit.org/changeset/159931 [WebAudio] Fix a crash in the webaudio source provider when the audio track is going away.
    - http://trac.webkit.org/changeset/155112 [WebAudio] Precision updates in WebAudio.
    - http://trac.webkit.org/changeset/152846 [WebAudio] Only the first call to 'stop' method of AudioBufferSourceNode must be entertained.
    - http://trac.webkit.org/changeset/152702 [WebAudio] Add support for WaveShaperNode.oversample
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152489 [WebAudio] Update Exception handling in WebAudio.
    - http://trac.webkit.org/changeset/151914 [WebAudio] WaveTable name has changed to PeriodicWave
    - http://trac.webkit.org/changeset/151606 [WebAudio] REGRESSION (r150651): Web Audio doesn't work at all (silence or squawks) on Mountain Lion
    - http://trac.webkit.org/changeset/151558 [WebAudio] Avoid unwanted thread hops in ScriptProcessorNode when 'onaudioprocess' listener is not set.
    - http://trac.webkit.org/changeset/151302 [WebAudio] Restrict WebAudio from playing when disallowed by page.
    - http://trac.webkit.org/changeset/151301 [WebAudio][iOS] Upstream iOS WebAudio behavior restrictions.
    - http://trac.webkit.org/changeset/151101 [WebAudio] 'onended' event is not received in AudioBufferSourceNode and OscillatorNode.
    - http://trac.webkit.org/changeset/150905 [WebAudio] Support the 'onended' EventListener property for AudioBufferSourceNode and OscillatorNode.
    - http://trac.webkit.org/changeset/150810 [WebAudio] Made AudioNode an EventTarget
    - http://trac.webkit.org/changeset/150663 [WebAudio] Remove custom code for webkitAudioContext global constructor getter
    - http://trac.webkit.org/changeset/149175 [WebAudio] Remove reduplicative addInput() in AnalyserNode.
    - http://trac.webkit.org/changeset/148566 [WebAudio] Repeated use of decodeAudioData() causes leak
    - http://trac.webkit.org/changeset/148170 [WebAudio] Replace ENABLE_LEGACY_WEB_AUDIO preprocessor statements in IDL files with Conditional attribute
    - http://trac.webkit.org/changeset/147491 [WebAudio] Add support for using ARM FFT in WebAudio
    - http://trac.webkit.org/changeset/144720 [WebAudio] Add audio hardware support for multi-channel by implementing AudioDestinationNode.maxChannelCount
    - http://trac.webkit.org/changeset/144402 [WebAudio] Implement the memory report on IPP FFTFrame on Web Audio
    - http://trac.webkit.org/changeset/144235 [WebAudio] Implement channel up-mixing and down-mixing rules

### Graphics(jpeg/png/gif/webp)
- WebKit 538.38
    - http://trac.webkit.org/changeset/163928 [GIF] animations should be suspended when outside of viewport
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150666 [GIF] Animated GIFs don't repaint after TiledCoreAnimationDrawingArea un-suspends painting
    - http://trac.webkit.org/changeset/149033 [JPEG][BlackBerry] Add support for JPEG image quality during encoding.
    - http://trac.webkit.org/changeset/147048 [Webp] Add webp image color profile support

### Canvas
- WebKit 538.38
    - http://trac.webkit.org/changeset/169484 [Canvas] Remove redundant GraphicsContext::drawImage() function.
    - http://trac.webkit.org/changeset/168092 [Canvas] Calling createPattern with a broken image must throw an invalidstate error
    - http://trac.webkit.org/changeset/167451 [Canvas] Remove CANVAS_PATH where possible
    - http://trac.webkit.org/changeset/167248 [Canvas] Optimize Canvas fill and drawImage with SourceIn, DestinationIn, SourceOut, and DestinationAtop using transparencyLayer.
    - http://trac.webkit.org/changeset/167123 [Canvas] Optimize Canvas fill and drawImage with SourceIn, DestinationIn, SourceOut, and DestinationAtop using transparencyLayer.
    - http://trac.webkit.org/changeset/166836 [Canvas] stroke and strokeRect with SourceIn, DestinationIn, SourceOut, DestinationAtop and Copy have errors
    - http://trac.webkit.org/changeset/166746 [Canvas] lineDashOffset does not handle negative numbers correctly
    - http://trac.webkit.org/changeset/166660 [Canvas] Enable the CANVAS_PATH feature for Windows.
    - http://trac.webkit.org/changeset/166246 [Canvas] Implement ImageData constructors and WebWorkers exposure
    - http://trac.webkit.org/changeset/165976 [Canvas] Canvas methods clip/fill/stroke should not except 0 argument
    - http://trac.webkit.org/changeset/165927 [Canvas] Implement isPointInPath and isPointInStroke with Path2D argument
    - http://trac.webkit.org/changeset/165910 [Canvas] Implement method addPath for Path2D. ` new Path2D().addPath(new Path2D())`
    - http://trac.webkit.org/changeset/165651 [Canvas] Refactor Path to Path2D and remove currentPath
    - http://trac.webkit.org/changeset/155596 [Canvas] Canvas fillText and measureText handle ideographic spaces differently
    - http://trac.webkit.org/changeset/155137 [Canvas] Rename supportsContext to probablySupportsContext
    - http://trac.webkit.org/changeset/154819 [Canvas] canvas drawing on itself doesn't work with accelerated canvas
    - http://trac.webkit.org/changeset/154316 [Canvas] Canvas putImageData is not working as expected.  ImageBufferCairo::putImageArray didn't perform pre-multiply in case of zero alpha value.  If the alpha value is not 255, image data should always be pre-multiplied.
    - http://trac.webkit.org/changeset/153961 [Canvas] memory corruption with putImageData and accelerated canvas.
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151298 [Canvas] Expose HTMLCanvasElement supportsContext
    - http://trac.webkit.org/changeset/150137 [Canvas] Remove an overloaded strokeRect in &lt;canvas&gt;
    - http://trac.webkit.org/changeset/150040 [Canvas] toDataURL can return an empty image in some cases
    - http://trac.webkit.org/changeset/149723 [Canvas] Make optional arguments in CanvasRenderingContext2D match the spec.
    - http://trac.webkit.org/changeset/149504 [Canvas] border-radius clipping a canvas does not always clip
    - http://trac.webkit.org/changeset/149261 [Canvas][Mac] Disable canvas backing store scaling (HIGH_DPI_CANVAS)
    - http://trac.webkit.org/changeset/148859 [Canvas] Division by zero in CSSGradientValue::addStops()
    - http://trac.webkit.org/changeset/143505 [Canvas] Enable CANVAS_PATH flag
    - http://trac.webkit.org/changeset/143502 [Canvas][Chromium] Add runtime flag for CanvasPath

### WebGL
- WebKit 538.38
    - http://trac.webkit.org/changeset/168639 [WebGL] Implement EXT_shader_texture_lod in WebGL.
    - http://trac.webkit.org/changeset/167126 [WebGL] need error checking after texture uploads
    - http://trac.webkit.org/changeset/167109 [WebGL] need error checking after texture and buffer uploads in some cases
    - http://trac.webkit.org/changeset/166563 [WebGL] Enable MSAA support for WebGL Canvas
    - http://trac.webkit.org/changeset/164607 [WebGL] Disabled WebGL on WinCairo. WebGL has not worked on WinCairo since [r163079](http://trac.webkit.org/changeset/163079)
    - http://trac.webkit.org/changeset/164468 [WebGL] Remove unused chromium stuff in Extensions3D
    - http://trac.webkit.org/changeset/163646 [WebGL] doesn't update with remotely hosted layers
    - http://trac.webkit.org/changeset/163181 [WebGL] Guard GLContextEGL::platformContext() with USE(3D_GRAPHICS)
    - http://trac.webkit.org/changeset/163127 [WebGL] WebGL load policy should be queried for the top level document.
    - http://trac.webkit.org/changeset/162565 [WebGL] Implement ANGLE_instanced_arrays
    - http://trac.webkit.org/changeset/162085 [WebGL] Validation function for compressed formats incorrect
    - http://trac.webkit.org/changeset/162031 [WebGL] WebGLRenderingContext::validateCompressedTexDimensions improperly calculates values
    - http://trac.webkit.org/changeset/162000 [WebGL] Add support for handling WebGL load policies.
    - http://trac.webkit.org/changeset/161907 [WebGL] Invalid range checking in WebGLRenderingContext::validateTexFuncLevel
    - http://trac.webkit.org/changeset/161789 [WebGL] Revise typed array implementations to match ECMAScript and WebGL Specification
    - http://trac.webkit.org/changeset/161702 [WebGL] Revise typed array implementations to match ECMAScript and WebGL Specification
    - http://trac.webkit.org/changeset/161693 [WebGL] iOS doesn't have `<OpenGL/gl.h>` fix iOS build.
    - http://trac.webkit.org/changeset/161688 [WebGL] Implement OES texture half float linear
    - http://trac.webkit.org/changeset/161684 [WebGL] Correct uniform input validation for texture sampler uniform
    - http://trac.webkit.org/changeset/161274 [WebGL] Revise WebGL DataView test to match ECMAScript Draft Specification
    - http://trac.webkit.org/changeset/160567 [WebGL] Check for global variable precision mismatch between vertex and fragment shaders.
    - http://trac.webkit.org/changeset/160119 [WebGL] Support for texImage2D of type HALF_FLOAT_OES
    - http://trac.webkit.org/changeset/160030 [WebGL] Implement OES texture float linear
    - http://trac.webkit.org/changeset/157843 [WebGL] Implement a software rendering option on Mac
    - http://trac.webkit.org/changeset/157647 [WebGL] Unable to upload <img src="foo.svg"> as WebGL texture
    - http://trac.webkit.org/changeset/157138 [WebGL] Support unprefixed WebGL context creation
    - http://trac.webkit.org/changeset/156352 [WebGL] Implement symbol name hashing for WebGL shaders
    - http://trac.webkit.org/changeset/155409 [WebGL] Allow multithreaded OpenGL contexts
    - http://trac.webkit.org/changeset/155379 [WebGL] Enable WebGL for OS X nightlies
    - http://trac.webkit.org/changeset/155189 [WebGL] WebGL rendering is slow.
    - http://trac.webkit.org/changeset/154793 [WebGL] CoreGraphics can provide greyscale image data
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152531 [WebGL] REGRESSION(r151957): WebGL textures do not show
    - http://trac.webkit.org/changeset/151226 [WebGL] Support using GLContext from multiple threads
    - http://trac.webkit.org/changeset/146820 [WebGL] WEBGL_compressed_texture_pvrtc needs implementation
    - http://trac.webkit.org/changeset/146795 [WebGL] Enabled canvas.getContext("webgl") on Desktop Chrome
    - http://trac.webkit.org/changeset/144535 [WebGL] Support for texImage2D of type HALF_FLOAT_OES with ArrayBufferView.

### HTML
- WebKit 538.38
    - http://trac.webkit.org/changeset/168428 [HTML] Default argument to HTMLTableElement.insertRow() should be -1
    - http://trac.webkit.org/changeset/168390 [HTML] Default argument to HTMLTableRowElement.insertCell() should be -1
    - http://trac.webkit.org/changeset/168365 [HTML] Default argument to HTMLTableSectionElement.insertRow() should be -1
    - http://trac.webkit.org/changeset/168180 [HTML][iOS][WK2] File Upload Support. `<input type="file">`
    - http://trac.webkit.org/changeset/167569 [HTML] Crashes in HTMLFormElement::submit.
    - http://trac.webkit.org/changeset/163427 [HTML] Remove `<iframe seamless>` support.
    - http://trac.webkit.org/changeset/162260 [HTML] Remove ENABLE_THREADED_HTML_PARSER defines everywhere
        - http://trac.webkit.org/changeset/162253 Remove HTMLParserThread
        - http://trac.webkit.org/changeset/162251 Remove files only used by the threaded HTML parser
    - http://trac.webkit.org/changeset/160072 [HTML] bgColor, setBgColor, alinkColor, setAlinkColor, and etc... on HTMLBodyElement are useless
    - http://trac.webkit.org/changeset/159610 [HTML] Hoist `<template>` to head when found between `</head>` and `<body>` for consistency with `<script>`
    - http://trac.webkit.org/changeset/159550 [HTML] Enable HTMLTemplateElement on Mac port
    - http://trac.webkit.org/changeset/156381 [HTML] Remove `<content>`
    - http://trac.webkit.org/changeset/154308 [HTML] `input[type=range]`: Fix a crash by changing input type in 'input' event handler
    - http://trac.webkit.org/changeset/153647 [HTML] `<input type="search">` doesn't correctly handle the "size" attribute
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150102 [HTML] REGRESSION(r147548): Broken comboboxes
    - http://trac.webkit.org/changeset/149151 [HTML] Ignore invalid regular expressions for `input[pattern]`.
    - http://trac.webkit.org/changeset/145772 [HTML] `<template>` EOF should unwind the stack of template insertion modes iteratively

### Render
- WebKit 538.38
    - http://trac.webkit.org/changeset/169300 [Render] [iOS][WK2] The page scale factor randomly resets to initial scale when editing
    - http://trac.webkit.org/changeset/168830 [Render] GIF animations don't restart after scrolling on iOS WebKit1
    - http://trac.webkit.org/changeset/168424 [Render] REGRESSION: Animated GIF inside compositing layer never resumes animation when scrolled back into view
    - http://trac.webkit.org/changeset/167694 [Render] Do not paint border image when the border rect is empty.
    - http://trac.webkit.org/changeset/167598 [Render] REGRESSION ([r160908](http://trac.webkit.org/changeset/160908)): Safari doesn't draw rotated images properly first time
    - http://trac.webkit.org/changeset/167498 [Render] Worse animation performance on pages with 3D transforms
    - http://trac.webkit.org/changeset/167266 [Render] Run filter animations in the UI process with UI-side compositing
    - http://trac.webkit.org/changeset/165918 [Render] REGRESSION(r156316): Scrollbar on a large document is broken
    - http://trac.webkit.org/changeset/165740 [Render] Safari should not render a cell if the `<td>` is empty
    - http://trac.webkit.org/changeset/157056 [Render] Animated images are not restarted when page visibility changes
    - http://trac.webkit.org/changeset/153701 [Render] Background doesn't fully repaint when body has margins.
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151772 [Render] `background-color` and `text-decoration` are not preserved when merging paragraphs
    - http://trac.webkit.org/changeset/151624 [Render] Fixed backgrounds in composited layers not repainted on scrolling
    - http://trac.webkit.org/changeset/151623 [Render] Painting of fixed background images is wrong in composited layers
    - http://trac.webkit.org/changeset/151327 [Render] REGRESSION: Lines jump up and down while typing Chinese or Japanese
    - http://trac.webkit.org/changeset/149918 [Render] REGRESSION (r14568http://trac.webkit.org/changeset/1615910): No box shadow rendered on element with positioned child that obscures it

### CSS
- WebKit 538.38
    - http://trac.webkit.org/changeset/169474 [CSS][Mac] Support `-apple-system-font` on OS X. Guard on both family names: `-apple-system-font` and `-webkit-system-font`
    - http://trac.webkit.org/changeset/169430 [CSS][iOS][WK2] Improve behavior of position:fixed inside accelerated overflow-scroll
    - http://trac.webkit.org/changeset/169408 [CSS][iOS][WK2] Prepare for position:sticky support inside accelerated overflow-scroll with WK2
    - http://trac.webkit.org/changeset/169407 [CSS] vw/vh units used as font/line-height values don't scale with the viewport
    - http://trac.webkit.org/changeset/169223 [CSS][iOS] Enable `-apple-system-` styled elements to respond to system font size changes.
    - http://trac.webkit.org/changeset/169024 [CSS] Input `::selection` pseudo class does not work leading to hidden selection
    - http://trac.webkit.org/changeset/168440 [CSS][iOS] Acclerated `-webkit-overflow-scrolling` broken in WK1
    - http://trac.webkit.org/changeset/168190 [CSS][iOS][WK2] Don't create backing store for `-webkit-overflow-scrolling:touch` that can't scroll
    - http://trac.webkit.org/changeset/168119 [CSS][Render] Don't always make backing store for `-webkit-backface-visibility:hidden`
    - http://trac.webkit.org/changeset/167749 [CSS][iOS][WK2] Missing content inside long `-webkit-overflow-scrolling:touch`
    - http://trac.webkit.org/changeset/167740 [CSS][iOS][WK2] Make `-webkit-overflow-scrolling:touch` work
    - http://trac.webkit.org/changeset/166967 [CSS][SVG] Fix CSS transform handling when zoomed
    - http://trac.webkit.org/changeset/166883 [CSS] Split CSS Selectors pseudo class and pseudo elements
    - http://trac.webkit.org/changeset/166860 [CSS][calc] Rework CSS calc logic, fixing some reference count mistakes in Length
    - http://trac.webkit.org/changeset/164629 [CSS] Switch from prefixed CSS gradient to unprefixed. `-webkit-linear-gradient` → `linear-gradient`
    - http://trac.webkit.org/changeset/164526 [CSS] Inner text element should not use `-webkit-user-modify`
    - http://trac.webkit.org/changeset/164501 [CSS] Disallow the use of `-webkit-user-modify` on shadow pseudo elements
    - http://trac.webkit.org/changeset/164120 [CSS][iOS][WK2] Cannot scroll to the bottom of the page when the keyboard is on the screen
    - http://trac.webkit.org/changeset/164115 [CSS] Implement `text-decoration-skip:auto`
    - http://trac.webkit.org/changeset/164061 [CSS] css3-text Support `-webkit-text-decoration-skip:` objects
    - http://trac.webkit.org/changeset/163919 [CSS][iOS][WK2] Support WebSelections in WK2 on iOS.
    - http://trac.webkit.org/changeset/163916 [CSS] Convert `position:fixed` property to `position:absolute` upon copy
    - http://trac.webkit.org/changeset/163840 [CSS] Update `-webkit-aspect-ratio` property to have constraining keywords. `-webkit-aspect-ratio`
    - http://trac.webkit.org/changeset/163764 [CSS] `-webkit-clip-path` should support fill, stroke, view-box keywords
    - http://trac.webkit.org/changeset/163560 [CSS] Remove `display:run-in` support.
    - http://trac.webkit.org/changeset/163359 [CSS] Remove the CSS `@host` rule.
    - http://trac.webkit.org/changeset/163263 [CSS] Remove StyleScopeResolver
    - http://trac.webkit.org/changeset/163165 [CSS] Fix table sizing when `max-width` is used.
    - http://trac.webkit.org/changeset/163157 [CSS][iOS][WK2] Some fixed position elements disappear in WK2 on iOS
    - http://trac.webkit.org/changeset/162644 [CSS] Remove CSS Custom Filters code and tests
    - http://trac.webkit.org/changeset/162582 [CSS][iOS][WK2] Support WebSelections in WK2 on iOS. `::selection`
    - http://trac.webkit.org/changeset/162213 [CSS] Add rendering support for `-webkit-text-align-last`
    - http://trac.webkit.org/changeset/162207 [CSS] Unprefix `text-emphasis` CSS properties
    - http://trac.webkit.org/changeset/162084 [CSS] Remove the CSS selector profiler.
    - http://trac.webkit.org/changeset/161696 [CSS] `word-spacing` property does not obey percentages
    - http://trac.webkit.org/changeset/161628 [CSS] Add support for blendmode to Core Animation layer. `-webkit-blend-mode: ...`
    - http://trac.webkit.org/changeset/159842 [CSS] Remove feature: CSS variables. The feature is unmaintained and it is getting in the way of refactoring. 
    - http://trac.webkit.org/changeset/159591 [CSS] Implement CSS `-webkit-alt` property (text alternative for generated content pseudo-elements `::before` and `::after`)
    - http://trac.webkit.org/changeset/159030 [CSS] Implement `white-space` property on simple line layout path. `white-space:pre-wrap`
    - http://trac.webkit.org/changeset/158389 [CSS] Move CSS3 text decoration implementation behind ENABLE(CSS3_TEXT_DECORATION)
    - http://trac.webkit.org/changeset/156391 [CSS][Masking] Implement luminance masking
    - http://trac.webkit.org/changeset/155546 [CSS] REGRESSION (143483): `overflow:hidden` doesn't quash big repaints from `text-indent: -9999px`
    - http://trac.webkit.org/changeset/155240 [CSS][Filter][CSS Animation] Interpolate between CSS `filter()` and cached images
    - http://trac.webkit.org/changeset/155179 [CSS][Filter][CSS Animation] Allow string as image reference on `filter()`
    - http://trac.webkit.org/changeset/154909 [CSS][CSS Animation] Animations should use double for key values, not floats (WebKit 537.67)
    - http://trac.webkit.org/changeset/154906 [CSS][Filter][CSS Animation] Image `filter()` function
    - http://trac.webkit.org/changeset/154875 [CSS][Masking] `-webkit-mask-repeat:` space does not work
    - http://trac.webkit.org/changeset/154858 [CSS] Implement `object-fit` CSS property
    - http://trac.webkit.org/changeset/154742 [CSS][Masking] Add `-webkit-mask-source-type` shorthand property.
    - http://trac.webkit.org/changeset/154711 [CSS] 100% cpu usage for `transition: opacity` animation
    - http://trac.webkit.org/changeset/154497 [CSS][HIDPI] Fix srcset's image candidate algorithm when DPR exceeds all candidates
    - http://trac.webkit.org/changeset/154430 [CSS][Filter] Setting `-webkit-filter:` in :active selector causes failure to redraw
    - http://trac.webkit.org/changeset/154375 [CSS][Canvas] Pass an image orientation data to CanvasRenderingContext2D#drawImage()
    - http://trac.webkit.org/changeset/154338 [CSS] Implement CSS3 `text-decoration` shorthand
    - http://trac.webkit.org/changeset/154174 [CSS][Masking] Add `-webkit-mask-source-type` property, with auto, alpha and luminance values
    - http://trac.webkit.org/changeset/154133 [CSS][Filter] `-webkit-filter()` Implement CSS Image filter() function
    - http://trac.webkit.org/changeset/154081 [CSS][Exclusions] Minimal support for using an image to define a shape
    - http://trac.webkit.org/changeset/153624 [CSS][HIDPI] Implement img element's srcset attribute
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152653 [CSS][SVG] Text with `text-overflow:ellipsis` and an SVG font do not render correctly
    - http://trac.webkit.org/changeset/152185 [CSS] `-webkit-line-break: after-white-space` sometimes truncates DOM on copy and paste
    - http://trac.webkit.org/changeset/151622 [CSS] `-webkit-backface-visibility` on a parent element stops `background-position` from updating
    - http://trac.webkit.org/changeset/151565 [CSS] Updating the `-webkit-background-blend-mode` property dynamically does not trigger a redraw of the element.
    - http://trac.webkit.org/changeset/151549 [CSS] Setting `overflow:hidden` on position:absolute does not repaint hidden content
    - http://trac.webkit.org/changeset/151510 [CSS] Skipping `{}`, `()` and `[]` blocks while error recovering in CSS
    - http://trac.webkit.org/changeset/151110 [CSS][Filter] REGRESSION (r143070): Overflow:scroll content does not get clipped properly when the parent box has CSS3 filter on.
    - http://trac.webkit.org/changeset/150941 [CSS] ` -webkit-text-underline-position` should not be inherited
    - http://trac.webkit.org/changeset/150862 [CSS][CSS Animation] Animations do not restart after exiting page cache
    - http://trac.webkit.org/changeset/150776 [CSS][var] `-webkit-var` prefix is case-sensitive
    - http://trac.webkit.org/changeset/150775 [CSS] `drop-shadow` filter with `overflow:hidden` child misbehaves.
    - http://trac.webkit.org/changeset/150631 [CSS] REGRESSION (r150399): Scrollbar missing for all overflow scroll
    - http://trac.webkit.org/changeset/150387 [CSS][Exclusions] Add CSS parsing support for image URI `shape-inside` and `shape-outside` values
    - http://trac.webkit.org/changeset/150239 [CSS][Transition] Regression: Event#stopPropagation() does not halt bubbling for webkitTransitionEnd
    - http://trac.webkit.org/changeset/150207 [CSS][var] CSS Variables are case-sensitive
    - http://trac.webkit.org/changeset/150136 [CSS] text-decoration-line now accepts "blink" as valid value
    - http://trac.webkit.org/changeset/150070 [CSS] Remove `::-webkit-distributed()`
    - http://trac.webkit.org/changeset/150039 [CSS][Flex] Regressions in flexbox layout caused by the flexing optimizations.
    - http://trac.webkit.org/changeset/149740 [CSS][var] Allow blank spaces before colon (:) on CSS variable definition
    - http://trac.webkit.org/changeset/149576 [CSS][CSS Animation] Animations and Transitions should not start when globally suspended
    - http://trac.webkit.org/changeset/149288 [CSS][CSS Animation] Animate clip `rect()` between different Length types
    - http://trac.webkit.org/changeset/149106 [CSS][CSS Animation] CSS parser: Add error recovery while parsing `@-webkit-keyframes` key values.
    - http://trac.webkit.org/changeset/148658 [CSS] Rendering `-webkit-hanging` value for `text-indent` from css3-text
    - http://trac.webkit.org/changeset/148582 [CSS][Exclusions] polygon `shape-inside` layout fails
    - http://trac.webkit.org/changeset/148414 [CSS] Parsing `-webkit-hanging` value for `text-indent` from css3-text
    - http://trac.webkit.org/changeset/148208 [CSS] Use CSS4 `image-rendering` to determing image scaling quality
    - http://trac.webkit.org/changeset/147513 [CSS] Rendering `-webkit-each-line` value for `text-indent` from css3-text
    - http://trac.webkit.org/changeset/147295 [CSS] Text representation of pseudo elements, `::-webkit-distributed`, is wrong in `CSSSelector::selectorText()`.
    - http://trac.webkit.org/changeset/147245 [CSS] `min-width`, `max-width` of `min-content`, `max-content` don't work correctly if width is specified
    - http://trac.webkit.org/changeset/146684 [CSS][Flex] REGRESSION (r146272): layout issues for flex boxes that have `-webkit-flex-wrap:` wrap
    - http://trac.webkit.org/changeset/146622 [CSS][Flex] REGRESSION: `-webkit-box-reflect` does not show on video elements
    - http://trac.webkit.org/changeset/146408 [CSS] Parsing `-webkit-each-line` value for `text-indent` from css3-text
    - http://trac.webkit.org/changeset/146104 [CSS] Add rendering support for `-webkit-text-underline-position`
    - http://trac.webkit.org/changeset/145785 [CSS] Add support for `text-decoration-color`
    - http://trac.webkit.org/changeset/143419 [CSS] 'round' not implemented in `border-image-repeat`
    - http://trac.webkit.org/changeset/142904 [CSS] Support the `ch` unit from css3-values
    - http://trac.webkit.org/changeset/142739 [CSS] Implement css-conditional's CSS.supports(), `@supports`

### CSS JIT
- WebKit 538.38
    - http://trac.webkit.org/changeset/169506 [CSS JIT] move two utility functions out of the properties-matcher section
    - http://trac.webkit.org/changeset/169480 [CSS JIT] Enable css jit by default on arm64.
    - http://trac.webkit.org/changeset/169479 [CSS JIT] Prepare css jit for arm64 and other architectures.
    - http://trac.webkit.org/changeset/169298 [CSS JIT] Apply backtracking optimization to adjacent backtracking
    - http://trac.webkit.org/changeset/169297 [CSS JIT] Make CSS JIT run on ARM64.
    - http://trac.webkit.org/changeset/168606 [CSS JIT] reduce cost of computing backtracking height
    - http://trac.webkit.org/changeset/168236 [CSS JIT] optimize direct / indirect adjacent's traversal backtracking
    - http://trac.webkit.org/changeset/167920 [CSS JIT] backtracking with current / parent element for child
    - http://trac.webkit.org/changeset/167557 [CSS JIT] Make the CSS JIT compile for ARM64
    - http://trac.webkit.org/changeset/167218 [CSS JIT] compile the `:nth-child()` pseudo class
    - http://trac.webkit.org/changeset/166862 [CSS JIT] add support for `:last-child` and `:only-child`
    - http://trac.webkit.org/changeset/166537 [CSS JIT] compile the `:first-child` pseudo class

### Multicolumn
- WebKit 538.38
    - http://trac.webkit.org/changeset/168380 [CSS][Multicolumn] Begin Removal of Old Multi-Column Code.
    - http://trac.webkit.org/changeset/168046 [CSS][Multicolumn] Enable new multi-column mode
    - http://trac.webkit.org/changeset/168024 [CSS][Multicolumn] Region offset not factored in when mapping to local coords
    - http://trac.webkit.org/changeset/167965 [CSS][Multicolumn] Implement support for compositing
    - http://trac.webkit.org/changeset/167910 [CSS][Multicolumn] event.offsetX/offsetY don't work correctly
    - http://trac.webkit.org/changeset/167808 [CSS][Multicolumn] Add support for offsetLeft and offsetTop.
    - http://trac.webkit.org/changeset/167335 [CSS][Multicolumn] Add support for `column-span:all`
    - http://trac.webkit.org/changeset/164649 [CSS][Multicolumn] `-webkit-column-break-inside:avoid` doesn't work

### CSS Shapes
- WebKit 538.38
    - http://trac.webkit.org/changeset/167518 [CSS Shapes] Add parsing support for gradients
    - http://trac.webkit.org/changeset/167132 [CSS Shapes] inset args and radial args should serialize to the simplest form
    - http://trac.webkit.org/changeset/166790 [CSS Shapes] Simplify Polygon implementation
    - http://trac.webkit.org/changeset/161980 [CSS Shapes] Shape images are now `<image>` types, not just URIs
    - http://trac.webkit.org/changeset/158044 [CSS Shapes] CORS-enabled fetch for shape image values
    - http://trac.webkit.org/changeset/154152 [CSS Shapes] Add support for `-webkit-shape-outside:` image values
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152122 [CSS Shapes] New positioning model: basic support for rectangle shape-outside
    - http://trac.webkit.org/changeset/151517 [CSS Shapes] rectangle and inset-rectangle do not properly handle rx and ry
    - http://trac.webkit.org/changeset/150904 [CSS Shapes] Support parsing inset-rectangle shapes

### CSS Regions
- WebKit 538.38
    - http://trac.webkit.org/changeset/168288 [CSS Regions] Elements with overflow:auto are not painted inside regions when following a float
    - http://trac.webkit.org/changeset/167215 [CSS Regions] Hit testing doesn't work in video
    - http://trac.webkit.org/changeset/159337 [CSS Regions] Implement visual overflow for first & last regions
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151777 [CSS Regions] Add new regionOversetChange event
    - http://trac.webkit.org/changeset/151647 [CSS Regions] `::before` and `::after` pseudo-elements are not displayed for regions
    - http://trac.webkit.org/changeset/151570 [CSS Regions][CSS Shapes] Respect bottom positioned shapes and content adjustment inside shapes
    - http://trac.webkit.org/changeset/151555 [CSS Regions] `-webkit-background-clip: text` does not clip the background in regions
    - http://trac.webkit.org/changeset/151554 [CSS Regions] Regions auto-height and absolute positioning bug
    - http://trac.webkit.org/changeset/151309 [CSS Regions] `getBoundingClientRect` wrong for inline content nodes
    - http://trac.webkit.org/changeset/150881 [CSS Regions] Content that has overflow: scroll cannot be scrolled by dragging the scroll thumbs with the mouse
    - http://trac.webkit.org/changeset/150868 [CSS Regions] Mouse over an element does not trigger :hover state for parent when the element is flowed in a region
    - http://trac.webkit.org/changeset/150383 [CSS Regions] Fix offsetLeft / offsetTop for elements inside named flow
    - http://trac.webkit.org/changeset/150375 [CSS Regions][CSS Exclusions] `shape-inside` on regions should respect positioned shapes and overflow
    - http://trac.webkit.org/changeset/149168 [CSS Regions] Hit testing is broken for absolutely positioned regions that have overflow: hidden

### CSS Blending
- WebKit 538.38
    - http://trac.webkit.org/changeset/168314 [CSS Blending] Webkit-blend-mode fails for accelerated parent with overflow:hidden
    - http://trac.webkit.org/changeset/168167 [CSS Blending] Remove support for non-separable blend modes from background-blend-mode
    - http://trac.webkit.org/changeset/167796 [CSS Blending] Incomplete body painting when using blend modes.
    - http://trac.webkit.org/changeset/167448 [CSS Blending] Remove the -webkit- prefix for `mix-blend-mode` and isolation CSS properties
    - http://trac.webkit.org/changeset/164795 [CSS Blending] Parse and implement the `-webkit-isolation` CSS property.
    - http://trac.webkit.org/changeset/164480 [CSS Blending] Refactor `-webkit-blend-mode` to `-webkit-mix-blend-mode`
    - http://trac.webkit.org/changeset/163955 [CSS Blending] Implement the software path of `-webkit-blend-mode` with Core Graphics.
    - http://trac.webkit.org/changeset/163633 [CSS Blending] Unprefix the `-webkit-background-blend-mode` property
    - http://trac.webkit.org/changeset/161965 [CSS Blending] Background layer with `-webkit-cross-fade` doesn't blend when having `-webkit-background-blending` applied.
    - http://trac.webkit.org/changeset/153702 [CSS Blending] Specifying background-image and `background-color` with opaque image doesn't trigger blending. The fix consists of adding a check whether blend mode is set in hasOpaqueImage.
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151566 [CSS Blending][SVG] Enable CSS Background blending for layers with SVGs.
    - http://trac.webkit.org/changeset/151547 [CSS Blending] Gradients don't blend with any of the layers behind.

### CSS Grid Layout
- WebKit 538.38
    - http://trac.webkit.org/changeset/169349 [CSS Grid Layout] Implementation of the "grid" shorthand.
    - http://trac.webkit.org/changeset/168108 [CSS Grid Layout] Clamping the number of repetitions in repeat()
    - http://trac.webkit.org/changeset/167993 [CSS Grid Layout] Enable runtime feature by default
    - http://trac.webkit.org/changeset/167799 [CSS Grid Layout] Implementation of the grid-template shorthand.
    - http://trac.webkit.org/changeset/163888 [CSS Grid Layout][calc] Support calc() breadth size type
    - http://trac.webkit.org/changeset/163547 [CSS Grid Layout] getComputedStyle() is wrong for `grid-definition-{columns|rows}`
    - http://trac.webkit.org/changeset/159808 [CSS Grid Layout] Support `grid-definition-{rows|columns}` repeat() syntax
    - http://trac.webkit.org/changeset/158744 [CSS Grid Layout] Add support for named grid areas
    - http://trac.webkit.org/changeset/157393 [CSS Grid Layout] Implement support for `<flex>`
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152479 [CSS Grid Layout] Rename `grid-{rows|columns}` to `grid-definition-{rows|columns}`
    - http://trac.webkit.org/changeset/146274 [CSS Grid Layout] Add parsing for `grid-auto-{row|column}`

### CSS Custom filter/Shaders
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151784 [CSS Shaders] Add WebCore files for CSS Shaders to CMakeLists.txt
    - http://trac.webkit.org/changeset/151513 [CSS Shaders] Animations and transitions should use validated custom programs
    - http://trac.webkit.org/changeset/149153 [CSS Shaders] Remove the meshType from the CustomFilterOperation
    - http://trac.webkit.org/changeset/148802 [CSS Custom filter] Parse color value for custom() function parameters
    - http://trac.webkit.org/changeset/148581 [CSS Shaders] Add a test with a vertex, fragment shader pair that compiles but don't link

### Subpixel rendering
- WebKit 538.38
    - http://trac.webkit.org/changeset/169515 [Subpixel rendering] Selection gap produces a pixel line overlap on inline boxes.
    - http://trac.webkit.org/changeset/169257 [Subpixel rendering] Make webkit-box-shadow painting subpixel aware.
    - http://trac.webkit.org/changeset/167129 [Subpixel rendering][WK1] Trail of cruft in redraw during animations.
    - http://trac.webkit.org/changeset/163171 [Subpixel rendering] Change RenderBoxModelObject's border functions' signature to support subpixel border painting.
    - http://trac.webkit.org/changeset/163159 [Subpixel rendering] Change drawRect()/drawLine() signature to support subpixel rendering.
    - http://trac.webkit.org/changeset/163156 [Subpixel rendering] Make RoundedRect layout unit aware.
    - http://trac.webkit.org/changeset/162742 [Subpixel rendering] layout Default style of input type=checkbox/radio (0.5ex) adds 1px extra margin on both left and right.
    - http://trac.webkit.org/changeset/162732 [Subpixel rendering] Make PaintInfo layout unit aware.

### Web Replay
- WebKit 538.38
    - http://trac.webkit.org/changeset/167261 [Web Replay] memoize fallback time values for document.lastModified
    - http://trac.webkit.org/changeset/167174 [Web Replay] code generator should consider enclosing class when computing duplicate type names
    - http://trac.webkit.org/changeset/167173 [Web Replay] consolidate decoding macros used in SerializationMethods
    - http://trac.webkit.org/changeset/167157 [Web Replay] memoize nondeterministic attributes of the Navigator interface
    - http://trac.webkit.org/changeset/167140 [Web Replay] CodeGeneratorJS should guard includes of replay-related headers
    - http://trac.webkit.org/changeset/167085 [Web Replay] memoize plugin data for navigator.mimeTypes and navigator.plugins
    - http://trac.webkit.org/changeset/166984 [Web Replay] memoize nondeterministic attributes of the Screen interface
    - http://trac.webkit.org/changeset/166880 [Web Replay] detect possible replay divergence from unexpected DOM event dispatches
    - http://trac.webkit.org/changeset/166856 [Web Replay] add methods to encode a frame's index based on its FrameTree position
    - http://trac.webkit.org/changeset/166851 [Web Replay] Enable WEB_REPLAY for PLATFORM(MAC)
    - http://trac.webkit.org/changeset/166811 [Web Replay] capture and replay wheel events and scroll commands
    - http://trac.webkit.org/changeset/166434 [Web Replay] add page-level setting to bypass the MemoryCache
    - http://trac.webkit.org/changeset/166006 [Web Replay] capture and replay mouse events
    - http://trac.webkit.org/changeset/164986 [Web Replay] upstream input storage, capture/replay machinery, and inspector domain


### DOM
- WebKit 538.38
    - http://trac.webkit.org/changeset/167818 [DOM] Crash applying editing commands from iframe onload event
    - http://trac.webkit.org/changeset/162062 [DOM] DocumentFragment should be constructable.
    - http://trac.webkit.org/changeset/158186 [DOM] Text selected with http://trac.webkit.org/changeset/161591 double-click gets unselected after DOM modification
    - http://trac.webkit.org/changeset/156692 [DOM] Remove support for DOMFileSystem
    - http://trac.webkit.org/changeset/154012 [DOM] NodeList.item() does not behave according to specification
    - http://trac.webkit.org/changeset/153955 [DOM] Define DOM_KEY_LOCATION_* constants on KeyboardEvent
    - http://trac.webkit.org/changeset/153905 [DOM] Add support for KeyboardEvent.location attribute
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151312 [DOM] Frame flattening: crash when child iframe is removed during beforeload.
    - http://trac.webkit.org/changeset/151100 [DOM] `<select>` element's text is clipped when a height is specified along with CSS line-height.
    - http://trac.webkit.org/changeset/151009 [DOM] selectionStart/selectionEnd return "obsolete" values when requested during "input" event
    - http://trac.webkit.org/changeset/150863 [DOM] REGRESSION (r150169): Images from file: URLs display after a delay even though they were preloaded by JavaScript
    - http://trac.webkit.org/changeset/148898 [DOM] Range.getClientRects() should not include rects for partially selected elements
    - http://trac.webkit.org/changeset/148614 [DOM] getAttribute does not behave correctly for mixed-case attributes on HTML elements
    - http://trac.webkit.org/changeset/148597 [DOM] execCommand("RemoveFormat") might remove format after the selection
    - http://trac.webkit.org/changeset/143386 [DOM] Support both MutationObserver and WebKitMutationObserver
    - http://trac.webkit.org/changeset/142701 [DOM][iOS] Enable PAGE_VISIBILITY_API

### DOM Event
- WebKit 538.38
    - http://trac.webkit.org/changeset/169466 [DOM Event][iOS] Need to notify the keyboard about every KeyDown event.
    - http://trac.webkit.org/changeset/168038 [DOM Event][iOS][WK2] Fix Page Visibility on iOS
    - http://trac.webkit.org/changeset/167867 [DOM EVent][Touch] TouchEvent is not handled after releasing any point among touched points.
    - http://trac.webkit.org/changeset/167805 [DOM Event][Touch][iOS] Web process is crashed during dispatching touchEvent created by JS.
    - http://trac.webkit.org/changeset/167698 [DOM Event][Touch][iOS][WK2] Split iOS touch event dispatch for the regular touch event dispatch
    - http://trac.webkit.org/changeset/165089 [DOM Event][iOS][WK2] WKScrollView should be able to cancel touches in content view
    - http://trac.webkit.org/changeset/164871 [DOM Event] MouseEvent.offsetX/Y should just return 0,0 for simulated clicks.
    - http://trac.webkit.org/changeset/164495 [DOM Event] 'mouseenter' mouse compat event not fired when listeners for touch events
    - http://trac.webkit.org/changeset/163558 [DOM Event] Wheel events don't latch to inner scrollable elements
    - http://trac.webkit.org/changeset/162755 [DOM Event] Improve latching behavior for wheel events
    - http://trac.webkit.org/changeset/154673 [DOM Event] Implement DOM3 wheel event
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/151815 [DOM Event] Enable DOM4 Events Constructor
    - http://trac.webkit.org/changeset/150861 [DOM Event] Drag to move DOM nodes does not work
    - http://trac.webkit.org/changeset/150695 [DOM Event] Unprefix Page Visibility API
    - http://trac.webkit.org/changeset/149173 [DOM Event] Mouseenter and mouseleave events not supported
    - http://trac.webkit.org/changeset/148088 [DOM Event] Add support for Page Visibility
    - http://trac.webkit.org/changeset/143560 [DOM Event] Mouseup event does not fire on Scroll Bar

### Shadow DOM
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150430 [Shadow DOM] Simplify Shadow DOM distribution code
    - http://trac.webkit.org/changeset/150192 [Shadow DOM] Disable the shadow DOM
    - http://trac.webkit.org/changeset/149786 [Shadow DOM] Disable SHADOW DOM feature in FeatureList.pm
    - http://trac.webkit.org/changeset/149596 [Shadow DOM] Shadow DOM should be disabled at compile time
    - http://trac.webkit.org/changeset/142855 [Shadow DOM] Implements a '::distributed()' pseudo element.

### SVG
- WebKit 538.38
    - http://trac.webkit.org/changeset/169522 [SVG] getBBox() returns (0,0) when width or height is zero.
    - http://trac.webkit.org/changeset/169368 [SVG] Remove special case for transparent SVG root layers
    - http://trac.webkit.org/changeset/169118 [SVG] Only set title on SVG documents
    - http://trac.webkit.org/changeset/168915 [SVG] element may reference arbitrary DOM element before running its insertion logic
    - http://trac.webkit.org/changeset/168674 [SVG] root element accepts background color but fails to repaint it
    - http://trac.webkit.org/changeset/168651 [SVG] `<svg>` with opacity and compositing double-applies its opacity
    - http://trac.webkit.org/changeset/168645 [SVG] outline property is broken and inefficient
    - http://trac.webkit.org/changeset/168358 [SVG][SVG2] Share "on"- event attributes with HTMLElement
    - http://trac.webkit.org/changeset/168350 [SVG] Adapt inline SVG sizing behavior to Firefox and Blink
    - http://trac.webkit.org/changeset/168313 [SVG][SVG2] tabindex support in SVG2
    - http://trac.webkit.org/changeset/164294 [SVG][CSS Blending] Add -webkit-blend-mode support for SVG.
    - http://trac.webkit.org/changeset/163453 [SVG] SVG preserveAspectRatio=none is not honored.
    - http://trac.webkit.org/changeset/163440 [SVG] Remove ENABLE(SVG) guards
    - http://trac.webkit.org/changeset/163286 [SVG] Fix context save/restore mistake spotted in SVGInlineTextBox::paintTextWithShadows
    - http://trac.webkit.org/changeset/162438 [SVG] Fix SVG animations which set rx or ry attributes
    - http://trac.webkit.org/changeset/161964 [SVG] Background-blend-mode doesn't work for an element with an SVG image as background and border-style or padding set.
    - http://trac.webkit.org/changeset/159559 [SVG] Cannot animate "points" attribute for <svg:polygon>
    - http://trac.webkit.org/changeset/156393 [SVG] Support kerning with SVG web fonts
    - http://trac.webkit.org/changeset/155178 [SVG] Support SVG filters on -webkit-filter() function
    - http://trac.webkit.org/changeset/154896 [SVG] SVG error parsing empty path
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152167 [SVG] Introduce SVGGraphicsElement IDL interface
    - http://trac.webkit.org/changeset/152105 [SVG][IOS] crash while navigating with SVG
    - http://trac.webkit.org/changeset/152020 [SVG] Speed up SVG sprites by only painting the source rect in SVGImage::draw
    - http://trac.webkit.org/changeset/151525 [SVG] Fix crashes due to failed ImageBuffer allocation. `SVGImage::drawPatternForContainer()`
    - http://trac.webkit.org/changeset/151265 [SVG] SVG objects are misplaced when SVG root has CSS transform.
    - http://trac.webkit.org/changeset/146515 [SVG] SVG text path referencing parent text infinite loops

### Font
- WebKit 538.38
    - http://trac.webkit.org/changeset/167046 [Font] Remove "System Font" from whitelisted DRT fonts and char width calculations
    - http://trac.webkit.org/changeset/165455 [Font] Add "System Font" to the list of whitelisted DRT fonts
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/150897 Share FontGlyphs
    - http://trac.webkit.org/changeset/149698 Support -webkit-system-font on OS X.
    - http://trac.webkit.org/changeset/149102 SVG: Fix viewBox animations on shapes with non-scaling-stroke.

### WebAnimation
- WebKit 538.38
    - http://trac.webkit.org/changeset/166535 [WebAnimation] Remove WEB_ANIMATIONS. (Remove this feature flag until we plan to implement).
    - http://trac.webkit.org/changeset/157479 [WebAnimation] Add ENABLE_WEB_ANIMATIONS flag

### Battery
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/149600 [Battery] Make the WebBatteryManagerProxy a supplement to the WebContext
    - http://trac.webkit.org/changeset/149063 [Battery] API won't return updated battery status until client calls didChangeBatteryStatus

### Vibration
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152070 [Vibration] cannot be canceled during pattern vibration.
    - http://trac.webkit.org/changeset/151727 [Vibration] can be canceled even if page visibility status is hidden

### WebView
- WebKit 538.38
    - http://trac.webkit.org/changeset/164618 Add WebViewGroup
    - http://trac.webkit.org/changeset/163404 Add back/forward related methods to WKWebView
    - http://trac.webkit.org/changeset/162087 Crash when multiple WebView instances have different PrivateBrowsing settings
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/149207 Layer-backed WebViews don't repaint content outside the visible area

### Web Notification
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/147979 [WebNotification][Chromium] Remove HTML Notification.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/notifications/NotificationCenter.idl
            - createNotification
            - checkPermission
            - requestPermission

### UI
- WebKit 538.38
    - iOS 8 β1 ではアドレスバーにIPアドレスを直接入力可能になりました
        - iOS 6 では正しく機能していたのですが、iOS 7 では http://192.168.1.1 の形で入力しないとアクセスできませんでした
    - http://trac.webkit.org/changeset/169245 [iOS][WK2] Add support for minimal-ui viewports
    - http://trac.webkit.org/changeset/167916 [UI][iOS][WK2] Restore the scroll position and scale from the HistoryItem (mostly)
    - http://trac.webkit.org/changeset/167517 [UI] REGRESSION ([r155700](http://trac.webkit.org/changeset/155700)): Pasting an image into content-editable regions is broken.
    - http://trac.webkit.org/changeset/166432 [UI][Mac] Enable async text input implementation
    - http://trac.webkit.org/changeset/166333 [UI] Hook up -webkit-overflow-scrolling:touch for iOS WK2
    - http://trac.webkit.org/changeset/165554 [UI][iOS][WK2] Crash on iPad when displaying a select element with options.
    - http://trac.webkit.org/changeset/165352 [UI][iOS][Wk2] Can't scroll after going back to page in page cache
    - http://trac.webkit.org/changeset/165116 [UI][iOS][WK2] support multi-select and select with groups for iPhone.
    - http://trac.webkit.org/changeset/165022 [UI][iOS][WK2] Text fields don't zoom in when focused
    - http://trac.webkit.org/changeset/163666 [UI][iOS][WK2] View Gestures (Swipe): Support for iOS
    - http://trac.webkit.org/changeset/161610 [UI][iOS] Enable async scrolling for iOS
    - http://trac.webkit.org/changeset/156546 [UI][Mac] Implement the media controls in JavaScript.
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/156257 [UI] iframe and scrollbar with "overflow:auto" should support autoscroll with mousedrag
    - http://trac.webkit.org/changeset/152335 [UI] Don't set z-index: 0 on lots of elements with -webkit-overflow-scrolling: touch
    - http://trac.webkit.org/changeset/152198 [UI] An element with -webkit-user-select: all should be selected on single click
    - http://trac.webkit.org/changeset/148508 [UI] REGRESSION(r148128): window.resizeTo doesn't work from Safari address bar.

### WebCrypto
- WebKit 538.38
    - http://trac.webkit.org/changeset/163025 [WebCrypto] Add a WebCrypto test to verify that BigInteger allows for leading zeroes
    - http://trac.webkit.org/changeset/160455 [WebCrypto] keys should support structured clone
    - http://trac.webkit.org/changeset/159966 [WebCrypto] Support WebCrypto AES-KW
    - http://trac.webkit.org/changeset/159944 [WebCrypto] Add support for WebCrypto RSA-OAEP
    - http://trac.webkit.org/changeset/159578 [WebCrypto] Use std::function callbacks in CryptoAlgorithm instead of JS promises
    - http://trac.webkit.org/changeset/159379 [WebCrypto] no longer uses sequences of ArrayBuffers
    - http://trac.webkit.org/changeset/159310 [WebCrypto] Implement raw format for WebCrypto key export
    - http://trac.webkit.org/changeset/159179 [WebCrypto] Disable WebCrypto on Mountain Lion
    - http://trac.webkit.org/changeset/159068 [WebCrypto] Support WebCrypto KeyPair interface
    - http://trac.webkit.org/changeset/158582 [WebCrypto] Implement generateKey for HMAC and AES-CBC
    - http://trac.webkit.org/changeset/158494 [WebCrypto] Implement remaining SHA variations for WebCrypto
    - http://trac.webkit.org/changeset/158427 [WebCrypto] Add a Mac WebCrypto implementation of HMAC importKey/sign/verify
    - http://trac.webkit.org/changeset/158396 [WebCrypto] Enable WebCrypto on Mac
    - http://trac.webkit.org/changeset/158387 [WebCrypto] Add SHA-1
    - http://trac.webkit.org/changeset/158485 [WebCrypto] Add WebCrypto AES-CBC

### Plugin
- WebKit 538.38
    - http://trac.webkit.org/changeset/168079 [Pligin][Video] Remove ENABLE_PLUGIN_PROXY_FOR_VIDEO
    - http://trac.webkit.org/changeset/167759 [Pligin][Flash][GTK] `wmode='transparent'` for flash plugin doesn't work

### Blink/Chromium/Android
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/167760 [Blink][Chromiun] Remove screenColorProfile(). Only chromium used screenColorProfile() since [r120789](http://trac.webkit.org/changeset/120789).
    - http://trac.webkit.org/changeset/149270 [Blink][Chromium] Remove Chromium code from Tools/BuildSlaveSupport
    - http://trac.webkit.org/changeset/147893 [Blink][Android] Remove the android code from WebCore
    - http://trac.webkit.org/changeset/146724 [Blink][Chromium] Implement Web Speech Synthesis for Chromium
    - http://trac.webkit.org/changeset/146639 [Blink][Chromium] Remove Android platform expectations from Chromium TestExpectations.
    - http://trac.webkit.org/changeset/143735 [Blink][Android] Add support for emulating legacy Android WebView 'setInitialScale' method

### Web Timing
- WebKit 538.38
    - http://trac.webkit.org/changeset/169082 [Web Timing] Collect web timing data on iOS.
    - http://trac.webkit.org/changeset/167377 [Web Timing] Add WEB_TIMING support

### Other

- WebKit 538.38
    - http://trac.webkit.org/changeset/169445 [GTK] Add HighDPI support for non-accelerated compositing contents
    - http://trac.webkit.org/changeset/169380 Remove BLOB guards
    - http://trac.webkit.org/changeset/168839 Remove CSS_STICKY_POSITION guards
    - http://trac.webkit.org/changeset/167872 [EFL] Remove indexedDB's dependency on leveldb and disable indexedDB
    - http://trac.webkit.org/changeset/167786 Rename "IMAGE_CONTROLS" feature to "SERVICE_CONTROLS"
    - http://trac.webkit.org/changeset/167632 [DataCue][Mac] implement WebKitDataCue
        ```js
        window.webkitDataCue
        ```

    - http://trac.webkit.org/changeset/167503 [iOS][WK2] Make window.scroll() and window.scrollBy() work
    - http://trac.webkit.org/changeset/167502 [bmalloc] Added an XSmall line size
    - http://trac.webkit.org/changeset/167488 Remove NETWORK_INFO support
    - http://trac.webkit.org/changeset/167480 origin spoofing possible (HTTP Origin, postMessage event.origin) due to inappropriate URL escape sequence decoding
    - http://trac.webkit.org/changeset/166950 [bmalloc] Added bmalloc to the WebKit workspace.
    - http://trac.webkit.org/changeset/166947 [bmalloc] Build bmalloc on iOS too
    - http://trac.webkit.org/changeset/166893 [bmalloc] Initial commit.
    - http://trac.webkit.org/changeset/166667 Let's benchmark malloc
    - http://trac.webkit.org/changeset/166385 [iOS][WK2] Share network process code between iOS and Mac
    - http://trac.webkit.org/changeset/166384 [iOS] Add support for AirPlay picker in WK2 for iOS.
    - http://trac.webkit.org/changeset/165998 [iOS] asynchronous media callbacks should happen on the web thread
    - http://trac.webkit.org/changeset/165014 [iOS][WK2] Support IOS Accessibility in WK2
    - http://trac.webkit.org/changeset/164807 speechSynthesis.speak of a zero length utterance kills future speech
    - http://trac.webkit.org/changeset/163701 Remove unused ENABLE(REPAINT_THROTTLING) flag.
    - http://trac.webkit.org/changeset/163602 [iOS][WK2] should use accelerated drawing by default, except in the simulator
        - Turn full-page accelerated drawing on for iOS, except the simulator which doesn't support it.
        - Turn canvas accelerated drawing on for all platforms except the iOS simulator, for the same reason.
        - The defaults remain the same for non-iOS platforms.
    - http://trac.webkit.org/changeset/163588 [iOS][WK2] can't access the GPU
    - http://trac.webkit.org/changeset/163483 Remove ENABLE(DIRECTORY_UPLOAD).
    - http://trac.webkit.org/changeset/163440 Remove ENABLE(SVG) guards
    - http://trac.webkit.org/changeset/163079 Remove the ACCELERATED_COMPOSITING flag
    - http://trac.webkit.org/changeset/162839 Remove repaint throttling. Nowadays we throttle layer flushes. This code is unnecessary.
    - http://trac.webkit.org/changeset/162837 Remove repaint throttling. Nowadays we throttle layer flushes. This code is unnecessary.
    - http://trac.webkit.org/changeset/161597 Remove blackberry from WebCore/platform
    - http://trac.webkit.org/changeset/161591 Remove the WebKit layer of the Blackberry port
    - http://trac.webkit.org/changeset/153928 Bootstrap canvas profiler
    - http://trac.webkit.org/changeset/152911 OSX: ePub: Unable to select text in vertical Japanese book
- WebKit 537.51 (iOS 7 相当)
    - http://trac.webkit.org/changeset/152529 Workaround for x86 optimizer bug in MSVC 2012.
    - http://trac.webkit.org/changeset/152207 REGRESSION(151586): multipart/x-mixed-replace images are broken
    - http://trac.webkit.org/changeset/151858 GraphicsContext3DNEON.h cannot be found on Windows and does not need to be found.
    - http://trac.webkit.org/changeset/150840 Disable some feature flags.
        + Disabled flags:
            * ENABLE_CSS_COMPOSITING
            * ENABLE_CSS_EXCLUSIONS
            * ENABLE_CSS_SHADERS
            * ENABLE_IFRAME_SEAMLESS
            * ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED
            * ENABLE_SHARED_WORKERS
    - http://trac.webkit.org/changeset/148782 WWDC session videos don’t play at developer.apple.com
    - http://trac.webkit.org/changeset/148757 Remove the OpenVG backend
    - http://trac.webkit.org/changeset/148439 Schedule rendering at regular interval (60fps)
    - http://trac.webkit.org/changeset/147470 [Skia] Enable GPU-accelerated Skia path for FEComposite filter.
    - http://trac.webkit.org/changeset/144043 Implement JIT on Windows 64 bits