# COMPASS ROSE

[Home](Home) › [探索](Genre-Exploration) › COMPASS ROSE

最後に測った方角と距離帯を手がかりに、埋まった遺物を掘り当てるゲームです。全10地点です。JR100devの`COMPASS ROSE 3.0.0`（`games/compass_rose/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。岩の列、遺物の位置、方角と距離帯、補給、測定と掘る回数は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [探索](Genre-Exploration) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/compass-rose/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `b80d56e9675cc83fbfe39c96f41d605033731b064fb895108f243cba13d92a04` |
| Package SHA-256 | `ac911ecc8312e47f8152dfbc4582f9ed0e9a6444fd6f20df9f00166b5dbb9ec0` |
| 起動 | `compass-rose.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/compass-rose-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/compass-rose/0.1.0/compass-rose.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=compass-rose&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/compass-rose-main-f16a800-title.png" alt="COMPASS ROSE — タイトル画面。砂地、足跡、探検家、岩、光" width="640">

タイトル画面。砂地、足跡、探検家、岩、光

<img src="media/compass-rose-main-f16a800-help.png" alt="COMPASS ROSE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/compass-rose-main-f16a800-play.png" alt="COMPASS ROSE — 岩にぶつかった後、東へ2歩進んで測り直した場面" width="640">

岩にぶつかった後、東へ2歩進んで測り直した場面

<img src="media/compass-rose-main-f16a800-clear.png" alt="COMPASS ROSE — 遺物を掘り当てた1地点目のクリア" width="640">

遺物を掘り当てた1地点目のクリア

<img src="media/compass-rose-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1地点目で測定し、岩を回り込んで遺物を掘り当てるまで](media/compass-rose-main-f16a800-video.webm)（ダウンロード、音付きWebM、5.4秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/compass-rose-title.png" alt="COMPASS ROSE: タイトル画面。砂地、足跡、探検家、岩、光" width="640">

タイトル画面。砂地、足跡、探検家、岩、光

<img src="media/compass-rose-play.png" alt="COMPASS ROSE: 岩にぶつかった後、東へ2歩進んで測り直した場面" width="640">

岩にぶつかった後、東へ2歩進んで測り直した場面

<img src="media/compass-rose-clear.png" alt="COMPASS ROSE: 遺物を掘り当てた1地点目のクリア" width="640">

遺物を掘り当てた1地点目のクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1地点目で測定し、岩を回り込んで遺物を掘り当てるまで](media/compass-rose-goal.webm)（WebM、音付き、5.4秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 8×8の荒れ地を歩き、遺物のあるマスで掘ると発見してクリアです。
- 開始時に1回だけ無料で測定します。`X`で追加の測定ができます（4回まで、補給2）。
  測定結果は測った場所のもので、歩いても自動では変わりません。
- BEARINGは遺物の方角（N/S/W/E）、距離帯は上下左右の合計でNEAR（0〜2）、MID（3〜5）、FAR（6以上）です。
- 1歩ごとに補給（STEPS）が1減り、0になると失敗（`OUT OF TRAVEL SUPPLIES`）です。岩と端にぶつかっても補給は減りません。
- 掘り外すとDIGSが1減り、3回外すと失敗（`NO DIGS REMAIN`）です。
- 10地点をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | 上・左・下・右へ1歩 |
| `X` | 今いる場所で測定する（補給2） |
| `RETURN` | 掘る |
| `SPACE` | この地点のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

測定の輪が広がる演出、掘る演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 最初の測定の方角で、岩の列の切れ目（毎回位置が変わる）を探して進みます。
- 距離帯の境目を越えたところで測り直すと、候補が大きく絞れます。
- 掘るのは候補が1マスに絞れてからにします。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| まだ歩いていない砂地 | 黄 | 点 |
| 歩いた跡 | 緑 | 足跡 |
| 岩 | 赤の地に白 | 岩 |
| 探検家 | 白 | 向きのある人形 |
| 最後に測った場所 | 水色 | `+` |
| 測定の輪 | 水色 | `*`（距離1・2・3の順に広がる） |
| 掘った穴 | 赤 | `O` |
| 方角 | 黄 | `N`／`S`、`W`／`E`、`HERE` |
| 距離帯 | NEARは緑、MIDは黄、FARは赤 | 文字 |
| 発見 | 黄 | 光 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ホ短調の3声の行進曲（音源F・D・Cを同時に使用、ループ） |
| 歩く・掘る | 短い音（音源C） |
| 測定 | 3段に上がる音（音源C） |
| 岩にぶつかる・掘り外す | 低いブザー（音源C） |
| 発見 | 3音の効果音（音源C） |
| クリア | 3声のホ長調アルペジオ |
| 失敗 | 3声の下がる音型 |

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$4FFF`です。

### 開発

```sh
JRASM=/absolute/path/to/jrasm make build
RUNNER_BUNDLE=/absolute/path/to/emulator/bundle make run
```

`tests/model.py`は上流`rules.py`を写したPythonモデルで、`tests/expectations.json`のRAM期待値を計算します。
各地点へは、モデルの探索（`path()`）で求めた岩を避ける最短経路で進みます。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、岩にぶつかる移動と測定、歩行、1地点目の発見、掘り外し3回と補給切れの失敗、再挑戦、測定回数の上限、全10地点のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1地点目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/compass-rose/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/compass-rose/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 13 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `9966dcb21553bc45989759e5e6668767bc955a5c043f1e36f8b2b572143a5025`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/compass-rose)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
