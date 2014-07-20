## Spec.prototype.isWebStoage

Spec#isWebStorage():Boolean は、 WebStorage が利用可能な場合に true を返します。  
プライベートブラウジングモードでは false を返します。

```js
function Spec_isWebStoage() { // @ret Boolean
                              // @desc enable WebStorage
    if ("localStorage" in global) {
        return !_isPrivateMode();
    }
    return false;
}
```

```js
var spec = new Spec();

if ( spec.isWebStoage() ) {
    ;
}
```

## Spec.prototype.isWebSQL

Spec#isWebSQL():Boolean は、WebSQL が利用可能な場合に true を返します。
プライベートブラウジングモードでは false を返します。

```js
function Spec_isWebSQL() { // @ret Boolean
                           // @desc enable WebSQL
    if ("openDatabase" in global) {
        return !_isPrivateMode();
    }
    return false;
}
```


## Spec.prototype.isIndexedDB

Spec#isIndexedDB():Boolean は、 IndexedDB が利用可能な場合に true を返します。  
プライベートブラウジングモードでは false を返します。

```js
function Spec_isIndexedDB() { // @ret Boolean
                              // @desc enable IndexedDB
    if ("indexedDB" in global) {
        return !_isPrivateMode();
    }
    return false;
}
```


## Spec.prototype.isApplicationCache

Spec#isApplicationCache():Boolean は、 Application Cache が利用可能な場合に true を返します。  
プライベートブラウジングモードでは false を返します。

```js
function Spec_isApplicationCache() { // @ret Boolean
                                     // @desc enable ApplicationCache
    if ("applicationCache" in global) {
        return !_isPrivateMode();
    }
    return false;
}
```

## Spec.prototype.isQuota

Spec#isQuota():Boolean は、 Disk Quota が利用可能な場合に true を返します。  
プライベートブラウジングモードでは false を返します。

```js
function Spec_isQuota() { // @ret Boolean
                          // @desc enable Disk quota
    if ("navigator" in global) {
        var persistentStorage = navigator[ this.prefix(navigator, "persistentStorage") ];

        if (persistentStorage) {
            return !_isPrivateMode();
        }
    }
    return false;
}
```
