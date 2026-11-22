# MEMORY MOSAIC

[Home](Home) › [テーブル](Genre-Tabletop) › MEMORY MOSAIC

16枚の札を2枚ずつめくり、同じ絵柄の組を8組すべてそろえる神経衰弱です。全10面です。JR100devの`MEMORY MOSAIC 3.0.0`（`games/memory_mosaic/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。札の混ぜ方、めくり方、連続一致（CHAIN）、不一致の上限は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [テーブル](Genre-Tabletop) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/memory-mosaic/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `7cf519ba27739a471a0909085272cc01098efba9b3232372c71cda5ef49c1b8a` |
| Package SHA-256 | `5ceb3d2ac7efcd2af5877c9ade5079ca72120a4de55da1d08b5041b6ead640f9` |
| 起動 | `memory-mosaic.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/memory-mosaic-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/memory-mosaic/0.1.0/memory-mosaic.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=memory-mosaic&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/memory-mosaic-main-f16a800-title.png" alt="MEMORY MOSAIC — タイトル画面。8種類の絵柄と色" width="640">

タイトル画面。8種類の絵柄と色

<img src="media/memory-mosaic-main-f16a800-help.png" alt="MEMORY MOSAIC — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/memory-mosaic-main-f16a800-play.png" alt="MEMORY MOSAIC — 最初の2枚が同じ絵柄でそろった場面" width="640">

最初の2枚が同じ絵柄でそろった場面

<img src="media/memory-mosaic-main-f16a800-clear.png" alt="MEMORY MOSAIC — 8組がそろって1面クリア" width="640">

8組がそろって1面クリア

<img src="media/memory-mosaic-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1面で8組をそろえてクリアし、3声のジングルが鳴るまで（音付き）](media/memory-mosaic-main-f16a800-video.webm)（ダウンロード、音付きWebM、18.8秒、等速）

撮影方法は合成ROMで再現した操作です。

## 配布版の画面・動画

### 画面

<img src="media/memory-mosaic-title.png" alt="MEMORY MOSAIC: タイトル画面。8種類の絵柄と色" width="640">

タイトル画面。8種類の絵柄と色

<img src="media/memory-mosaic-play.png" alt="MEMORY MOSAIC: 最初の2枚が同じ絵柄でそろった場面" width="640">

最初の2枚が同じ絵柄でそろった場面

<img src="media/memory-mosaic-clear.png" alt="MEMORY MOSAIC: 8組がそろって1面クリア" width="640">

8組がそろって1面クリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1面で8組をそろえてクリアし、3声のジングルが鳴るまで（音付き）](media/memory-mosaic-goal.webm)（WebM、音付き、18.6秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 札を1枚めくり、もう1枚めくって同じ絵柄なら組がそろい、表のまま残ります。
- 違う絵柄なら不一致（MISSES）が1つ増えます。次の`RETURN`で2枚とも裏へ戻ります。
- 8組そろえるとクリアです。不一致が上限（1〜3面12、4〜6面11、7〜9面10、10面9）に達すると
  失敗（`TOO MANY PAIRS DID NOT MATCH`）です。
- 10面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

札の並びは、面が始まった時点のタイトル曲の進み具合（上流の`entropy()`に当たる値）と面の番号から決まります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | 札を選ぶ（端では止まる） |
| `RETURN` | 札をめくる。2枚めくった後は、次の`RETURN`で確かめ終える |
| `SPACE` | この面のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

札が返る演出と、一致の光が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- まだ見ていない札を1枚めくり、見覚えのある絵柄ならその相手をめくります。
- 色と形の両方で絵柄を覚えると、取り違えが減ります。
- 続けてそろえるとCHAINが伸びます。不一致で0に戻ります。

### 画面（色と記号）

| 絵柄 | 色 | 形 |
| --- | --- | --- |
| 0 | 赤 | 円 |
| 1 | 緑 | 四角の枠 |
| 2 | 黄 | 山形 |
| 3 | 水色 | ひし形 |
| 4 | 紫 | 星 |
| 5 | 白 | ハート |
| 6 | 白地に青 | 十字 |
| 7 | 黄地に黒 | 輪 |

裏向きの札は青の網目、返る途中の札は白です。`MATCHED!`は緑、`MISMATCH`は赤で表示します。
右側にそろった組（PAIRS）、不一致と上限（MISSES）、連続一致（CHAIN）を表示します。

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ト長調の3声の曲（音源F・D・Cを同時に使用、ループ） |
| 札を返す | 短いクリック（音源C） |
| 一致 | 3音の効果音（音源C） |
| 不一致 | 低い2音（音源C） |
| クリア | 3声のト長調アルペジオ |
| 失敗 | 3声の下がるト短調の音型 |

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

`tests/model.py`は上流`rules.py`を写したPythonモデルです。面の開始時に取った値（origin）だけは
エミュレータの実行から`$4720`の記録として受け取り、札の並びを含むほかのRAM期待値はモデルが計算します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、端、一致、不一致、1面クリア、上限までの不一致、全10面のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1面クリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/memory-mosaic/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/memory-mosaic/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 11 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `88eaf89aba13d420957e464b35fa656a031d20e8b550fa79e3ea6d3e48ff97fe`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/memory-mosaic)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
