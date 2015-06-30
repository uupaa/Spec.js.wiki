このエントリでは、デバイスを断捨離する方法について説明します。

この機能を使用するには、**あらかじめデバイスのサポートポリシーを決めておく** 必要があります。

------

## デバイスのサポートポリシーを明らかにする

Spec.SETTING.xxx にパラメタを設定し、[Spec#SLOW_CPU](./Spec#slow_cpu), [Spec#SLOW_GPU](./Spec#slow_gpu), [Spec#OLD_DEVICE](./Spec#old_device) を参照することで、サポート対象のデバイスかどうかをブラウザ上で判別することができます。

```js
// --- サポートポリシーをコード化する ---
Spec.SETTING.CPU_SPEED_THRESHOLD  = 2.0; // 1.5 GHz 以下のCPUを持つデバイスはサポートしたくない
Spec.SETTING.CPU_CORES_THRESHOLD  = 2;   // デュアルコア以下のCPUを持つデバイスはサポートしたくない
Spec.SETTING.GPU_GFLOPS_THRESHOLD = 80;  // 80 GFLOPS 以下のヌルヌル動かないデバイスはサポートしたくない
Spec.SETTING.OLD_DEVICE_THRESHOLD = 36;  // 発売から36ヶ月(+6ヶ月)以上経過したデバイスはサポートしたくない

// --- サポートポリシーに基づき判定する ---
var spec = new Spec();

if (spec.SLOW_CPU || spec.SLOW_GPU || spec.OLD_DEVICE || !spec.WEBGL_CONTEXT) {
  alert("お使いの端末では快適に遊ぶ事ができません");
  location.href = "http://example.com/sorry.html";
}
```

### 2012年夏モデルを断捨離する

2012年夏頃に国内で発売された Android 4.0 なデバイスや、古い iOS デバイスを判別する例です。

```js
// 設定せずデフォルト値のまま使う
// Spec.SETTING.CPU_SPEED_THRESHOLD  = 1.2; // 1.2 GHz 以上のCPUを持つデバイスのみをサポートしたい
// Spec.SETTING.CPU_CORES_THRESHOLD  = 2;   // デュアルコア以上のCPUを持つデバイスのみをサポートしたい
// Spec.SETTING.GPU_GFLOPS_THRESHOLD = 19;  // 19 GFLOPS 以上で動作するデバイスのみをサポートしたい

var spec = new Spec();

if (spec.SLOW_CPU || spec.SLOW_GPU) {
  alert("お使いの端末では快適に遊ぶ事ができません");
}
```

この例では主に以下の非力なデバイスを断捨離できます。

- iOS
    - iPhone 3G/3GS/4/4S
    - iPad 1/2/3/mini
    - iPod touch 3/4/5
- Android
    - Android one
    - Nexus S/one/
    - Galaxy Nexus/S/S II/Tab
    - Xperia PLAY/arc/acro/acro HD/ray
    - Zenfone 5


特別扱いする場合は、個別に指定してください。

```js
var spec = new Spec();

if (spec.SLOW_CPU || spec.SLOW_GPU) {
  var ready = false;

  if (spec.OS === "iOS") { // iOS デバイスは除外する
    ready = true;
  } else if (/^(Xperia|Galaxy)/.test(spec.DEVICE)) { // 大人の事情
    ready = true;
  }

  if (!ready) {
    alert("お使いの端末では快適に遊ぶ事ができません");
  }
}
```

## デフォルト値の根拠について

| Property   | デフォルト値                  |
|-----------|------------------------------|
| [`Spec#SLOW_CPU`](./Spec#slow_cpu)  | 1.2 GHz 以下で 2 Core 以下の非力なCPU |
| [`Spec#SLOW_GPU`](./Spec#slow_gpu)  | 19 GFLOPS 以下の非力なGPU           |
| [`Spec#OLD_DEVICE`](./Spec#old_device) | 24ヶ月または30ヶ月が経過した古いデバイス |

これらのデフォルト値は、以下を根拠に設定しています。

- 2年縛り文化
    - 24ヶ月ごとに新しいデバイスに乗り換えるユーザが多くいます
- バッテリー寿命の劣化
    - 500回充電すると容量が60%に劣化し、1000回充電すると40%になります
- Nexus シリーズのアップデートポリシー
    - Google Nexus シリーズの OS アップデート保証期間は発売から18ヶ月です
- 人気のあるデバイスは +6ヶ月
    - 販売実績があり影響力の高いデバイスは、発売後も OS アップデートが継続的に行われます
    - 反対にあまり売れなかったデバイスや、問題の多いデバイスはアップデートされません

## サポートポリシーに該当するデバイスの確認

[Spec#SUPPORT_DEVICE](./Spec#support_device) を使うと、設定したサポートポリシーに該当するデバイスの一覧を確認できます。

```js
Spec.SETTING.CPU_SPEED_THRESHOLD  = 2.0; // 2.0 GHz 以上のCPUを持つデバイスのみをサポートしたい
Spec.SETTING.CPU_CORES_THRESHOLD  = 4;   // クアッドコア以上のCPUを持つデバイスのみをサポートしたい
Spec.SETTING.GPU_GFLOPS_THRESHOLD = 120; // 120 GFLOPS 以上のヌルヌル動くデバイスのみをサポートしたい
Spec.SETTING.OLD_DEVICE_THRESHOLD = 12;  // 発売から12ヶ月(+6ヶ月)以内のデバイスのみをサポートしたい

var spec = new Spec();
spec.SUPPORT_DEVICE.join(", ");
```

> Nexus 9, Nexus 6, Mi Pad, SHIELD Tablet, SO-04G, DM-01G, SO-01G, SO-02G,
> SC-01G, SC-02G, SC-03G, SH-01G, SH-02G, F-02G, F-03G, SC-04F, SO-04F,
> SH-06F, SO-02F, KYV33, SHV31, KYV32, SCT21, LGV31, KYV31, SOL26, SCL24,
> SOT21, HTL23, KYY23, SHL25, SCL23, LGL24, SOL24, SOL23, 402SH, 401SO,
> KFSAWA, KFSAWI, KFAPWA, KFTHWA, Lumia 930"

非サポートデバイスの一覧を確認するには[Spec#LEGACY_DEVICE](./Spec#legacy_device) を使います。
