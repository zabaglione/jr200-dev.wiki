# FROST STEPS

[Home](Home) › [パズル](Genre-Puzzle) › FROST STEPS

氷の部屋を壁まで滑り、ダイヤ形のクリスタルをすべて集めるパズルです。全40部屋です。JR100devの`FROST STEPS 1.7.2`（`games/frost_steps/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。40部屋（上流`levels.json`）、壁まで滑る動き、クリスタル、任意のルーン、手数とPAR、星の評価は上流と同じです。ステージマップ、各部屋の最高評価、パスワードは、上流の評価つきキャンペーン（`rankedCampaign`）を写したSDKの`sdk/ranked.inc`で動きます。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/frost-steps/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `7472e7a1596a81080318e4f8e9a50e51be03c5fe40ce0cdd70603ed115d70689` |
| Package SHA-256 | `39fed351c43f5248d86127a95821a05d1fccc72869f25dd78b3bd36d52e79c04` |
| 起動 | `frost-steps.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/frost-steps-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/frost-steps/0.1.0/frost-steps.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=frost-steps&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/frost-steps-main-f16a800-title.png" alt="FROST STEPS — タイトル画面。氷、滑る人、クリスタル、ルーン、壁" width="640">

タイトル画面。氷、滑る人、クリスタル、ルーン、壁

<img src="media/frost-steps-main-f16a800-help.png" alt="FROST STEPS — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/frost-steps-main-f16a800-play.png" alt="FROST STEPS — 40部屋のステージマップと星の記録" width="640">

40部屋のステージマップと星の記録

<img src="media/frost-steps-main-f16a800-clear.png" alt="FROST STEPS — 星3つで1部屋目をクリア" width="640">

星3つで1部屋目をクリア

<img src="media/frost-steps-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1部屋目で両方のルーンを拾い、PAR以内でクリスタルを集めるまで](media/frost-steps-main-f16a800-video.webm)（ダウンロード、音付きWebM、2.9秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/frost-steps-title.png" alt="FROST STEPS: タイトル画面。氷、滑る人、クリスタル、ルーン、壁" width="640">

タイトル画面。氷、滑る人、クリスタル、ルーン、壁

<img src="media/frost-steps-play.png" alt="FROST STEPS: 40部屋のステージマップと星の記録" width="640">

40部屋のステージマップと星の記録

<img src="media/frost-steps-clear.png" alt="FROST STEPS: 星3つで1部屋目をクリア" width="640">

星3つで1部屋目をクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1部屋目で両方のルーンを拾い、PAR以内でクリスタルを集めるまで](media/frost-steps-goal.webm)（WebM、音付き、2.9秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 向きを選ぶと、壁か盤の端に当たるまで滑ります。実際に滑れた1回が1手です（動けなかった入力は数えません）。
- 滑る途中で通ったクリスタル（菱形）とルーン（丸）を拾います。クリスタルをすべて拾うとクリアです。失敗はありません。
- 評価は星3つまでです。PAR以内なら星2つ、さらにルーンを2つとも拾えば星3つ、PARを超えると星1つです。
- 各部屋の最高評価（BEST）は、やり直し・タイトル・マップへ戻っても残ります（電源を切ると消えます）。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 選んでいる部屋を遊ぶ |
| タイトル | `F` | ステージマップ |
| タイトル | `X` | パスワード入力 |
| タイトル | そのほか | 説明 |
| 部屋 | `W` / `A` / `S` / `D` | 上・左・下・右へ滑る |
| 部屋 | `SPACE` | やり直し（確認あり） |
| 部屋 | `F` | ステージマップ（確認あり） |
| クリア後 | `RETURN` | 次の部屋 |
| クリア後 | `SPACE` | やり直し |
| クリア後 | `F` | マップ |
| マップ | `W` / `A` / `S` / `D` | 部屋を選ぶ（端は反対側へ回る） |
| マップ | `RETURN` | 遊ぶ |
| マップ | `SPACE` | タイトル |
| マップ | `X` | パスワード |
| パスワード | 英字 | 入力（`ACDEFGHJKMNPQRTW`の16文字、大文字・小文字どちらでも） |
| パスワード | `-` / `BACKSPACE` | 1文字消す |
| パスワード | `RETURN` | 読み込む |
| パスワード | `X` | 取り消す |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

パスワードは、タイトルとマップの`PW`の行に出ます。選んでいる部屋と40部屋すべての最高評価を含み、CRCで誤りを検出します。ほかの作品の文字列は受け付けません。

### 最初の目標と序盤のコツ

- 止まれる場所は壁の手前だけです。クリスタルの手前で止まれる壁を探します。
- ルーンを拾う順番まで考えると、PAR以内で星3つになります。
- 最後のクリスタルを拾った滑りでクリアになるので、ルーンは先に拾います。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 氷 | 青の地に水色 | 霜の点 |
| 壁 | 白 | レンガ |
| クリスタル（必須） | 青の地に紫 | 菱形 |
| ルーン（任意） | 青の地に黄 | 丸に十字 |
| 滑る人 | 青の地に白 | 向きのある人形。滑る途中はマスの中間に表示 |
| 星（評価） | 黄 | 塗りの星と白抜きの星 |
| パスワード | 緑 | `PW`の行 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | 嬰ヘ短調の3声のワルツ（音源F・D・Cを同時に使用、ループ） |
| 滑る | 短い音（音源C） |
| クリスタル・ルーン | 上がる3音（音源C） |
| クリア | 3声の嬰ヘ長調アルペジオ |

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

`tests/model.py`は上流`rules.py`、`tests/ranked_model.py`は上流の評価つきキャンペーンとパスワード（`campaign_runtime.asm`、`password.asm`、`password.py`）を写したPythonモデルです。
`tests/expectations.json`のRAM期待値（盤面、評価、`$4760`の最高評価表）はこれらが計算します。
各部屋は上流`solutions.json`（星3つ）と`challenges.json`のクリア手順（星2つ）を再生します。40部屋は20部屋ずつに分け、後半はパスワードで21部屋目から再開します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、滑り、1部屋目の星3つと星2つのクリア、やり直し、タイトルからのマップ、マップでの選択（端の回り込み）と開始、部屋からのマップ（確認）、クリア後のマップ、パスワード入力画面、パスワードでの部屋と評価の復元、誤ったパスワードの拒否、全40部屋の星3つ、BASIC復帰を確認。タイトル曲と1部屋目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/frost-steps/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/frost-steps/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 18 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `90680a9be39091153b6d7fb79ccefa6f136075aed3c66d896f8221221eca1bc1`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/frost-steps)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
