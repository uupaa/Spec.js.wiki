## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [new Spec](#new-spec) - インスタンスを生成します
- [Spec.has](#spechas) - [SpecCatalog] に一致するIDがあるか検索します
- [Spec.dump](#specdump) - 条件に一致するデバイスの一覧をダンプします

## new Spec

new Spec(**ua**:[UserAgent](https://github.com/uupaa/UserAgent.js/wiki/UserAgent)) は、デバイス情報の収集と分析を行い、Spec のインスタンスを返します。

返されるインスタンスを通じてデバイスの情報を取得できます。

| Spec properties                                                          | result      |                   |
|--------------------------------------------------------------------------|-------------|-------------------|
| <a name="UNKNOWN">[`spec.UNKNOWN`](#unknown)                             | false       | 不明なデバイスIDならtrue |
| <a name="SOC">[`spec.SOC`](#soc)                                         | "A6"        | SoC ID            |
| <a name="GPU">[`spec.GPU`](#gpu)                                         | "SGX543MP3" | GPU ID            |
| <a name="RAM">[`spec.RAM`](#ram)                                         | 1024        | デバイスのRAM(MB) |
| <a name="BLE">[`spec.BLE`](#ble)                                         | true        | BLEが使用可能ならtrue |
| <a name="NFC">[`spec.NFC`](#nfc)                                         | true        | NFCが使用可能ならtrue |
| <a name="ATOM">[`spec.ATOM`](#atom)                                      | false       | ATOMならtrue |
| <a name="SIMD">[`spec.SIMD`](#simd)                                      | true        | SIMD(NEON)が使用可能ならtrue |
| <a name="MAX_THREADS">[`spec.MAX_THREADS`](#max_threads)                 | 2           | 最大スレッド数 |
| <a name="MAX_TOUCH_POINTS">[`spec.MAX_TOUCH_POINTS`](#max_touch_points)  | 5           | 最大タッチポイント数 |
| <a name="LOW_END">[`spec.LOW_END`](#low_end)                             | false       | 低スペックデバイスで true |
| <a name="OUTMODED">[`spec.OUTMODED`](#outmoded)                          | false       | 古いデバイスで true |

```js
var ua = new UserAgent();
var spec = new Spec(ua);

ua.DEVICE       // -> "Nexus 5"

spec.LOW_END    // -> false
spec.OUTMODED   // -> false
```


## SOC

System-on-a-chip 名です。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.SOC // -> "MSM8255"
```

## GPU

GPU 名です。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.GPU // -> "ADRENO 320"
```


## RAM

デバイスに搭載されているメモリです。単位はMBです。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.RAM // -> 2048
```


## BLE

デバイスに Bluetooth Low Energy が搭載されている場合に true になります。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.BLE // -> true
```

## NFC

デバイスに NFC が搭載されている場合に true になります。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.NFC // -> true
```

## ATOM

デバイスに Intel ATOM プロセッサーが搭載されている場合に true になります。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.ATOM // -> true
```


## SIMD

デバイスで SIMD (NEON) が利用可能な場合に true になります。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.SIMD // -> true
```

## MAX_THREADS

デバイスの最大スレッド数です。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.MAX_THREADS // -> 2
```

## MAX_TOUCH_POINTS

デバイスの最大同時タッチ数です。1 ならマルチタッチ機能は利用できません。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.MAX_TOUCH_POINTS // -> 5
```

## LOW_END

遅い CPU や 遅い GPU を搭載したデバイスで true になります。

このプロパティは、
Spec.THRESHOLD.LOW_END_CPU_CORES,
Spec.THRESHOLD.LOW_END_CPU_SPEED,
Spec.THRESHOLD.LOW_END_GPU_GFLOPS の値に依存します。

[SupportPolicy](./SupportPolicy) を参照してください。


```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.LOW_END // -> false
```


## OUTMODED

発売から一定期間(24ヶ月または30ヶ月)が経過したデバイスで true になります。

このプロパティは、Spec.THRESHOLD.OUTMODED の値に依存します。

デフォルトでは発売から24ヶ月経過したデバイスで true になり、
OS バージョンアップが行われたデバイスは30ヶ月後に true になります。

[SupportPolicy](./SupportPolicy) を参照してください。

```js
var ua = new UserAgent();
var spec = new Spec(ua);

spec.OUTMODED // -> false
```


## Spec.has

Spec.has(**id**:IDString):Boolean は、**id** が [SpecCatalog] に存在する場合に true を返します。

```js
Spec.has("Nexus 7")    // -> true
Spec.has("ADRENO 420") // -> true
Spec.has("A8X")        // -> true
```

## Spec.dump

Spec.dump(**type**:String = "modern"):DeviceIDArray は type に指定した条件に一致するデバイスIDの配列を返します。


| type              | filter             |
|-------------------|--------------------|
| "modern"          | 低スペックではなく、発売から2年以内のデバイスの一覧 |
| "lowend"          | 低スペックのデバイスの一覧 |
| "outdated"        | 発売から2年以上経過したデバイスの一覧 |
| "onehand"         | 片手で操作可能なデバイスの一覧 |
| "bothhands"       | 両手で操作可能なデバイスの一覧 |



[SpecCatalog]: https://github.com/uupaa/Spec.js/blob/master/lib/SpecCatalog.js


