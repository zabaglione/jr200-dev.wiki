# FIVE FORGE

[Home](Home) › [テーブル](Genre-Tabletop) › FIVE FORGE

8×8の盤で、縦・横・斜めのどれかに自分の石を5つ並べる五目並べです。1面です。JR100devの`FIVE FORGE 1.6.1`（`games/five_forge/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。五連の判定、相手の手の選び方（攻め×3＋守り、すぐの五連を最優先で防ぐ）、石の落下と五連の点滅は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [テーブル](Genre-Tabletop) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/five-forge/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `a0002d227154b40035c9c283a149d304555102d3837dd9d0c9be4be4f04628c7` |
| Package SHA-256 | `fc77686c738d47cb8d65a3fb902d069f8024c20dd13b31e4b028e7f1001b495a` |
| 起動 | `five-forge.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/five-forge-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/five-forge/0.1.0/five-forge.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=five-forge&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/five-forge-main-f16a800-title.png" alt="FIVE FORGE — タイトル画面。白い石の五連と黒い石" width="640">

タイトル画面。白い石の五連と黒い石

<img src="media/five-forge-main-f16a800-help.png" alt="FIVE FORGE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/five-forge-main-f16a800-play.png" alt="FIVE FORGE — 3手目を置き、相手が打ち返した場面" width="640">

3手目を置き、相手が打ち返した場面

<img src="media/five-forge-main-f16a800-clear.png" alt="FIVE FORGE — 斜めの五連ができたクリア" width="640">

斜めの五連ができたクリア

<img src="media/five-forge-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[5手で斜めの五連を作ってクリアするまで](media/five-forge-main-f16a800-video.webm)（ダウンロード、音付きWebM、22.7秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/five-forge-title.png" alt="FIVE FORGE: タイトル画面。白い石の五連と黒い石" width="640">

タイトル画面。白い石の五連と黒い石

<img src="media/five-forge-play.png" alt="FIVE FORGE: 3手目を置き、相手が打ち返した場面" width="640">

3手目を置き、相手が打ち返した場面

<img src="media/five-forge-clear.png" alt="FIVE FORGE: 斜めの五連ができたクリア" width="640">

斜めの五連ができたクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[5手で斜めの五連を作ってクリアするまで](media/five-forge-goal.webm)（WebM、音付き、22.7秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 空いたマスを選んで石を置くと、相手がすぐに1手打ち返します。
- 先に5つ並べるとクリア、相手が5つ並べると失敗（`RIVAL COMPLETED FIVE`）です。
- 盤が埋まっても五連ができなければ失敗（`BOARD FULL - NO FIVE`）です。
- 1面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

相手は、空きマスごとに「そこに置いたときの自分の最長の並び×3＋あなたの最長の並び」を計算し、最も高いマスに打ちます。
相手が5つ並べられるマスが最優先、次にあなたの五連を防ぐマスです。同点なら左上に近いマスを選びます。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | マスを選ぶ |
| `RETURN` | 石を置く（石のあるマスでは何もしない） |
| `SPACE` | やり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

石が落ちてつぶれ、元の形に戻る演出と、相手の考慮と着手が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 相手はすぐの五連しか確実には防ぎません。両端が空いた4つの並びを作ると勝てます。
- 相手の石の並びも見て、相手の4つの並びは早めに止めます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 盤 | 黄の地に黒 | 十字の目 |
| 自分の石 | 黄の地に白 | 白い石 |
| 相手の石 | 黄の地に黒 | 黒い石 |
| カーソル | 黄の地に赤 | 角の印。石の上では水色の地 |
| 置いている石 | 水色の地 | 上から落ち、つぶれて戻る |
| できた五連 | 紫の地 | 3回点滅してから残る |
| 手番 | 白（あなたの番）、黄（あなたの着手）、赤（相手の着手）、緑（最後の手） | 文字 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | 変ロ長調の3声の行進曲（音源F・D・Cを同時に使用、ループ） |
| 石を置く | 落ちる2音と着地の音（音源C） |
| 五連の点滅 | 短い音（音源C） |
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
勝つ手順は、モデル上の相手に対する深さ優先探索（`plan()`）で求めた5手です。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、カーソル移動、最初の3手、石のあるマスの無視、五連でのクリア、相手の五連での失敗と再挑戦、全面クリア、やり直し確認、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認。盤が埋まる失敗（`BOARD FULL - NO FIVE`）は、あなたの手で64個目が埋まることがないため通常の進行では起きず、リプレイでは確認していません |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/five-forge/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/five-forge/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `08ec4765e1480d47ce65fa0ae482a2d73c8682acd7dbf7a4ca6c22c83b7ba1fd`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/five-forge)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
