# LOOP TEN

[Home](Home) › [探索](Genre-Exploration) › LOOP TEN

10秒ごとに最初の部屋の出発点へ戻される時間ループから、12の部屋の封印をすべて点灯させて脱出する探索パズルです。JR100devの`LOOP TEN 1.6.1`（`games/loop_ten`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。上流はJR-100向けの手書きアセンブリで、Pythonのルールモデルがありません。この版の`tests/model.py`は上流のアセンブリ（`REWIND`、`GAME_INPUT`、`MOVE_TEST`、`GATE`、`HAZARD`、`INTERACT`、`TIMER_TICK`と押し続けの反復）と`check_rules.py`／`replay.py`から作った検証用モデルです。12部屋の地図と名前は上流の`rooms.json`です。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [探索](Genre-Exploration) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/loop-ten/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `794b9c79d777b1c015bb5c6c4d5685eee5ff6925f13bf97c48cb61660a8682e1` |
| Package SHA-256 | `2ff427fd016f5444c80944df18b573e52c993fa85968008097fc53533c70b7f5` |
| 起動 | `loop-ten.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/loop-ten-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/loop-ten/0.1.0/loop-ten.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=loop-ten&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/loop-ten-main-f16a800-title.png" alt="LOOP TEN — タイトル画面" width="640">

タイトル画面

<img src="media/loop-ten-main-f16a800-help.png" alt="LOOP TEN — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/loop-ten-main-f16a800-play.png" alt="LOOP TEN — 自動デモで封印へ向かう場面" width="640">

自動デモで封印へ向かう場面

<img src="media/loop-ten-main-f16a800-goal.png" alt="LOOP TEN — 12番目の封印を点灯させ、ループから脱出する" width="640">

12番目の封印を点灯させ、ループから脱出する

<img src="media/loop-ten-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[自動デモで12の封印を点灯させて脱出する（等速）](media/loop-ten-main-f16a800-video.webm)（ダウンロード、音付きWebM、32秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/loop-ten-title.png" alt="LOOP TEN: タイトル画面" width="640">

タイトル画面

<img src="media/loop-ten-play.png" alt="LOOP TEN: 自動デモで封印へ向かう場面" width="640">

自動デモで封印へ向かう場面

<img src="media/loop-ten-goal.png" alt="LOOP TEN: 12番目の封印を点灯させ、ループから脱出する" width="640">

12番目の封印を点灯させ、ループから脱出する

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[自動デモで12の封印を点灯させて脱出する（等速）](media/loop-ten-goal.webm)（WebM、音付き、32.0秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 部屋は16×10マスです。`W`/`A`/`S`/`D`で歩きます。押し続けると繰り返し歩きます。
- 菱形の封印の上か上下左右の隣で`RETURN`を押すと封印が点灯し、その部屋の右端の扉が開きます。扉を通ると次の部屋です。
- 10秒たつと、最初の部屋の出発点へ戻されます（ループ）。点灯した封印と開いた扉は、巻き戻っても残ります。
- 各部屋の出発点にある時計（アンカー）の上で`RETURN`を押すと、最初の未点灯の部屋へ移ります。
- 点灯済みの封印をもう一度使うか`SPACE`で、早めに巻き戻せます。赤い床（罠）に触れても巻き戻ります。
- 12番目の部屋の封印を点灯させると脱出です（ループ数を表示）。失敗はありません。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 始める |
| タイトル | `P` | 自動デモ（脱出まで、`DEMO`表示） |
| タイトル | `T` | 開発用の自己試験（下記） |
| タイトル | そのほか | 説明 |
| 探索 | `W` / `A` / `S` / `D` | 歩く（押し続けで繰り返し） |
| 探索 | `RETURN` | 封印を使う／アンカーで移動する |
| 探索 | `SPACE` | 早めに巻き戻す |
| 脱出後 | `RETURN` | 結果画面、もう一度でタイトル |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- 最初のループで1部屋目の封印を点灯させます。2回目のループからは、出発点のアンカーで次の部屋へ直行できます。
- 上段の`TIME`は残り秒数、`LOOP`はループ回数、`ROOM`は部屋番号です。2段目は残り時間のバー（最後の3秒は赤、秒ごとに音）と、12個の封印の点灯状態です。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 壁 | 青 | 四角い石 |
| 床 | 青 | 小さな2つの点 |
| 主人公 | 緑 | 人 |
| 封印 | 紫（点灯で黄） | 菱形の輪（点灯で塗りつぶし） |
| 扉 | 水色 | 格子（開くと床） |
| 罠 | 赤 | とげ |
| アンカー | 白 | 時計 |
| 反応 | 黄 | 光、火花、粒 |
| 時間バー | 水色（最後の3秒は赤） | 帯 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | イ短調の3声の時計の曲（音源F・D・Cを同時に使用、ループ） |
| 歩く／ぶつかる | 短い音／低い音（音源C） |
| 扉を通る・アンカー | 2音（音源C） |
| 封印の点灯 | 上がる3音（音源C） |
| 罠・巻き戻し | 下がる音型（音源C） |
| 最後の3秒 | 1秒ごとの短い音（音源C） |
| 脱出 | 3声のイ長調の鐘 |

### 速さ

上流は1秒60 tickで、10秒は600 tick、押し続けは6 tickごとに繰り返します。この版の1 tickは上流の6 tick（0.1秒）で、
1ループは100 tickです。固定エミュレータでは1 tickが約14.5万cycle（描画を含み約0.108秒）なので、1ループは約10.8秒です。
上流と同じく、封印・罠・巻き戻しの演出の間は時計が止まります（上流`FX_BEGIN`）。
押し続けの最初の繰り返しは、押してから1〜2 tick後です（キーを押した時刻はtickの間にあるため）。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$5FFF`（専用stackと自己試験の結果を含む）です。
押し続けはキーボードMCUの走査（`sdk/keyscan.inc`）で読みます。

### 開発と自己試験

tickとキーの時間関係はcycleに依存するため、ルールの一致はプログラム内の自己試験で確かめます
（`sdk/selftest.inc`）。タイトルで`T`を押すと、`tests/selftest.py`の18件のfixture（歩行、壁、閉じた扉と開いた扉、罠、
アンカー、封印の点灯と再使用、最後の封印、手動の巻き戻し、時計、時間切れ、押し続けの反復）と、
上流`replay.py`と同じ最短経路で12部屋を順に点灯させる入力スクリプトを実行し、結果を`$5000`以降へ書き出します。
`tests/expectations.json`の期待値は`tests/model.py`と`tests/selftest_model.py`が計算した値で、エミュレータの出力を写したものではありません。
`P`の自動デモは同じスクリプトを通常の速さで再生します（12ループで脱出）。
`src/rooms.inc`は`python3 games/loop-ten/tests/make_rooms.py`、`src/selftest.inc`は`python3 tests/make_selftest.py loop-ten`で生成します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、歩行、押し続けの反復、SPACEの巻き戻し、時間切れの巻き戻し、自己試験（18件のfixtureと12部屋の通し）、自動デモでの脱出、BASIC復帰を確認。タイトル曲と脱出のジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。部屋の地図と名前は上流の`rooms.json`（MIT）から変換しました。
CJRに組み込むjr200-dev SDKはBSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/loop-ten/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/loop-ten/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 11 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `2566cfc69bcbf3af45e811f61f247df9a7cba5d59797fadf803dd51390137703`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/loop-ten)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
