# PHASE PAIRS

[Home](Home) › [パズル](Genre-Puzzle) › PHASE PAIRS

4×4の盤で、上下左右に隣り合い合計が10になる2つの数を組にして消していくパズルです。全10面です。JR100devの`PHASE PAIRS 1.6.1`（`games/phase_pairs/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。10面の盤（上流`levels.json`）、組の条件、合体の演出、誤りの種類、6回の上限は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/phase-pairs/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `93cf4bc488d3d41175fd5caad3ea6f76af69cc885d45b116d46a860afa2d5ef0` |
| Package SHA-256 | `545e236af7067de2ce8b19ed7a1d72290eef736c12b31fc16930d4a90458139c` |
| 起動 | `phase-pairs.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/phase-pairs-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/phase-pairs/0.1.0/phase-pairs.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=phase-pairs&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/phase-pairs-main-f16a800-title.png" alt="PHASE PAIRS — タイトル画面。3と7、4と6の札" width="640">

タイトル画面。3と7、4と6の札

<img src="media/phase-pairs-main-f16a800-help.png" alt="PHASE PAIRS — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/phase-pairs-main-f16a800-play.png" alt="PHASE PAIRS — 2組を消した後の盤" width="640">

2組を消した後の盤

<img src="media/phase-pairs-main-f16a800-clear.png" alt="PHASE PAIRS — 16個すべてを消した1面目のクリア" width="640">

16個すべてを消した1面目のクリア

<img src="media/phase-pairs-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1面目の8組を消してクリアするまで](media/phase-pairs-main-f16a800-video.webm)（ダウンロード、音付きWebM、17.8秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/phase-pairs-title.png" alt="PHASE PAIRS: タイトル画面。3と7、4と6の札" width="640">

タイトル画面。3と7、4と6の札

<img src="media/phase-pairs-play.png" alt="PHASE PAIRS: 2組を消した後の盤" width="640">

2組を消した後の盤

<img src="media/phase-pairs-clear.png" alt="PHASE PAIRS: 16個すべてを消した1面目のクリア" width="640">

16個すべてを消した1面目のクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1面目の8組を消してクリアするまで](media/phase-pairs-goal.webm)（WebM、音付き、17.8秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 数を選んで`RETURN`で1つ目を決め、隣の数を選んで`RETURN`で2つ目を決めます。
- 2つが上下左右に隣り合い（斜めは不可）、合計が10なら「10」に合体して消えます。16個すべて消すとクリアです。
- 隣でない組は`NEIGHBORS ONLY`、合計が10でない組は`SUM MUST BE 10`で、どちらも誤り（MISS）が1増えます。6回で失敗（`TRY AGAIN - RETURN TO RESTART`）です。
- 10面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | 数を選ぶ |
| `RETURN` | 1つ目・2つ目を決める |
| `SPACE` | この面のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

2枚が寄り合って「10」になり光を散らす演出と、誤りの表示が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 1つ目を選ぶと、組にできる隣の札の四隅に`*`が付きます。
- 端から消していくと、残った数が隣り合わなくなることがあります。消す順番を先に考えます。
- 札の地の色は、合計10になる組ごとに同じ色です（1と9は赤、2と8は黄、3と7は緑、4と6は水色、5は紫）。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 数の札 | 組ごとの地の色（上記） | 大きな7セグメントの数字 |
| 1つ目の札 | 札の地に白 | 上辺の`V` |
| 組にできる隣の札 | 札の地に白 | 四隅の`*`（上流は点滅。JR-200版は点灯） |
| 合体 | 白の地に黒 | 大きな「10」と四隅の黄の`*` |
| カーソル | 黄 | `>` |
| PAIR・LEFT・MISS | 白 | 大きな数字 |
| ゲージ | 緑（消した組）、青（残り） | `#`・`.` |
| 誤り・合体 | 赤・緑 | `NEIGHBORS ONLY`、`SUM MUST BE 10`、`PHASE FUSION!` |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | 変ロ長調の3声の電子的な曲（音源F・D・Cを同時に使用、ループ） |
| 選ぶ・寄り合う | 短い音（音源C） |
| 合体 | 上がる4音（音源C） |
| 誤り | 低いブザー（音源C） |
| クリア | 3声の変ロ長調アルペジオ |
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
各面は上流`solutions.json`の組の順に解いています。上流の`src/hints.asm`（候補の点滅）は、JR-200版では点灯した`*`に置き換えています。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、カーソル移動、1つ目と候補の表示、2組の合体、2種類の誤り、1面目のクリア、6回の誤りでの失敗と再挑戦、全10面のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1面目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/phase-pairs/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/phase-pairs/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 13 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `9acac5c637b3ace84147768c5458f07f3d0b88c6c6ea37d6b807739ec40c518c`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/phase-pairs)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
