### コンパイルフラグ(feature define)と、そこから推測される機能について

WebKit では、仕様や実装が安定するまでの間は、試験的な機能をコンパイルフラグを伴った形で実装しています。

コンパイルフラグがOFFになっていると、リポジトリ上では機能が実装されているように見えても、実機では利用できません。  
リリース直前で(不幸にも)不具合が発覚した場合はコンパイルフラグが OFF の状態でリリースされる事があります。

どのようなコンパイルフラグが存在し、その時点で ON なのか OFF なのかは、以下のファイルを調査することで推察が可能です。

- http://trac.webkit.org/browser/trunk/Source/JavaScriptCore/Configurations/FeatureDefines.xcconfig
- http://trac.webkit.org/browser/trunk/Source/WebKit2/Configurations/FeatureDefines.xcconfig
- http://trac.webkit.org/browser/trunk/Source/WebCore/bindings/generic/RuntimeEnabledFeatures.cpp

### diff
- iOS 8.0 ▶ 9.0 の差分
    - ENABLE_CSS_SELECTORS_LEVEL4
    - ENABLE_FONT_LOAD_EVENTS
    - ENABLE_IOS_GESTURE_EVENTS
    - ENABLE_IOS_TOUCH_EVENTS
    - ENABLE_SATURATED_LAYOUT_ARITHMETIC

- iOS 7.0 ▶ 8.0 の差分
    - ENABLE_ACCELERATED_OVERFLOW_SCROLLING
    - ENABLE_AVF_CAPTIONS
    - ENABLE_CACHE_PARTITIONING
    - ENABLE_CONTENT_FILTERING
    - ENABLE_CSS_GRID_LAYOUT
    - ENABLE_CSS_SELECTORS_LEVEL4
    - ENABLE_CSS3_CONDITIONAL_RULES
    - ENABLE_CURSOR_VISIBILITY
    - ENABLE_DETAILS_ELEMENT
    - ENABLE_INDEXED_DATABASE
    - ENABLE_INPUT_TYPE_DATETIME_INCOMPLETE
    - ENABLE_INSPECTOR
    - ENABLE_IOS_AIRPLAY
    - ENABLE_IOS_TEXT_AUTOSIZING
    - ENABLE_LEGACY_CSS_VENDOR_PREFIXES
    - ENABLE_LEGACY_VENDOR_PREFIXES
    - ENABLE_LEGACY_WEB_AUDIO
    - ENABLE_LETTERPRESS
    - ENABLE_MATHML
    - ENABLE_MEDIA_CONTROLS_SCRIPT
    - ENABLE_NAVIGATOR_HWCONCURRENCY
    - ENABLE_PICTURE_SIZES
    - ENABLE_PROMISES
    - ENABLE_REMOTE_INSPECTOR
    - ENABLE_SHARED_WORKERS
    - ENABLE_CSS_SCROLL_SNAP
    - ENABLE_SPEECH_SYNTHESIS
    - ENABLE_SUBPIXEL_LAYOUT
    - ENABLE_SUBTLE_CRYPTO
    - ENABLE_TELEPHONE_NUMBER_DETECTION
    - ENABLE_TEMPLATE_ELEMENT
    - ENABLE_TOUCH_EVENTS
    - ENABLE_WEBGL
    - ENABLE_WEB_TIMING
    - ENABLE_WEBVTT_REGIONS
    - ENABLE_XSLT
    - ENABLE_FTL_JIT


| Feature Define                            | iOS 7     | iOS 8     | latest   |
|-------------------------------------------|-----------|-----------|----------|
| ENABLE_3D_RENDERING                       | ON        | ON        | ON       |
| ENABLE_ACCELERATED_2D_CANVAS              | OFF       | OFF       | OFF      |
| ENABLE_ACCELERATED_OVERFLOW_SCROLLING     |           | **ON**    | ON       |
| ENABLE_AVF_CAPTIONS                       |           | **ON**    | ON       |
| ENABLE_CACHE_PARTITIONING                 |           | **ON**    | ON       |
| ENABLE_CANVAS_PATH                        | ON        | ON        | ON       |
| ENABLE_CANVAS_PROXY                       | OFF       | OFF       | OFF      |
| ENABLE_CHANNEL_MESSAGING                  | ON        | ON        | ON       |
| ENABLE_CONTENT_FILTERING                  |           | **ON**    | ON       |
| ENABLE_CSP_NEXT                           |           | OFF       | OFF      |
| ENABLE_CSS_BOX_DECORATION_BREAK           | ON        | ON        | ON       |
| ENABLE_CSS_COMPOSITING                    | ON        | ON        | ON       |
| ENABLE_CSS_DEVICE_ADAPTATION              |           | OFF       | OFF      |
| ENABLE_CSS_GRID_LAYOUT                    |           | **ON**    | ON       |
| ENABLE_CSS_IMAGE_ORIENTATION              | OFF       | OFF       | OFF      |
| ENABLE_CSS_IMAGE_RESOLUTION               | OFF       | OFF       | OFF      |
| ENABLE_CSS_REGIONS                        | ON        | ON        | ON       |
| ENABLE_CSS_SELECTORS_LEVEL4               |           | **ON**    | ON       |
| ENABLE_CSS_SHAPES                         | ON        | ON        | ON       |
| ENABLE_CSS3_TEXT                          | OFF       | OFF       | OFF      |
| ENABLE_CSS3_TEXT_LINE_BREAK               | OFF       | OFF       | OFF      |
| ENABLE_CURSOR_VISIBILITY                  |           | **ON**    | ON       |
| ENABLE_CUSTOM_SCHEME_HANDLER              |           | OFF       | OFF      |
| ENABLE_DATALIST_ELEMENT                   | OFF       | OFF       | OFF      |
| ENABLE_DATA_TRANSFER_ITEMS                |           | OFF       | OFF      |
| ENABLE_DETAILS_ELEMENT                    |           | **ON**    | ON       |
| ENABLE_DEVICE_ORIENTATION                 | ON        | ON        | ON       |
| ENABLE_DOM4_EVENTS_CONSTRUCTOR            | ON        | ON        | ON       |
| [ENABLE_FONT_LOAD_EVENTS](http://trac.webkit.org/changeset/144614) | OFF       | OFF       | **ON**   |
| ENABLE_GAMEPAD                            | OFF       | OFF       | OFF      |
| ENABLE_GEOLOCATION                        | ON        | ON        | ON       |
| ENABLE_HIDDEN_PAGE_<br />DOM_TIMER_THROTTLING |       | OFF       | OFF      |
| ENABLE_INDEXED_DATABASE                   | OFF       | **ON**    | ON       |
| ENABLE_INDEXED_DATABASE_IN_WORKERS        |           | OFF       | OFF      |
| ENABLE_INDIE_UI                           |           | ON        | ON       |
| ENABLE_INPUT_TYPE_DATE                    | ON        | ON        | ON       |
| ENABLE_INPUT_TYPE_DATETIME_INCOMPLETE     | ON        | **OFF**   | OFF      |
| ENABLE_INPUT_TYPE_DATETIMELOCAL           | ON        | ON        | ON       |
| ENABLE_INPUT_TYPE_MONTH                   | ON        | ON        | ON       |
| ENABLE_INPUT_TYPE_TIME                    | ON        | ON        | ON       |
| ENABLE_INPUT_TYPE_WEEK                    | ON        | ON        | ON       |
| ENABLE_INSPECTOR                          |           | **ON**    | ON       |
| ENABLE_IOS_AIRPLAY                        |           | **ON**    | ON       |
| ENABLE_IOS_GESTURE_EVENTS                 |           |           | **ON**   |
| ENABLE_IOS_TEXT_AUTOSIZING                |           | **ON**    | ON       |
| ENABLE_IOS_TOUCH_EVENTS                   |           |           | **ON**   |
| ENABLE_LEGACY_CSS_VENDOR_PREFIXES         |           | **ON**    | ON       |
| ENABLE_LEGACY_VENDOR_PREFIXES             |           | **ON**    | ON       |
| ENABLE_LEGACY_WEB_AUDIO                   |           | **ON**    | ON       |
| ENABLE_LETTERPRESS                        |           | **ON**    | ON       |
| ENABLE_LINK_PREFETCH                      |           | OFF       | OFF      |
| ENABLE_MATHML                             |           | **ON**    | ON       |
| ENABLE_MEDIA_CONTROLS_SCRIPT              |           | **ON**    | ON       |
| ENABLE_MEDIA_STATISTICS                   |           | OFF       | OFF      |
| ENABLE_MHTML                              |           | OFF       | OFF      |
| ENABLE_NAVIGATOR_CONTENT_UTILS            |           | OFF       | OFF      |
| ENABLE_NAVIGATOR_HWCONCURRENCY            |           | **ON**    | ON       |
| ENABLE_NOSNIFF                            |           | OFF       | OFF      |
| ENABLE_PICTURE_SIZES                      |           | **ON**    | ON       |
| ENABLE_POINTER_LOCK                       |           | OFF       | OFF      |
| ENABLE_PROMISES                           |           | **ON**    | ON       |
| ENABLE_PROXIMITY_EVENTS                   | OFF       | OFF       | OFF      |
| ENABLE_PUBLIC_SUFFIX_LIST                 |           | ON        | ON       |
| [ENABLE_QUOTA](http://www.w3.org/TR/quota-api/) | OFF | OFF       | OFF      |
| ENABLE_REQUEST_ANIMATION_FRAME            | ON        | ON        | ON       |
| ENABLE_REQUEST_AUTOCOMPLETE               |           |           | OFF      |
| ENABLE_REMOTE_INSPECTOR                   |           | **ON**    | ON       |
| ENABLE_RESOLUTION_MEDIA_QUERY             | OFF       | OFF       | OFF      |
| ENABLE_RUBBER_BANDING                     |           |           | OFF      |
| ENABLE_SHARED_WORKERS                     | OFF       | **ON**    | ON       |
| ENABLE_CSS_SCROLL_SNAP                    |           | **ON**    | ON       |
| ENABLE_SPEECH_SYNTHESIS                   | OFF       | **ON**    | ON       |
| ENABLE_SQL_DATABASE                       | ON        | ON        | ON       |
| ENABLE_SUBTLE_CRYPTO                      |           | **ON**    | ON       |
| ENABLE_SVG_FONTS                          | ON        | ON        | ON       |
| ENABLE_TELEPHONE_NUMBER_DETECTION         |           | **ON**    | ON       |
| [ENABLE_TEMPLATE_ELEMENT](https://dvcs.w3.org/hg/webcomponents/raw-file/tip/explainer/index.html#template-section) | OFF | **ON** | ON |
| ENABLE_TEXT_AUTOSIZING                    | OFF       | OFF       | OFF      |
| ENABLE_TOUCH_EVENTS                       |           | **ON**    | ON       |
| ENABLE_TOUCH_ICON_LOADING                 |           | OFF       | OFF      |
| ENABLE_USERSELECT_ALL                     | ON        | ON        | ON       |
| ENABLE_VIDEO                              | ON        | ON        | ON       |
| ENABLE_VIDEO_TRACK                        |           | ON        | ON       |
| ENABLE_DATACUE_VALUE                      |           | ON        | ON       |
| ENABLE_VIEW_MODE_CSS_MEDIA                |           | OFF       | OFF      |
| ENABLE_WEBGL                              |           | **ON**    | ON       |
| ENABLE_WEB_AUDIO                          | ON        | ON        | ON       |
| ENABLE_WEB_REPLAY                         |           | OFF       | OFF      |
| ENABLE_WEB_SOCKETS                        | ON        | ON        | ON       |
| ENABLE_WEB_TIMING                         | OFF       | **ON**    | ON       |
| ENABLE_WEBVTT_REGIONS                     |           | **ON**    | ON       |
| ENABLE_XHR_TIMEOUT                        | ON        | ON        | ON       |
| ENABLE_XSLT                               |           | **ON**    | ON       |
| [ENABLE_FTL_JIT](http://trac.webkit.org/changeset/154747) |           | **ON**    | ON       |
| ENABLE_LLINT_C_LOOP                       |           | OFF       | OFF      |
| [ENABLE_SATURATED_LAYOUT_ARITHMETIC](http://trac.webkit.org/changeset/126509)  |           |           | **ON**   |

### 削除されたフラグ


#### コンパイルフラグの追加と削除について

コンパイルフラグは状況に応じて追加と削除が行われます。

- 安定したとみなされた機能のコンパイルフラグは削除されます。以下の表では、(STABLE) と表記してます
- 仕様の消滅や再検討が必要になった機能は削除されます。(REMOVED) と表記しています
- メンテナ不在になると機能が削除される事があります。(NO MAINT) と表記しています
    - WebKit から Blink が fork したタイミングで、幾つかの重要な機能がドロップしています

| Feature Define                            | iOS 7     | iOS 8     | latest   |
|-------------------------------------------|-----------|-----------|----------|
| ENABLE_BLOB                               | ON        | (STABLE)  |          |
| ENABLE_CSS_EXCLUSIONS                     | ON        | ON        | (STABLE) |
| ENABLE_CSS_FILTERS                        | ON        | ON        | (STABLE) |
| ENABLE_CSS_SHADERS                        | ON        | (REMOVED) |          |
| ENABLE_CSS_STICKY_POSITION                | ON        | (STABLE)  |          |
| ENABLE_CSS_TRANSFORMS_<br />ANIMATIONS_UNPREFIXED | ON  | (STABLE) |         |
| ENABLE_CSS_VARIABLES                      | OFF       | (REMOVED) |          |
| ENABLE_CSS3_CONDITIONAL_RULES             | OFF       | **ON**    | **OFF**  |
| ENABLE_DIRECTORY_UPLOAD                   | OFF       | (REMOVED) |          |
| ENABLE_FILE_SYSTEM                        | OFF       | (REMOVED) |          |
| ENABLE_FILTERS                            | ON        | ON        |          |
| [ENABLE_HIGH_DPI_CANVAS](http://trac.webkit.org/changeset/113467) | OFF |  | [(REMOVED)](http://trac.webkit.org/changeset/149261) |
| ENABLE_IFRAME_SEAMLESS                    | ON        | (NO MAINT) |          |
| ENABLE_INPUT_SPEECH                       | OFF       | OFF       |          |
| ENABLE_LEGACY_NOTIFICATIONS               |           | (NO MAINT) |         |
| ENABLE_LINK_LONG_PRESS                    |           | OFF       | (REMOVED) |
| ENABLE_JAVASCRIPT_DEBUGGER                | ON        | (STABLE)  |          |
| ENABLE_NOTIFICATIONS                      | OFF       | ?         |          |
| ENABLE_PAGE_VISIBILITY_API                | ON        | (STABLE)  |          |
| ENABLE_PROGRESS_ELEMENT                   | ON        | (STABLE)  |          |
| ENABLE_SCRIPTED_SPEECH                    | OFF       | (REMOVED)  |         |
| ENABLE_SHADOW_DOM                         | OFF       | (NO MAINT) |         |
| ENABLE_STYLE_SCOPED                       | OFF       | (NO MAINT) |         |
| ENABLE_SUBPIXEL_LAYOUT                    | OFF       | **ON**    | (STABLE) |
| ENABLE_SVG                                | ON        | (STABLE)  |          |
| ENABLE_THREADED_HTML_PARSER               |           | (NO MAINT) |         |
| ENABLE_WEB_ANIMATIONS                     |           | (NO MAINT) |         |
| ENABLE_WORKERS                            | ON        | (STABLE)  |          |

### 扱いがよくわからないもの

| Feature Define                            | iOS 7     | iOS 8     | latest   |
|-------------------------------------------|-----------|-----------|----------|
| ENABLE_ENCRYPTED_MEDIA                    |           |           |          |
| ENABLE_ENCRYPTED_MEDIA_V2                 |           |           |          |
| ENABLE_FULLSCREEN_API                     |           |           |          |
| ENABLE_INPUT_TYPE_COLOR                   | ?         | ?         | ?        |
| ENABLE_INPUT_TYPE_COLOR_POPOVER           | ?         | ?         | ?        |
| ENABLE_MEDIA_SOURCE                       |           | ?         | ?        |
| ENABLE_METER_ELEMENT                      | ON        | ?         | ?        |
| ENABLE_MOUSE_CURSOR_SCALE                 |           | ?         | ?        |


