# MAGNET VAULT

[Home](Home) › [パズル](Genre-Puzzle) › MAGNET VAULT

磁石で箱を引き寄せ、2つの受け口（菱形）の両方に箱を入れるパズルです。全40の金庫室です。JR100devの`MAGNET VAULT 1.6.1`（`games/magnet_vault/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。40の金庫室（上流`levels.json`）、歩行と向き、前の箱を引く動き、2つの受け口、任意のルーン、手数とPAR、星の評価は上流と同じです。ステージマップ、各金庫室の最高評価、パスワードは、上流の評価つきキャンペーンを写したSDKの`sdk/ranked.inc`で動きます（操作はFROST STEPSと共通です）。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/magnet-vault/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `f9c8f6c4170eaad13bd9799108f61ec8c1160ea326f421660132124b0a8af5c8` |
| Package SHA-256 | `c45b282c7f31c80867f0e7282276b92745332fdc109a9d75bf0ea20dda615b35` |
| 起動 | `magnet-vault.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/magnet-vault-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/magnet-vault/0.1.0/magnet-vault.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=magnet-vault&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/magnet-vault-main-f16a800-title.png" alt="MAGNET VAULT — タイトル画面" width="640">

タイトル画面

<img src="media/magnet-vault-main-f16a800-help.png" alt="MAGNET VAULT — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/magnet-vault-main-f16a800-play.png" alt="MAGNET VAULT — 箱を引き寄せたあと" width="640">

箱を引き寄せたあと

<img src="media/magnet-vault-main-f16a800-clear.png" alt="MAGNET VAULT — 星3つで1室目をクリア" width="640">

星3つで1室目をクリア

<img src="media/magnet-vault-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1室目を星3つでクリア](media/magnet-vault-main-f16a800-video.webm)（ダウンロード、音付きWebM、5.2秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/magnet-vault-title.png" alt="MAGNET VAULT: タイトル画面" width="640">

タイトル画面

<img src="media/magnet-vault-play.png" alt="MAGNET VAULT: 箱を引き寄せたあと" width="640">

箱を引き寄せたあと

<img src="media/magnet-vault-clear.png" alt="MAGNET VAULT: 星3つで1室目をクリア" width="640">

星3つで1室目をクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1室目を星3つでクリア](media/magnet-vault-goal.webm)（WebM、音付き、5.2秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 上下左右に1マスずつ歩きます。壁と箱は通れません。進めなくても向きは変わります。
- `RETURN`で、向いている前の箱を1マス引き寄せ、自分は1歩後ろへ下がります。後ろが壁や箱なら引けません。押すことはできません。
- 2つの受け口の両方に箱が入るとクリアです。失敗はありません。
- 1歩、向きを変えるだけの操作、1回の引き寄せがそれぞれ1手です。PAR以内なら星2つ、さらにルーンを2つとも通れば星3つ、PARを超えると星1つです。
- 各金庫室の最高評価（BEST）は、やり直し・タイトル・マップへ戻っても残ります。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 選んでいる金庫室を遊ぶ |
| タイトル | `F` | ステージマップ |
| タイトル | `X` | パスワード入力 |
| タイトル | そのほか | 説明 |
| 金庫室 | `W` / `A` / `S` / `D` | 歩く・向きを変える |
| 金庫室 | `RETURN` | 前の箱を引き寄せる |
| 金庫室 | `SPACE` | やり直し（確認あり） |
| 金庫室 | `F` | マップ（確認あり） |
| クリア後 | `RETURN` | 次の金庫室 |
| クリア後 | `SPACE` | やり直し |
| クリア後 | `F` | マップ |
| マップ | `W` / `A` / `S` / `D` | 金庫室を選ぶ |
| マップ | `RETURN` | 遊ぶ |
| マップ | `SPACE` | タイトル |
| マップ | `X` | パスワード |
| パスワード | 英字 | 入力（`ACDEFGHJKMNPQRTW`、大文字・小文字どちらでも） |
| パスワード | `-` / `BACKSPACE` | 1文字消す |
| パスワード | `RETURN` | 読み込む |
| パスワード | `X` | 取り消す |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- 箱は引くことしかできないので、箱の向こう側へ回り込んでから受け口の方へ引きます。
- 向きを変えるだけでも1手です。右のFACINGに今の向き（N/S/W/E）が出ます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 床 | 青 | 点 |
| 壁 | 白 | レンガ |
| 受け口 | 紫 | 菱形 |
| 箱 | 水色 | 鋼の箱 |
| 受け口に入った箱 | 緑の地に白 | 鋼の箱 |
| ルーン（任意） | 黄 | 丸に十字 |
| 磁石使い | 白 | 向きのある人形 |
| 星（評価） | 黄 | 塗りの星と白抜きの星 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ト短調の3声の機械室の曲（音源F・D・Cを同時に使用、ループ） |
| 歩く | 短い音（音源C） |
| 引き寄せ | 上がる3音（音源C） |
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

`tests/model.py`は上流`rules.py`、`tests/ranked_model.py`は上流の評価つきキャンペーンとパスワードを写したPythonモデルです。
`tests/expectations.json`のRAM期待値（盤面、箱、評価、`$4760`の最高評価表）はこれらが計算します。
各金庫室は上流`solutions.json`（星3つ）と`challenges.json`のクリア手順（星2つ）を再生します。40室は1-20、21-30、31-40の3回に分け、2回目以降はパスワードで再開します（1回の実行の上限サイクル数のため）。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、歩行と引き寄せ、1室目の星3つと星2つのクリア、やり直し、マップ（タイトル・金庫室・クリア後から）、マップでの選択と開始、パスワードでの復元と誤ったパスワードの拒否、全40室の星3つ、BASIC復帰を確認。タイトル曲と1室目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/magnet-vault/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/magnet-vault/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 19 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `e4ad404965e7808479bfa7bd080247eab2f75492eb57fb1275ce0ebf9da931ca`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/magnet-vault)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
