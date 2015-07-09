このエントリは、日本の携帯キャリアから提供されている端末のリリースや更新情報についての情報をまとめたものです。

| Date       | Model                                | Type         | Subject        |
|------------|--------------------------------------|--------------|----------------|
| 2015-07-09 | [AQUOS CRYSTAL Y](http://www.datacider.com/65130.php) | Release | Y!mobile |
| 2015-07-xx | ??? (AQUOS CRYSTAL 2)                | Release      | SoftBank       |
| 2015-07-xx | SO-05G (Xperia Z4 Tablet)            | Release      | docomo         |
| 2015-07-xx | SOV32 (Xperia Z4 Tablet)             | Release      | au             |
| 2015-06-xx | ??? (KYOCERA TORQUE G02)             | Release      | au             |
| 2015-06-xx | ??? (URBANO V02)                     | Release      | au             |
| 2015-06-xx | ??? (KYOCERA Qua tab 01)             | Release      | au             |
| 2015-06-xx | SH-04G (AQUOS EVER)                  | Release      | docomo         |
| 2015-06-xx | SH-05G (AQUOS PAD)                   | Release      | docomo         |
| 2015-06-18 | SO-04G (Xperia A4)                   | Release      | docomo         |
| 2015-06-xx | ??? (AQUOS Xx)                       | Release      | SoftBank       |
| 2015-06-12 | 402SO (Xperia Z4)                    | Release      | SoftBank       |
| 2015-06-11 | SOV31 (Xperia Z4)                    | Release      | au             |
| 2015-06-10 | SO-03G (Xperia Z4)                   | Release      | au             |
| 2015-06-09 | SCL23 (Galaxy S5)                    | OS Update    | 4.4.2 -> 5.0.0 |
| 2015-06-05 | HTV31 (HTC J butterfly)              | Release      | au             |
| 2015-06-05 | SHV32 (AQUOS SERIE)                  | Release      | au             |
| 2015-06-04 | SC-04F (GALAXY S5)                   | OS Update    | 4.4.2 -> 5.0.0 |
| 2015-06-02 | SC-02G (GALAXY S5 ACTIVE)            | OS Update    | 4.4.2 -> 5.0.0 |
| 2015-05-29 | LGV32 (isai vivid)                   | Release      | au             |
| 2015-05-29 | 404SC (Galaxy S6 edge)               | Release      | SoftBank       |
| 2015-05-29 | DM-01G (Disney Mobile)               | Release      | docomo         |
| 2015-05-28 | F-04G (ARROWS NX)                    | Release      | docomo         |
| 2015-05-28 | SH-03G (AQUOS ZETA)                  | Release      | docomo         |
| 2015-03-03 | SOL26 (Xperia Z3)                    | [Patch](#sol26-gpu-reset-patch) | |
| 2015-02-27 | 404KC (KYOCERA DIGNO U)              | Release      | Softbank       |
| 2015-02-05 | F-01F (ARROWS NX F-01F)              | OS Update    | 4.2.2 -> 4.4.2 |

# パッチ提供/修理受付ポリシー

各社から提供されるパッチや OS Update, 修理受付ポリシーについて調べました。

- docomo
    - パッチ提供期間は、提供開始から約3年間です
    - 修理受付終了は、販売開始から約3.5〜4年間ほどです。2015年に発売された端末は2019年に修理受付を終了するようです
- au
    - パッチ提供ポリシーは不明です。提供期間についての記述は見つけられませんでした
- SoftBank
    - パッチ提供期間は、提供開始から約3年間です

発売から3年が経過した端末はサポート終了(EOL)とみなすのが合理的と考えられます。

# SOL26 GPU RESET PATCH

Xperia Z3 には、ブラウザゲームで画面の一部が拡大表示されたり、矩形が黒や特定の色で塗りつぶされるなど、GPU や ドライバを原因とする不具合が潜んでいます。この不具合は再現度はあまり高くないのですが、回避方法がなく、ゲームの進行が不能になるなどの症状となって現れます。Chrome 39 〜 42 で Canvas を使った場合に発生することが確認されています。

この問題を解決する[パッチが au から配布されています](http://www.au.kddi.com/information/notice_mobile/update/update-20150303-01/)。このパッチを当てると、Canvas の描画崩壊が修正されます。

docomo や SoftBank から発売されている Xperia Z3 (SO-01G, 401SO) にはこのパッチが配布されていないため、引き続き不具合が発生しています。Xperia Z3 Compact で発生するかどうかは未確認です。

