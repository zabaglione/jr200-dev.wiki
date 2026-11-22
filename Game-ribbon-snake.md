# RIBBON SNAKE

[Home](Home) › [アクション](Genre-Action) › RIBBON SNAKE

餌を食べて伸びるリボン（蛇）を操り、6つの庭で目標の数だけ餌を食べるアクションゲームです。JR100devの`RIBBON SNAKE 2.0.0`（`games/ribbon_snake/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。庭ごとの岩の配置、餌の出る場所、目標数（8〜13個）、ブレーキ、3種類の失敗は上流と同じで、上流の1 tickをこの版の1 tickとして移しています。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.1` |
| ジャンル | [アクション](Genre-Action) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/ribbon-snake/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `9f5048d844fd06c47cf112278fbfe69a0a17e5a25d5923f0e5dfee9c3349e757` |
| Package SHA-256 | `4dbe3062a72ef7c00286ee661efdcd5d2c2577e995b4bc8e687a7d98d4b76b2d` |
| 起動 | `ribbon-snake.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-title-artwork-2026-11-22/ribbon-snake-0.1.1.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/ribbon-snake/0.1.1/ribbon-snake.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=ribbon-snake&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 画面

<img src="media/ribbon-snake-title.png" alt="RIBBON SNAKE: タイトル画面" width="640">

タイトル画面

<img src="media/ribbon-snake-play.png" alt="RIBBON SNAKE: 自動デモで餌へ向かうリボン" width="640">

自動デモで餌へ向かうリボン

<img src="media/ribbon-snake-clear.png" alt="RIBBON SNAKE: 8個目を食べて1つ目の庭をクリア" width="640">

8個目を食べて1つ目の庭をクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

## 動画

[1つ目の庭の自動デモ（8個食べてクリア）](media/ribbon-snake-goal.webm)（WebM、音付き、19.6秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- リボンは一定の間隔で前へ1マス進みます。`W` / `A` / `S` / `D`で向きを変えます。今の向きと正反対の入力は無視されます。
- 餌を食べると1マス伸び、次の餌が出ます。GOALの数だけ食べると庭のクリアです。
- 頭を盤の端・岩・自分の胴体に当てると失敗です（原因が下に出ます）。尻尾は同じ瞬間に動くので、餌を食べない限り尻尾のあったマスへは進めます。
- `RETURN`はブレーキです。8 tickの間、2 tickに1回だけ進みます（4回の移動が半分の速さ）。1つの庭で3回まで使えます。
- 6つ目の庭をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 1つ目の庭から始める |
| タイトル | `P` | 1つ目の庭の自動デモ（`DEMO`表示） |
| タイトル | `T` | 開発用の自己試験（下記） |
| タイトル | そのほか | 説明 |
| 庭 | `W` / `A` / `S` / `D` | 向きを変える |
| 庭 | `RETURN` | ブレーキ |
| 庭 | `SPACE` | やり直し（確認あり） |
| クリア後 | `RETURN` | 次の庭 |
| 失敗後 | `RETURN` | やり直し確認 |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- 1つ目の庭は岩が2つ、目標は8個です。餌へまっすぐ向かうより、伸びた胴体の逃げ道を残す向きを選びます。
- 狭い通路はブレーキで速さを落としてから曲がります。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 地面 | 緑 | 点 |
| 岩 | 水色 | ごつごつした丸 |
| 餌 | 赤 | 実 |
| 胴体 | 紫 | 帯の模様 |
| 頭 | 白 | 向きのある顔 |
| ぶつかったマス・食べた瞬間 | 黄の地に赤 | 点滅 |
| ブレーキ中 | 赤 | 右の`SLOW` |

進むたびに全身がマスの中間を通って滑ります。

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ハ長調の3声のワルツ（音源F・D・Cを同時に使用、ループ） |
| ブレーキ | 下がる3音（音源C） |
| 餌 | 上がる3音（音源C） |
| クリア | 3声のハ長調の駆け上がり |
| 失敗 | 3声の下降 |

### 速さ

上流は14/60秒（約0.23秒）に1 tickです。この版は、固定エミュレータで1 tickが約33万cycle（約0.25秒、
描画と滑る演出を含む）です。餌を食べたときの光やぶつかったときの点滅の間はtickが止まります。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$5FFF`（専用stackと自己試験の結果を含む）です。

### 開発と自己試験

tickとキーの時間関係はcycleに依存するため、ルールの一致はプログラム内の自己試験で確かめます
（`sdk/selftest.inc`）。タイトルで`T`を押すと、`tests/selftest.py`の17件のfixture（状態を置いて1 tickまたは1操作）と、
6つの庭それぞれの入力スクリプト（tickに同期した操作列）での通し遊びを実行し、結果を`$5000`以降へ書き出します。
`tests/expectations.json`の期待値は`tests/model.py`（上流`rules.py`のPythonモデル）と`tests/selftest_model.py`が計算した値です。
スクリプトはモデル上の探索で作り、6つの庭すべてをクリアします。`P`の自動デモは1つ目の庭のスクリプトを通常の速さで再生します。
`src/selftest.inc`は`python3 tests/make_selftest.py ribbon-snake`で生成します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始直後の状態、向きの変更、無入力での端への衝突と原因表示、やり直し、自己試験（17件のfixtureと6庭の通し遊び）、自動デモでの1つ目の庭のクリア、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/ribbon-snake/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/ribbon-snake/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 10 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7f65a87ada7d620db1b360b94123aa68d8d095e1`
- Source snapshot SHA-256: `e66303b941adf09f867441972e4eea852d4d1af46a9dcda9f89513271b1ac1d6`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/ribbon-snake)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
