# STAR LANCE

[Home](Home) › [アクション](Genre-Action) › STAR LANCE

左右に行進しながら迫る18隻の艦隊を、軽い弾と重い弾で撃ち落とすシューティングゲームです。全6波です。JR100devの`STAR LANCE 4.0.0`（`games/star_lance/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。艦隊の行進と降下、装甲のある前列、狙って撃つ敵の充填と誘導弾（3波目から3発）、軽い弾・重い弾、武器の熱と過熱、撃つ直前の敵を倒したときの冷却、船体とシールドは上流と同じで、上流の1 tickをこの版の1 tickとして移しています。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [アクション](Genre-Action) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/star-lance/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `d11120711eb72ca10623c6f3a5f9e7885e2974397346e53f503a70ebcba58f8a` |
| Package SHA-256 | `9226a1dd73a4c06a136c80ade07da33f46162a9df7c7fb0953500f16ee926075` |
| 起動 | `star-lance.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/star-lance-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/star-lance/0.1.0/star-lance.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=star-lance&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/star-lance-main-f16a800-title.png" alt="STAR LANCE — タイトル画面" width="640">

タイトル画面

<img src="media/star-lance-main-f16a800-help.png" alt="STAR LANCE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/star-lance-main-f16a800-play.png" alt="STAR LANCE — 自動デモで艦隊を撃つ場面" width="640">

自動デモで艦隊を撃つ場面

<img src="media/star-lance-main-f16a800-clear.png" alt="STAR LANCE — 18隻を撃ち落として1つ目の波をクリア" width="640">

18隻を撃ち落として1つ目の波をクリア

<img src="media/star-lance-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1つ目の波の自動デモ（18隻を撃ち落とす）](media/star-lance-main-f16a800-video.webm)（ダウンロード、音付きWebM、19.2秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/star-lance-title.png" alt="STAR LANCE: タイトル画面" width="640">

タイトル画面

<img src="media/star-lance-play.png" alt="STAR LANCE: 自動デモで艦隊を撃つ場面" width="640">

自動デモで艦隊を撃つ場面

<img src="media/star-lance-clear.png" alt="STAR LANCE: 18隻を撃ち落として1つ目の波をクリア" width="640">

18隻を撃ち落として1つ目の波をクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1つ目の波の自動デモ（18隻を撃ち落とす）](media/star-lance-goal.webm)（WebM、音付き、19.1秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- `A` / `D`を押し続けて船（ランス）を左右に動かします。`RETURN`で軽い弾（1ダメージ、熱+3）、`W`で重い弾（2ダメージ、熱+5）を撃ちます。
- 熱（HEAT）が12になると28 tickの間撃てません（`COOLING`）。熱は時間とともに下がります。
- 敵は1隻を選んで点滅しながら充填し、船へ向けて弾を撃ちます（3波目からは左右にも1発ずつ）。点滅中の敵を倒すと熱が4下がり（`COOL +4`）、撃たれません。
- 前列（4波目からは2列）の敵は装甲があり、2ダメージで倒れます。
- 敵の弾に当たると船体（HULL）を1失い、しばらく無敵になります。3つ失うか、艦隊が6段降りてくると失敗です。
- 18隻をすべて倒すと波のクリアです。6波目をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 1波目から始める |
| タイトル | `P` | 1波目の自動デモ（`DEMO`表示） |
| タイトル | `T` | 開発用の自己試験（下記） |
| タイトル | そのほか | 説明 |
| 波 | `A` / `D`（押し続ける） | 左右に動く |
| 波 | `RETURN` / `W` | 軽い弾／重い弾 |
| 波 | `SPACE` | やり直し（確認あり） |
| クリア後 | `RETURN` | 次の波 |
| 失敗後 | `RETURN` | やり直し確認 |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

押し続けの判定はキーボードMCUの走査（`sdk/keyscan.inc`）で読みます。JR-200のMCUは押しているキーを1つだけ返すため、
移動しながらの射撃は、キーを押した瞬間（上流と同じく次のtickまで保持）で行います。

### 最初の目標と序盤のコツ

- 点滅している敵を先に倒すと、撃たれずに熱も下がります。
- 装甲のある前列には重い弾を使います。熱が高いときは軽い弾でつなぎます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 敵 | 水色 | 小さな艦 |
| 装甲のある敵 | 紫 | 大きな艦 |
| 撃つ直前・被弾した敵 | 赤 | 点滅 |
| 爆発 | 黄 | 広がる破片（3段階） |
| ランス | 白（被弾で黄の地に赤、無敵中は点滅） | 砲台 |
| 軽い弾／重い弾 | 黄 | 細い線／太い弾 |
| 敵の弾 | 赤 | 揺れる光 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | 変ロ長調の3声の行進曲（音源F・D・Cを同時に使用、ループ） |
| 軽い弾／重い弾 | 高い2音／低い3音（音源C） |
| 命中 | 下がる3音（音源C） |
| 過熱・被弾 | 3回の警告音（音源C） |
| 冷却 | 上がる4音（音源C） |
| 敵の充填 | 2音の警告（音源C） |
| クリア | 3声の変ロ長調のファンファーレ |
| 失敗 | 3声の下降 |

### 速さ

上流は4/60秒（約0.067秒）に1 tickです。この版は、固定エミュレータで1 tickが約9.5万cycle（約0.071秒、描画とキー走査を含む）です。
被弾の演出の間はtickが止まります。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$64FF`（専用stackと自己試験の結果を含む）です。
ROMなしの固定エミュレータでは、キー走査の初期化に約130万cycleかかるため、試験の操作はその後に始めます。

### 開発と自己試験

tickとキーの時間関係はcycleに依存するため、ルールの一致はプログラム内の自己試験で確かめます
（`sdk/selftest.inc`）。タイトルで`T`を押すと、`tests/selftest.py`の34件のfixture（状態を置いて1 tickまたは1操作）と、
6波それぞれの入力スクリプト（tickに同期した押しているボタンの組）での通し遊びを実行し、結果を`$5000`以降へ書き出します
（爆発の表示位置を除く131 bytes）。
`tests/expectations.json`の期待値は`tests/model.py`（上流`rules.py`のPythonモデル）と`tests/selftest_model.py`が計算した値です。
スクリプトはモデル上で「狙いを合わせ、弾の着地点を避ける」方針で作り、6波すべてを被弾なしでクリアします。
`P`の自動デモは1波目のスクリプトを通常の速さで再生します。
`src/selftest.inc`は`python3 tests/make_selftest.py star-lance`で生成します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始直後の状態、`A`押し続けでの左端までの移動、無操作での撃墜と原因表示、やり直し、自己試験（34件のfixtureと6波の通し遊び）、自動デモでの1波目のクリア、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施（キーボードMCUの走査手順は固定エミュレータの実装に基づく） |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/star-lance/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/star-lance/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 10 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `bf63de40a78324457c379d6a9959c52483d15623fdb198721aec7dd7e41c7753`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/star-lance)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
