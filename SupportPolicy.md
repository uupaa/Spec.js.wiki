このエントリでは、デバイスを断捨離する方法について説明します。

この機能を使用するには、**あらかじめデバイスのサポートポリシーを決めておく** 必要があります。

------

## デバイスのサポートポリシーを明らかにする

Spec.SETTING.xxx にパラメタを設定し、[Spec#SLOW_CPU](./Spec#slow_cpu), [Spec#SLOW_GPU](./Spec#slow_gpu), [Spec#OLD_DEVICE](./Spec#old_device) を参照することで、サポート対象のデバイスかどうかをブラウザ上で判別することができます。

```js
// --- サポートポリシーをコード化する ---
Spec.SETTING.CPU_SPEED_THRESHOLD  = 1.5; // 1.5 GHz 以下の遅いCPUはサポートしたくない
Spec.SETTING.CPU_CORES_THRESHOLD  = 2;   // デュアルコア以下の遅いCPUはサポートしたくない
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

> iPad Air 2, Nexus 9, Nexus 6, Nexus 5, Mi Pad, ASUS_Z00AD, ME581C, SHIELD Tablet,
> Nexus Player, SO-03G, SO-04G, SO-05G, SC-04G, SC-05G, SH-03G, SH-05G, F-04G, DM-01G,
> SO-01G, SO-02G, SC-01G, SC-02G, SC-03G, SH-01G, SH-02G, F-02G, F-03G, SC-04F, SO-03F,
> SO-04F, SO-05F, SH-04F, SH-05F, SH-06F, F-05F, L-01F, SC-01F, SC-02F, SH-01F, SH-01FDQ,
> SH-02F, SO-01F, SO-02F, F-01F, F-02F, F-03F, SCV31, SOV31, SOT31, HTV31, LGV32, SHV32,
> KYV33, SHV31, KYV32, SCT21, LGV31, KYV31, SOL26, SCL24, AST21, SOT21, HTL23, KYY23,
> SHL25, SCL23, SOL25, LGL24, SHT22, SHL24, LGL23, SOL24, FJT21, SOL23, SCL22, KYL22,
> LGL22, SHL23, FJL22, 402SO, 404SC, 402SH, 401SO, 304SH, SBM303SH, DM016SH, 301F,
> SBM302SH, KFSAWA, KFSAWI, KFAPWA, KFAPWI, KFTHWA, KFTHWI, Lumia 930, Lumia Icon, Lumia 1520"

非サポートデバイスの一覧を確認するには[Spec#LEGACY_DEVICE](./Spec#legacy_device) を使います。
