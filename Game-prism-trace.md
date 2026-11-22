# PRISM TRACE

[Home](Home) › [パズル](Genre-Puzzle) › PRISM TRACE

7×7の盤にある6枚の鏡の向きを変え、左から入る光を右上の受光器へ届けるパズルです。1面です。JR100devの`PRISM TRACE 1.6.1`（`games/prism_trace/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。鏡の配置、光の進み方と反射、同じ入り方を2度たどったら止まる規則、受光器は上流と同じです。光の線は上流の`src/optics.asm`（JR-100の文字の組み合わせ）ではなく、JR-200の色付きタイルで描きます。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/prism-trace/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `63636f604f08773a8cff8ac7647f48ced0db9b85aa8337ab072da7efd13bfc15` |
| Package SHA-256 | `46d84d4053b1db005dd654321c3905b37296f92d7fdf083e4e357426d342a50a` |
| 起動 | `prism-trace.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/prism-trace-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/prism-trace/0.1.0/prism-trace.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=prism-trace&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/prism-trace-main-f16a800-title.png" alt="PRISM TRACE — タイトル画面。光源、鏡、受光器をつなぐ光" width="640">

タイトル画面。光源、鏡、受光器をつなぐ光

<img src="media/prism-trace-main-f16a800-help.png" alt="PRISM TRACE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/prism-trace-main-f16a800-play.png" alt="PRISM TRACE — 3枚回して光が伸びた途中" width="640">

3枚回して光が伸びた途中

<img src="media/prism-trace-main-f16a800-clear.png" alt="PRISM TRACE — 光が受光器に届いたクリア" width="640">

光が受光器に届いたクリア

<img src="media/prism-trace-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[5枚の鏡を回して光を受光器へ届けるまで](media/prism-trace-main-f16a800-video.webm)（ダウンロード、音付きWebM、7.8秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/prism-trace-title.png" alt="PRISM TRACE: タイトル画面。光源、鏡、受光器をつなぐ光" width="640">

タイトル画面。光源、鏡、受光器をつなぐ光

<img src="media/prism-trace-play.png" alt="PRISM TRACE: 3枚回して光が伸びた途中" width="640">

3枚回して光が伸びた途中

<img src="media/prism-trace-clear.png" alt="PRISM TRACE: 光が受光器に届いたクリア" width="640">

光が受光器に届いたクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[5枚の鏡を回して光を受光器へ届けるまで](media/prism-trace-goal.webm)（WebM、音付き、7.8秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 鏡のあるマスを選んで`RETURN`を押すと、`/`と`\`が入れ替わります。光の道はすぐに引き直されます。
- 光が右上の受光器に届くとクリアです。失敗はありません。
- クリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。ROTATIONSは鏡を回した回数です。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | マスを選ぶ（上の`V`と右の`<`の交点） |
| `RETURN` | 選んだマスの鏡を回す（鏡のないマスでは何もしない） |
| `SPACE` | 鏡を元に戻す確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

光が1マスずつ伸び、鏡で反射音とともに折れる演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 光は左の`IN`から右へ進みます。まず光が当たっている鏡から、進みたい向きへ回します。
- 同じ場所を同じ向きで2度通ると光は止まります（ループしません）。
- 5枚の鏡を回すと届きます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 光 | 黄 | 横・縦・十字の線 |
| 光の当たらない鏡 | 白 | `/`・`\` |
| 光の当たる鏡 | 黄の地に黒 | `/`・`\` |
| 受光器 | 水色。届くと緑の地に黄 | 同心の円 |
| 光源 | 赤 | 左端の`IN` |
| 空きマス | 青 | 小さな点 |
| 選んでいる位置 | 黄 | 上の`V`と右の`<` |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ホ長調の3声のきらめく分散和音（音源F・D・Cを同時に使用、ループ） |
| 鏡を回す | 2音（音源C） |
| 鏡での反射 | 短い高い音（音源C） |
| クリア | 3声のホ長調アルペジオ |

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
回す鏡は、受光器に届く最小の組（`plan()`）です。より小さい組では届かないので、途中で先にクリアすることはありません。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、カーソル移動と鏡のないマス、3枚回した途中、同じ鏡を2回回して元に戻る、5枚目でのクリア、全面クリア、やり直し確認、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/prism-trace/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/prism-trace/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 10 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `d0255c8b896f0cbea49d82a5f100b58ba8c51d27c62e17fc2320f5d6cf677607`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/prism-trace)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
