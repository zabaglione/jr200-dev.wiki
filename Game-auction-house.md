# AUCTION HOUSE

[Home](Home) › [経営・運営](Genre-Management) › AUCTION HOUSE

鑑定額と相手の入札を読み、6品の競りで持ち金40を増やすゲームです。全3市場です。JR100devの`AUCTION HOUSE 3.0.0`（`games/auction_house/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。品物の表、市場の乱数、相手が降りる基準、鑑定、目標額は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [経営・運営](Genre-Management) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/auction-house/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `5c710b2224b5ae1d589cf001b9ceb9e5ea4308a3d978e76e19983e8cf7ddc653` |
| Package SHA-256 | `e13d6c98346baef572536cc2f04b1d93bd7c8ca4414a9fcf99ea4ee7468b0d96` |
| 起動 | `auction-house.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/auction-house-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/auction-house/0.1.0/auction-house.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=auction-house&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/auction-house-main-f16a800-title.png" alt="AUCTION HOUSE — タイトル画面。木槌、壺、コイン" width="640">

タイトル画面。木槌、壺、コイン

<img src="media/auction-house-main-f16a800-help.png" alt="AUCTION HOUSE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/auction-house-main-f16a800-play.png" alt="AUCTION HOUSE — 鑑定で価値を確かめてから入札し、相手が+2で応じた場面" width="640">

鑑定で価値を確かめてから入札し、相手が+2で応じた場面

<img src="media/auction-house-main-f16a800-clear.png" alt="AUCTION HOUSE — 6品を終えて持ち金が目標に届いた1市場目のクリア" width="640">

6品を終えて持ち金が目標に届いた1市場目のクリア

<img src="media/auction-house-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1市場目の6品を競り、目標に届くまで](media/auction-house-main-f16a800-video.webm)（ダウンロード、音付きWebM、18.3秒、等速）

撮影方法は合成ROMで再現した操作です。

## 配布版の画面・動画

### 画面

<img src="media/auction-house-title.png" alt="AUCTION HOUSE: タイトル画面。木槌、壺、コイン" width="640">

タイトル画面。木槌、壺、コイン

<img src="media/auction-house-play.png" alt="AUCTION HOUSE: 鑑定で価値を確かめてから入札し、相手が+2で応じた場面" width="640">

鑑定で価値を確かめてから入札し、相手が+2で応じた場面

<img src="media/auction-house-clear.png" alt="AUCTION HOUSE: 6品を終えて持ち金が目標に届いた1市場目のクリア" width="640">

6品を終えて持ち金が目標に届いた1市場目のクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1市場目の6品を競り、目標に届くまで](media/auction-house-goal.webm)（WebM、音付き、18.3秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 1品ごとに`BID +2`・`BID +6`・`INSPECT`・`PASS`から選びます。
- 入札額が相手の限度に届くと落札し、入札額を払って品物の価値を受け取ります（持ち金の上限は99）。
  届かないと相手が+2で応じます。
- `BID +6`（大きな入札）は相手が降りる基準を4下げます。
- `INSPECT`は持ち金1で正確な価値を見せます（1品に1回）。`PASS`はその品を見送ります。
- 6品を終えたときに持ち金が目標（1市場目58、2市場目60、3市場目61）以上ならクリア、足りなければ失敗
  （`THE AUCTION ENDED BELOW TARGET`）です。
- 3市場をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

品物の価値は市場を始めるたびに変わります。上流はJR-100のタイマー（`entropy()`）を種にしますが、
JR-200版はタイトル曲の再生位置を種にします。

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D`（`W` / `S`） | 選択肢を選ぶ（4つで循環） |
| `RETURN` | 決定 |
| `SPACE` | この市場のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

入札、相手の応答、落札の木槌、次の品への切り替えの演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- APPRAISALは価値の見積もり幅です。最低額でも利益が出る品は大きな入札で早く落札します。
- 見積もり幅が広い品は、持ち金1で鑑定してから決めます。
- 利益が出ない品は`PASS`で見送ります。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 品物 | 水色 | 壺 |
| 持ち金 | 黄 | 積んだコイン |
| 木槌 | 白 | 木槌。落札時に3段階で振り下ろす |
| 競売卓 | 赤 | `=` |
| 見積もり | 白。鑑定後は緑 | `低-高` |
| 持ち金の数字 | 白。目標以上で緑 | 数字 |
| 選択中の選択肢 | 黄 | 文字と`^` |
| 相手の応答・持ち金不足 | 赤 | `RIVAL +2`、`NO CASH` |
| 落札 | 黄 | `SOLD! VALUE`と価値 |
| 鑑定 | 緑 | `APPRAISED` |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ヘ長調の3声のラグタイム（音源F・D・Cを同時に使用、ループ） |
| 入札・見送り | 短い2音（音源C） |
| 落札・鑑定 | 木槌の3音（音源C） |
| 相手の応答 | 低い2音（音源C） |
| 持ち金不足 | 低いブザー（音源C） |
| クリア | 3声の木槌3打とヘ長調の和音 |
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
エミュレータから取るのは各市場の開始時の種（`origin`、`$4720`に記録）だけで、ほかの値はすべてモデルの予測です。
各市場の選択は、その種に対してモデルの探索（`plan()`）で求めています。全256通りの種で3市場とも目標に届く手順があることもテストで確認します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、選択肢の移動、鑑定（2回目は無効）と相手の応答、最初の2品、1市場目のクリア、全品見送りの失敗と再挑戦、全3市場のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1市場目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認。持ち金不足（`NO CASH`）は通常の進行では起きないため、リプレイでは確認していません |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/auction-house/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/auction-house/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `80a38b74cf60ca064e6fc3a8b3438fd125807da4bbe275067ca182a0853a7f6f`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/auction-house)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
