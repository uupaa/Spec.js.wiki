[WebKit Changeset](http://trac.webkit.org/) にある情報を元に、次期 iOS に搭載される可能性の高いトピックをピックアップしています。

以下のリンクも参照してください。

- [Version table](./iOS-and-WebKit-version-table)
- [Feature define](./iOS-7-and-8-Feature-Define)
- [iOS 8.x](./iOS-8.x-Changesets)
- [iOS 7.x](./iOS-7.x-Changesets)

# WebKit1(WK1) と WebKit2(WK2) について

- WebKit1 と WebKit2 には互換性がありません
- WebKit1 は iOS の UIWebView が利用しています
- WebKit2 は Mobile Safari が[利用しています](http://steps.dodgson.org/b/2012/03/28/webkit2-and-other-approaches/)

## WebKit Changesets

iOS 7 以降の changeset です。重複や重要度の低い changeset はスキップしています

<!-- 今 175395 (10/30) まで調査済み -->

## diff
- iOS 8.0.2 ▶ 8.1.0 の差分
    - なし

- iOS 8.0 ▶ 8.0.2 の差分
    - [JavaScript](#javascirpt)
        - [173851](http://trac.webkit.org/changeset/173851) [Cocoa] Add UI delegate callback when window.close() is called
        - [173839](http://trac.webkit.org/changeset/173839) Simple ES6 feature: Number constructor extras.
            - Number.EPSILON
            - Number.MAX_SAFE_INTEGER
            - Number.MIN_SAFE_INTEGER
            - Number.isFinite
            - Number.isInteger
            - Number.parseFloat
            - Number.parseInt
        - [173761](http://trac.webkit.org/changeset/173761) Simple ES6 feature:String prototype additions.
            - String#startWith
            - String#endWith
            - String#contains
    - [WebGL](#webgl)
        - [173776](http://trac.webkit.org/changeset/173776) Multithreaded WebGL is a bad idea - remove it.
        - [173323](http://trac.webkit.org/changeset/173323) Increase number of maximum active WebGL contexts.
    - [IndexedDB](#indexeddb)
        - [173324](http://trac.webkit.org/changeset/173324) IDB version changed events should have a valid eventType().
    - [WebAudio](#webaudio)
        - [172816](http://trac.webkit.org/changeset/172816) WebAudio FFT analysis uses incorrect scaling.
    - [Canvas](#canvas)
        - [172871](http://trac.webkit.org/changeset/172871) Google Canvas2D maps are too slow and uncontrollable with Safari with full screen mode.
    - [HTML](#html)
        - [172989](http://trac.webkit.org/changeset/172989) FileReader cannot read files selected with `<input type="file">` in iOS 8
        - [172914](http://trac.webkit.org/changeset/172914) Merge r172317 - HTML `<sub>` and `<sup>` elements do not work in some 64-bit builds.
    - [Render](#render)
        - [172832](http://trac.webkit.org/changeset/172832) overflow:scroll elements should support rubber-banding.
        - [172797](http://trac.webkit.org/changeset/172797) Dashed/dotted borders do not paint.
    - [CSS](#css-generic)
        - [173572](http://trac.webkit.org/changeset/173572) Unprefix the flexbox CSS properties.
        - [173294](http://trac.webkit.org/changeset/173294) CSS filter on a compositing layer should not cause unncessary backing store allocation.
    - [CSS Selector](#css-selector)
        - [173328](http://trac.webkit.org/changeset/173328) Update the current matching of :read-only and :read-write to the latest spec.
        - [172833](http://trac.webkit.org/changeset/172833) REGRESSION: CSS not() selector does not work when it appears after or within @supports.
        - [172826](http://trac.webkit.org/changeset/172826) Implement the :placeholder-shown pseudo-class from Selectors Level 4.
    - [Promise](#promise)
        - [173681](http://trac.webkit.org/changeset/173681) Drop Promise.cast.
    - [Blink](#blink)
        - [172883](http://trac.webkit.org/changeset/172883) Remove LevelDB.
    - [XMLHttpRequest](#xmlhttprequest)
        - [173254](http://trac.webkit.org/changeset/173254) XMLHttpRequest always defaults Content-Type to application/xml, while it should depend on data type
    - [WebSotcket](#websocket)
        - [173848](http://trac.webkit.org/changeset/173848) WebSocket crash when a connection is closed from server side.
    - [Other](#other)
        - [173651](http://trac.webkit.org/changeset/173651) Add [Wayland](http://ja.wikipedia.org/wiki/Wayland)Display.

## Index

- HTML5
    - [JavaScript](#javascript)
        - [ES6](#es6)
        - [Promises](#promises)
    - [WebWorkers](#webworkers)
    - [Web Replay](#web-replay)
    - [Web Notification](#web-notification)
    - [Web Crypto](#web-crypto)
    - [Web Timing](#web-timing)
    - [Pointer Lock](#pointer-lock)
- Storage
    - [Application Cache](#applicationcache)
    - [Web Storage](#webstorage)
    - [Web SQL](#websql)
    - [Disk Quota](#quota)
- Network
    - [XMLHttpRequest](#xmlhttprequest)
    - [Web Socket](#websocket)
- [Media](#media-video-audio)
    - [WebAudio](#webaudio)
    - [Graphics](#graphics)
    - [Canvas](#canvas)
    - [WebGL](#webgl)
    - [SVG](#svg)
- [UI](#ui)
- [WebView](#webview)
- [Render](#render)
    - [HTML](#html)
    - [Font](#font)
    - [Web Animation](#web-animation)
- [CSS](#css-generic)
    - [CSS Selector](#css-selector)
    - [CSS JIT](#css-jit)
    - [CSS Multicolumn](#css-multicolumn)
    - [CSS Shapes](#css-shapes)
    - [CSS Regions](#css-regions)
    - [CSS Blending](#css-blending)
    - [CSS Grid Layout](#css-grid-layout)
    - [CSS Custom filter/Shaders](#css-custom-filter-Shaders)
- [DOM](#dom)
    - [DOM Event](#dom-event)
    - [Shadow DOM](#shadow-dom)
- Hardware
    - [Battery](#Battery)
    - [Vibration](#vibration)
    - [Game Pad API](#game-pad-api)
- [Other](#other)
    - [Plugin](#plugin)
    - [Blink](#blink), [Chromium](#chromium), [Android](#android)


### Web Inspector
- latest
    - [172404](http://trac.webkit.org/changeset/172404) console.profile shouldn't stop auto-recorded profiles

### JavaScript
- latest
    - [174049](http://trac.webkit.org/changeset/174049) Simple ES6 feature: Number constructor extras
        - Number.isNaN
        - Number.isSafeInteger
    - [174036](http://trac.webkit.org/changeset/174036) Disable function.arguments
    - [173851](http://trac.webkit.org/changeset/173851) [Cocoa] Add UI delegate callback when window.close() is called
    - [173839](http://trac.webkit.org/changeset/173839) Simple ES6 feature: Number constructor extras.
        - Number.EPSILON
        - Number.MAX_SAFE_INTEGER
        - Number.MIN_SAFE_INTEGER
        - Number.isFinite
        - Number.isInteger
        - Number.parseFloat
        - Number.parseInt
    - [173761](http://trac.webkit.org/changeset/173761) Simple ES6 feature:String prototype additions.
        - String#startWith
        - String#endWith
        - String#contains
    - [172380](http://trac.webkit.org/changeset/172380) JSC Lexer is allowing octals 08 and 09 in strict mode functions
- WebKit 600.1.4 (iOS 8 相当)
    - [171323](http://trac.webkit.org/changeset/171323) [TypedArray] new Int32Array(new ArrayBuffer(100), 1, 1) shouldn't throw an error that says "RangeError: Byte offset and length out of range of buffer"
    - [170063](http://trac.webkit.org/changeset/170063) Avoid synchronous layout in window.scrollTo(0,0) when already at (0,0)
    - [169316](http://trac.webkit.org/changeset/169316) Object.prototype.toString() should use cached strings for null/undefined.
    - [169299](http://trac.webkit.org/changeset/169299) [iOS][WK2] REGRESSION (iOS WebKit2): requestAnimationFrame fires more than once between layer tree commits
    - [169017](http://trac.webkit.org/changeset/169017) navigator.hardwareConcurrency
    - [167951](http://trac.webkit.org/changeset/167951) String.prototype.trim removes U+200B from strings.
    - [167584](http://trac.webkit.org/changeset/167584) Add Element.matches, the standard name for webkitMatchesSelector
        - Element.matches
        - Element.webkitMatchesSelector

        ```js
        <span id="lower1">lower 1</span>
        document.querySelector("lower1").webkitMatchesSelector("#lower1")
        ```

    - [167481](http://trac.webkit.org/changeset/167481) [iOS][WK2] Implement support for screen.{availHeight, availWidth, height, width} in WebKit2 for iOS.
        - screen.availHeight
        - screen.availWidth
        - screen.height
        - screen.width
    - [167272](http://trac.webkit.org/changeset/167272) [Function#bind] `Function.prototype.bind` itself is too slow
    - [167249](http://trac.webkit.org/changeset/167249) [Array#concat] `Array.prototype.concat` should allocate output storage only once.
    - [167199](http://trac.webkit.org/changeset/167199) [Function#bind] Rewrite `Function.prototype.bind` as a builtin
    - [167165](http://trac.webkit.org/changeset/167165) [Function#bind] Rollout - Rewrite `Function.prototype.bind` as a builtin
    - [167020](http://trac.webkit.org/changeset/167020) [Function#bind] Rewrite `Function.prototype.bind` as a builtin
    - [164924](http://trac.webkit.org/changeset/164924) Optimized `querySelector(All)` when selector contains #id
    - [164835](http://trac.webkit.org/changeset/164835) Slow cases for function.apply and function.call should not require vm re-entry
    - [164819](http://trac.webkit.org/changeset/164819) `Math.{max, min}()` must not return after first NaN value
    - [164738](http://trac.webkit.org/changeset/164738) [Function#apply] `Function.prototype.apply` has a bad time with the spread operator
    - [164139](http://trac.webkit.org/changeset/164139) [Array#...] Implement a few more Array prototype functions in JS
    - [163960](http://trac.webkit.org/changeset/163960) Make it possible to implement JS builtins in JS
    - [163321](http://trac.webkit.org/changeset/163321) Simplified name scope creation for function expressions. 3X speedup on js/regress/script-tests/function-with-eval.js.
    - [163208](http://trac.webkit.org/changeset/163208) [URL] Implement (most of) URL API
    - [163024](http://trac.webkit.org/changeset/163024) Remove ENABLE(JAVASCRIPT_DEBUGGER) guards
    - [159679](http://trac.webkit.org/changeset/159679) Remove ENABLE_WORKERS
    - [158877](http://trac.webkit.org/changeset/158877) DOMTokenList::add can add duplicated values if arguments had duplicated values
    - [158714](http://trac.webkit.org/changeset/158714) `getComputedStyle(x).lineHeight` is affected by zooming
    - [158663](http://trac.webkit.org/changeset/158663) HTMLCollection should not be NodeList
    - [158628](http://trac.webkit.org/changeset/158628) Implement base64url encoding from RFC 4648
    - [154881](http://trac.webkit.org/changeset/154881) `setAttributeNode()` does not set the new value to an existing attribute if specified attribute is in a different case.
    - [154614](http://trac.webkit.org/changeset/154614) `document.body.scrollTop` & `document.documentElement.scrollTop` differ cross-browser.
    - [152859](http://trac.webkit.org/changeset/152859) Make `atob()` / `btoa()` argument non optional
- WebKit 537.51 (iOS 7 相当)
    - [152554](http://trac.webkit.org/changeset/152554) `Range.getClientRects()` not working correctly for partially contained vertically styled text nodes
    - [152380](http://trac.webkit.org/changeset/152380) Guard remaining calls to decodeURIComponent with a try/catch.
    - [152005](http://trac.webkit.org/changeset/152005) getComputedStyle().width wrong after text changed
    - [151951](http://trac.webkit.org/changeset/151951) Add support for `document.currentScript`
    - [151877](http://trac.webkit.org/changeset/151877) `screen.availWidth` always returns width of primary display
    - [150883](http://trac.webkit.org/changeset/150883) `String(new Date(2010,10,1))` is wrong in KRAT, YAKT
    - [150659](http://trac.webkit.org/changeset/150659) We broke `!(0/0)`
    - [150469](http://trac.webkit.org/changeset/150469) dispatchEvent call can execute javascript and blow away endRoot from underneath
    - [150015](http://trac.webkit.org/changeset/150015) `requestAnimationFrame` performance issues
    - [149152](http://trac.webkit.org/changeset/149152) Fix problems with processing negative zero on DFG.
    - [146704](http://trac.webkit.org/changeset/146704) Add runtime setting for hidden page DOM timer throttling and CSS animation suspension
    - [145628](http://trac.webkit.org/changeset/145628) [Array#sort] `Array.prototype.sort` should at least try to be PTIME even when the array is in some bizarre mode
    - [144647](http://trac.webkit.org/changeset/144647) `getComputedStyle` not implemented for `-webkit-columns` shorthand
    - [144485](http://trac.webkit.org/changeset/144485) `getComputedStyle` not implemented for `-webkit-column-rule` shorthand

### ES6
- WebKit 600.1.4 (iOS 8 相当)
    - [170517](http://trac.webkit.org/changeset/170517) [iOS] iOS 8 beta 2 ES6 'Set' clear() broken.
    - [169751](http://trac.webkit.org/changeset/169751) In a certain app state, Array.prototype.filter() returns incorrect results
    - [169598](http://trac.webkit.org/changeset/169598) ArrayIterator should not be exposed in Safari 8
    - [169162](http://trac.webkit.org/changeset/169162) Array.prototype.find and findIndex should skip holes
    - [167797](http://trac.webkit.org/changeset/167797) Implement Array.prototype.find()
    - [167380](http://trac.webkit.org/changeset/167380) Simple ES6 feature: `Array.prototype.fill`
    - [167189](http://trac.webkit.org/changeset/167189) Math.fround() should be an intrinsic
    - [165795](http://trac.webkit.org/changeset/165795) Implement Math.hypot
    - [165047](http://trac.webkit.org/changeset/165047) Implement Number.prototype.clz()
    - [160876](http://trac.webkit.org/changeset/160876) Implement ArrayBuffer.isView
    - [159031](http://trac.webkit.org/changeset/159031) Implement Set iterators
    - [159008](http://trac.webkit.org/changeset/159008) Add Map Iterators
    - [158929](http://trac.webkit.org/changeset/158929) Map.forEach crashes on deleted values
    - [158793](http://trac.webkit.org/changeset/158793) Support iteration of the Arguments object. `for (... of arguments)`
    - [158401](http://trac.webkit.org/changeset/158401) Implement basic ES6 Math functions
    - [157545](http://trac.webkit.org/changeset/157545) Implement ES6 spread operator. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator
    - [156791](http://trac.webkit.org/changeset/156791) Implement Array key, value and entries iterators
    - [156785](http://trac.webkit.org/changeset/156785) [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) Implement prefixed-destructuring assignment. `var [a, b] = [b, a];`
    - [156910](http://trac.webkit.org/changeset/156910) Support `for-of syntax
    - [155473](http://trac.webkit.org/changeset/155473) Support WeakMap
    - [155008](http://trac.webkit.org/changeset/155008) Support structured clone of Map and Set
    - [154916](http://trac.webkit.org/changeset/154916) Implement ES6 Set class
    - [154861](http://trac.webkit.org/changeset/154861) Implement ES6 Map object
    - [154630](http://trac.webkit.org/changeset/154630) Object.defineProperty should be able to create a PropertyDescriptor where m_attributes == 0
- WebKit 537.51 (iOS 7 相当)
    - [149159](http://trac.webkit.org/changeset/149159) Add support for Math.imul

### Promises
- latest
    - [173681](http://trac.webkit.org/changeset/173681) Drop Promise.cast.
- WebKit 600.1.4 (iOS 8 相当)
    - [164722](http://trac.webkit.org/changeset/164722) ENABLE_PROMISES is improperly specified as ENABLE_PROMISE in Features.pm
    - [164396](http://trac.webkit.org/changeset/164396) Convert Promise.prototype.catch to be a built-in
    - [161365](http://trac.webkit.org/changeset/161365) Implement Promise.all()
    - [161330](http://trac.webkit.org/changeset/161330) Implement Promise.race()
    - [161241](http://trac.webkit.org/changeset/161241) Update Promises to the → https://github.com/domenic/promises-unwrapping spec
    - [158317](http://trac.webkit.org/changeset/158317) Add a way to fulfill promises from DOM code
    - [154847](http://trac.webkit.org/changeset/154847) Add ENABLE guards for Promises
    - [154670](http://trac.webkit.org/changeset/154670) Revert "Add support for Promises"
    - [154629](http://trac.webkit.org/changeset/154629) Add support for Promises

### ApplicationCache
- latest
    - [173419](http://trac.webkit.org/changeset/173419) Application Cache Storage: failed to execute statement "DELETE FROM CacheGroups" error "no such table: CacheGroups".
- WebKit 600.1.4 (iOS 8 相当)
    - [169208](http://trac.webkit.org/changeset/169208) [iOS][WK2] Application cache is broken
    - [166847](http://trac.webkit.org/changeset/166847) REGRESSION (NetworkProcess): Subresources fail to load from AppCache
    - [166844](http://trac.webkit.org/changeset/166844) REGRESSION (r163914): Application cache cannot be used in main frame
    - [162789](http://trac.webkit.org/changeset/162789) Remove more unnecessary #if PLATFORM(IOS)s in ApplicationCacheStorage.cpp
    - [161665](http://trac.webkit.org/changeset/161665) Possible crash in ApplicationCache::removeResource.
    - [158450](http://trac.webkit.org/changeset/158450) Expose setApplicationCacheOriginQuota via window.internals
- WebKit 537.51 (iOS 7 相当)
    - [151099](http://trac.webkit.org/changeset/151099) Webkit crashes while loading content from Application Cache.
    - [149733](http://trac.webkit.org/changeset/149733) Crash when loading link to audio file. Do not access a null pointer frame.

### WebStorage
- WebKit 600.1.4 (iOS 8 相当)
    - [171661](http://trac.webkit.org/changeset/171661) [WK2] Crash when accessing window.localStorage after calling window.close()
    - [170471](http://trac.webkit.org/changeset/170471) Don't allow sudden termination while writing to local storage.
    - [163212](http://trac.webkit.org/changeset/163212) Expose creation and modification times for LocalStorage
- WebKit 537.51 (iOS 7 相当)
    - [150543](http://trac.webkit.org/changeset/150543) Fix crash when closing a page that's trying to access session storage
    - [149680](http://trac.webkit.org/changeset/149680) Each local storage database should know its origin
    - [148716](http://trac.webkit.org/changeset/148716) Dispatch local storage events
    - [148695](http://trac.webkit.org/changeset/148695) Differentiate between creating local storage maps and session storage maps

### IndexedDB
- latest
    - [175378](http://trac.webkit.org/changeset/175378) IndexedDB is deleting data when a PK is shared amongst two objectStores
    - [173324](http://trac.webkit.org/changeset/173324) IDB version changed events should have a valid eventType().
    - [172603](http://trac.webkit.org/changeset/172603) IndexedDB should respect SchemeRegistry's database access setting.
    - [172193](http://trac.webkit.org/changeset/172193) IDB transactions never reset if the Web Process ends before cleaning up

### WebSQL
- WebKit 600.1.4 (iOS 8 相当)
    - [170303](http://trac.webkit.org/changeset/170303) [Cocoa] No way to grant storage quotas for WebSQL
    - [169587](http://trac.webkit.org/changeset/169587) [SQLite] WebKit should adopt journal_mode=wal for all SQLite databases.
- WebKit 537.51 (iOS 7 相当)
    - [151248](http://trac.webkit.org/changeset/151248) forces 16-bit strings
    - [144760](http://trac.webkit.org/changeset/144760) Improve robustness of WebSQL quota management.
    - [144006](http://trac.webkit.org/changeset/144006) Need a more robust WebSQL disk usage computation.

### Disk Quota
- WebKit 600.1.4 (iOS 8 相当)
- WebKit 537.51 (iOS 7 相当)
    - [146764](http://trac.webkit.org/changeset/146764) Support Quota API in Workers.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/quota/WorkerNavigatorStorageQuota.idl?rev=146764
        - navigator.webkitTemporaryStorage
        - navigator.webkitTemporaryStorage.queryUsageAndQuota

### XMLHttpRequest
- latest
    - [175053](http://trac.webkit.org/changeset/175053) XMLHttpRequest should support attribute responseURL as per latest XHR spec.
    - [173552](http://trac.webkit.org/changeset/173552) The overrideMimeType in XMLHttpRequest should throw the exception.
    - [173254](http://trac.webkit.org/changeset/173254) XMLHttpRequest always defaults Content-Type to application/xml, while it should depend on data type
- WebKit 600.1.4 (iOS 8 相当)
    - [170960](http://trac.webkit.org/changeset/170960) overrideMimeType() should be able to change encoding in HEADERS RECEIVED state
    - [170530](http://trac.webkit.org/changeset/170530) open method must uppercase only standard method types.
    - [170534](http://trac.webkit.org/changeset/170534) XHR should keep attributes on instance.
    - [165229](http://trac.webkit.org/changeset/165229) status and statusText throw DOM Exception 11 when the state is UNSENT or OPENED.
    - [163915](http://trac.webkit.org/changeset/163915) should not send DNT header
    - [163444](http://trac.webkit.org/changeset/163444) performs too many copies for ArrayBuffer results
    - [163022](http://trac.webkit.org/changeset/163022) Have XHR.getResponseHeader() return null and XHR.getAllResponseHeader() return the empty string in initial ready states
    - [161051](http://trac.webkit.org/changeset/161051) status and statusText throw DOM Exception 11 when the state is UNSENT or OPENED.
    - [158333](http://trac.webkit.org/changeset/158333) XHR.response is null when requesting empty file as arraybuffer
    - [154992](http://trac.webkit.org/changeset/154992) Support the "json" responseType and JSON response entity in XHR (WebKit 537.68)
    - [154800](http://trac.webkit.org/changeset/154800) Stop throwing DOM exceptions in internal 'XMLHttpRequest' response getters
    - [153553](http://trac.webkit.org/changeset/153553) Reuse of XMLHttpRequests causes character corruption in response text
- WebKit 537.51 (iOS 7 相当)
    - [150938](http://trac.webkit.org/changeset/150938) WebKit should expose HSTS APIs to determine whether a host is in the HSTS cache and to reset HSTS policies

### WebSocket
- latest
    - [173848](http://trac.webkit.org/changeset/173848) WebSocket crash when a connection is closed from server side.
- WebKit 600.1.4 (iOS 8 相当)
- WebKit 537.51 (iOS 7 相当)
    - [150991](http://trac.webkit.org/changeset/150991) Fix double hash lookup in WebSocket::connect loop
    - [148968](http://trac.webkit.org/changeset/148968) Return type of send() should be void if hybi-10 protocol is chosen

### WebWorkers
- WebKit 600.1.4 (iOS 8 相当)
    - [167436](http://trac.webkit.org/changeset/167436) Add INDEXED_DATABASE_IN_WORKERS
    - [156277](http://trac.webkit.org/changeset/156277) SharedWorkerProcess code is dead
    - [152885](http://trac.webkit.org/changeset/152885) WorkerGlobalScope should support onoffline/ononline event handlers
- WebKit 537.51 (iOS 7 相当)
    - [152100](http://trac.webkit.org/changeset/152100) Remove [NoInterfaceObject] from WorkerGlobalScope
    - [151956](http://trac.webkit.org/changeset/151956) Update AbstractWorker, http://trac.webkit.org/changeset/165740and SharedWorker to match the specification
    - [151169](http://trac.webkit.org/changeset/151169) Automatically generate WorkerContext constructor attributes
    - [150664](http://trac.webkit.org/changeset/150664) Global constructors exposed in worker environment have wrong attributes
    - [146764](http://trac.webkit.org/changeset/146764) [Quota] Support Quota API in Workers
    - [146633](http://trac.webkit.org/changeset/146633) [Quota][Chromium] Support Quota API in Worker

### Media/Video/Audio
- latest
    - [172828](http://trac.webkit.org/changeset/172828) WebkitWebProcess crashing navigating away from ogg video element.
    - [171973](http://trac.webkit.org/changeset/171973) Support both window and view based video fullscreen.
- WebKit 600.1.4 (iOS 8 相当)
    - [172657](http://trac.webkit.org/changeset/172657) Implement a maximum buffer size for SourceBuffer.
    - [171081](http://trac.webkit.org/changeset/171081) [iOS] Some videos play as inline audio-only content.
    - [170815](http://trac.webkit.org/changeset/170815) [iOS] Prevent page zoom if it started in the video element
    - [170485](http://trac.webkit.org/changeset/170485) [iOS] no need to deactivate audio session
    - [170336](http://trac.webkit.org/changeset/170336) HTMLMediaElement seek algorithm should allow cancelling previous seeks.
    - [170075](http://trac.webkit.org/changeset/170075) [Audio][iOS][Background] enable background audio in WK2
    - [169743](http://trac.webkit.org/changeset/169743) [MediaStream] Add getTracks() support to MediaStream.
    - [169611](http://trac.webkit.org/changeset/169611) [MediaStream] MediaStream.addTrack should not check for tracks ended state.
    - [169596](http://trac.webkit.org/changeset/169596) [iOS] allow UA to specify network interface
    - [168169](http://trac.webkit.org/changeset/168169) [Video] Pause playback on exit fullscreen when inline playback not allowed.
    - [168125](http://trac.webkit.org/changeset/168125) [Video][Audio][iOS] audio and video should automatically play to active external device
    - [168075](http://trac.webkit.org/changeset/168075) [Video][iOS] do not pause video when entering background while playing to external device
    - [167962](http://trac.webkit.org/changeset/167962) [Video][Mac][iOS] Support caption activation via JS webkitHasClosedCaptions method
        - document.createElement("video").webkitClosedCaptionsVisible
        - document.createElement("video").webkitHasClosedCaptions
    - [167750](http://trac.webkit.org/changeset/167750) [Video][MediaStream] Implement MediaStream active attribute
    - [167670](http://trac.webkit.org/changeset/167670) [Vidoe][Mac] Begin implementation of video using Media Foundation.
    - [167282](http://trac.webkit.org/changeset/167282) [Mac] video.currentTime is sometimes negative.
    - [167153](http://trac.webkit.org/changeset/167153) [Video][iOS][WK2] Videos should animate into and out of fullscreen.
    - [167057](http://trac.webkit.org/changeset/167057) [iOS] Media controls should resize as the user zooms
    - [167044](http://trac.webkit.org/changeset/167044) [Video] Enable fullscreen captions selection
    - [166939](http://trac.webkit.org/changeset/166939) [Video][iOS] Consecutive videos in full screen display only black
    - [166892](http://trac.webkit.org/changeset/166892) [Video][Audio][iOS] MediaDocument should allow autoplay
    - [166423](http://trac.webkit.org/changeset/166423) [Video][Audio] Implement support for SourceBuffer.remove()
    - [166268](http://trac.webkit.org/changeset/166268) [iOS] Enable caption support in full screen.
    - [166247](http://trac.webkit.org/changeset/166247) [iOS] Playing video does not disable display sleep.
    - [164174](http://trac.webkit.org/changeset/164174) Setting currentTime on HTMLMediaElement with media controller should throw exception.
    - [164142](http://trac.webkit.org/changeset/164142) Add support for specced event handlers to HTMLMediaElement
    - [163958](http://trac.webkit.org/changeset/163958) Update the HTML Media Capture implementation.
    - [162145](http://trac.webkit.org/changeset/162145) Allow MediaSessionManager to restrict inline `<video>` playback
    - [161280](http://trac.webkit.org/changeset/161280) [Video][Audio][iOS] Enable JavaScript Media Controls on iOS.
    - [159363](http://trac.webkit.org/changeset/159363) HTMLMediaElement should not throw an exception from setCurrentTime or fastSeek.
    - [159208](http://trac.webkit.org/changeset/159208) Add support for HTMLMediaElement.fastSeek()
    - [158870](http://trac.webkit.org/changeset/158870) Crash in HTMLMediaElement::contextDestroyed
    - [158760](http://trac.webkit.org/changeset/158760) Add "id" attribute to TextTrack
    - [158599](http://trac.webkit.org/changeset/158599) [Video] Add a setting to disable video plugin proxy support in HTMLMediaElement.
    - [158527](http://trac.webkit.org/changeset/158527) [Video][Audio] Remove HTMLMediaElement.initialTime
    - [158112](http://trac.webkit.org/changeset/158112) Remove HTMLMediaElement.startTime
    - [154944](http://trac.webkit.org/changeset/154944) [Audio] Volume slider value should be 0 when audio is muted
    - [154921](http://trac.webkit.org/changeset/154921) [Video] with object-fit: cover can spill outside the box
    - [153431](http://trac.webkit.org/changeset/153431) REGRESSION(148300) GIFs not reanimated after resumeActiveDOMObjectAndAnimations
- WebKit 537.51 (iOS 7 相当)
    - [151684](http://trac.webkit.org/changeset/151684) [Video] element delays document load event for ~ 3 seconds
    - [151512](http://trac.webkit.org/changeset/151512) [Video] Allow for toggling fullscreen on `<video>` elements
    - [151003](http://trac.webkit.org/changeset/151003) [Video] WebKit's Enter Full Screen for `<video>` elements isn't working
    - [150971](http://trac.webkit.org/changeset/150971) HTMLMediaElement will not unthrottle page when playback stops for nreasons other than user-initiated pause.
    - [150651](http://trac.webkit.org/changeset/150651) [Video][Mac] Set the default audio buffer size to a large value for &lt;video&gt; elements.
    - [150066](http://trac.webkit.org/changeset/150066) [Video] cannot seek after video finished
    - [149237](http://trac.webkit.org/changeset/149237) [Audio][QuickTime] REGRESSION (r147261): Audio controls background not displayed after loading audio file
    - [149232](http://trac.webkit.org/changeset/149232) [Video] playback has corruption on the edges of the video
    - [149111](http://trac.webkit.org/changeset/149111) [Audio] Add audio/speex MIME type as supported
    - [148099](http://trac.webkit.org/changeset/148099) [Video][Audio] Update all float attributes in HTMLMediaElement to double

### WebAudio
- WebKit latest
    - [172816](http://trac.webkit.org/changeset/172816) WebAudio FFT analysis uses incorrect scaling.
    - [172657](http://trac.webkit.org/changeset/172657) [MSE] Implement a maximum buffer size for SourceBuffer
- WebKit 600.1.4 (iOS 8 相当)
    - [167309](http://trac.webkit.org/changeset/167309) ScriptProcessorNode is garbage collected while still active if unreachable (breaks multiple webaudio test)
    - [167131](http://trac.webkit.org/changeset/167131) "playbackTime" parameter is not present in AudioProcessingEvent Interface as per W3C spec
    - [159931](http://trac.webkit.org/changeset/159931) Fix a crash in the webaudio source provider when the audio track is going away.
    - [155112](http://trac.webkit.org/changeset/155112) Precision updates in WebAudio.
    - [152846](http://trac.webkit.org/changeset/152846) Only the first call to 'stop' method of AudioBufferSourceNode must be entertained.
    - [152702](http://trac.webkit.org/changeset/152702) Add support for WaveShaperNode.oversample
- WebKit 537.51 (iOS 7 相当)
    - [152489](http://trac.webkit.org/changeset/152489) Update Exception handling in WebAudio.
    - [151914](http://trac.webkit.org/changeset/151914) WaveTable name has changed to PeriodicWave
    - [151606](http://trac.webkit.org/changeset/151606) REGRESSION (r150651): Web Audio doesn't work at all (silence or squawks) on Mountain Lion
    - [151558](http://trac.webkit.org/changeset/151558) Avoid unwanted thread hops in ScriptProcessorNode when 'onaudioprocess' listener is not set.
    - [151302](http://trac.webkit.org/changeset/151302) Restrict WebAudio from playing when disallowed by page.
    - [151301](http://trac.webkit.org/changeset/151301) [iOS] Upstream iOS WebAudio behavior restrictions.
    - [151101](http://trac.webkit.org/changeset/151101) 'onended' event is not received in AudioBufferSourceNode and OscillatorNode.
    - [150905](http://trac.webkit.org/changeset/150905) Support the 'onended' EventListener property for AudioBufferSourceNode and OscillatorNode.
    - [150810](http://trac.webkit.org/changeset/150810) Made AudioNode an EventTarget
    - [150663](http://trac.webkit.org/changeset/150663) Remove custom code for webkitAudioContext global constructor getter
    - [149175](http://trac.webkit.org/changeset/149175) Remove reduplicative addInput() in AnalyserNode.
    - [148566](http://trac.webkit.org/changeset/148566) Repeated use of decodeAudioData() causes leak
    - [148170](http://trac.webkit.org/changeset/148170) Replace ENABLE_LEGACY_WEB_AUDIO preprocessor statements in IDL files with Conditional attribute
    - [147491](http://trac.webkit.org/changeset/147491) Add support for using ARM FFT in WebAudio
    - [144720](http://trac.webkit.org/changeset/144720) Add audio hardware support for multi-channel by implementing AudioDestinationNode.maxChannelCount
    - [144402](http://trac.webkit.org/changeset/144402) Implement the memory report on IPP FFTFrame on Web Audio
    - [144235](http://trac.webkit.org/changeset/144235) Implement channel up-mixing and down-mixing rules

### Graphics
jpeg/png/gif/webp

- WebKit 600.1.4 (iOS 8 相当)
    - [163928](http://trac.webkit.org/changeset/163928) [GIF] animations should be suspended when outside of viewport
- WebKit 537.51 (iOS 7 相当)
    - [150666](http://trac.webkit.org/changeset/150666) [GIF] Animated GIFs don't repaint after TiledCoreAnimationDrawingArea un-suspends painting
    - [149033](http://trac.webkit.org/changeset/149033) [JPEG][BlackBerry] Add support for JPEG image quality during encoding.
    - [147048](http://trac.webkit.org/changeset/147048) [Webp] Add webp image color profile support

### Canvas
- latest
    - [173709](http://trac.webkit.org/changeset/173709) Unreviewed. Use a power-of-2 image size instead so that WebGL tests won’t complain.
    - [173591](http://trac.webkit.org/changeset/173591) CanvasRenderingContext2D should update the computed style while setting the font.
    - [172871](http://trac.webkit.org/changeset/172871) Google Canvas2D maps are too slow and uncontrollable with Safari with full screen mode.
        - Canvas のGPUアクセラレーションがOFFになる条件が変更。2048px 固定からOSが返すIOSurfaceGetPropertyMaximum の値になった
        - https://developer.apple.com/library/mac/documentation/Miscellaneous/Reference/IOSurfaceAPI_header_reference/Reference/reference.html#//apple_ref/c/func/IOSurfaceGetPropertyMaximum
        - http://answers.unity3d.com/questions/563094/mobile-max-texture-size.html
        - これにより、2048px 以上の Canvas を生成すると GPUアクセラレーションモード を OFF に出来るというワークアラウンドな知識はもはや通用しない
- WebKit 600.1.4 (iOS 8 相当)
    - [172723](http://trac.webkit.org/changeset/172723) Implement CanvasRenderingContext2D [direction](http://www.whatwg.org/specs/web-apps/current-work/multipage/scripting.html#dom-context-2d-direction) attribute
    - [172119](http://trac.webkit.org/changeset/172119) [iOS] strokeRect does not honor lineJoin.
    - [170872](http://trac.webkit.org/changeset/170872) [iOS] Turn on accelerated drawing for WebKit2 by default
        - DEFAULT_ACCELERATED_DRAWING_ENABLED
        - DEFAULT_CANVAS_USES_ACCELERATED_DRAWING
    - [170675](http://trac.webkit.org/changeset/170675) [iOS] Subsampled JPEG images do not draw correctly via the canvas APIs.
    - [169484](http://trac.webkit.org/changeset/169484) Remove redundant GraphicsContext::drawImage() function.
    - [168092](http://trac.webkit.org/changeset/168092) Calling createPattern with a broken image must throw an invalidstate error
    - [167451](http://trac.webkit.org/changeset/167451) Remove CANVAS_PATH where possible
    - [167248](http://trac.webkit.org/changeset/167248) Optimize Canvas fill and drawImage with SourceIn, DestinationIn, SourceOut, and DestinationAtop using transparencyLayer.
    - [167123](http://trac.webkit.org/changeset/167123) Optimize Canvas fill and drawImage with SourceIn, DestinationIn, SourceOut, and DestinationAtop using transparencyLayer.
    - [166836](http://trac.webkit.org/changeset/166836) stroke and strokeRect with SourceIn, DestinationIn, SourceOut, DestinationAtop and Copy have errors
    - [166746](http://trac.webkit.org/changeset/166746) lineDashOffset does not handle negative numbers correctly
    - [166660](http://trac.webkit.org/changeset/166660) Enable the CANVAS_PATH feature for Windows.
    - [166246](http://trac.webkit.org/changeset/166246) Implement ImageData constructors and WebWorkers exposure
    - [165976](http://trac.webkit.org/changeset/165976) Canvas methods clip/fill/stroke should not except 0 argument
    - [165927](http://trac.webkit.org/changeset/165927) Implement isPointInPath and isPointInStroke with Path2D argument
    - [165910](http://trac.webkit.org/changeset/165910) Implement method addPath for Path2D. ` new Path2D().addPath(new Path2D())`
    - [165651](http://trac.webkit.org/changeset/165651) Refactor Path to Path2D and remove currentPath
    - [155596](http://trac.webkit.org/changeset/155596) Canvas fillText and measureText handle ideographic spaces differently
    - [155137](http://trac.webkit.org/changeset/155137) Rename supportsContext to probablySupportsContext
    - [154819](http://trac.webkit.org/changeset/154819) canvas drawing on itself doesn't work with accelerated canvas
    - [154316](http://trac.webkit.org/changeset/154316) Canvas putImageData is not working as expected.  ImageBufferCairo::putImageArray didn't perform pre-multiply in case of zero alpha value.  If the alpha value is not 255, image data should always be pre-multiplied.
    - [153961](http://trac.webkit.org/changeset/153961) memory corruption with putImageData and accelerated canvas.
- WebKit 537.51 (iOS 7 相当)
    - [151298](http://trac.webkit.org/changeset/151298) Expose HTMLCanvasElement supportsContext
    - [150137](http://trac.webkit.org/changeset/150137) Remove an overloaded strokeRect in &lt;canvas&gt;
    - [150040](http://trac.webkit.org/changeset/150040) toDataURL can return an empty image in some cases
    - [149723](http://trac.webkit.org/changeset/149723) Make optional arguments in CanvasRenderingContext2D match the spec.
    - [149504](http://trac.webkit.org/changeset/149504) border-radius clipping a canvas does not always clip
    - [149261](http://trac.webkit.org/changeset/149261) [Mac] Disable canvas backing store scaling (HIGH_DPI_CANVAS)
    - [148859](http://trac.webkit.org/changeset/148859) Division by zero in CSSGradientValue::addStops()
    - [143505](http://trac.webkit.org/changeset/143505) Enable CANVAS_PATH flag
    - [143502](http://trac.webkit.org/changeset/143502) [Chromium] Add runtime flag for CanvasPath

### WebGL
- latest
    - [174915](http://trac.webkit.org/changeset/174915) Use glFinish instead of glFlush when drawing WebGL output to screen.
    - [174855](http://trac.webkit.org/changeset/174855) Calling glReadPixels with BGRA format on an NVIDIA machine with an opaque context returns the wrong alpha values.
    - [174744](http://trac.webkit.org/changeset/174744) glReadPixels on NVIDIA cards returns the wrong values for the alpha channel when alpha is off.
    - [174414](http://trac.webkit.org/changeset/174414) Safari 8 on OSX 10.10 does not run WebGL in Retina HiDPI mode.
    - [173776](http://trac.webkit.org/changeset/173776) Multithreaded WebGL is a bad idea - remove it.
    - [173323](http://trac.webkit.org/changeset/173323) Increase number of maximum active WebGL contexts.
- WebKit 600.1.4 (iOS 8 相当)
    - [170718](http://trac.webkit.org/changeset/170718) Fix crash when glsl expressions are too complex.
    - [170849](http://trac.webkit.org/changeset/170849) [iOS] Fix crash with too many nested glsl functions.
    - [170295](http://trac.webkit.org/changeset/170295) [iOS] Fix video in WebGL.
    - [170285](http://trac.webkit.org/changeset/170285) [iOS] Use WebGLLayer rather than PlatformLayer in GraphicsContext3D
    - [170271](http://trac.webkit.org/changeset/170271) WebGL layer may use GC3D after free with remote layer hosting
    - [170128](http://trac.webkit.org/changeset/170128) [iOS] Fixed WEBGL_compressed_texture_pvrtc.
    - [169730](http://trac.webkit.org/changeset/169730) [iOS] Fix EXT_shader_texture_lod.
    - [169714](http://trac.webkit.org/changeset/169714) [iOS] Implement OES_vertex_array_object for iOS.
    - [169654](http://trac.webkit.org/changeset/169654) [iOS] Float texture extension has a slightly different name
    - [169601](http://trac.webkit.org/changeset/169601) Enable WebGL on Windows.
    - [168639](http://trac.webkit.org/changeset/168639) Implement EXT_shader_texture_lod in WebGL.
    - [167126](http://trac.webkit.org/changeset/167126) need error checking after texture uploads
    - [167109](http://trac.webkit.org/changeset/167109) need error checking after texture and buffer uploads in some cases
    - [166563](http://trac.webkit.org/changeset/166563) Enable MSAA support for WebGL Canvas
    - [164607](http://trac.webkit.org/changeset/164607) Disabled WebGL on WinCairo. WebGL has not worked on WinCairo since [r163079](http://trac.webkit.org/changeset/163079)
    - [164468](http://trac.webkit.org/changeset/164468) Remove unused chromium stuff in Extensions3D
    - [163646](http://trac.webkit.org/changeset/163646) doesn't update with remotely hosted layers
    - [163181](http://trac.webkit.org/changeset/163181) Guard GLContextEGL::platformContext() with USE(3D_GRAPHICS)
    - [163127](http://trac.webkit.org/changeset/163127) WebGL load policy should be queried for the top level document.
    - [162565](http://trac.webkit.org/changeset/162565) Implement ANGLE_instanced_arrays
    - [162085](http://trac.webkit.org/changeset/162085) Validation function for compressed formats incorrect
    - [162031](http://trac.webkit.org/changeset/162031) WebGLRenderingContext::validateCompressedTexDimensions improperly calculates values
    - [162000](http://trac.webkit.org/changeset/162000) Add support for handling WebGL load policies.
    - [161907](http://trac.webkit.org/changeset/161907) Invalid range checking in WebGLRenderingContext::validateTexFuncLevel
    - [161789](http://trac.webkit.org/changeset/161789) Revise typed array implementations to match ECMAScript and WebGL Specification
    - [161702](http://trac.webkit.org/changeset/161702) Revise typed array implementations to match ECMAScript and WebGL Specification
    - [161693](http://trac.webkit.org/changeset/161693) iOS doesn't have `<OpenGL/gl.h>` fix iOS build.
    - [161688](http://trac.webkit.org/changeset/161688) Implement OES texture half float linear
    - [161684](http://trac.webkit.org/changeset/161684) Correct uniform input validation for texture sampler uniform
    - [161274](http://trac.webkit.org/changeset/161274) Revise WebGL DataView test to match ECMAScript Draft Specification
    - [160567](http://trac.webkit.org/changeset/160567) Check for global variable precision mismatch between vertex and fragment shaders.
    - [160119](http://trac.webkit.org/changeset/160119) Support for texImage2D of type HALF_FLOAT_OES
    - [160030](http://trac.webkit.org/changeset/160030) Implement OES texture float linear
    - [157843](http://trac.webkit.org/changeset/157843) Implement a software rendering option on Mac
    - [157647](http://trac.webkit.org/changeset/157647) Unable to upload <img src="foo.svg"> as WebGL texture
    - [157138](http://trac.webkit.org/changeset/157138) Support unprefixed WebGL context creation
    - [156352](http://trac.webkit.org/changeset/156352) Implement symbol name hashing for WebGL shaders
    - [155409](http://trac.webkit.org/changeset/155409) Allow multithreaded OpenGL contexts
    - [155379](http://trac.webkit.org/changeset/155379) Enable WebGL for OS X nightlies
    - [155189](http://trac.webkit.org/changeset/155189) WebGL rendering is slow.
    - [154793](http://trac.webkit.org/changeset/154793) CoreGraphics can provide greyscale image data
- WebKit 537.51 (iOS 7 相当)
    - [152531](http://trac.webkit.org/changeset/152531) REGRESSION(r151957): WebGL textures do not show
    - [151226](http://trac.webkit.org/changeset/151226) Support using GLContext from multiple threads
    - [146820](http://trac.webkit.org/changeset/146820) WEBGL_compressed_texture_pvrtc needs implementation
    - [146795](http://trac.webkit.org/changeset/146795) Enabled canvas.getContext("webgl") on Desktop Chrome
    - [144535](http://trac.webkit.org/changeset/144535) Support for texImage2D of type HALF_FLOAT_OES with ArrayBufferView.

### HTML
- latest
    - [172989](http://trac.webkit.org/changeset/172989) FileReader cannot read files selected with `<input type="file">` in iOS 8
    - [172914](http://trac.webkit.org/changeset/172914) Merge r172317 - HTML `<sub>` and `<sup>` elements do not work in some 64-bit builds.
    - [172796](http://trac.webkit.org/changeset/172796) Ignore usemap attributes without '#' in img element
    - [172600](http://trac.webkit.org/changeset/172600) srcset with w descriptor doesn't behave as expected when sizes is not supported.
    - [172317](http://trac.webkit.org/changeset/172317) HTML `<sub>` and `<sup>` elements do not work in some 64-bit builds
- WebKit 600.1.4 (iOS 8 相当)
    - [170576](http://trac.webkit.org/changeset/170576) Add support for HTMLImageElement's sizes attribute. `<img sizes=...>`
    - [169660](http://trac.webkit.org/changeset/169660) [iOS] Support pasting HTML
    - [169637](http://trac.webkit.org/changeset/169637) Align srcset parser with recent spec changes
    - [169570](http://trac.webkit.org/changeset/169570) [META][iOS] Start ignoring common bogus viewport parameters
        - http://trac.webkit.org/changeset/169570/trunk/Source/WebCore/dom/ViewportArguments.cpp

        ```js
        // A large amount of pages are using the viewport width=device-width + scaling parameters incorrectly. 
        // This has become so pervasive that the vast majority of those pages render better without viewport meta tag than with it. 
        // Clearing the width is a workaround for the most common incorrect viewports. :( 
        ```

    - [168428](http://trac.webkit.org/changeset/168428) Default argument to HTMLTableElement.insertRow() should be -1
    - [168390](http://trac.webkit.org/changeset/168390) Default argument to HTMLTableRowElement.insertCell() should be -1
    - [168365](http://trac.webkit.org/changeset/168365) Default argument to HTMLTableSectionElement.insertRow() should be -1
    - [168180](http://trac.webkit.org/changeset/168180) [iOS][WK2] File Upload Support. `<input type="file">`
    - [167569](http://trac.webkit.org/changeset/167569) Crashes in HTMLFormElement::submit.
    - [163427](http://trac.webkit.org/changeset/163427) Remove `<iframe seamless>` support.
    - [162260](http://trac.webkit.org/changeset/162260) Remove ENABLE_THREADED_HTML_PARSER defines everywhere
    - [162253](http://trac.webkit.org/changeset/162253) Remove HTMLParserThread
    - [162251](http://trac.webkit.org/changeset/162251) Remove files only used by the threaded HTML parser
    - [160072](http://trac.webkit.org/changeset/160072) bgColor, setBgColor, alinkColor, setAlinkColor, and etc... on HTMLBodyElement are useless
    - [159610](http://trac.webkit.org/changeset/159610) Hoist `<template>` to head when found between `</head>` and `<body>` for consistency with `<script>`
    - [159550](http://trac.webkit.org/changeset/159550) Enable HTMLTemplateElement on Mac port
    - [156381](http://trac.webkit.org/changeset/156381) Remove `<content>`
    - [154308](http://trac.webkit.org/changeset/154308) `input[type=range]`: Fix a crash by changing input type in 'input' event handler
    - [153647](http://trac.webkit.org/changeset/153647) `<input type="search">` doesn't correctly handle the "size" attribute
- WebKit 537.51 (iOS 7 相当)
    - [150102](http://trac.webkit.org/changeset/150102) REGRESSION(r147548): Broken comboboxes
    - [149151](http://trac.webkit.org/changeset/149151) Ignore invalid regular expressions for `input[pattern]`.
    - [145772](http://trac.webkit.org/changeset/145772) `<template>` EOF should unwind the stack of template insertion modes iteratively

### Render
- latest
    - [174971](http://trac.webkit.org/changeset/174971) Introduce an isCSSAnimated flag on RenderElement for performance
    - [174716](http://trac.webkit.org/changeset/174716) REGRESSION (Safari 7.1/8.0): Border-radius and overflow hidden renders incorrectly.
    - [173741](http://trac.webkit.org/changeset/173741) Improve fullscreen video rotation animation.
    - [172832](http://trac.webkit.org/changeset/172832) overflow:scroll elements should support rubber-banding.
    - [172797](http://trac.webkit.org/changeset/172797) Dashed/dotted borders do not paint.
- WebKit 600.1.4 (iOS 8 相当)
    - [172153](http://trac.webkit.org/changeset/172153) Text-shadow with (0, 0) offset and radius = 0 is ugly.
    - [171101](http://trac.webkit.org/changeset/171101) [iOS] Don't progressively re-render tiles while pinch-zooming under memory pressure.
    - [170830](http://trac.webkit.org/changeset/170830) [GIF] Don't throttle layer flushes when the main resource is a GIF
    - [170282](http://trac.webkit.org/changeset/170282) Make offset from ancestor computation explicit by moving it to the callers.
    - [169715](http://trac.webkit.org/changeset/169715) REGRESSION: missing underline under CJK text
    - [169300](http://trac.webkit.org/changeset/169300) [iOS][WK2] The page scale factor randomly resets to initial scale when editing
    - [168830](http://trac.webkit.org/changeset/168830) GIF animations don't restart after scrolling on iOS WebKit1
    - [168424](http://trac.webkit.org/changeset/168424) REGRESSION: Animated GIF inside compositing layer never resumes animation when scrolled back into view
    - [167694](http://trac.webkit.org/changeset/167694) Do not paint border image when the border rect is empty.
    - [167598](http://trac.webkit.org/changeset/167598) REGRESSION ([r160908](http://trac.webkit.org/changeset/160908)): Safari doesn't draw rotated images properly first time
    - [167498](http://trac.webkit.org/changeset/167498) Worse animation performance on pages with 3D transforms
    - [167266](http://trac.webkit.org/changeset/167266) Run filter animations in the UI process with UI-side compositing
    - [165918](http://trac.webkit.org/changeset/165918) REGRESSION(r156316): Scrollbar on a large document is broken
    - [165740](http://trac.webkit.org/changeset/165740) Safari should not render a cell if the `<td>` is empty
    - [157056](http://trac.webkit.org/changeset/157056) Animated images are not restarted when page visibility changes
    - [153701](http://trac.webkit.org/changeset/153701) Background doesn't fully repaint when body has margins.
- WebKit 537.51 (iOS 7 相当)
    - [151772](http://trac.webkit.org/changeset/151772) `background-color` and `text-decoration` are not preserved when merging paragraphs
    - [151624](http://trac.webkit.org/changeset/151624) Fixed backgrounds in composited layers not repainted on scrolling
    - [151623](http://trac.webkit.org/changeset/151623) Painting of fixed background images is wrong in composited layers
    - [151327](http://trac.webkit.org/changeset/151327) REGRESSION: Lines jump up and down while typing Chinese or Japanese
    - [149918](http://trac.webkit.org/changeset/149918) REGRESSION (r14568http://trac.webkit.org/changeset/1615910): No box shadow rendered on element with positioned child that obscures it

### CSS Generic
- latest
    - [174191](http://trac.webkit.org/changeset/174191) Add support for midpoint to CSS gradients
    - [172711](http://trac.webkit.org/changeset/172711) calc() doesn't work for SVG CSS properties
    - [172620](http://trac.webkit.org/changeset/172620) Preserve editing style for `-webkit-tap-highlight-color` on all ports that enable ENABLE_TOUCH_EVENTS
    - [172192](http://trac.webkit.org/changeset/172192) Implement parsing for CSS scroll snap points
    - [172033](http://trac.webkit.org/changeset/172033) Fixing calc() parameter parsing in cubic-bezier functions
    - [173572](http://trac.webkit.org/changeset/173572) Unprefix the flexbox CSS properties.
    - [173295](http://trac.webkit.org/changeset/173295) border-radius should not force layer backing store.
    - [173294](http://trac.webkit.org/changeset/173294) CSS filter on a compositing layer should not cause unncessary backing store allocation.
- WebKit 600.1.4 (iOS 8 相当)
    - [172524](http://trac.webkit.org/changeset/172524) [Text] Add rendering support for the none value of text-justify property.
    - [172220](http://trac.webkit.org/changeset/172220) Compile scrollbar pseudoclass css selectors.
    - [171886](http://trac.webkit.org/changeset/171886) [Font Loading] Rename document.fontloader to document.fonts
    - [171690](http://trac.webkit.org/changeset/171690) [Font Loading] Update Font Loading Code.
    - [170746](http://trac.webkit.org/changeset/170746) [iOS] Removing an element with CSS `-webkit-overflow-scrolling:` touch breaks subsequent touch events.
    - [170690](http://trac.webkit.org/changeset/170690) Improve behavior of `position:sticky` on zoomed pages
    - [170568](http://trac.webkit.org/changeset/170568) [iOS][WK2] position:fixed inside accelerated overflow:scroll is jumpy.
    - [170541](http://trac.webkit.org/changeset/170541) [iOS][WK2] Fix touch-scrollable elements with overflow:scroll on just one axis, and RTL scrolling.
    - [170307](http://trac.webkit.org/changeset/170307) [Clip] CSS clip property should make layers non-opaque
    - [170198](http://trac.webkit.org/changeset/170198) [WK2] Make -webkit-overflow-scrolling:touch work in iframes (breaks MSWord previews)
    - [169474](http://trac.webkit.org/changeset/169474) [Mac] Support `-apple-system-font` on OS X. Guard on both family names: `-apple-system-font` and `-webkit-system-font`
    - [169430](http://trac.webkit.org/changeset/169430) [iOS][WK2] Improve behavior of position:fixed inside accelerated overflow-scroll
    - [169408](http://trac.webkit.org/changeset/169408) [iOS][WK2] Prepare for position:sticky support inside accelerated overflow-scroll with WK2
    - [169407](http://trac.webkit.org/changeset/169407) vw/vh units used as font/line-height values don't scale with the viewport
    - [169223](http://trac.webkit.org/changeset/169223) [iOS] Enable `-apple-system-` styled elements to respond to system font size changes.
    - [169024](http://trac.webkit.org/changeset/169024) Input `::selection` pseudo class does not work leading to hidden selection
    - [168440](http://trac.webkit.org/changeset/168440) [iOS] Acclerated `-webkit-overflow-scrolling` broken in WK1
    - [168190](http://trac.webkit.org/changeset/168190) [iOS][WK2] Don't create backing store for `-webkit-overflow-scrolling:touch` that can't scroll
    - [168119](http://trac.webkit.org/changeset/168119) [Render] Don't always make backing store for `-webkit-backface-visibility:hidden`
    - [167749](http://trac.webkit.org/changeset/167749) [iOS][WK2] Missing content inside long `-webkit-overflow-scrolling:touch`
    - [167740](http://trac.webkit.org/changeset/167740) [iOS][WK2] Make `-webkit-overflow-scrolling:touch` work
    - [166967](http://trac.webkit.org/changeset/166967) [SVG] Fix CSS transform handling when zoomed
    - [166883](http://trac.webkit.org/changeset/166883) Split CSS Selectors pseudo class and pseudo elements
    - [166860](http://trac.webkit.org/changeset/166860) [calc] Rework CSS calc logic, fixing some reference count mistakes in Length
    - [164629](http://trac.webkit.org/changeset/164629) Switch from prefixed CSS gradient to unprefixed. `-webkit-linear-gradient` → `linear-gradient`
    - [164526](http://trac.webkit.org/changeset/164526) Inner text element should not use `-webkit-user-modify`
    - [164501](http://trac.webkit.org/changeset/164501) Disallow the use of `-webkit-user-modify` on shadow pseudo elements
    - [164120](http://trac.webkit.org/changeset/164120) [iOS][WK2] Cannot scroll to the bottom of the page when the keyboard is on the screen
    - [164115](http://trac.webkit.org/changeset/164115) Implement `text-decoration-skip:auto`
    - [164061](http://trac.webkit.org/changeset/164061) css3-text Support `-webkit-text-decoration-skip:` objects
    - [163919](http://trac.webkit.org/changeset/163919) [iOS][WK2] Support WebSelections in WK2 on iOS.
    - [163916](http://trac.webkit.org/changeset/163916) Convert `position:fixed` property to `position:absolute` upon copy
    - [163840](http://trac.webkit.org/changeset/163840) Update `-webkit-aspect-ratio` property to have constraining keywords. `-webkit-aspect-ratio`
    - [163764](http://trac.webkit.org/changeset/163764) `-webkit-clip-path` should support fill, stroke, view-box keywords
    - [163560](http://trac.webkit.org/changeset/163560) Remove `display:run-in` support.
    - [163359](http://trac.webkit.org/changeset/163359) Remove the CSS `@host` rule.
    - [163263](http://trac.webkit.org/changeset/163263) Remove StyleScopeResolver
    - [163165](http://trac.webkit.org/changeset/163165) Fix table sizing when `max-width` is used.
    - [163157](http://trac.webkit.org/changeset/163157) [iOS][WK2] Some fixed position elements disappear in WK2 on iOS
    - [162644](http://trac.webkit.org/changeset/162644) Remove CSS Custom Filters code and tests
    - [162582](http://trac.webkit.org/changeset/162582) [iOS][WK2] Support WebSelections in WK2 on iOS. `::selection`
    - [162213](http://trac.webkit.org/changeset/162213) Add rendering support for `-webkit-text-align-last`
    - [162207](http://trac.webkit.org/changeset/162207) Unprefix `text-emphasis` CSS properties
    - [162084](http://trac.webkit.org/changeset/162084) Remove the CSS selector profiler.
    - [161696](http://trac.webkit.org/changeset/161696) `word-spacing` property does not obey percentages
    - [161628](http://trac.webkit.org/changeset/161628) Add support for blendmode to Core Animation layer. `-webkit-blend-mode: ...`
    - [159842](http://trac.webkit.org/changeset/159842) Remove feature: CSS variables. The feature is unmaintained and it is getting in the way of refactoring. 
    - [159591](http://trac.webkit.org/changeset/159591) Implement CSS `-webkit-alt` property (text alternative for generated content pseudo-elements `::before` and `::after`)
    - [159030](http://trac.webkit.org/changeset/159030) Implement `white-space` property on simple line layout path. `white-space:pre-wrap`
    - [158389](http://trac.webkit.org/changeset/158389) Move CSS3 text decoration implementation behind ENABLE(CSS3_TEXT_DECORATION)
    - [156391](http://trac.webkit.org/changeset/156391) [Masking] Implement luminance masking
    - [155546](http://trac.webkit.org/changeset/155546) REGRESSION (143483): `overflow:hidden` doesn't quash big repaints from `text-indent: -9999px`
    - [155240](http://trac.webkit.org/changeset/155240) [Filter][CSS Animation] Interpolate between CSS `filter()` and cached images
    - [155179](http://trac.webkit.org/changeset/155179) [Filter][CSS Animation] Allow string as image reference on `filter()`
    - [154909](http://trac.webkit.org/changeset/154909) [CSS Animation] Animations should use double for key values, not floats (WebKit 537.67)
    - [154906](http://trac.webkit.org/changeset/154906) [Filter][CSS Animation] Image `filter()` function
    - [154875](http://trac.webkit.org/changeset/154875) [Masking] `-webkit-mask-repeat:` space does not work
    - [154858](http://trac.webkit.org/changeset/154858) Implement `object-fit` CSS property
    - [154742](http://trac.webkit.org/changeset/154742) [Masking] Add `-webkit-mask-source-type` shorthand property.
    - [154711](http://trac.webkit.org/changeset/154711) 100% cpu usage for `transition: opacity` animation
    - [154497](http://trac.webkit.org/changeset/154497) [HIDPI] Fix srcset's image candidate algorithm when DPR exceeds all candidates
    - [154430](http://trac.webkit.org/changeset/154430) [Filter] Setting `-webkit-filter:` in :active selector causes failure to redraw
    - [154375](http://trac.webkit.org/changeset/154375) [Canvas] Pass an image orientation data to CanvasRenderingContext2D#drawImage()
    - [154338](http://trac.webkit.org/changeset/154338) Implement CSS3 `text-decoration` shorthand
    - [154174](http://trac.webkit.org/changeset/154174) [Masking] Add `-webkit-mask-source-type` property, with auto, alpha and luminance values
    - [154133](http://trac.webkit.org/changeset/154133) [Filter] `-webkit-filter()` Implement CSS Image filter() function
    - [154081](http://trac.webkit.org/changeset/154081) [Exclusions] Minimal support for using an image to define a shape
    - [153624](http://trac.webkit.org/changeset/153624) [HIDPI] Implement img element's srcset attribute
- WebKit 537.51 (iOS 7 相当)
    - [152653](http://trac.webkit.org/changeset/152653) [SVG] Text with `text-overflow:ellipsis` and an SVG font do not render correctly
    - [152185](http://trac.webkit.org/changeset/152185) `-webkit-line-break: after-white-space` sometimes truncates DOM on copy and paste
    - [151622](http://trac.webkit.org/changeset/151622) `-webkit-backface-visibility` on a parent element stops `background-position` from updating
    - [151565](http://trac.webkit.org/changeset/151565) Updating the `-webkit-background-blend-mode` property dynamically does not trigger a redraw of the element.
    - [151549](http://trac.webkit.org/changeset/151549) Setting `overflow:hidden` on position:absolute does not repaint hidden content
    - [151510](http://trac.webkit.org/changeset/151510) Skipping `{}`, `()` and `[]` blocks while error recovering in CSS
    - [151110](http://trac.webkit.org/changeset/151110) [Filter] REGRESSION (r143070): Overflow:scroll content does not get clipped properly when the parent box has CSS3 filter on.
    - [150941](http://trac.webkit.org/changeset/150941) ` -webkit-text-underline-position` should not be inherited
    - [150862](http://trac.webkit.org/changeset/150862) [CSS Animation] Animations do not restart after exiting page cache
    - [150776](http://trac.webkit.org/changeset/150776) [var] `-webkit-var` prefix is case-sensitive
    - [150775](http://trac.webkit.org/changeset/150775) `drop-shadow` filter with `overflow:hidden` child misbehaves.
    - [150631](http://trac.webkit.org/changeset/150631) REGRESSION (r150399): Scrollbar missing for all overflow scroll
    - [150387](http://trac.webkit.org/changeset/150387) [Exclusions] Add CSS parsing support for image URI `shape-inside` and `shape-outside` values
    - [150239](http://trac.webkit.org/changeset/150239) [Transition] Regression: Event#stopPropagation() does not halt bubbling for webkitTransitionEnd
    - [150207](http://trac.webkit.org/changeset/150207) [var] CSS Variables are case-sensitive
    - [150136](http://trac.webkit.org/changeset/150136) text-decoration-line now accepts "blink" as valid value
    - [150070](http://trac.webkit.org/changeset/150070) Remove `::-webkit-distributed()`
    - [150039](http://trac.webkit.org/changeset/150039) [Flex] Regressions in flexbox layout caused by the flexing optimizations.
    - [149740](http://trac.webkit.org/changeset/149740) [var] Allow blank spaces before colon (:) on CSS variable definition
    - [149576](http://trac.webkit.org/changeset/149576) [CSS Animation] Animations and Transitions should not start when globally suspended
    - [149288](http://trac.webkit.org/changeset/149288) [CSS Animation] Animate clip `rect()` between different Length types
    - [149106](http://trac.webkit.org/changeset/149106) [CSS Animation] CSS parser: Add error recovery while parsing `@-webkit-keyframes` key values.
    - [148658](http://trac.webkit.org/changeset/148658) Rendering `-webkit-hanging` value for `text-indent` from css3-text
    - [148582](http://trac.webkit.org/changeset/148582) [Exclusions] polygon `shape-inside` layout fails
    - [148414](http://trac.webkit.org/changeset/148414) Parsing `-webkit-hanging` value for `text-indent` from css3-text
    - [148208](http://trac.webkit.org/changeset/148208) Use CSS4 `image-rendering` to determing image scaling quality
    - [147513](http://trac.webkit.org/changeset/147513) Rendering `-webkit-each-line` value for `text-indent` from css3-text
    - [147295](http://trac.webkit.org/changeset/147295) Text representation of pseudo elements, `::-webkit-distributed`, is wrong in `CSSSelector::selectorText()`.
    - [147245](http://trac.webkit.org/changeset/147245) `min-width`, `max-width` of `min-content`, `max-content` don't work correctly if width is specified
    - [146684](http://trac.webkit.org/changeset/146684) [Flex] REGRESSION (r146272): layout issues for flex boxes that have `-webkit-flex-wrap:` wrap
    - [146622](http://trac.webkit.org/changeset/146622) [Flex] REGRESSION: `-webkit-box-reflect` does not show on video elements
    - [146408](http://trac.webkit.org/changeset/146408) Parsing `-webkit-each-line` value for `text-indent` from css3-text
    - [146104](http://trac.webkit.org/changeset/146104) Add rendering support for `-webkit-text-underline-position`
    - [145785](http://trac.webkit.org/changeset/145785) Add support for `text-decoration-color`
    - [143419](http://trac.webkit.org/changeset/143419) 'round' not implemented in `border-image-repeat`
    - [142904](http://trac.webkit.org/changeset/142904) Support the `ch` unit from css3-values
    - [142739](http://trac.webkit.org/changeset/142739) Implement css-conditional's CSS.supports(), `@supports`

### CSS Selector
- latest
    - [175301](http://trac.webkit.org/changeset/175301) CSS4 Selectors: Add the pseudo class :any-link
    - [173698](http://trac.webkit.org/changeset/173698) Add parsing for :nth-child(An+B of selector).
    - [173328](http://trac.webkit.org/changeset/173328) Update the current matching of :read-only and :read-write to the latest spec.
    - [172833](http://trac.webkit.org/changeset/172833) REGRESSION: CSS not() selector does not work when it appears after or within @supports.
    - [172826](http://trac.webkit.org/changeset/172826) Implement the :placeholder-shown pseudo-class from Selectors Level 4.
- WebKit 600.1.4 (iOS 8 相当)
    - [172023](http://trac.webkit.org/changeset/172023) Add a flag for the CSS Selectors level 4 implementation

### CSS JIT
- latest
- WebKit 600.1.4 (iOS 8 相当)
    - [172619](http://trac.webkit.org/changeset/172619) compile the :empty pseudo class
    - [172408](http://trac.webkit.org/changeset/172408) support :scope
    - [171588](http://trac.webkit.org/changeset/171588) Implement Pseudo Element.
    - [170061](http://trac.webkit.org/changeset/170061) Enable css jit for armv7 on iOS.
    - [170001](http://trac.webkit.org/changeset/170001) add support for the :lang() pseudo class
    - [169958](http://trac.webkit.org/changeset/169958) Enable css jit for armv7 on iOS.
    - [169571](http://trac.webkit.org/changeset/169571) Corrected arm64 assertion in css jit.
    - [169569](http://trac.webkit.org/changeset/169569) add support for the "any" pseudo class
    - [169525](http://trac.webkit.org/changeset/169525) add support for the "not" pseudo class
    - [169506](http://trac.webkit.org/changeset/169506) move two utility functions out of the properties-matcher section
    - [169480](http://trac.webkit.org/changeset/169480) Enable css jit by default on arm64.
    - [169479](http://trac.webkit.org/changeset/169479) Prepare css jit for arm64 and other architectures.
    - [169298](http://trac.webkit.org/changeset/169298) Apply backtracking optimization to adjacent backtracking
    - [169297](http://trac.webkit.org/changeset/169297) Make CSS JIT run on ARM64.
    - [168606](http://trac.webkit.org/changeset/168606) reduce cost of computing backtracking height
    - [168236](http://trac.webkit.org/changeset/168236) optimize direct / indirect adjacent's traversal backtracking
    - [167920](http://trac.webkit.org/changeset/167920) backtracking with current / parent element for child
    - [167557](http://trac.webkit.org/changeset/167557) Make the CSS JIT compile for ARM64
    - [167218](http://trac.webkit.org/changeset/167218) compile the `:nth-child()` pseudo class
    - [166862](http://trac.webkit.org/changeset/166862) add support for `:last-child` and `:only-child`
    - [166537](http://trac.webkit.org/changeset/166537) compile the `:first-child` pseudo class

### CSS Multicolumn
- WebKit 600.1.4 (iOS 8 相当)
    - [168380](http://trac.webkit.org/changeset/168380) Begin Removal of Old Multi-Column Code.
    - [168046](http://trac.webkit.org/changeset/168046) Enable new multi-column mode
    - [168024](http://trac.webkit.org/changeset/168024) Region offset not factored in when mapping to local coords
    - [167965](http://trac.webkit.org/changeset/167965) Implement support for compositing
    - [167910](http://trac.webkit.org/changeset/167910) event.offsetX/offsetY don't work correctly
    - [167808](http://trac.webkit.org/changeset/167808) Add support for offsetLeft and offsetTop.
    - [167335](http://trac.webkit.org/changeset/167335) Add support for `column-span:all`
    - [164649](http://trac.webkit.org/changeset/164649) `-webkit-column-break-inside:avoid` doesn't work

### CSS Shapes
- WebKit 600.1.4 (iOS 8 相当)
    - [169606](http://trac.webkit.org/changeset/169606) Image lifetime is not properly handled for gradient shapes
    - [169604](http://trac.webkit.org/changeset/169604) Fix off by one in creating a RasterShape
    - [167518](http://trac.webkit.org/changeset/167518) Add parsing support for gradients
    - [167132](http://trac.webkit.org/changeset/167132) inset args and radial args should serialize to the simplest form
    - [166790](http://trac.webkit.org/changeset/166790) Simplify Polygon implementation
    - [161980](http://trac.webkit.org/changeset/161980) Shape images are now `<image>` types, not just URIs
    - [158044](http://trac.webkit.org/changeset/158044) CORS-enabled fetch for shape image values
    - [154152](http://trac.webkit.org/changeset/154152) Add support for `-webkit-shape-outside:` image values
- WebKit 537.51 (iOS 7 相当)
    - [152122](http://trac.webkit.org/changeset/152122) New positioning model: basic support for rectangle shape-outside
    - [151517](http://trac.webkit.org/changeset/151517) rectangle and inset-rectangle do not properly handle rx and ry
    - [150904](http://trac.webkit.org/changeset/150904) Support parsing inset-rectangle shapes

### CSS Regions
- WebKit 600.1.4 (iOS 8 相当)
    - [169639](http://trac.webkit.org/changeset/169639) Region box incorrectly overlaps floating box
    - [168288](http://trac.webkit.org/changeset/168288) Elements with overflow:auto are not painted inside regions when following a float
    - [167215](http://trac.webkit.org/changeset/167215) Hit testing doesn't work in video
    - [159337](http://trac.webkit.org/changeset/159337) Implement visual overflow for first & last regions
- WebKit 537.51 (iOS 7 相当)
    - [151777](http://trac.webkit.org/changeset/151777) Add new regionOversetChange event
    - [151647](http://trac.webkit.org/changeset/151647) `::before` and `::after` pseudo-elements are not displayed for regions
    - [151570](http://trac.webkit.org/changeset/151570) [CSS Shapes] Respect bottom positioned shapes and content adjustment inside shapes
    - [151555](http://trac.webkit.org/changeset/151555) `-webkit-background-clip: text` does not clip the background in regions
    - [151554](http://trac.webkit.org/changeset/151554) Regions auto-height and absolute positioning bug
    - [151309](http://trac.webkit.org/changeset/151309) `getBoundingClientRect` wrong for inline content nodes
    - [150881](http://trac.webkit.org/changeset/150881) Content that has overflow: scroll cannot be scrolled by dragging the scroll thumbs with the mouse
    - [150868](http://trac.webkit.org/changeset/150868) Mouse over an element does not trigger :hover state for parent when the element is flowed in a region
    - [150383](http://trac.webkit.org/changeset/150383) Fix offsetLeft / offsetTop for elements inside named flow
    - [150375](http://trac.webkit.org/changeset/150375) [CSS Exclusions] `shape-inside` on regions should respect positioned shapes and overflow
    - [149168](http://trac.webkit.org/changeset/149168) Hit testing is broken for absolutely positioned regions that have overflow: hidden

### CSS Blending
- WebKit 600.1.4 (iOS 8 相当)
    - [168314](http://trac.webkit.org/changeset/168314) Webkit-blend-mode fails for accelerated parent with overflow:hidden
    - [168167](http://trac.webkit.org/changeset/168167) Remove support for non-separable blend modes from background-blend-mode
    - [167796](http://trac.webkit.org/changeset/167796) Incomplete body painting when using blend modes.
    - [167448](http://trac.webkit.org/changeset/167448) Remove the -webkit- prefix for `mix-blend-mode` and isolation CSS properties
    - [164795](http://trac.webkit.org/changeset/164795) Parse and implement the `-webkit-isolation` CSS property.
    - [164480](http://trac.webkit.org/changeset/164480) Refactor `-webkit-blend-mode` to `-webkit-mix-blend-mode`
    - [163955](http://trac.webkit.org/changeset/163955) Implement the software path of `-webkit-blend-mode` with Core Graphics.
    - [163633](http://trac.webkit.org/changeset/163633) Unprefix the `-webkit-background-blend-mode` property
    - [161965](http://trac.webkit.org/changeset/161965) Background layer with `-webkit-cross-fade` doesn't blend when having `-webkit-background-blending` applied.
    - [153702](http://trac.webkit.org/changeset/153702) Specifying background-image and `background-color` with opaque image doesn't trigger blending. The fix consists of adding a check whether blend mode is set in hasOpaqueImage.
- WebKit 537.51 (iOS 7 相当)
    - [151566](http://trac.webkit.org/changeset/151566) [SVG] Enable CSS Background blending for layers with SVGs.
    - [151547](http://trac.webkit.org/changeset/151547) Gradients don't blend with any of the layers behind.

### CSS Grid Layout
- WebKit 600.1.4 (iOS 8 相当)
    - [171010](http://trac.webkit.org/changeset/171010) Implement justify-self css property
    - [170996](http://trac.webkit.org/changeset/170996) Update grid-auto-flow to the new syntax
    - [170474](http://trac.webkit.org/changeset/170474) Properly support for z-index on grid items
    - [169349](http://trac.webkit.org/changeset/169349) Implementation of the "grid" shorthand.
    - [168108](http://trac.webkit.org/changeset/168108) Clamping the number of repetitions in repeat()
    - [167993](http://trac.webkit.org/changeset/167993) Enable runtime feature by default
    - [167799](http://trac.webkit.org/changeset/167799) Implementation of the grid-template shorthand.
    - [163888](http://trac.webkit.org/changeset/163888) [calc] Support calc() breadth size type
    - [163547](http://trac.webkit.org/changeset/163547) getComputedStyle() is wrong for `grid-definition-{columns|rows}`
    - [159808](http://trac.webkit.org/changeset/159808) Support `grid-definition-{rows|columns}` repeat() syntax
    - [158744](http://trac.webkit.org/changeset/158744) Add support for named grid areas
    - [157393](http://trac.webkit.org/changeset/157393) Implement support for `<flex>`
- WebKit 537.51 (iOS 7 相当)
    - [152479](http://trac.webkit.org/changeset/152479) Rename `grid-{rows|columns}` to `grid-definition-{rows|columns}`
    - [146274](http://trac.webkit.org/changeset/146274) Add parsing for `grid-auto-{row|column}`

### CSS Custom filter
- WebKit 537.51 (iOS 7 相当)
    - [148802](http://trac.webkit.org/changeset/148802) [CSS Custom filter] Parse color value for custom() function parameters

### CSS Shaders
- WebKit 600.1.4 (iOS 8 相当)
- WebKit 537.51 (iOS 7 相当)
    - [151784](http://trac.webkit.org/changeset/151784) Add WebCore files for CSS Shaders to CMakeLists.txt
    - [151513](http://trac.webkit.org/changeset/151513) Animations and transitions should use validated custom programs
    - [149153](http://trac.webkit.org/changeset/149153) Remove the meshType from the CustomFilterOperation
    - [148581](http://trac.webkit.org/changeset/148581) Add a test with a vertex, fragment shader pair that compiles but don't link

### Subpixel rendering
- WebKit 600.1.4 (iOS 8 相当)
    - [169620](http://trac.webkit.org/changeset/169620) border-radius painting falls back to rectangle when the snapped rounded rect becomes non-renderable.
    - [169615](http://trac.webkit.org/changeset/169615) Buttons in default media controls shift vertically when controls fade in or out.
    - [169515](http://trac.webkit.org/changeset/169515) Selection gap produces a pixel line overlap on inline boxes.
    - [169257](http://trac.webkit.org/changeset/169257) Make webkit-box-shadow painting subpixel aware.
    - [167129](http://trac.webkit.org/changeset/167129) [WK1] Trail of cruft in redraw during animations.
    - [163171](http://trac.webkit.org/changeset/163171) Change RenderBoxModelObject's border functions' signature to support subpixel border painting.
    - [163159](http://trac.webkit.org/changeset/163159) Change drawRect()/drawLine() signature to support subpixel rendering.
    - [163156](http://trac.webkit.org/changeset/163156) Make RoundedRect layout unit aware.
    - [162742](http://trac.webkit.org/changeset/162742) layout Default style of input type=checkbox/radio (0.5ex) adds 1px extra margin on both left and right.
    - [162732](http://trac.webkit.org/changeset/162732) Make PaintInfo layout unit aware.

### Web Replay
- WebKit 600.1.4 (iOS 8 相当)
    - [172180](http://trac.webkit.org/changeset/172180) dispatch timing information should be stored out-of-line in a replay segment.
    - [167261](http://trac.webkit.org/changeset/167261) memoize fallback time values for document.lastModified
    - [167174](http://trac.webkit.org/changeset/167174) code generator should consider enclosing class when computing duplicate type names
    - [167173](http://trac.webkit.org/changeset/167173) consolidate decoding macros used in SerializationMethods
    - [167157](http://trac.webkit.org/changeset/167157) memoize nondeterministic attributes of the Navigator interface
    - [167140](http://trac.webkit.org/changeset/167140) CodeGeneratorJS should guard includes of replay-related headers
    - [167085](http://trac.webkit.org/changeset/167085) memoize plugin data for navigator.mimeTypes and navigator.plugins
    - [166984](http://trac.webkit.org/changeset/166984) memoize nondeterministic attributes of the Screen interface
    - [166880](http://trac.webkit.org/changeset/166880) detect possible replay divergence from unexpected DOM event dispatches
    - [166856](http://trac.webkit.org/changeset/166856) add methods to encode a frame's index based on its FrameTree position
    - [166851](http://trac.webkit.org/changeset/166851) Enable WEB_REPLAY for PLATFORM(MAC)
    - [166811](http://trac.webkit.org/changeset/166811) capture and replay wheel events and scroll commands
    - [166434](http://trac.webkit.org/changeset/166434) add page-level setting to bypass the MemoryCache
    - [166006](http://trac.webkit.org/changeset/166006) capture and replay mouse events
    - [164986](http://trac.webkit.org/changeset/164986) upstream input storage, capture/replay machinery, and inspector domain

### DOM
- latest
    - [174336](http://trac.webkit.org/changeset/174336) Add a deprecation warning for Element.webkitMatchesSelector
    - [174324](http://trac.webkit.org/changeset/174324) Implement Element.closest() API
    - [173694](http://trac.webkit.org/changeset/173694) DOM timer throttling for hidden plugins.
- WebKit 600.1.4 (iOS 8 相当)
    - [167818](http://trac.webkit.org/changeset/167818) Crash applying editing commands from iframe onload event
    - [162062](http://trac.webkit.org/changeset/162062) DocumentFragment should be constructable.
    - [158186](http://trac.webkit.org/changeset/158186) Text selected with http://trac.webkit.org/changeset/161591 double-click gets unselected after DOM modification
    - [156692](http://trac.webkit.org/changeset/156692) Remove support for DOMFileSystem
    - [154012](http://trac.webkit.org/changeset/154012) NodeList.item() does not behave according to specification
    - [153955](http://trac.webkit.org/changeset/153955) Define DOM_KEY_LOCATION_* constants on KeyboardEvent
    - [153905](http://trac.webkit.org/changeset/153905) Add support for KeyboardEvent.location attribute
- WebKit 537.51 (iOS 7 相当)
    - [151312](http://trac.webkit.org/changeset/151312) Frame flattening: crash when child iframe is removed during beforeload.
    - [151100](http://trac.webkit.org/changeset/151100) `<select>` element's text is clipped when a height is specified along with CSS line-height.
    - [151009](http://trac.webkit.org/changeset/151009) selectionStart/selectionEnd return "obsolete" values when requested during "input" event
    - [150863](http://trac.webkit.org/changeset/150863) REGRESSION (r150169): Images from file: URLs display after a delay even though they were preloaded by JavaScript
    - [148898](http://trac.webkit.org/changeset/148898) Range.getClientRects() should not include rects for partially selected elements
    - [148614](http://trac.webkit.org/changeset/148614) getAttribute does not behave correctly for mixed-case attributes on HTML elements
    - [148597](http://trac.webkit.org/changeset/148597) execCommand("RemoveFormat") might remove format after the selection
    - [143386](http://trac.webkit.org/changeset/143386) Support both MutationObserver and WebKitMutationObserver
    - [142701](http://trac.webkit.org/changeset/142701) [iOS] Enable PAGE_VISIBILITY_API

### DOM Event
- latest
    - [172367](http://trac.webkit.org/changeset/172367) [Mac][LONG_MOUSE_PRESS] Implement long mouse press over links. Part of 135257 - Add long mouse press gesture.

- WebKit 600.1.4 (iOS 8 相当)
    - [170808](http://trac.webkit.org/changeset/170808) input type=range element should only fire change events after committing a value.
    - [170629](http://trac.webkit.org/changeset/170629) [iOS][WK2] The long press gesture recognizers should not block the pinch gesture.
    - [170622](http://trac.webkit.org/changeset/170622) [iOS][WK2] Improve double-tap-to-scroll on image documents.
    - [170506](http://trac.webkit.org/changeset/170506) [iOS][WK1] Use native touch event's timestamp for DOM touch event.
    - [169626](http://trac.webkit.org/changeset/169626) [iOS][WK2] WebPage sometimes forces two resize events on animated resize.
    - [169625](http://trac.webkit.org/changeset/169625) [iOS][WK2] Add device orientation
    - [169466](http://trac.webkit.org/changeset/169466) [iOS] Need to notify the keyboard about every KeyDown event.
    - [168038](http://trac.webkit.org/changeset/168038) [iOS][WK2] Fix Page Visibility on iOS
    - [167867](http://trac.webkit.org/changeset/167867) [Touch] TouchEvent is not handled after releasing any point among touched points.
    - [167805](http://trac.webkit.org/changeset/167805) [Touch][iOS] Web process is crashed during dispatching touchEvent created by JS.
    - [167698](http://trac.webkit.org/changeset/167698) [Touch][iOS][WK2] Split iOS touch event dispatch for the regular touch event dispatch
    - [165089](http://trac.webkit.org/changeset/165089) [iOS][WK2] WKScrollView should be able to cancel touches in content view
    - [164871](http://trac.webkit.org/changeset/164871) MouseEvent.offsetX/Y should just return 0,0 for simulated clicks.
    - [164495](http://trac.webkit.org/changeset/164495) 'mouseenter' mouse compat event not fired when listeners for touch events
    - [163558](http://trac.webkit.org/changeset/163558) Wheel events don't latch to inner scrollable elements
    - [162755](http://trac.webkit.org/changeset/162755) Improve latching behavior for wheel events
    - [154673](http://trac.webkit.org/changeset/154673) Implement DOM3 wheel event
- WebKit 537.51 (iOS 7 相当)
    - [151815](http://trac.webkit.org/changeset/151815) Enable DOM4 Events Constructor
    - [150861](http://trac.webkit.org/changeset/150861) Drag to move DOM nodes does not work
    - [150695](http://trac.webkit.org/changeset/150695) Unprefix Page Visibility API
    - [149173](http://trac.webkit.org/changeset/149173) Mouseenter and mouseleave events not supported
    - [148088](http://trac.webkit.org/changeset/148088) Add support for Page Visibility
    - [143560](http://trac.webkit.org/changeset/143560) Mouseup event does not fire on Scroll Bar

### Shadow DOM
- WebKit 600.1.4 (iOS 8 相当)
- WebKit 537.51 (iOS 7 相当)
    - [150430](http://trac.webkit.org/changeset/150430) Simplify Shadow DOM distribution code
    - [150192](http://trac.webkit.org/changeset/150192) Disable the shadow DOM
    - [149786](http://trac.webkit.org/changeset/149786) Disable SHADOW DOM feature in FeatureList.pm
    - [149596](http://trac.webkit.org/changeset/149596) Shadow DOM should be disabled at compile time
    - [142855](http://trac.webkit.org/changeset/142855) Implements a '::distributed()' pseudo element.

### SVG
- WebKit 600.1.4 (iOS 8 相当)
    - [170433](http://trac.webkit.org/changeset/170433) [CSS][Canvas] Add all blend modes to feBlend. feBlend should support all blend modes from CSS and Canvas
    - [169689](http://trac.webkit.org/changeset/169689) Subpixel rendering] Mask with transformed text does not render.
    - [169591](http://trac.webkit.org/changeset/169591) Lists styled with SVG fonts are not rendered as expected
    - [169522](http://trac.webkit.org/changeset/169522) getBBox() returns (0,0) when width or height is zero.
    - [169368](http://trac.webkit.org/changeset/169368) Remove special case for transparent SVG root layers
    - [169118](http://trac.webkit.org/changeset/169118) Only set title on SVG documents
    - [168915](http://trac.webkit.org/changeset/168915) element may reference arbitrary DOM element before running its insertion logic
    - [168674](http://trac.webkit.org/changeset/168674) root element accepts background color but fails to repaint it
    - [168651](http://trac.webkit.org/changeset/168651) `<svg>` with opacity and compositing double-applies its opacity
    - [168645](http://trac.webkit.org/changeset/168645) outline property is broken and inefficient
    - [168358](http://trac.webkit.org/changeset/168358) [SVG2] Share "on"- event attributes with HTMLElement
    - [168350](http://trac.webkit.org/changeset/168350) Adapt inline SVG sizing behavior to Firefox and Blink
    - [168313](http://trac.webkit.org/changeset/168313) [SVG2] tabindex support in SVG2
    - [164294](http://trac.webkit.org/changeset/164294) [CSS Blending] Add -webkit-blend-mode support for SVG.
    - [163453](http://trac.webkit.org/changeset/163453) SVG preserveAspectRatio=none is not honored.
    - [163440](http://trac.webkit.org/changeset/163440) Remove ENABLE(SVG) guards
    - [163286](http://trac.webkit.org/changeset/163286) Fix context save/restore mistake spotted in SVGInlineTextBox::paintTextWithShadows
    - [162438](http://trac.webkit.org/changeset/162438) Fix SVG animations which set rx or ry attributes
    - [161964](http://trac.webkit.org/changeset/161964) Background-blend-mode doesn't work for an element with an SVG image as background and border-style or padding set.
    - [159559](http://trac.webkit.org/changeset/159559) Cannot animate "points" attribute for <svg:polygon>
    - [156393](http://trac.webkit.org/changeset/156393) Support kerning with SVG web fonts
    - [155178](http://trac.webkit.org/changeset/155178) Support SVG filters on -webkit-filter() function
    - [154896](http://trac.webkit.org/changeset/154896) SVG error parsing empty path
- WebKit 537.51 (iOS 7 相当)
    - [152167](http://trac.webkit.org/changeset/152167) Introduce SVGGraphicsElement IDL interface
    - [152105](http://trac.webkit.org/changeset/152105) [IOS] crash while navigating with SVG
    - [152020](http://trac.webkit.org/changeset/152020) Speed up SVG sprites by only painting the source rect in SVGImage::draw
    - [151525](http://trac.webkit.org/changeset/151525) Fix crashes due to failed ImageBuffer allocation. `SVGImage::drawPatternForContainer()`
    - [151265](http://trac.webkit.org/changeset/151265) SVG objects are misplaced when SVG root has CSS transform.
    - [146515](http://trac.webkit.org/changeset/146515) SVG text path referencing parent text infinite loops

### Font
- latest
    - [173531](http://trac.webkit.org/changeset/173531) Enable CSS Font Loading on Mac.
    - [173521](http://trac.webkit.org/changeset/173521) Initial implementation of SVG to OTF font converter.
- WebKit 600.1.4 (iOS 8 相当)
    - [167046](http://trac.webkit.org/changeset/167046) Remove "System Font" from whitelisted DRT fonts and char width calculations
    - [165455](http://trac.webkit.org/changeset/165455) Add "System Font" to the list of whitelisted DRT fonts
- WebKit 537.51 (iOS 7 相当)
    - [150897](http://trac.webkit.org/changeset/150897) Share FontGlyphs
    - [149698](http://trac.webkit.org/changeset/149698) Support -webkit-system-font on OS X.
    - [149102](http://trac.webkit.org/changeset/149102) SVG: Fix viewBox animations on shapes with non-scaling-stroke.

### Web Animation
- WebKit 600.1.4 (iOS 8 相当)
    - [166535](http://trac.webkit.org/changeset/166535) Remove WEB_ANIMATIONS. (Remove this feature flag until we plan to implement).
    - [157479](http://trac.webkit.org/changeset/157479) Add ENABLE_WEB_ANIMATIONS flag

### Battery
- WebKit 600.1.4 (iOS 8 相当)
- WebKit 537.51 (iOS 7 相当)
    - [149600](http://trac.webkit.org/changeset/149600) Make the WebBatteryManagerProxy a supplement to the WebContext
    - [149063](http://trac.webkit.org/changeset/149063) API won't return updated battery status until client calls didChangeBatteryStatus

### Vibration
- WebKit 600.1.4 (iOS 8 相当)
- WebKit 537.51 (iOS 7 相当)
    - [152070](http://trac.webkit.org/changeset/152070) cannot be canceled during pattern vibration.
    - [151727](http://trac.webkit.org/changeset/151727) can be canceled even if page visibility status is hidden

### WebView
- WebKit 600.1.4 (iOS 8 相当)
    - [174029](http://trac.webkit.org/changeset/174029) Add API for loading local files
    - [170157](http://trac.webkit.org/changeset/170157) No way to handle HTTP Authentication with WKWebView
    - [170111](http://trac.webkit.org/changeset/170111) Give WKWebView on iOS a mobile user agent
    - [164618](http://trac.webkit.org/changeset/164618) Add WebViewGroup
    - [163404](http://trac.webkit.org/changeset/163404) Add back/forward related methods to WKWebView
    - [162087](http://trac.webkit.org/changeset/162087) Crash when multiple WebView instances have different PrivateBrowsing settings
- WebKit 537.51 (iOS 7 相当)
    - [149207](http://trac.webkit.org/changeset/149207) Layer-backed WebViews don't repaint content outside the visible area

### Web Notification
- WebKit 600.1.4 (iOS 8 相当)
- WebKit 537.51 (iOS 7 相当)
    - [147979](http://trac.webkit.org/changeset/147979) [Chromium] Remove HTML Notification.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/notifications/NotificationCenter.idl
            - createNotification
            - checkPermission
            - requestPermission

### UI
- WebKit 600.1.4 (iOS 8 相当)
    - iOS 8 β1 ではアドレスバーにIPアドレスを直接入力可能になりました
        - iOS 6 では正しく機能していたのですが、iOS 7 では http://192.168.1.1 の形で入力しないとアクセスできませんでした
    - [169245](http://trac.webkit.org/changeset/169245) [iOS][WK2] Add support for minimal-ui viewports
    - [167916](http://trac.webkit.org/changeset/167916) [iOS][WK2] Restore the scroll position and scale from the HistoryItem (mostly)
    - [167517](http://trac.webkit.org/changeset/167517) REGRESSION ([r155700](http://trac.webkit.org/changeset/155700)): Pasting an image into content-editable regions is broken.
    - [166432](http://trac.webkit.org/changeset/166432) [Mac] Enable async text input implementation
    - [166333](http://trac.webkit.org/changeset/166333) Hook up -webkit-overflow-scrolling:touch for iOS WK2
    - [165554](http://trac.webkit.org/changeset/165554) [iOS][WK2] Crash on iPad when displaying a select element with options.
    - [165352](http://trac.webkit.org/changeset/165352) [iOS][Wk2] Can't scroll after going back to page in page cache
    - [165116](http://trac.webkit.org/changeset/165116) [iOS][WK2] support multi-select and select with groups for iPhone.
    - [165022](http://trac.webkit.org/changeset/165022) [iOS][WK2] Text fields don't zoom in when focused
    - [163666](http://trac.webkit.org/changeset/163666) [iOS][WK2] View Gestures (Swipe): Support for iOS
    - [161610](http://trac.webkit.org/changeset/161610) [iOS] Enable async scrolling for iOS
    - [156546](http://trac.webkit.org/changeset/156546) [Mac] Implement the media controls in JavaScript.
- WebKit 537.51 (iOS 7 相当)
    - [156257](http://trac.webkit.org/changeset/156257) iframe and scrollbar with "overflow:auto" should support autoscroll with mousedrag
    - [152335](http://trac.webkit.org/changeset/152335) Don't set z-index: 0 on lots of elements with -webkit-overflow-scrolling: touch
    - [152198](http://trac.webkit.org/changeset/152198) An element with -webkit-user-select: all should be selected on single click
    - [148508](http://trac.webkit.org/changeset/148508) REGRESSION(r148128): window.resizeTo doesn't work from Safari address bar.

### Web Crypto
- WebKit 600.1.4 (iOS 8 相当)
    - [163025](http://trac.webkit.org/changeset/163025) Add a WebCrypto test to verify that BigInteger allows for leading zeroes
    - [160455](http://trac.webkit.org/changeset/160455) keys should support structured clone
    - [159966](http://trac.webkit.org/changeset/159966) Support WebCrypto AES-KW
    - [159944](http://trac.webkit.org/changeset/159944) Add support for WebCrypto RSA-OAEP
    - [159578](http://trac.webkit.org/changeset/159578) Use std::function callbacks in CryptoAlgorithm instead of JS promises
    - [159379](http://trac.webkit.org/changeset/159379) no longer uses sequences of ArrayBuffers
    - [159310](http://trac.webkit.org/changeset/159310) Implement raw format for WebCrypto key export
    - [159179](http://trac.webkit.org/changeset/159179) Disable WebCrypto on Mountain Lion
    - [159068](http://trac.webkit.org/changeset/159068) Support WebCrypto KeyPair interface
    - [158582](http://trac.webkit.org/changeset/158582) Implement generateKey for HMAC and AES-CBC
    - [158494](http://trac.webkit.org/changeset/158494) Implement remaining SHA variations for WebCrypto
    - [158427](http://trac.webkit.org/changeset/158427) Add a Mac WebCrypto implementation of HMAC importKey/sign/verify
    - [158396](http://trac.webkit.org/changeset/158396) Enable WebCrypto on Mac
    - [158387](http://trac.webkit.org/changeset/158387) Add SHA-1
    - [158485](http://trac.webkit.org/changeset/158485) Add WebCrypto AES-CBC

### Plugin
- WebKit 600.1.4 (iOS 8 相当)
    - [169724](http://trac.webkit.org/changeset/169724) Flash video controls hit-test incorrectly after changing topContentInset
    - [169618](http://trac.webkit.org/changeset/169618) [Mac][Silverlight] Tweak plug-in sandbox profiles
    - [168079](http://trac.webkit.org/changeset/168079) [Video] Remove ENABLE_PLUGIN_PROXY_FOR_VIDEO
    - [167759](http://trac.webkit.org/changeset/167759) [Flash][GTK] `wmode='transparent'` for flash plugin doesn't work

### Blink
### Chromium
### Android
- latest
    - [172883](http://trac.webkit.org/changeset/172883) Remove LevelDB.
- WebKit 600.1.4 (iOS 8 相当)
- WebKit 537.51 (iOS 7 相当)
    - [167760](http://trac.webkit.org/changeset/167760) [Blink][Chromiun] Remove screenColorProfile(). Only chromium used screenColorProfile() since [r120789](http://trac.webkit.org/changeset/120789).
    - [149270](http://trac.webkit.org/changeset/149270) [Blink][Chromium] Remove Chromium code from Tools/BuildSlaveSupport
    - [147893](http://trac.webkit.org/changeset/147893) [Blink][Android] Remove the android code from WebCore
    - [146724](http://trac.webkit.org/changeset/146724) [Blink][Chromium] Implement Web Speech Synthesis for Chromium
    - [146639](http://trac.webkit.org/changeset/146639) [Blink][Chromium] Remove Android platform expectations from Chromium TestExpectations.
    - [143735](http://trac.webkit.org/changeset/143735) [Blink][Android] Add support for emulating legacy Android WebView 'setInitialScale' method

### Web Timing
- WebKit 600.1.4 (iOS 8 相当)
    - [169641](http://trac.webkit.org/changeset/169641) WebTiming information not shown in the inspector
    - [169082](http://trac.webkit.org/changeset/169082) Collect web timing data on iOS.
    - [167377](http://trac.webkit.org/changeset/167377) Add WEB_TIMING support

### Game Pad API
- WebKit 600.1.4 (iOS 8 相当)
    - [170957](http://trac.webkit.org/changeset/170957) Fire connected/disconnected events for Gamepads.
    - [170911](http://trac.webkit.org/changeset/170911) DOMWindows should register themselves with the GamepadManager when they have event listeners
    - [170553](http://trac.webkit.org/changeset/170553) The user pressing a button on a gamepad should cause gamepads to become visible to all NavigatorGamepads.
    - [170551](http://trac.webkit.org/changeset/170551) HIDGamepads should populate themselves with initial input values.
    - [170549](http://trac.webkit.org/changeset/170549) HIDGamepadProvider should only be active when someone is interested in Gamepads.
    - [170500](http://trac.webkit.org/changeset/170500) Remove use of PlatformStrategies for Gamepad API.
    - [170465](http://trac.webkit.org/changeset/170465) [Mac] Add HID-based gamepad implementation for Mac
    - [170459](http://trac.webkit.org/changeset/170459) Add new platform gamepad abstractions
    - [170400](http://trac.webkit.org/changeset/170400) [Mac] Enable GAMEPAD in the Mac build, but disabled at runtime.
    - [170314](http://trac.webkit.org/changeset/170314) Add skeleton code for updated Gamepad API

### Pointer Lock
- WebKit 600.1.4 (iOS 8 相当)
    - [170897](http://trac.webkit.org/changeset/170897) Remove webkit prefix from pointer lock tests.
    - [170648](http://trac.webkit.org/changeset/170648) [iOS] Compile fix with pointer lock enabled.
    - [170585](http://trac.webkit.org/changeset/170585) Remove webkit prefix from pointer lock.
    - [170585](http://trac.webkit.org/changeset/170585) Remove webkit prefix from pointer lock.

### Other
- latest
    - [175389](http://trac.webkit.org/changeset/175389) Enable bmalloc in 32bit builds
    - [174927](http://trac.webkit.org/changeset/174927) [SOUP] Disable SSLv3
    - [174827](http://trac.webkit.org/changeset/174827) [iOS] Crash when load is canceled while waiting for the user to type HTTP authentication credentials
    - [174819](http://trac.webkit.org/changeset/174819) [EFL] window.screen.width returns wrong value if more displays are available
    - [174808](http://trac.webkit.org/changeset/174808) Update target platform to remove Leopard, Snow Leopard, Lion. Add Yosemite.
    - [174633](http://trac.webkit.org/changeset/174633) [EFL] Enable WebP support.
    - [173949](http://trac.webkit.org/changeset/173949) Remove WinCE port from trunk
- WebKit 600.1.4 (iOS 8 相当)
    - [173651](http://trac.webkit.org/changeset/173651) Add [Wayland](http://ja.wikipedia.org/wiki/Wayland)Display.
    - [172758](http://trac.webkit.org/changeset/172758) Remove ENABLE(SUBPIXEL_LAYOUT).
    - [172548](http://trac.webkit.org/changeset/172548) Enable CSS_SCROLL_SNAP for iOS
    - [172316](http://trac.webkit.org/changeset/172316) Get rid of SCRIPTED_SPEECH
    - [172259](http://trac.webkit.org/changeset/172259) Get rid of INPUT_SPEECH
    - [172194](http://trac.webkit.org/changeset/172194) ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED is not used anywhere. Remove it.
    - [171651](http://trac.webkit.org/changeset/171651) [iOS][WK2] Add support for caret movement for the 3rd party keyboard protocol.
    - [171336](http://trac.webkit.org/changeset/171336) [iOS][WK2] Improve event throttling for Scroll Events.
    - [170978](http://trac.webkit.org/changeset/170978) [Memory][iOS][WK2] Don't uninstall the memory pressure listener after first signal.
    - [170933](http://trac.webkit.org/changeset/170933) [CSS][Canvas][Color] color parsing accepts invalid color identifiers
    - [170670](http://trac.webkit.org/changeset/170670) [Speak][iOS][WK2] Support for Speak selection.
    - [170501](http://trac.webkit.org/changeset/170501) [iOS][Fast Malloc] Bump FastMalloc thread cache max size to 1MB on iOS.
    - [170425](http://trac.webkit.org/changeset/170425) Remove build guard for progress element. PROGRESS_ELEMENT
    - [170420](http://trac.webkit.org/changeset/170420) [Fast Malloc][iOS] Run the FastMalloc scavenger thread on iOS as well.
    - [170353](http://trac.webkit.org/changeset/170353) Enable concurrent JIT on EFL.
    - [170235](http://trac.webkit.org/changeset/170235) Removing PAGE_VISIBILITY_API compile guard.
    - [170009](http://trac.webkit.org/changeset/170009) [Stable][UserAgent] Fix the "Safari" part of the UA
    - [169607](http://trac.webkit.org/changeset/169607) [MathML] operators not stretched horizontally
    - [169445](http://trac.webkit.org/changeset/169445) [GTK] Add HighDPI support for non-accelerated compositing contents
    - [169380](http://trac.webkit.org/changeset/169380) Remove BLOB guards
    - [168839](http://trac.webkit.org/changeset/168839) Remove CSS_STICKY_POSITION guards
    - [167872](http://trac.webkit.org/changeset/167872) [EFL] Remove indexedDB's dependency on leveldb and disable indexedDB
    - [167786](http://trac.webkit.org/changeset/167786) Rename "IMAGE_CONTROLS" feature to "SERVICE_CONTROLS"
    - [167632](http://trac.webkit.org/changeset/167632) [DataCue][Mac] implement WebKitDataCue `window.webkitDataCue`
    - [167503](http://trac.webkit.org/changeset/167503) [iOS][WK2] Make window.scroll() and window.scrollBy() work
    - [167502](http://trac.webkit.org/changeset/167502) [bmalloc] Added an XSmall line size
    - [167488](http://trac.webkit.org/changeset/167488) Remove NETWORK_INFO support
    - [167480](http://trac.webkit.org/changeset/167480) origin spoofing possible (HTTP Origin, postMessage event.origin) due to inappropriate URL escape sequence decoding
    - [166950](http://trac.webkit.org/changeset/166950) [bmalloc] Added bmalloc to the WebKit workspace.
    - [166947](http://trac.webkit.org/changeset/166947) [bmalloc] Build bmalloc on iOS too
    - [166893](http://trac.webkit.org/changeset/166893) [bmalloc] Initial commit.
    - [166667](http://trac.webkit.org/changeset/166667) Let's benchmark malloc
    - [166385](http://trac.webkit.org/changeset/166385) [iOS][WK2] Share network process code between iOS and Mac
    - [166384](http://trac.webkit.org/changeset/166384) [iOS] Add support for AirPlay picker in WK2 for iOS.
    - [165998](http://trac.webkit.org/changeset/165998) [iOS] asynchronous media callbacks should happen on the web thread
    - [165014](http://trac.webkit.org/changeset/165014) [iOS][WK2] Support IOS Accessibility in WK2
    - [164807](http://trac.webkit.org/changeset/164807) speechSynthesis.speak of a zero length utterance kills future speech
    - [163701](http://trac.webkit.org/changeset/163701) Remove unused ENABLE(REPAINT_THROTTLING) flag.
    - [163602](http://trac.webkit.org/changeset/163602) [iOS][WK2] should use accelerated drawing by default, except in the simulator
        - Turn full-page accelerated drawing on for iOS, except the simulator which doesn't support it.
        - Turn canvas accelerated drawing on for all platforms except the iOS simulator, for the same reason.
        - The defaults remain the same for non-iOS platforms.
    - [163588](http://trac.webkit.org/changeset/163588) [iOS][WK2] can't access the GPU
    - [163483](http://trac.webkit.org/changeset/163483) Remove ENABLE(DIRECTORY_UPLOAD).
    - [163440](http://trac.webkit.org/changeset/163440) Remove ENABLE(SVG) guards
    - [163079](http://trac.webkit.org/changeset/163079) Remove the ACCELERATED_COMPOSITING flag
    - [162839](http://trac.webkit.org/changeset/162839) Remove repaint throttling. Nowadays we throttle layer flushes. This code is unnecessary.
    - [162837](http://trac.webkit.org/changeset/162837) Remove repaint throttling. Nowadays we throttle layer flushes. This code is unnecessary.
    - [161597](http://trac.webkit.org/changeset/161597) Remove blackberry from WebCore/platform
    - [161591](http://trac.webkit.org/changeset/161591) Remove the WebKit layer of the Blackberry port
    - [153928](http://trac.webkit.org/changeset/153928) Bootstrap canvas profiler
    - [152911](http://trac.webkit.org/changeset/152911) OSX: ePub: Unable to select text in vertical Japanese book
- WebKit 537.51 (iOS 7 相当)
    - [152529](http://trac.webkit.org/changeset/152529) Workaround for x86 optimizer bug in MSVC 2012.
    - [152207](http://trac.webkit.org/changeset/152207) REGRESSION(151586): multipart/x-mixed-replace images are broken
    - [151858](http://trac.webkit.org/changeset/151858) GraphicsContext3DNEON.h cannot be found on Windows and does not need to be found.
    - [150840](http://trac.webkit.org/changeset/150840) Disable some feature flags.
        + Disabled flags:
            * ENABLE_CSS_COMPOSITING
            * ENABLE_CSS_EXCLUSIONS
            * ENABLE_CSS_SHADERS
            * ENABLE_IFRAME_SEAMLESS
            * ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED
            * ENABLE_SHARED_WORKERS
    - [148782](http://trac.webkit.org/changeset/148782) WWDC session videos don’t play at developer.apple.com
    - [148757](http://trac.webkit.org/changeset/148757) Remove the OpenVG backend
    - [148439](http://trac.webkit.org/changeset/148439) Schedule rendering at regular interval (60fps)
    - [147470](http://trac.webkit.org/changeset/147470) [Skia] Enable GPU-accelerated Skia path for FEComposite filter.
    - [144043](http://trac.webkit.org/changeset/144043) Implement JIT on Windows 64 bits

