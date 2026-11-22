# GLYPH SHIFT

[Home](Home) › [パズル](Genre-Puzzle) › GLYPH SHIFT

「箱が壁」と「敵が壁」の規則を書き換えながら通り道を作り、菱形の門へたどり着くパズルです。全40部屋です。JR100devの`GLYPH SHIFT 1.6.1`（`games/glyph_shift/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。40部屋（上流`levels.json`）、規則の書き換え、門、任意のルーン、手数とPAR、星の評価は上流と同じです。ステージマップ、各部屋の最高評価、パスワードは、上流の評価つきキャンペーンを写したSDKの`sdk/ranked.inc`で動きます（操作はFROST STEPSと共通です）。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/glyph-shift/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `d281983f6669844db0e2d5d3254bb9f9a0ab0695cbd912c9c5f234e2c98bf873` |
| Package SHA-256 | `57293ccd7e4e1d92f6a7a93e23317ca8889f6b46ccbdb4cae385bf52faf29fdf` |
| 起動 | `glyph-shift.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/glyph-shift-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/glyph-shift/0.1.0/glyph-shift.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=glyph-shift&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/glyph-shift-main-f16a800-title.png" alt="GLYPH SHIFT — タイトル画面。壁、歩く人、箱、敵、ルーン、門" width="640">

タイトル画面。壁、歩く人、箱、敵、ルーン、門

<img src="media/glyph-shift-main-f16a800-help.png" alt="GLYPH SHIFT — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/glyph-shift-main-f16a800-play.png" alt="GLYPH SHIFT — 規則を書き換えて進む途中" width="640">

規則を書き換えて進む途中

<img src="media/glyph-shift-main-f16a800-clear.png" alt="GLYPH SHIFT — 星3つで1部屋目をクリア" width="640">

星3つで1部屋目をクリア

<img src="media/glyph-shift-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1部屋目で規則を書き換え、両方のルーンを通って門に着くまで](media/glyph-shift-main-f16a800-video.webm)（ダウンロード、音付きWebM、4.2秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/glyph-shift-title.png" alt="GLYPH SHIFT: タイトル画面。壁、歩く人、箱、敵、ルーン、門" width="640">

タイトル画面。壁、歩く人、箱、敵、ルーン、門

<img src="media/glyph-shift-play.png" alt="GLYPH SHIFT: 規則を書き換えて進む途中" width="640">

規則を書き換えて進む途中

<img src="media/glyph-shift-clear.png" alt="GLYPH SHIFT: 星3つで1部屋目をクリア" width="640">

星3つで1部屋目をクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1部屋目で規則を書き換え、両方のルーンを通って門に着くまで](media/glyph-shift-goal.webm)（WebM、音付き、4.2秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 上下左右に1マスずつ歩きます。壁は通れません。
- `RETURN`で規則を書き換えます。初めは箱が壁で敵は通れ、書き換えると敵が壁で箱は通れます。
- 門（菱形）に着くとクリアです。失敗はありません。
- 1歩と1回の書き換えがそれぞれ1手です。PAR以内なら星2つ、さらにルーンを2つとも通れば星3つ、PARを超えると星1つです。
- 各部屋の最高評価（BEST）は、やり直し・タイトル・マップへ戻っても残ります。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 選んでいる部屋を遊ぶ |
| タイトル | `F` | ステージマップ |
| タイトル | `X` | パスワード入力 |
| タイトル | そのほか | 説明 |
| 部屋 | `W` / `A` / `S` / `D` | 歩く |
| 部屋 | `RETURN` | 規則を書き換える |
| 部屋 | `SPACE` | やり直し（確認あり） |
| 部屋 | `F` | マップ（確認あり） |
| クリア後 | `RETURN` | 次の部屋 |
| クリア後 | `SPACE` | やり直し |
| クリア後 | `F` | マップ |
| マップ | `W` / `A` / `S` / `D` | 部屋を選ぶ |
| マップ | `RETURN` | 遊ぶ |
| マップ | `SPACE` | タイトル |
| マップ | `X` | パスワード |
| パスワード | 英字 | 入力（`ACDEFGHJKMNPQRTW`、大文字・小文字どちらでも） |
| パスワード | `-` / `BACKSPACE` | 1文字消す |
| パスワード | `RETURN` | 読み込む |
| パスワード | `X` | 取り消す |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- 書き換えも1手です。書き換える回数が少ない道を探します。
- 右のRULE TABLEで、いま壁になっている方が赤い地で表示されます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 床 | 青 | 点 |
| 壁 | 白 | レンガ |
| 箱 | 壁のとき赤の地に黄、通れるとき青 | 四角の紋 |
| 敵 | 壁のとき赤の地に紫、通れるとき青 | 目の紋 |
| 門 | 緑 | 菱形 |
| ルーン（任意） | 黄 | 丸に十字 |
| 歩く人 | 白 | 向きのある人形 |
| いまの規則 | 黄 | RULE TABLEの`>` |
| 星（評価） | 黄 | 塗りの星と白抜きの星 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ニ短調の3声の行進曲（音源F・D・Cを同時に使用、ループ） |
| 歩く | 短い音（音源C） |
| 書き換え・ルーン | 上がる3音（音源C） |
| クリア | 3声のニ長調アルペジオ |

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
`tests/expectations.json`のRAM期待値（盤面、評価、`$4760`の最高評価表）はこれらが計算します。
各部屋は上流`solutions.json`（星3つ）と`challenges.json`のクリア手順（星2つ）を再生します。40部屋は20部屋ずつに分け、後半はパスワードで21部屋目から再開します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、歩行と書き換え、1部屋目の星3つと星2つのクリア、やり直し、マップ（タイトル・部屋・クリア後から）、マップでの選択と開始、パスワードでの復元と誤ったパスワードの拒否、全40部屋の星3つ、BASIC復帰を確認。タイトル曲と1部屋目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/glyph-shift/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/glyph-shift/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 18 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `940a4626eb351fe04cf1e2b313c8be5545cdaa43eec937bb5949390968214017`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/glyph-shift)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
