## iOS 7.x Changesets

WebKit 536.26.0 〜 537.51.2 までの主な変化をまとめました。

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
