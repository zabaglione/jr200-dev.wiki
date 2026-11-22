# CHAIN SUIT

[Home](Home) › [テーブル](Genre-Tabletop) › CHAIN SUIT

5枚の手札から最大2枚を引き直して役を作り、3回の手札で合計25点を目指すカードゲームです。1面です。JR100devの`CHAIN SUIT 1.6.1`（`games/chain_suit/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。配られる数字とスート、引き直しの札、役の判定と点数は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.1` |
| ジャンル | [テーブル](Genre-Tabletop) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/chain-suit/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `e3ebd4fe3ce2d62cbf5c95a754d1b0fb84cc107e645fb96c033a1ad0a978100c` |
| Package SHA-256 | `dd3e60998fb4b8fe20b96b157e3152848cfedaa64569cf880637f763a8bc0c3c` |
| 起動 | `chain-suit.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-title-artwork-2026-11-22/chain-suit-0.1.1.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/chain-suit/0.1.1/chain-suit.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=chain-suit&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 画面

<img src="media/chain-suit-title.png" alt="CHAIN SUIT: タイトル画面。4つのスート" width="640">

タイトル画面。4つのスート

<img src="media/chain-suit-play.png" alt="CHAIN SUIT: 1枚目と3枚目を引き直してスリーカードになった手札" width="640">

1枚目と3枚目を引き直してスリーカードになった手札

<img src="media/chain-suit-clear.png" alt="CHAIN SUIT: 3回目の手札を採点して25点を超えたクリア" width="640">

3回目の手札を採点して25点を超えたクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

## 動画

[3回の手札で引き直して48点を取るまで](media/chain-suit-goal.webm)（WebM、音付き、23.9秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 各手札で最大2回、選んだ札を引き直せます。`RETURN`で採点して次の手札へ進みます。
- 役なし3点、ワンペア8点、同じ数字の組が複数できる役（ツーペア、スリーカード、フルハウス、フォーカード、ファイブカード）16点、
  5枚が同じスートなら25点です。
- 3回の手札の合計が25点以上ならクリア、足りなければ失敗（`TOTAL BELOW 25`）です。
- クリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

札は乱数ではなく、手札の回数と引き直しの累計回数から決まります。

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D` | 札を選ぶ（5枚で循環） |
| `W` | 選んだ札を引き直す（各手札2回まで） |
| `RETURN` | 採点して次の手札へ |
| `SPACE` | やり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

引き直す札が細くなって側面を見せ、新しい札として開く演出と、採点時の印の点滅と約2秒の間が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 最初の手札は役なしです。引き直した札の数字とスートは、引き直しの累計回数で変わります。
- 1回目の手札で2回とも引き直すと、次の手札の配り方も変わります。
- 25点のスートそろいは強力ですが、2回の引き直しでは難しい手札もあります。ペアを確実に取るのも手です。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 札 | 白 | 白い札に数字とスート |
| スペード・クラブ | 白の地に黒 | 数字とスート記号 |
| ハート・ダイヤ | 白の地に赤 | 数字とスート記号 |
| 選んだ札 | 黄 | 札の上の`V` |
| 役に入る札 | 黄 | 札の下の`*`（採点時に点滅） |
| 役名 | 役なしは白、ワンペアは水色、ツーペア・スリーカードは緑、フルハウス以上は黄、スートそろいは紫 | 文字 |
| 合計点 | 白。25点以上で緑 | 数字 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ハ長調の3声の軽快な曲（音源F・D・Cを同時に使用、ループ） |
| 引き直し | 札をめくる2音（音源C） |
| 採点 | 上がる4音（音源C） |
| クリア | 3声のハ長調アルペジオ |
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
引き直しの手順は、3回の手札の引き直しの選び方をすべて調べた最高点の手順（`plan()`、48点）です。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、札の選択、2回の引き直しと3回目の拒否、48点でのクリア、引き直しなしの9点での失敗と再挑戦、全面クリア、やり直し確認、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/chain-suit/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/chain-suit/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7f65a87ada7d620db1b360b94123aa68d8d095e1`
- Source snapshot SHA-256: `be6412c00b31659893fac62ab996176f29a4e81864c1ab0290eb500c001bdf7e`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/chain-suit)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
