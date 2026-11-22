# BRICK PULSE

[Home](Home) › [アクション](Genre-Action) › BRICK PULSE

A／Dを押し続けてパドルを動かし、ボールで12面のブロックを崩すアクションゲームです。各面3球、何度も当てる装甲ブロック、3面目からのドローン、6面目からの爆弾、W／S／Gのアイテムがあります。JR100devの`BRICK PULSE 2.3.1`（`games/brick_pulse/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。面の構成、反射、得点に当たる数値、残球、敵とアイテムの出現、効果時間は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.1` |
| ジャンル | [アクション](Genre-Action) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/brick-pulse/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `ed27d003afab3adda49d722514bed00ffe10575cac8cfc0f9bcfb34e15f86972` |
| Package SHA-256 | `327c6ce5017b68a2d10c4cd821a6c1a0019097c22ffb448c8421b74d4d406a7e` |
| 起動 | `brick-pulse.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/brick-pulse-0.1.1/brick-pulse-0.1.1.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/brick-pulse/0.1.1/brick-pulse.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=brick-pulse&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/brick-pulse-main-f16a800-title.png" alt="BRICK PULSE — 所有ROM/FONTの通常MLOAD/USR後のタイトル画面（無加工）" width="640">

所有ROM/FONTの通常MLOAD/USR後のタイトル画面（無加工）

<img src="media/brick-pulse-main-f16a800-help.png" alt="BRICK PULSE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/brick-pulse-main-f16a800-play.png" alt="BRICK PULSE — 所有ROM/FONTで第1面を実行し、A/Dの保持と離上を試した場面（無加工）" width="640">

所有ROM/FONTで第1面を実行し、A/Dの保持と離上を試した場面（無加工）

<img src="media/brick-pulse-main-f16a800-clear.png" alt="BRICK PULSE — 所有ROM/FONTの自動デモで第1面をクリアした場面（無加工）" width="640">

所有ROM/FONTの自動デモで第1面をクリアした場面（無加工）

<img src="media/brick-pulse-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[所有ROM/FONTで通常MLOAD/USR後、Pで第1面を自動デモクリアするまで（等速、実ゲームPCM、無加工）](media/brick-pulse-main-f16a800-video.webm)（ダウンロード、音付きWebM、45.4秒、等速）

動画の撮影方法はローカル実ROMで通常カセット起動です。操作図解には合成ROMによる撮影を含みます。

## 配布版の画面・動画

### 画面

<img src="media/brick-pulse-title.png" alt="BRICK PULSE: 所有ROM/FONTの通常MLOAD/USR後のタイトル画面（無加工）" width="640">

所有ROM/FONTの通常MLOAD/USR後のタイトル画面（無加工）

<img src="media/brick-pulse-play.png" alt="BRICK PULSE: 所有ROM/FONTで第1面を実行し、A/Dの保持と離上を試した場面（無加工）" width="640">

所有ROM/FONTで第1面を実行し、A/Dの保持と離上を試した場面（無加工）

<img src="media/brick-pulse-clear.png" alt="BRICK PULSE: 所有ROM/FONTの自動デモで第1面をクリアした場面（無加工）" width="640">

所有ROM/FONTの自動デモで第1面をクリアした場面（無加工）

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

### 動画

[所有ROM/FONTで通常MLOAD/USR後、Pで第1面を自動デモクリアするまで（等速、実ゲームPCM、無加工）](media/brick-pulse-goal.webm)（WebM、音付き、45.4秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 面のブロックをすべて壊し、ドローンがいる面ではドローンも倒すと面クリアです。
- パドルの下へボールを落とすと1球減り、3球すべて失うと失敗です（`TRY AGAIN`）。
- 12面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

| 要素 | 内容 |
| --- | --- |
| ブロック | 黄＝あと1回、紫＝2回、赤＝3回。模様も回数で変わる |
| ドローン | 3面目から上段を往復。当てると減り、全滅で`G`を落とす |
| 爆弾 | 6面目からドローンが落とす。パドルに当たると`JAM`（幅4、約48 tick） |
| `W` | パドルが幅10に広がる（`WIDE`） |
| `S` | ボールが半分の速さになる（`SLOW`） |
| `G` | 下に1回だけボールや爆弾を防ぐ線を張る（`GUARD`） |

アイテムはブロックを3個壊すごとに落ち、同時に落ちるのは1個だけです。

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D`（押し続ける） | パドルを左右に動かす。短く押すと1歩だけ動く |
| `RETURN` | タイトルで開始、面クリア後に次の面、失敗後にやり直し確認 |
| `P`（タイトル） | 1面の自動デモを見る（`DEMO`表示） |
| `CTRL+C` | ゲームの終了処理を通してBASICへ戻る。Webエミュレータでは`CTRL+SHIFT+C`で送る |

押している間の判定はキーボードMCUの走査（BASIC ROMの入力走査と同じ手順）で読みます。
キーを離すと次のtickで止まり、ブラウザのフォーカスが外れてキーが離された場合も同じです。
ブロックに当たったときの点滅と破片の演出の間はゲームの時計が止まります。
ジョイスティックには対応していません。
Webエミュレータの`Escape`キーはJR-200の`BREAK`（NMI）です。ゲームの終了処理を通らず、
画面が復元されないため、終了操作には使わないでください。

### 最初の目標と序盤のコツ

- ボールはパドルの端で当てると斜めに、中央付近で当てると急角度で跳ね返ります。
- 最初の目標は1面（装甲なし、12個）を3球のうちにクリアすることです。
- 爆弾が落ちる面では、`G`を取っておくと爆弾を1回防げます。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAMとキー制御ポートは起動前の状態に戻ります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$5FFF`（専用stackと自己試験の結果を含む）です。
上流は1 tick＝1/60秒×5でしたが、この版は1 tickが約10万cycle（固定エミュレータで約13 tick/秒）です。

### 開発と自己試験

タイトルで`T`を押すと開発用の自己試験を実行し、終わるとタイトルへ戻ります。
`tests/fixtures.py`の34件の状態から1 tickずつ進めた結果と、自動操縦で12面を最後まで遊んだ結果を
`$5000`以降のRAMへ書き出します。`tests/expectations.json`の期待値は`tests/model.py`（上流ルールの
Pythonモデル）が計算した値で、固定runnerはエミュレータ上の結果が一致しなければ失敗します。
自動操縦は全12面を計8,918 tickでクリアします。`src/fixtures.inc`は`tests/make_fixtures.py`で
`tests/fixtures.py`から生成します。

キー入力はtickとの時間関係で結果が変わるため、短押し・押し続けの試験はパドル位置だけを観測します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 34件のルールfixture、自動操縦での12面クリア、自動デモ、無入力での3球喪失と再挑戦、短押し・押し続け・離上、BASIC復帰を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR` | 固定runnerで12面の自己試験、1面の自動デモ、3球喪失・再挑戦、左右の保持・離上を確認。ローカルChromiumの100%速度で起動・単発操作・`CTRL+SHIFT+C`でのBASIC復帰を確認し、終了前後のPCG・画面コード・属性・フォントの比較対象各256バイトは一致。ローカルChrome 153／Firefox 155／Playwright WebKit 26.6では100%速度の第1面で短押し・保持・離上・タブフォーカス喪失を確認し、最初の移動までそれぞれ70／77／55ms。native Safari 26.6.2では公開0.1.0の第12面で180ms短押しの未応答を発見。修正版0.1.1のCJRを通常MLOAD/USRから3回試験し、15件の押下すべて応答、最大34ms。方法と数値は[追加受入記録](https://github.com/zabaglione/jr200-dev/blob/main/docs/BRICK_PULSE_SAFARI_ACCEPTANCE.md)を参照。公開版の選択はWebカタログの版表示で確認 |
| 物理JR-200 | 未実施（キーボードMCUの走査手順は固定エミュレータの実装に基づく） |

### ライセンス

移植固有のソースと絵は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/brick-pulse/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/brick-pulse/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `42a0f00010036c247d130766b5fb8747acb20238`
- Source snapshot SHA-256: `5ed6ae62dfd735ec60e1480c4af19d8f34ccfafee48f95c9a15fa4dce3e14ed2`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/brick-pulse)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
