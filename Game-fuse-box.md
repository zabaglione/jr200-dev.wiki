# FUSE BOX

[Home](Home) › [パズル](Genre-Puzzle) › FUSE BOX

5×5のスイッチ盤で、行と列ごとに指定された個数だけヒューズを入れるパズルです。全10面です。JR100devの`FUSE BOX 1.6.1`（`games/fuse_box/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。面の生成式、行・列の個数の規則、5段階の切り替え演出は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/fuse-box/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `42fa53a2367527ed1efa250b0f9cecb0f653ce53575cbaabd73da03be8112644` |
| Package SHA-256 | `c8fe35ea040128311297ff7b29b5589b72861dbef507ab66c22a8de6de9f4084` |
| 起動 | `fuse-box.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/fuse-box-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/fuse-box/0.1.0/fuse-box.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=fuse-box&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/fuse-box-main-f16a800-title.png" alt="FUSE BOX — タイトル画面。入と切のヒューズと切り替え中の形" width="640">

タイトル画面。入と切のヒューズと切り替え中の形

<img src="media/fuse-box-main-f16a800-help.png" alt="FUSE BOX — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/fuse-box-main-f16a800-play.png" alt="FUSE BOX — 1面で4個のスイッチを入れた途中。合った行と列の数字が緑に反転" width="640">

1面で4個のスイッチを入れた途中。合った行と列の数字が緑に反転

<img src="media/fuse-box-main-f16a800-clear.png" alt="FUSE BOX — すべての行と列の個数がそろって1面クリア" width="640">

すべての行と列の個数がそろって1面クリア

<img src="media/fuse-box-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1面の開始から10個のスイッチを入れてクリアし、3声のジングルが鳴るまで（音付き）](media/fuse-box-main-f16a800-video.webm)（ダウンロード、音付きWebM、8.9秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/fuse-box-title.png" alt="FUSE BOX: タイトル画面。入と切のヒューズと切り替え中の形" width="640">

タイトル画面。入と切のヒューズと切り替え中の形

<img src="media/fuse-box-play.png" alt="FUSE BOX: 1面で4個のスイッチを入れた途中。合った行と列の数字が緑に反転" width="640">

1面で4個のスイッチを入れた途中。合った行と列の数字が緑に反転

<img src="media/fuse-box-clear.png" alt="FUSE BOX: すべての行と列の個数がそろって1面クリア" width="640">

すべての行と列の個数がそろって1面クリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1面の開始から10個のスイッチを入れてクリアし、3声のジングルが鳴るまで（音付き）](media/fuse-box-goal.webm)（WebM、音付き、8.9秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 左の数字は行ごと、上の数字は列ごとに入れるスイッチの個数です。
- すべての行と列の個数が一致すればクリアです。個数が合っていれば、どの配置でも正解です。
- 失敗や回数の上限はありません。やり直すときは`SPACE`で盤を戻します。
- 10面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | スイッチを選ぶ（端では止まる） |
| `RETURN` | 選んだスイッチの入／切を切り替える |
| `SPACE` | この面のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- 最初の目標は1面（行2・3・2・2・2、列3・2・2・2・2）をそろえることです。
- 個数の多い行と列が交わるマスから入れると、残りの候補が絞れます。
- 数字が緑の背景に変わった行・列は個数が合っています。入れ過ぎると元の白に戻ります。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 入っているスイッチ | 黄 | 塗りつぶした四角と光る芯 |
| 切れているスイッチ | 青 | 枠だけの四角 |
| 切り替え中 | 白 | 面が細くなり、側面を見せてから反対の面が開く |
| 個数が合った数字 | 緑の背景に黒 | 白黒が反転した数字 |
| 個数が合わない数字 | 黒の背景に白 | 通常の数字 |

右側に面の番号（STAGE）と切り替えた回数（FLIPS）を表示します。

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ホ短調の3声の曲（音源F・D・Cを同時に使用、ループ） |
| 切り替え開始・終了 | 短いクリックと2音の効果音（音源C） |
| クリア | 3声のホ長調アルペジオ。直後の効果音の間もF・D声部は鳴り続ける |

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
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、端、入／切の往復、途中、1面クリア、全10面のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1面クリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/fuse-box/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/fuse-box/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 10 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `2102554922faedf4f085bb7195868a170f80eeb52675962333f5a339c93fb7e5`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/fuse-box)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
