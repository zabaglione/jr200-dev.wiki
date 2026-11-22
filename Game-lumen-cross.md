# LUMEN CROSS

[Home](Home) › [パズル](Genre-Puzzle) › LUMEN CROSS

選んだ場所と上下左右の明かりを反転し、5×5の盤をすべて消灯する全18面のパズルです。JR100devの`LUMEN CROSS 2.0.0`（`games/lumen_cross/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。面の生成式、60回の操作上限、PAR表は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/lumen-cross/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `20331241139e3f64813234baea0dc5870c430269957929041ccb501d67e59f1c` |
| Package SHA-256 | `8bc380c1772cddd3fd9e00a13917b4957f98a4e43a84ab3e0f8585b8fd1e3c52` |
| 起動 | `lumen-cross.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/games-2026-09-25/lumen-cross-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/lumen-cross/0.1.0/lumen-cross.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=lumen-cross&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/lumen-cross-main-f16a800-title.png" alt="LUMEN CROSS — 所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）

<img src="media/lumen-cross-main-f16a800-help.png" alt="LUMEN CROSS — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/lumen-cross-main-f16a800-play.png" alt="LUMEN CROSS — 所有ROM/FONTで通常MLOAD/USR後、ステージ1開始直後。カーソルの十字に^の予告が付く（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、ステージ1開始直後。カーソルの十字に^の予告が付く（画面全体・無加工）

<img src="media/lumen-cross-main-f16a800-clear.png" alt="LUMEN CROSS — 所有ROM/FONTで通常MLOAD/USR後、ステージ1をPAR 4回で全消灯し、PERFECT CIRCUITを表示（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、ステージ1をPAR 4回で全消灯し、PERFECT CIRCUITを表示（画面全体・無加工）

<img src="media/lumen-cross-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[所有ROM/FONTで通常MLOAD/USR後、ステージ1を開始してPAR 4回で全消灯するまで（音付き）（画面全体・無加工）](media/lumen-cross-main-f16a800-video.webm)（ダウンロード、音付きWebM、6秒、等速）

動画の撮影方法はローカル実ROMで通常カセット起動です。操作図解には合成ROMによる撮影を含みます。

## 配布版の画面・動画

### 画面

<img src="media/lumen-cross-title.png" alt="LUMEN CROSS: 所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）

<img src="media/lumen-cross-play.png" alt="LUMEN CROSS: 所有ROM/FONTで通常MLOAD/USR後、ステージ1開始直後。カーソルの十字に^の予告が付く（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、ステージ1開始直後。カーソルの十字に^の予告が付く（画面全体・無加工）

<img src="media/lumen-cross-clear.png" alt="LUMEN CROSS: 所有ROM/FONTで通常MLOAD/USR後、ステージ1をPAR 4回で全消灯し、PERFECT CIRCUITを表示（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、ステージ1をPAR 4回で全消灯し、PERFECT CIRCUITを表示（画面全体・無加工）

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

### 動画

[所有ROM/FONTで通常MLOAD/USR後、ステージ1を開始してPAR 4回で全消灯するまで（音付き）（画面全体・無加工）](media/lumen-cross-goal.webm)（WebM、音付き、6秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- すべての明かりを消すと面クリア。最短回数PAR以内なら`PERFECT CIRCUIT`を表示します。
- 1面につき60回反転しても消せなければ失敗（`SIXTY SWITCHES WERE NOT ENOUGH`）。
- 18面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | セルを選ぶ（端では止まる） |
| `RETURN` | 選んだセルの十字（最大5個）を反転。タイトルでは開始、クリア後は次の面 |
| `SPACE` | この面のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定、`SPACE`で取消 |
| `CTRL+C` | ゲームの終了処理を通してBASICへ戻る。Webエミュレータでは`CTRL+SHIFT+C`で送る |

タイトルで`RETURN`以外の操作キーを押すと遊び方の画面、もう一度押すとタイトルへ戻ります。
失敗後の`RETURN`もやり直し確認を開きます。反転の演出中に押したキーは捨てられます。
ジョイスティックには対応していません。
Webエミュレータの`Escape`キーはJR-200の`BREAK`（NMI）です。ゲームの終了処理を通らず、
画面が復元されないため、終了操作には使わないでください。

### 最初の目標と序盤のコツ

- 盤の`^`は、今のカーソルで`RETURN`を押したときに反転する明かりの予告です。
- 同じセルを2回押すと元に戻ります。押す順番は結果に関係しません。
- 最初の目標はステージ1を4回（PAR）で消すことです。上の行から順に、残った明かりの真下を押して
  いく「追いかけ」で最下段まで運び、残り方から最上段の押し方を考え直します。

### 画面

右側の`PRESSES`は使った回数、`REMAIN`は60回までの残り、`PAR`はその面の最短回数です。
明かりは点灯が黄色の格子模様、消灯が青い枠、反転中は水色で細くなる5段階の形で表示し、
色が見分けにくい場合も形で状態が分かるようにしています。

### 起動

1. JR-200（またはエミュレータ）でCJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAMは起動前の状態に戻ります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$4FFF`（専用stackを含む）です。

### 開発

```sh
JRASM=/absolute/path/to/jrasm make build
RUNNER_BUNDLE=/absolute/path/to/emulator/bundle make run
make game-play PROJECT=games/lumen-cross WEB_SITE=/absolute/path/to/emulator/site  # repository root
```

`tests/expectations.json`の各profileのRAM期待値は`tests/model.py`（上流ルールのPythonモデル）から
計算したもので、エミュレータの出力を記録したものではありません。`synthetic-all-stages`は18面を
最短解で解き切るreplayです。PARが各面の最短回数であることは、全解の列挙で`tests/test_lumen_cross.py`が
確認します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、端、2回押し、やり直し確認、60回失敗と再挑戦、18面クリア、BASIC復帰を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR` | ローカルWebエミュレータで起動、1面をPAR 4手でクリア、`CTRL+SHIFT+C`でBASIC復帰を確認。終了前後のPCG・画面コード・属性・フォントの比較対象各256バイトは一致 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソースと絵は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/lumen-cross/THIRD_PARTY_NOTICES.md)に対象moduleを記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/lumen-cross/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 14 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `25c50409af8e8f4909c9dbb9bb64cdb71bb3c4ae`
- Source snapshot SHA-256: `1038a721aad188761e8c8347eb003e11a25f6402814528adf1a5bda31a6b88b8`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/lumen-cross)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
