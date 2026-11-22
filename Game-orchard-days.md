# ORCHARD DAYS

[Home](Home) › [経営・運営](Genre-Management) › ORCHARD DAYS

ベリーとリンゴを植え、水をやり、雨を待って収穫し、28日以内に目標の実り（QUOTA）を集めるゲームです。全3季節です。JR100devの`ORCHARD DAYS 2.0.0`（`games/orchard_days/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。種と水の数、井戸、雨の周期、ベリーとリンゴの育ち方、収穫、目標は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [経営・運営](Genre-Management) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/orchard-days/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `9fd2aa23f9f69d459bafa19cc545a116de026db379529603086079ba1ceba3c4` |
| Package SHA-256 | `326e786997a4f21fb9a521933948196afe910325d7f2feae9263fc66ae17a28b` |
| 起動 | `orchard-days.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/orchard-days-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/orchard-days/0.1.0/orchard-days.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=orchard-days&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/orchard-days-main-f16a800-title.png" alt="ORCHARD DAYS — タイトル画面。畝、苗、ベリー、若木、リンゴ、水滴" width="640">

タイトル画面。畝、苗、ベリー、若木、リンゴ、水滴

<img src="media/orchard-days-main-f16a800-help.png" alt="ORCHARD DAYS — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/orchard-days-main-f16a800-play.png" alt="ORCHARD DAYS — リンゴとベリーが育つ畑" width="640">

リンゴとベリーが育つ畑

<img src="media/orchard-days-main-f16a800-clear.png" alt="ORCHARD DAYS — 実りが目標に届いた1季節目のクリア" width="640">

実りが目標に届いた1季節目のクリア

<img src="media/orchard-days-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1季節目にベリーを植えて育て、目標の実りに届くまで](media/orchard-days-main-f16a800-video.webm)（ダウンロード、音付きWebM、19.7秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/orchard-days-title.png" alt="ORCHARD DAYS: タイトル画面。畝、苗、ベリー、若木、リンゴ、水滴" width="640">

タイトル画面。畝、苗、ベリー、若木、リンゴ、水滴

<img src="media/orchard-days-play.png" alt="ORCHARD DAYS: リンゴとベリーが育つ畑" width="640">

リンゴとベリーが育つ畑

<img src="media/orchard-days-clear.png" alt="ORCHARD DAYS: 実りが目標に届いた1季節目のクリア" width="640">

実りが目標に届いた1季節目のクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1季節目にベリーを植えて育て、目標の実りに届くまで](media/orchard-days-goal.webm)（WebM、音付き、19.7秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 16区画の畑と、下段の道具（`BERRY`・`APPLE`・`WAIT`・`WELL`）を選んで`RETURN`で作業します。
- 空き区画には種をまき（種1）、育成中なら水をやり（水1）、実っていれば収穫します（種1が戻る）。
- ベリーは2段育つと実り、収穫で3。リンゴは4段育つと実り、収穫で7です。水をやった区画はその日のうちに1段育ちます。
- `WAIT`は1日待ち、`WELL`は1日使って水を3補給します（水は最大9。満杯のときは日数を使いません）。
  `BERRY`／`APPLE`の選択は日数を使いません。
- 雨は4・5・6日ごと（季節ごと）に降り、育成中の作物がすべて1段育ち、水が4増えます。
- 実りが目標（18、24、30）に届くとクリア、28日を過ぎると失敗（`THE SEASON ENDED BELOW QUOTA`）です。
- 3季節をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | 区画や下段の道具を選ぶ |
| `RETURN` | 種まき・水やり・収穫、道具の実行 |
| `SPACE` | この季節のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

種や水滴や実りが飛ぶ演出、雨、作物が1段ずつ育つ演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- RAIN INで次の雨までの日数を読みます。雨の直前に種をまいておくと、雨で全部が育ちます。
- ベリーは早く実り、種が戻るので回転が速く、リンゴは1回の収穫が大きくなります。
- 収穫すると種が1戻るので、実った区画にはすぐ植え直せます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 空き区画 | 赤 | 畝 |
| 芽・苗・若木 | 緑 | 芽、苗、木 |
| 実ったベリー | 緑の地に紫 | 実のついた茂み |
| 実ったリンゴ | 緑の地に赤 | 実のついた木 |
| 作物の種類 | ベリーは紫、リンゴは赤 | `B`／`A`と、実るまでの段数 |
| 水滴 | 水色 | 水滴。水の数と雨も水色 |
| 種 | 黄 | 数字 |
| 実り | 白。目標以上で緑 | `実り/目標` |
| カーソルと作物の選択 | 黄 | `>`と`^` |
| 雨 | 水色 | `/` |
| 育った区画 | 黄 | `*` |
| 収穫・種切れ・水切れ | 緑、赤、赤 | `HARVEST +n`、`NO SEEDS`、`WELL IS EMPTY` |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | イ長調の3声の牧歌（音源F・D・Cを同時に使用、ループ） |
| 種まき・水やり・育つ・井戸 | 短い音（音源C） |
| 収穫 | 3音の効果音（音源C） |
| 雨 | 高い粒の音（音源C） |
| 種切れ・水切れ | 低いブザー（音源C） |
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
各季節の作業は、モデル上の貪欲な手順（`best_plan()`）で求めています。リプレイのキー間隔は、モデルが数えた演出のフレーム数から決めています。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、カーソル移動、ベリーとリンゴの混ざった畑、1季節目のクリア、28日待機の失敗と再挑戦、種切れ（`NO SEEDS`）、全3季節のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1季節目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認。水切れ（`WELL IS EMPTY`）は、雨が水を戻すため1・2季節目では起きず、3季節目もモデル上の探索で起きる手順が見つからなかったので、リプレイでは確認していません |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/orchard-days/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/orchard-days/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `4b93cda7f0286b4df047ac3cca4e0b5ab8e4ed03caf89613208cd3d300c3a41e`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/orchard-days)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
