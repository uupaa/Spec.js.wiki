## Spec.prototype.isWebStoage

Spec#isWebStorage():Boolean は、 WebStorage が利用可能な場合に true を返します。  

```js
function Spec_isWebStoage() { // @ret Boolean
                              // @desc enable and writable WebStorage
    if ( !("sessionStorage" in global) &&
         !("localStorage" in global) ) {
        return false;
    }
    return !_writeSesscionStorage(global["sessionStorage"], "__SPEC__", "OK") &&
           !_writeSesscionStorage(global["localStorage"],   "__SPEC__", "OK");

    function _writeSesscionStorage(storage, key, value) {
        try {
            if (storage && storage.setItem) {
                storage.setItem(key, value);
                if (storage.getItem(key) === value) {
                    storage.removeItem(key);
                    return true;
                }
            }
        } catch (o_o) {}
        return false;
    }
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

```js
function Spec_isWebSQL() { // @ret Boolean
                           // @desc enable WebSQL
    return "openDatabase" in global;
}
```

## Spec.prototype.isIndexedDB

Spec#isIndexedDB():Boolean は、 IndexedDB が利用可能な場合に true を返します。  

```js
function Spec_isIndexedDB() { // @ret Boolean
                              // @desc enable IndexedDB
    return "indexedDB" in global;
}
```


## Spec.prototype.isApplicationCache

Spec#isApplicationCache():Boolean は、 Application Cache が利用可能な場合に true を返します。  

```js
function Spec_isApplicationCache() { // @ret Boolean
                                     // @desc enable ApplicationCache
    return "applicationCache" in global;
}
```

## Spec.prototype.isDiskQuota

Spec#isDiskQuota():Boolean は、 Disk Quota が利用可能な場合に true を返します。  

```js
function Spec_isDiskQuota() { // @ret Boolean
                              // @desc enable Disk quota
    if ("navigator" in global) {
        var temporaryStorage = navigator["temporaryStorage"] ||
                               navigator["webkitTemporaryStorage"];
        return !!temporaryStorage;
    }
    return false;
}
```
