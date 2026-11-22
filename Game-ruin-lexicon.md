# RUIN LEXICON

[Home](Home) › [探索](Genre-Exploration) › RUIN LEXICON

遺跡の碑文に刻まれた3つの和と1つの大小関係から、4つの文字（A〜D）に1〜4の数字を1つずつ割り当てる謎解きです。全20碑文です。JR100devの`RUIN LEXICON 2.1.0`（`games/ruin_lexicon/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。碑文の表、数字の回し方、1文字ずつの照合、5回の試行は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [探索](Genre-Exploration) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/ruin-lexicon/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `5427ac931ae8a5ee54ebc92f754d0a004cc9f7b0b07b1028fd12bc05400468be` |
| Package SHA-256 | `20c67c0af01a7b462bf369aa03116aaaedd196e69b79ab11269bd4785d8a22b4` |
| 起動 | `ruin-lexicon.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/ruin-lexicon-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/ruin-lexicon/0.1.0/ruin-lexicon.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=ruin-lexicon&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/ruin-lexicon-main-f16a800-title.png" alt="RUIN LEXICON — タイトル画面。柱と石板" width="640">

タイトル画面。柱と石板

<img src="media/ruin-lexicon-main-f16a800-help.png" alt="RUIN LEXICON — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/ruin-lexicon-main-f16a800-play.png" alt="RUIN LEXICON — 1回外して、合う和と合わない和に印が付いた場面" width="640">

1回外して、合う和と合わない和に印が付いた場面

<img src="media/ruin-lexicon-main-f16a800-clear.png" alt="RUIN LEXICON — 4文字がすべて合った1碑文目のクリア" width="640">

4文字がすべて合った1碑文目のクリア

<img src="media/ruin-lexicon-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1碑文目の和から数字を割り当てて照合するまで](media/ruin-lexicon-main-f16a800-video.webm)（ダウンロード、音付きWebM、4.5秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/ruin-lexicon-title.png" alt="RUIN LEXICON: タイトル画面。柱と石板" width="640">

タイトル画面。柱と石板

<img src="media/ruin-lexicon-play.png" alt="RUIN LEXICON: 1回外して、合う和と合わない和に印が付いた場面" width="640">

1回外して、合う和と合わない和に印が付いた場面

<img src="media/ruin-lexicon-clear.png" alt="RUIN LEXICON: 4文字がすべて合った1碑文目のクリア" width="640">

4文字がすべて合った1碑文目のクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1碑文目の和から数字を割り当てて照合するまで](media/ruin-lexicon-goal.webm)（WebM、音付き、4.5秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 左の碑文にA+B、B+C、C+Dの和と、AとDの大小（`<`／`>`）が出ます。
- 右の辞書で各文字に1〜4を割り当て、`RETURN`で照合します。4つとも合えばクリアです。
- 外れると試行（TRIES）が1減り、碑文の各和の横に、今の割り当てで合う和は`*`、合わない和は`X`が付きます。
- 5回外すと失敗（`FIVE DICTIONARIES REJECTED`）です。20碑文をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D` | 文字を選ぶ（4つで循環） |
| `W` / `S` | 数字を1つ上げる／下げる（1〜4で循環） |
| `RETURN` | 照合する |
| `SPACE` | この碑文のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

数字が回る演出と、4文字を順に照合する演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 1〜4を1つずつ使うので、4つの合計は必ず10です。A+BとC+Dの和から、B+Cの和の意味を考えます。
- 和が3ならその2文字は1と2、和が7なら3と4です。
- 最後にAとDの大小で、残った2通りから1つに決まります。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 碑文の石 | 青の地 | 文字は黄、`+` `=`は白、和と大小は水色 |
| 合う和・合わない和 | 緑・赤 | `*`・`X` |
| 辞書の石板 | 紫の地 | 文字は白、数字は黄。回している数字は`-` |
| 選んでいる文字・照合中の文字 | 黄 | `>`・`*` |
| 試行の残り | 白。残り1で赤 | 数字 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ニ・ドリアの3声の古い聖歌風の曲（音源F・D・Cを同時に使用、ループ） |
| 数字を回す・照合する | 短い音（音源C） |
| 外れ | 低いブザー（音源C） |
| クリア | 3声のニ長調アルペジオ |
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
各碑文の答えは、画面に出る3つの和と大小だけから`solve()`で求めています（上流の20碑文はすべて答えが1通りです）。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、文字の選択と数字の回転、外れの印、1碑文目のクリア、5回外しての失敗と再挑戦、全20碑文のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1碑文目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/ruin-lexicon/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/ruin-lexicon/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 11 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `d127bf5f5b5f64b12eb85a395f14fb950990e05541d9c97f5ee121fb1ea76e15`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/ruin-lexicon)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
