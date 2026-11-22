# PEG GARDEN

[Home](Home) › [パズル](Genre-Puzzle) › PEG GARDEN

十字形の庭に並んだ石（ペグ）を、隣の石を飛び越して取り除き、5個以下に減らすパズルです。JR100devの`PEG GARDEN 1.5.1`（`games/peg_garden/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。庭の形、飛び越しの規則、残り5個の目標は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/peg-garden/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `ccad0100acae6ce128110911157a5eef6d555a5d8ae699954e9ce2760e1ad1d0` |
| Package SHA-256 | `446c3da790bbda6ce9df8470f03092b1bbbae2d87b6cc68dede11d76a73f13a8` |
| 起動 | `peg-garden.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/peg-garden-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/peg-garden/0.1.0/peg-garden.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=peg-garden&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/peg-garden-main-f16a800-title.png" alt="PEG GARDEN — タイトル画面。ペグが隣のペグを飛び越える図" width="640">

タイトル画面。ペグが隣のペグを飛び越える図

<img src="media/peg-garden-main-f16a800-help.png" alt="PEG GARDEN — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/peg-garden-main-f16a800-play.png" alt="PEG GARDEN — 最初の1手。上の石が中央の穴へ飛び込み、間の石が消えた" width="640">

最初の1手。上の石が中央の穴へ飛び込み、間の石が消えた

<img src="media/peg-garden-main-f16a800-clear.png" alt="PEG GARDEN — 15回飛び越して残り5個でクリア" width="640">

15回飛び越して残り5個でクリア

<img src="media/peg-garden-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[開始から15回の飛び越しでクリアし、3声のジングルが鳴るまで（音付き）](media/peg-garden-main-f16a800-video.webm)（ダウンロード、音付きWebM、16.6秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/peg-garden-title.png" alt="PEG GARDEN: タイトル画面。ペグが隣のペグを飛び越える図" width="640">

タイトル画面。ペグが隣のペグを飛び越える図

<img src="media/peg-garden-play.png" alt="PEG GARDEN: 最初の1手。上の石が中央の穴へ飛び込み、間の石が消えた" width="640">

最初の1手。上の石が中央の穴へ飛び込み、間の石が消えた

<img src="media/peg-garden-clear.png" alt="PEG GARDEN: 15回飛び越して残り5個でクリア" width="640">

15回飛び越して残り5個でクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[開始から15回の飛び越しでクリアし、3声のジングルが鳴るまで（音付き）](media/peg-garden-goal.webm)（WebM、音付き、16.6秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 石は縦か横に隣の石を1つ飛び越し、その先の空いた穴へ移ります。飛び越された石は取り除かれます。
- 残りの石が5個以下になるとクリア（`CLEAR`）です。1面だけで、クリア後は`ALL STAGES CLEAR`になります。
- 失敗はありません。動けなくなったら`SPACE`で庭を最初に戻します。
- 四隅の岩（青）は動かせず、着地にも使えません。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | 位置を選ぶ（端では止まる） |
| `RETURN` | 石を選び、次に着地する穴を選ぶ。飛べない場所なら選択を取り消す |
| `SPACE` | 庭を最初に戻す確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

タイトルで`RETURN`以外の操作キーを押すと遊び方の画面になります。

### 最初の目標と序盤のコツ

- 最初の1手は、中央の穴へ上下左右のどれかから飛び込むことしかできません。
- 端の石を先に中央へ寄せ、最後に残る石が離れ離れにならないようにします。
- 15回飛べば残りは5個です。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 石 | 黄 | 丸い石 |
| 選んだ石 | 紫 | 四角い枠付きの石 |
| 空いた穴 | 黒 | 縁のある穴 |
| 岩（四隅） | 青 | ごつごつした岩 |
| 飛んでいる石 | 黄（背景は黒） | 1段上に浮いた石 |

庭は緑の芝の上に描き、カーソル`>`は白です。色が分からなくても形で区別できます。
右側に残りの石（REMAIN）と目標（TARGET）を表示します。

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ト長調の3声の曲（音源F・D・Cを同時に使用、ループ） |
| 石を選ぶ | 短いクリック（音源C） |
| 着地 | 2音の効果音（音源C） |
| クリア | 3声のト長調アルペジオ |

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

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、端、選択の規則、最初の飛び越し、途中、15手でのクリア、全面クリア、やり直し確認（実行・取消）、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/peg-garden/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/peg-garden/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `6ab6ce52a6b6c77d6e069408db881e0ea84dfe27d2dee71e41c42ee2f10c7b4e`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/peg-garden)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
