# WORD FOUNDRY

[Home](Home) › [パズル](Genre-Puzzle) › WORD FOUNDRY

3文字の英単語を1文字ずつ変えて、中継点（VIA）を通ってから目標（TARGET）へたどり着く単語はしごのパズルです。全16面です。JR100devの`WORD FOUNDRY 2.0.0`（`games/word_foundry/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。16語、面ごとの開始・中継・目標の単語、最短手数（PAR）と手数の上限（PAR＋2）は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/word-foundry/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `108ab38ffbdaf809d30d40cd0245f99f0749826d65ea2e40f72bf43d0300f726` |
| Package SHA-256 | `e7318843eec1a03a80ae130716dde5ef217fb52cb22726e085de63c9a7fe32bf` |
| 起動 | `word-foundry.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/word-foundry-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/word-foundry/0.1.0/word-foundry.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=word-foundry&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/word-foundry-main-f16a800-title.png" alt="WORD FOUNDRY — タイトル画面。CATからDOGへの単語はしご" width="640">

タイトル画面。CATからDOGへの単語はしご

<img src="media/word-foundry-main-f16a800-help.png" alt="WORD FOUNDRY — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/word-foundry-main-f16a800-play.png" alt="WORD FOUNDRY — CATをCOTに置き換えてVIAに到達。次に選べる単語が緑になる" width="640">

CATをCOTに置き換えてVIAに到達。次に選べる単語が緑になる

<img src="media/word-foundry-main-f16a800-clear.png" alt="WORD FOUNDRY — 5手でPIGに着いて1面クリア" width="640">

5手でPIGに着いて1面クリア

<img src="media/word-foundry-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1面でCATからVIAのCOTを通ってPIGまで5手でクリアし、3声のジングルが鳴るまで（音付き）](media/word-foundry-main-f16a800-video.webm)（ダウンロード、音付きWebM、5.5秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/word-foundry-title.png" alt="WORD FOUNDRY: タイトル画面。CATからDOGへの単語はしご" width="640">

タイトル画面。CATからDOGへの単語はしご

<img src="media/word-foundry-play.png" alt="WORD FOUNDRY: CATをCOTに置き換えてVIAに到達。次に選べる単語が緑になる" width="640">

CATをCOTに置き換えてVIAに到達。次に選べる単語が緑になる

<img src="media/word-foundry-clear.png" alt="WORD FOUNDRY: 5手でPIGに着いて1面クリア" width="640">

5手でPIGに着いて1面クリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1面でCATからVIAのCOTを通ってPIGまで5手でクリアし、3声のジングルが鳴るまで（音付き）](media/word-foundry-goal.webm)（WebM、音付き、5.5秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 盤の16語から、今の単語と1文字だけ違う単語を選んで置き換えます。2文字以上違う単語は選べません（ブザー）。
- VIAの単語を一度通ってからTARGETの単語になるとクリアです。先にTARGETに着いてもクリアになりません。
- 手数がPAR＋2に達するとはしごが尽きて失敗（`WORD LADDER RAN OUT OF STEPS`）です。`RETURN`でやり直し確認に進みます。
- 16面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | 盤の単語を選ぶ（端では止まる） |
| `RETURN` | 選んだ単語に置き換える |
| `SPACE` | この面のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

置き換えの演出と、VIAに着いたときの光の演出が終わってから次のキーを押してください。演出中のキーは捨てられます。

### 最初の目標と序盤のコツ

- 1面はCATからCOT（VIA）を通ってPIGへ。PARは5手です（CAT→COT→COG→DOG→DIG→PIG）。
- 緑の背景と`*`が付いた単語が、次に選べる単語です。
- 先にVIAまでの道を、次にTARGETまでの道を考えると、手数を無駄にしません。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 今の単語（CURRENT） | 青い札に黄 | 上段の札 |
| 目標（TARGET） | 赤い札に白 | 上段右の札 |
| 中継点（VIA） | 紫の札に白 | 通ると右に`*` |
| 次に選べる単語 | 緑の背景に黒 | 右に`*` |
| 盤の今の単語 | 青の背景に黄 | 盤の中の同じ単語 |
| 置き換わる文字 | 黄 | 今の単語の下へ落ちてくる |
| 経路 | 水色 | 画面下に直近8語 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | イ短調の3声の曲（音源F・D・Cを同時に使用、ループ） |
| 置き換え | 文字が動くたびのクリックと、置いたときの2音（音源C） |
| 選べない単語 | 低いブザー（音源C） |
| クリア | 3声のイ長調アルペジオ |
| 手数切れ | 3声の下がるイ短調の音型 |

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
各面の解答は幅優先探索の最短経路で、長さが上流のPARと一致することを試験しています。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、端、選べない単語、VIA到達、1面クリア、手数切れと再挑戦、全16面のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1面クリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。16語と面のデータは上流の
`game.json`の値です。CJRに組み込むjr200-dev SDKはBSD-3-Clauseで、
[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/word-foundry/THIRD_PARTY_NOTICES.md)に記載します。上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/word-foundry/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `f20ad209d37b05b1d7c2a11a3df6487218d5cd151cfabfecaee456339ae0b24c`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/word-foundry)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
