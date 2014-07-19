## Spec.prototype.isGoodByeAndroidBrowser

Spec#isGoodByeAndroidBrowser():Boolean は、spec.WEB_VIEW が false で Android 4.0〜4.3 の Android Browser の場合に true を返します。 

```js
function Spec_isGoodByeAndroidBrowser() { // @ret Boolean
                                          // @desc is Android 4.0-4.3 Browser
    var osVer = parseFloat(this["OS_VERSION"]);

    if (!this["WEB_VIEW"]) {
        if (this["OS"] === "Android") {
            if (osVer >= 4.0 && osVer < 4.4) {
                var ua = this["USER_AGENT"];

                if ( /Chrome/.test(ua) ) {
                    if ( /Version/.test(ua) ) {
                        return true;
                    }
                } else if ( !/Silk|Firefox/.test(ua) ) {
                    return true;
                }
            }
        }
    }
    return false;
}
```

## Spec.prototype.getHardwareConcurrency

Spec#getHardwareConcurrency():Boolean は、CPUの物理的なコア数を取得します。  
このAPIが返す値を使って、そのデバイスで利用可能な WebWorkers の同時スレッド数を推定することができます。

4 core Intel Core i7 では 8 になります。

```js
function Spec_getHardwareConcurrency() { // @ret Integer - from 1
    var nav = global["navigator"] || {};
    var cores = nav[ this.prefix(nav, "hardwareConcurrency") ] || this["CPU_CORES"] || 1;

    return cores;
}
```

## Spec.prototype.getMaxConnections

## Spec.prototype.getConnectionsPerHost

## Sepc.prototype.isMobileDevice