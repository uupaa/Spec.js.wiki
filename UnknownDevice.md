発売されたばかりの端末や国外で発売された端末は [SpecCatalog] に載っていません。
このようなデバイスは、特殊なケースとして以下のように処理します。

- iOS なら iPhone 5 によく似たデバイスとして扱います
- Android なら Nexus 5 によく似たデバイスとして扱います
- [Spec#USER_AGENT](./Spec#user_agent) から取得できた情報は各プロパティにそのまま設定します
    - Spec#DEVICE, Spec#OS, Spec#OS_VERSION などは USER_AGENT から取得した値になります

以下は、USER_AGENT に架空のデバイス **Nexus Ace** を設定した例です。

```js
var spec = new Spec();

spec.USER_AGENT = "Mozilla/5.0 (Linux; Android 6.0.5; en-us; Nexus Ace Build/JOP40D)" +
                  " AppleWebKit/535.19 (KHTML, like Gecko)" +
                  " Chrome/18.0.1025.166 Mobile Safari/535.19";

console.log( spec.DEVICE );     // "Nexus Ace"  (USER_AGENT から取得できた情報です)
console.log( spec.OS );         // "Android"    (USER_AGENT から取得できた情報です)
console.log( spec.OS_VERION);   // "6.0.5"      (USER_AGENT から取得できた情報です)
console.log( spec.SOC );        // "MSM8974AA"  (Nexus 5 の SoC です)
console.log( spec.GPU );        // "ADRENO 330" (Nexus 5 の GPU です)

console.log( spec.has(spec.DEVICE) ); // false  (SpecCatalog に存在しないデバイスIDです)
```

[SpecCatalog]: https://github.com/uupaa/Spec.js/blob/master/lib/SpecCatalog.js
