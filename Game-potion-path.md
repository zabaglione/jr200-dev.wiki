# POTION PATH

[Home](Home) › [経営・運営](Genre-Management) › POTION PATH

4種類の材料を注いで薬を盤面上で動かし、毒のマスを避けて注文の位置へ届ける錬金術のパズルです。全20注文です。JR100devの`POTION PATH 3.0.0`（`games/potion_path/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。注文の位置、毒のマス、最短手数（PAR）、材料ごとの動きと在庫、12回の上限は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [経営・運営](Genre-Management) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/potion-path/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `f637da392a7f7af7da7cf38b99c8011b18e7a5484ec6da4cf5c2e72f15b9528f` |
| Package SHA-256 | `6cc230f7263294ed4f04b4b5386715ec04e3427d14ace635c0e60828fa214dc5` |
| 起動 | `potion-path.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/potion-path-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/potion-path/0.1.0/potion-path.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=potion-path&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/potion-path-main-f16a800-title.png" alt="POTION PATH — タイトル画面。フラスコ、盤、毒、注文の星" width="640">

タイトル画面。フラスコ、盤、毒、注文の星

<img src="media/potion-path-main-f16a800-help.png" alt="POTION PATH — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/potion-path-main-f16a800-play.png" alt="POTION PATH — 1回注いで薬が動いた場面" width="640">

1回注いで薬が動いた場面

<img src="media/potion-path-main-f16a800-clear.png" alt="POTION PATH — 薬が注文の星に着いた1注文目のクリア" width="640">

薬が注文の星に着いた1注文目のクリア

<img src="media/potion-path-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1注文目で2種類の材料を注ぎ、薬を星へ届けるまで](media/potion-path-main-f16a800-video.webm)（ダウンロード、音付きWebM、4.2秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/potion-path-title.png" alt="POTION PATH: タイトル画面。フラスコ、盤、毒、注文の星" width="640">

タイトル画面。フラスコ、盤、毒、注文の星

<img src="media/potion-path-play.png" alt="POTION PATH: 1回注いで薬が動いた場面" width="640">

1回注いで薬が動いた場面

<img src="media/potion-path-clear.png" alt="POTION PATH: 薬が注文の星に着いた1注文目のクリア" width="640">

薬が注文の星に着いた1注文目のクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1注文目で2種類の材料を注ぎ、薬を星へ届けるまで](media/potion-path-goal.webm)（WebM、音付き、4.2秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 8×8の盤の中央付近から薬が始まります。材料を選んで`RETURN`で注ぐと、薬が材料ごとの向きに動きます。
  - ASH: 左へ2、MOSS: 右へ1・下へ2、SALT: 上へ1、ROOT: 右へ3・下へ1
- 各材料は4回まで使えます。盤の外へ出る注ぎ方、毒のマスへの着地、在庫切れの材料では何も消費しません。毒は飛び越えられます。
- 注文の位置（星）に着くとクリア、12回注いでも届かなければ失敗（`TWELVE DOSES MISSED THE RECIPE`）です。
- 20注文をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。PARは最短の回数です。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A`、`S` / `D` | 材料を選ぶ（4種類で循環） |
| `RETURN` | 選んだ材料を注ぐ |
| `SPACE` | この注文のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

材料が棚から飛び、薬が次の位置へ移る演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 注文までの横と縦の差を、材料の組み合わせで作ります。上へ動けるのはSALTだけです。
- 毒のマスの位置を先に見て、着地点が毒にならない順番を考えます。
- PARの回数で届く手順が必ずあります。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 薬 | 紫 | フラスコ |
| 注文 | 黄 | 星 |
| 毒のマス | 赤 | 枠付きのX |
| 盤 | 青 | 小さな点 |
| 材料 | ASHは白、MOSSは緑、SALTは水色、ROOTは赤 | 名前と動き。注ぐときは材料の色のフラスコが飛ぶ |
| 在庫 | 白。0で赤 | 数字 |
| 選んでいる材料 | 黄 | `>` |
| 在庫切れ・毒への着地 | 赤 | `INGREDIENT EMPTY`、`POISON LANDING` |
| 完成 | 黄 | 光 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | イ短調の3声のワルツ（音源F・D・Cを同時に使用、ループ） |
| 注ぐ | 上がる3音（音源C） |
| 薬が動く | 2音（音源C） |
| 在庫切れ・毒への着地 | 低いブザー（音源C） |
| クリア | 3声のイ長調アルペジオ |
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
各注文は幅優先探索（`solve()`）で求めた最短の手順で作ります。その回数は上流のPARと全20注文で一致します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、材料の選択、最初の1回、1注文目のクリア、在庫切れ、12回での失敗と再挑戦、全20注文のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1注文目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/potion-path/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/potion-path/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `ae13d2650e1ebf69263548acf710f6f2cfa2531c0bc0646100a34e50f318f368`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/potion-path)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
