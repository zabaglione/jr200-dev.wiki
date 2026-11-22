# GRAVITY WELL

[Home](Home) › [パズル](Genre-Puzzle) › GRAVITY WELL

部屋を傾けて2つの球を同時に転がし、2つの受け口（菱形）の両方に球を入れるパズルです。全40の井戸です。JR100devの`GRAVITY WELL 1.7.1`（`games/gravity_well/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。40の井戸（上流`levels.json`）、傾けたときの球の転がり方（最大6マス、上流と同じ順序で1マスずつ）、2つの受け口、任意のルーン、手数とPAR、星の評価は上流と同じです。ステージマップ、各井戸の最高評価、パスワードは、上流の評価つきキャンペーンを写したSDKの`sdk/ranked.inc`で動きます（操作はFROST STEPSと共通です）。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/gravity-well/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `1637c4abfdfa11feaf5d86b4fc05168a2d6be871a9b8c057c7a009effc8d5c3a` |
| Package SHA-256 | `3f8e4a67f1c3241160fcfd0cdc56f5ce0ef5fd6d70dc03c75f09c926dc0b4010` |
| 起動 | `gravity-well.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/gravity-well-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/gravity-well/0.1.0/gravity-well.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=gravity-well&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/gravity-well-main-f16a800-title.png" alt="GRAVITY WELL — タイトル画面" width="640">

タイトル画面

<img src="media/gravity-well-main-f16a800-help.png" alt="GRAVITY WELL — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/gravity-well-main-f16a800-play.png" alt="GRAVITY WELL — 部屋を傾けて球を転がしたあと" width="640">

部屋を傾けて球を転がしたあと

<img src="media/gravity-well-main-f16a800-clear.png" alt="GRAVITY WELL — 星3つで1つ目の井戸をクリア" width="640">

星3つで1つ目の井戸をクリア

<img src="media/gravity-well-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1つ目の井戸を星3つでクリア](media/gravity-well-main-f16a800-video.webm)（ダウンロード、音付きWebM、3.7秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/gravity-well-title.png" alt="GRAVITY WELL: タイトル画面" width="640">

タイトル画面

<img src="media/gravity-well-play.png" alt="GRAVITY WELL: 部屋を傾けて球を転がしたあと" width="640">

部屋を傾けて球を転がしたあと

<img src="media/gravity-well-clear.png" alt="GRAVITY WELL: 星3つで1つ目の井戸をクリア" width="640">

星3つで1つ目の井戸をクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1つ目の井戸を星3つでクリア](media/gravity-well-goal.webm)（WebM、音付き、3.7秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- `W` / `A` / `S` / `D`で部屋を傾けると、2つの球が同時にその向きへ転がり、壁かもう一方の球に当たって止まります。
- 2つの受け口の両方に球が止まるとクリアです。受け口の上で止まる必要があり、通り過ぎても入りません。失敗はありません。
- ルーンはどちらの球が通っても取れます。
- 球が1マスでも動いた傾きが1手です。どちらの球も動かない傾きは数えません。PAR以内なら星2つ、さらにルーンを2つとも取れば星3つ、PARを超えると星1つです。
- 各井戸の最高評価（BEST）は、やり直し・タイトル・マップへ戻っても残ります。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 選んでいる井戸を遊ぶ |
| タイトル | `F` | ステージマップ |
| タイトル | `X` | パスワード入力 |
| タイトル | そのほか | 説明 |
| 井戸 | `W` / `A` / `S` / `D` | 部屋を傾ける |
| 井戸 | `SPACE` | やり直し（確認あり） |
| 井戸 | `F` | マップ（確認あり） |
| クリア後 | `RETURN` | 次の井戸 |
| クリア後 | `SPACE` | やり直し |
| クリア後 | `F` | マップ |
| マップ | `W` / `A` / `S` / `D` | 井戸を選ぶ |
| マップ | `RETURN` | 遊ぶ |
| マップ | `SPACE` | タイトル |
| マップ | `X` | パスワード |
| パスワード | 英字 | 入力（`ACDEFGHJKMNPQRTW`、大文字・小文字どちらでも） |
| パスワード | `-` / `BACKSPACE` | 1文字消す |
| パスワード | `RETURN` | 読み込む |
| パスワード | `X` | 取り消す |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- 2つの球は必ず一緒に動きます。片方を壁際で止めておき、もう片方だけを進める手順が鍵になります。
- 球同士もぶつかって止まるので、並んだ球は位置関係を組み替える道具になります。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 床 | 青 | 点 |
| 壁 | 白 | レンガ |
| 受け口 | 紫 | 菱形 |
| 球 | 水色 | 丸い球 |
| 受け口で止まった球 | 緑の地に白 | 丸い球 |
| ルーン（任意） | 黄 | 丸に十字 |
| 星（評価） | 黄 | 塗りの星と白抜きの星 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | イ短調の3声のワルツ（音源F・D・Cを同時に使用、ループ） |
| 球が1マス転がるごと | 短い2音（音源C） |
| 止まったとき | 2音（音源C） |
| クリア | 3声のイ長調アルペジオ |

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

`tests/model.py`は上流`rules.py`、`tests/ranked_model.py`は上流の評価つきキャンペーンとパスワードを写したPythonモデルです。
`tests/expectations.json`のRAM期待値（盤面、球と転がり元、評価、`$4760`の最高評価表）はこれらが計算します。
各井戸は上流`solutions.json`（星3つ）と`challenges.json`のクリア手順（星2つ）を再生します。40の井戸は1-20、21-30、31-40の3回に分け、2回目以降はパスワードで再開します（1回の実行の上限サイクル数のため）。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、傾けて転がす動き、1つ目の井戸の星3つと星2つのクリア、やり直し、マップ（タイトル・井戸・クリア後から）、マップでの選択と開始、パスワードでの復元と誤ったパスワードの拒否、全40の井戸の星3つ、BASIC復帰を確認。タイトル曲と1つ目の井戸のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/gravity-well/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/gravity-well/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 19 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `2bd9dd18339bdc2982e08699f30ea765b3167e57747d64ccce009c1959932729`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/gravity-well)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
