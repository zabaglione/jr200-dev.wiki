# NIGHT SWARM

[Home](Home) › [アクション](Genre-Action) › NIGHT SWARM

8方向に動く船で、四方の入口から迫る群れを自動射撃と範囲パルスで倒し続けるアクションゲームです。全6波です。JR100devの`NIGHT SWARM 3.0.0`（`games/night_swarm/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。入口の予告と順番、敵の出現間隔と装甲、3 tickごとの行進、4 tickごとの自動射撃、パルスの範囲と再使用までの時間、4体ごとに残る回収物、船体は上流と同じで、上流の1 tickをこの版の1 tickとして移しています。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.1` |
| ジャンル | [アクション](Genre-Action) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/night-swarm/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `664fc5e47408637382614338e79ef50664a5396a22fb74946d38a6d067147740` |
| Package SHA-256 | `93535c74760e267ea606d7d4f5256ac7107db351e40408921764d8a56cf962a7` |
| 起動 | `night-swarm.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-title-artwork-2026-11-22/night-swarm-0.1.1.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/night-swarm/0.1.1/night-swarm.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=night-swarm&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 画面

<img src="media/night-swarm-title.png" alt="NIGHT SWARM: タイトル画面" width="640">

タイトル画面

<img src="media/night-swarm-play.png" alt="NIGHT SWARM: 自動デモで群れを迎え撃つ場面" width="640">

自動デモで群れを迎え撃つ場面

<img src="media/night-swarm-clear.png" alt="NIGHT SWARM: 12体を倒して1つ目の波をクリア" width="640">

12体を倒して1つ目の波をクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

## 動画

[1つ目の波の自動デモ（12体を倒して夜明け）](media/night-swarm-goal.webm)（WebM、音付き、17.1秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 8×8の盤で船を動かします。`W`/`X`（または`S`）で上下、`A`/`D`で左右、`Q`/`E`/`Z`/`C`で斜めに1マス動きます。
- 敵は盤の外周の入口（水色の渦、次の出現位置）から現れ、3 tickごとに船へ1マス近づきます。装甲のある敵（赤）は2回、ない敵（紫）は1回で倒れます。
- 4 tickごとに、距離2以内の最初の敵へ自動で撃ちます。`RETURN`で距離3以内の全員に当たるパルスを出します（その後8 tick使えません）。
- 敵が船に重なると、何体でも船体（HULL）を1失います。4つ失うと失敗です。
- 4体倒すごとに回収物（緑）が残ります。拾うと船体が1回復し（最大4）、パルスがすぐ使えます。
- 12体＋（波番号−1）×2体を倒すと波のクリアです。6波目をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 1波目から始める |
| タイトル | `P` | 1波目の自動デモ（`DEMO`表示） |
| タイトル | `T` | 開発用の自己試験（下記） |
| タイトル | そのほか | 説明 |
| 波 | `W` / `A` / `D` / `X`（`S`） | 上・左・右・下へ1マス |
| 波 | `Q` / `E` / `Z` / `C` | 左上・右上・左下・右下へ1マス |
| 波 | `RETURN` | パルス（`PULSE READY`のとき） |
| 波 | `SPACE` | やり直し（確認あり） |
| クリア後 | `RETURN` | 次の波 |
| 失敗後 | `RETURN` | やり直し確認 |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

上流の8方向入力（QWE/AD/ZXC）に合わせ、`X`を下にしています。`S`も下として使えます。

### 最初の目標と序盤のコツ

- 自動射撃は距離2以内にしか届きません。敵が集まったらパルスでまとめて倒します。
- 入口の渦を見て、次の敵が来る側から少し離れておきます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 船 | 白 | 向きのある船 |
| 装甲のある敵 | 赤 | 大きな虫 |
| 装甲のない敵 | 紫 | 小さな虫 |
| 入口（次の出現） | 水色 | 渦 |
| 回収物 | 緑 | 光る玉 |
| パルス・射撃 | 黄 | 星形の輪 |
| 被弾・撃破・回収 | 黄の地に赤／白の地に黄／緑の地に水色 | 点滅 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ハ短調の3声の緊迫した曲（音源F・D・Cを同時に使用、ループ） |
| 自動射撃 | 短い高い音（音源C） |
| 撃破・回収 | 上がる3音（音源C） |
| 装甲に当たる | 短い低い音（音源C） |
| パルス | 上がる5音（音源C） |
| 被弾 | 崩れる4音（音源C） |
| クリア | 3声のハ長調の夜明け |
| 失敗 | 3声の下降 |

### 速さ

上流は10/60秒（約0.17秒）に1 tickです。この版は、固定エミュレータで1 tickが約20万cycle（約0.15秒、描画を含む）です。
移動、行進、射撃、パルス、被弾と撃破の演出の間はtickが止まります。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$5FFF`（専用stackと自己試験の結果を含む）です。

### 開発と自己試験

tickとキーの時間関係はcycleに依存するため、ルールの一致はプログラム内の自己試験で確かめます
（`sdk/selftest.inc`）。タイトルで`T`を押すと、`tests/selftest.py`の27件のfixture（状態を置いて1 tickまたは1操作）と、
6波それぞれの入力スクリプト（tickに同期した操作列）での通し遊びを実行し、結果を`$5000`以降へ書き出します。
`tests/expectations.json`の期待値は`tests/model.py`（上流`rules.py`のPythonモデル）と`tests/selftest_model.py`が計算した値です。
スクリプトはモデル上で1 tickごとに次の手を先読みで選んで作り、6波すべてを船体を失わずにクリアします。
`P`の自動デモは1波目のスクリプトを通常の速さで再生します。
`src/selftest.inc`は`python3 tests/make_selftest.py night-swarm`で生成します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始直後の状態、斜め移動、無操作での船体の喪失と原因表示、やり直し、自己試験（27件のfixtureと6波の通し遊び）、自動デモでの1波目のクリア、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/night-swarm/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/night-swarm/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 11 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7f65a87ada7d620db1b360b94123aa68d8d095e1`
- Source snapshot SHA-256: `3ad77886eb79f1271e7326621258b82f864c7043944cdb1ea76a985eace7b6d3`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/night-swarm)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
