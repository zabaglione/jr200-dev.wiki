# CHRONO BREACH

[Home](Home) › [タクティクス](Genre-Tactics) › CHRONO BREACH

動いたときだけ時間が進む、20区画の戦術パズルです。衛兵の射線を読み、踏み込んでの攻撃と4マスの射撃で全員を倒し、出口へ抜けます。JR100devの`CHRONO BREACH 1.6.1`（`games/chrono_breach`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。上流はJR-100向けの手書きアセンブリで、規則は上流`src/turn.asm`と、それを独立に写した上流`solve.py`に従います。この版の`tests/model.py`は上流`solve.py`と全323行動で同じ結果になることを確かめた規則に、上流`src/main.asm`のメニューと確認を加えた検証用モデルです。20の区画、弾数、目標行動数は上流の`levels.json`、通しの手順は上流の`solutions.json`です。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [タクティクス](Genre-Tactics) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/chrono-breach/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `87f662f87d1544a261820f37be08792f321230a1fb419b3e6d19f286288fae50` |
| Package SHA-256 | `48983f4b8825b0b3c86089c567db5165a4a9d50c1c9e7678608fc58f0192e4c6` |
| 起動 | `chrono-breach.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/chrono-breach-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/chrono-breach/0.1.0/chrono-breach.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=chrono-breach&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/chrono-breach-main-f16a800-title.png" alt="CHRONO BREACH — タイトル画面" width="640">

タイトル画面

<img src="media/chrono-breach-main-f16a800-help.png" alt="CHRONO BREACH — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/chrono-breach-main-f16a800-play.png" alt="CHRONO BREACH — 射線をかわして撃ち、衛兵を倒した場面" width="640">

射線をかわして撃ち、衛兵を倒した場面

<img src="media/chrono-breach-main-f16a800-menu.png" alt="CHRONO BREACH — 戦術メニューで照準を選ぶ場面" width="640">

戦術メニューで照準を選ぶ場面

<img src="media/chrono-breach-main-f16a800-goal.png" alt="CHRONO BREACH — 20区画すべてを突破する" width="640">

20区画すべてを突破する

<img src="media/chrono-breach-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[最初の区画FIRST CONTACTを突破する（11行動、等速）](media/chrono-breach-main-f16a800-video.webm)（ダウンロード、音付きWebM、5.3秒、等速）

撮影方法は合成ROMで再現した操作です。

## 配布版の画面・動画

### 画面

<img src="media/chrono-breach-title.png" alt="CHRONO BREACH: タイトル画面" width="640">

タイトル画面

<img src="media/chrono-breach-play.png" alt="CHRONO BREACH: 射線をかわして撃ち、衛兵を倒した場面" width="640">

射線をかわして撃ち、衛兵を倒した場面

<img src="media/chrono-breach-menu.png" alt="CHRONO BREACH: 戦術メニューで照準を選ぶ場面" width="640">

戦術メニューで照準を選ぶ場面

<img src="media/chrono-breach-goal.png" alt="CHRONO BREACH: 20区画すべてを突破する" width="640">

20区画すべてを突破する

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[最初の区画FIRST CONTACTを突破する（11行動、等速）](media/chrono-breach-goal.webm)（WebM、音付き、5.3秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- `W`/`A`/`S`/`D`で1マス動きます。移動、射撃、待機のたびに、飛んでいる弾がすべて1マス進みます。止まっている間は何も動きません。
- 壁に向かって押すと向きだけが変わり、時間は進みません。
- 衛兵は3行動ごとに、向いている方向へ弾を撃ちます（最初の行動で最初の一斉射撃）。赤い点がその射線で、右の`FIRE IN`は次の射撃までの行動数です。
- 衛兵のマスへ踏み込むと倒せます。`F`は向いている方向へ4マス撃ち、壁か最初の衛兵で止まります。弾がないときは撃てず、時間も進みません。
- 弾は壁で消え、主人公や衛兵（味方の弾でも）に当たると倒します。弾のあるマスへ踏み込んでも倒されます。
- 衛兵を全員倒すと出口が開き、そこへ着けば区画の突破です。行動数が目標（`TARGET`）以内なら`ACE`と表示します。
- 弾に当たると失敗です（`CAUGHT IN THE CROSSFIRE`）。20区画を突破すると結果画面にやり直しの回数を表示します。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 始める |
| タイトル | そのほか | 説明 |
| 区画 | `W` / `A` / `S` / `D` | 移動（壁なら向きだけ変える） |
| 区画 | `F` | 撃つ |
| 区画 | `X` | 待つ |
| 区画 | `RETURN` / `SPACE` | 戦術メニュー |
| メニュー | `W` / `S` | FIRE／WAIT／RESET／TITLE／BACKを選ぶ |
| メニュー | `A` / `D` | 照準を北・南・西・東へ回す（時間は進まない） |
| メニュー | `RETURN` / `SPACE` | 決定／閉じる |
| RESET?・TO TITLE? | `A` / `D`、`RETURN` | YES／NO（最初はNO）、決定 |
| 突破後 | `RETURN` | 次の区画、最後は結果画面 |
| 失敗後 | `RETURN` | やり直すか確認（`D`でYES） |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- 最初の区画FIRST CONTACTでは、開始位置が西を向く衛兵の射線上にあります。まず上へ逃げ、弾の列の上を東へ進みます。
- 射線の外から撃つには、メニューで照準を回してから`FIRE`を選びます。上流の手順は11行動（目標13）です。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 主人公 | 黄 | 人（移動中は半マス先に描く） |
| 衛兵 | 赤 | 向きの分かる砲台 |
| 射線 | 赤 | 点 |
| 弾 | 白 | 丸 |
| 壁 | 青 | 金属の枠 |
| 出口 | 紫（閉）／緑（開） | 門 |
| 射撃 | 水色 | 横・縦の光線 |
| 倒れた衛兵 | 黄 | 発光、破片、粒の3段 |

右の欄は区画番号、残りの衛兵、弾数、次の射撃まで、行動数、目標、照準です。下の行には区画名か結果を表示します。
上流のタイトル絵、立体の壁と専用フォントは、この版では2×2文字のPCGと通常のフォントに置き換えています。

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ハ短調の3声の反復音型（音源F・D・Cを同時に使用、ループ） |
| 移動・メニュー | 短い1音（音源C） |
| 射撃 | 上がる3音（音源C） |
| 衛兵の射撃 | 低い1音（音源C） |
| 衛兵を倒す | 下がる3音（音源C） |
| 弾切れ | 低い1音（音源C） |
| 突破 | 3声のハ長調の和音 |
| 失敗 | 3声の下降 |

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$4FFF`（専用stackを含む）です。

### 開発と検証

ターン制なので、各規則と通しの成功・失敗を固定エミュレータのキーreplayで確かめます。
`tests/expectations.json`の期待値は`tests/model.py`が計算した値で、エミュレータの出力を写したものではありません。
`synthetic-all-sectors`は上流`solutions.json`の手順で20区画を通します（向きと違う方向への射撃は、メニューで照準を回してから撃ちます）。
キーの間隔は1キー25万cycleに、演出1フレームあたり7万cycleを足します。
`src/levels.inc`は`tests/make_levels.py`が`tests/levels.py`から生成します。
上流のタイトル画面での区画選択は、この版にはありません（常に最初の区画から始めます）。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、移動と壁での向き変え、待機と最初の一斉射撃、射撃と弾切れ、メニューと照準、メニューからの待機、RESET（YES／NO）、タイトルへ戻る、最初の撃破、最初の区画の突破、射線上での失敗とやり直し、20区画の突破、BASIC復帰を確認。タイトル曲、突破と失敗のジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。区画と手順は上流の`levels.json`と`solutions.json`（MIT）から移しました。
CJRに組み込むjr200-dev SDKはBSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/chrono-breach/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/chrono-breach/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 17 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `1a55ef238ca6e724dbc5b15f757a65e60b92890493c9faa0f01486a3028b097f`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/chrono-breach)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
