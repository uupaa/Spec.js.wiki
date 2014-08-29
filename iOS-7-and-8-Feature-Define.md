### コンパイルフラグ(feature define)と、そこから推測される機能について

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


| Feature Define                            | 537.51 (iOS 7) | 600.x.x (iOS 8) |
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
| ENABLE_CONTENT_FILTERING                  |           | **ON**    |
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
| ENABLE_CSS_SELECTORS_LEVEL4               |           | **ON** #  |
| ENABLE_CSS_SHADERS                        | ON        | (REMOVED) |
| ENABLE_CSS_SHAPES                         | ON        | ON        |
| ENABLE_CSS_STICKY_POSITION                | ON        | (STABLE)  |
| ENABLE_CSS_TRANSFORMS_<br />ANIMATIONS_UNPREFIXED | ON      | (STABLE)  |
| ENABLE_CSS_VARIABLES                      | OFF       | (REMOVED) |
| ENABLE_CSS3_CONDITIONAL_RULES             | OFF       | **ON**    |
| ENABLE_CSS3_TEXT                          | OFF       | OFF       |
| ENABLE_CSS3_TEXT_LINE_BREAK               | OFF       | OFF       |
| ENABLE_CURSOR_VISIBILITY                  |           | **ON**    |
| ENABLE_CUSTOM_SCHEME_HANDLER              |           | OFF       |
| ENABLE_DASHBOARD_SUPPORT                  |           |           |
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
| ENABLE_GAMEPAD                            | OFF       | OFF (MacはON) |
| ENABLE_GEOLOCATION                        | ON        | ON        |
| // ENABLE_HIDDEN_PAGE_<br />DOM_TIMER_THROTTLING |          | OFF (MacはON) |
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
| ENABLE_LINK_LONG_PRESS                    |           | OFF       |
| ENABLE_MATHML                             |           | **ON**    |
| ENABLE_MEDIA_CONTROLS_SCRIPT              |           | **ON**    |
| ENABLE_MEDIA_SOURCE                       |           | ?         |
| ENABLE_MEDIA_STATISTICS                   |           | OFF       |
| ENABLE_METER_ELEMENT                      | ON        | ?         |
| ENABLE_MHTML                              |           | OFF       |
| ENABLE_MOUSE_CURSOR_SCALE                 |           | ?         |
| ENABLE_NAVIGATOR_CONTENT_UTILS            |           | OFF       |
| ENABLE_NAVIGATOR_HWCONCURRENCY            |           | **ON**    |
| ENABLE_NOSNIFF                            |           | OFF       |
| ENABLE_JAVASCRIPT_DEBUGGER                | ON        | (STABLE)  |
| ENABLE_NOTIFICATIONS                      | OFF       | ?         |
| ENABLE_PAGE_VISIBILITY_API                | ON        | (STABLE)  |
| ENABLE_PDFKIT_PLUGIN                      |           | ?         |
| ENABLE_PICTURE_SIZES                      |           | **ON**        |
| ENABLE_POINTER_LOCK                       |           | OFF       |
| ENABLE_PROGRESS_ELEMENT                   | ON        | (STABLE)      |
| ENABLE_PROMISES                           |           | **ON**    |
| ENABLE_PROXIMITY_EVENTS                   | OFF       | OFF       |
| ENABLE_PUBLIC_SUFFIX_LIST                 |           | ON        |
| [ENABLE_QUOTA](http://www.w3.org/TR/quota-api/)  | OFF       | OFF       |
| ENABLE_REQUEST_ANIMATION_FRAME            | ON        | ON        |
| ENABLE_REMOTE_INSPECTOR                   |           | **ON**    |
| ENABLE_RESOLUTION_MEDIA_QUERY             | OFF       | OFF       |
| ENABLE_SCRIPTED_SPEECH                    | OFF       | (REMOVED)  |
| ENABLE_SHADOW_DOM                         | OFF       | (NO MAINT) |
| ENABLE_SHARED_WORKERS                     | OFF       | **ON**    |
| ENABLE_CSS_SCROLL_SNAP                    |           | **ON**    |
| ENABLE_SPEECH_SYNTHESIS                   | OFF       | **ON**    |
| ENABLE_SQL_DATABASE                       | ON        | ON        |
| ENABLE_STYLE_SCOPED                       | OFF       | (NO MAINT) |
| // ENABLE_SUBPIXEL_LAYOUT                    | OFF       | **ON**    |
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
