Spec.js には、[Spec#SLOW_CPU](./Spec#slow-cpu), [Spec#SLOW_GPU](./Spec#slow-gpu), [Spec#OLD_DEVICE](./Spec#old-device) があります。これらはデバイスが古いかどうかを客観的に示すプロバティです。 

Spec#SLOW_CPU や Spec#SLOW_GPU は、デフォルトでは **2012年夏頃に国内で発売された Android 4.0 なデバイスや、ローエンドなデバイス** で true になります(例外もあります)。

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

Spec#OLD_DEVICE は、デフォルトでは **発売から 24ヶ月 または 24 + 6ヶ月が経過したデバイス** で true になります。  

これらのデフォルト値は以下の理由から導いています。

- 2年縛り文化
    - 24ヶ月ごとに新しいデバイスに乗り換えるユーザが多くいます
- バッテリー寿命の劣化
    - 500回充電すると容量が60%に劣化し、1000回充電すると40%になります
- Nexus シリーズのアップデートポリシー
    - Google Nexus シリーズの OS アップデート保証期間は発売から18ヶ月です
- 人気のあるデバイスは +6ヶ月
    - 販売実績があり影響力の高いデバイスは、発売後も OS アップデートが継続的に行われます
    - 反対にあまり売れなかったデバイスや、問題の多いデバイスはアップデートされません

## デバイスのサポートポリシーを明らかにする

以下のようにすると、サポート対象のデバイスをコントロールできます。参考にしてください。

```js
Spec.SETTING.CPU_SPEED_THRESHOLD  = 2.0; // 2.0GHz 以上のCPUを持つデバイスのみをサポートしたい
Spec.SETTING.CPU_CORES_THRESHOLD  = 4;   // クアッドコアのCPUを持つデバイスのみをサポートしたい
Spec.SETTING.GPU_GFLOPS_THRESHOLD = 120; // 120GFLOPS 以上のヌルヌル動作するデバイスのみをサポートしたい
Spec.SETTING.OLD_DEVICE_THRESHOLD = 40;  // 発売から40ヶ月(+6ヶ月)以内のデバイスのみをサポートしたい

var spec = new Spec();
if (spec.SLOW_CPU || spec.SLOW_GPU || spec.OLD_DEVICE || !spec.WEBGL_CONTEXT) {
  alert("お使いのデバイスはサポートしていません");
  location.href = "http://example.com";
}
```

## ゴーストデバイスに取り憑かれないために

全てのデバイスを均等にケアすることはできません。  
開発リソースは限られています。貴重なリソースは新しい事を生み出すために使うべきです。  
「古いデバイスを手厚くサポートし、収益を最大化したい」と考える方は、そのための人を雇用するべきです。雇用できない場合はすっぱりと諦めましょう。無い袖は振れません。

また、アクセスログに現れるが、実際にはシェアが殆どない **ゴーストデバイス** に取り憑かれ、絶望し「Web は(古くて非力なデバイスが多くて)ダメだ」「Web は死んだ」と言う人もいますが、そういう人にこそ、Spec.js を使ってもらいたいと考えています。