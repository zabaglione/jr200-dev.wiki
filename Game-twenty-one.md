# TWENTY ONE

[Home](Home) › [テーブル](Genre-Tabletop) › TWENTY ONE

ディーラーを相手に、7回の勝負を終えたときに持ち金12以上を目指すブラックジャックです。1面です。JR100devの`TWENTY ONE 2.0.0`（`games/twenty_one/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。52枚の山札のシャッフル、配り方、エースの数え方、ディーラーが17まで引く規則、ダブル、ナチュラル21、7回の勝負と目標は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [テーブル](Genre-Tabletop) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/twenty-one/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `4dd3fd4dd3dc147bb3119c0a01ad82c35cb59c548d8fa0dad6bf28bad3381a69` |
| Package SHA-256 | `64ac4bdf37cf5b845979a6a824e6b0d3f210a9c90f9afa840ee60bdbb93d8cee` |
| 起動 | `twenty-one.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/twenty-one-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/twenty-one/0.1.0/twenty-one.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=twenty-one&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/twenty-one-main-f16a800-title.png" alt="TWENTY ONE — タイトル画面。スペードのA、ハートのK、伏せ札" width="640">

タイトル画面。スペードのA、ハートのK、伏せ札

<img src="media/twenty-one-main-f16a800-help.png" alt="TWENTY ONE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/twenty-one-main-f16a800-play.png" alt="TWENTY ONE — 3回目の勝負の最初の2枚" width="640">

3回目の勝負の最初の2枚

<img src="media/twenty-one-main-f16a800-clear.png" alt="TWENTY ONE — 7回を終えて持ち金が12以上になったクリア" width="640">

7回を終えて持ち金が12以上になったクリア

<img src="media/twenty-one-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[7回の勝負で持ち金を12以上にするまで](media/twenty-one-main-f16a800-video.webm)（ダウンロード、音付きWebM、54秒、等速）

撮影方法は合成ROMで再現した操作です。

## 配布版の画面・動画

### 画面

<img src="media/twenty-one-title.png" alt="TWENTY ONE: タイトル画面。スペードのA、ハートのK、伏せ札" width="640">

タイトル画面。スペードのA、ハートのK、伏せ札

<img src="media/twenty-one-play.png" alt="TWENTY ONE: 3回目の勝負の最初の2枚" width="640">

3回目の勝負の最初の2枚

<img src="media/twenty-one-clear.png" alt="TWENTY ONE: 7回を終えて持ち金が12以上になったクリア" width="640">

7回を終えて持ち金が12以上になったクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[7回の勝負で持ち金を12以上にするまで](media/twenty-one-goal.webm)（WebM、音付き、54.0秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 持ち金10で始まり、1回の賭け金は2です。合計が21を超えない範囲でディーラーより大きければ勝ちです。
- `HIT`で1枚引き、`STAND`で勝負します。`DOUBLE`は最初の2枚で持ち金4以上のときだけ選べ、賭け金を4にして1枚だけ引いて勝負します。
- エースは1または11、絵札は10です。最初の2枚で21（ナチュラル）なら勝ったときに3増えます。引き分けは持ち金が変わりません。
- ディーラーの2枚目は勝負まで伏せられ、ディーラーは17以上になるまで引きます。
- 持ち金が2未満になると失敗（`NO COINS LEFT AT THE TABLE`）、7回終えて12未満なら失敗（`SEVEN HANDS ENDED BELOW 12`）、12以上ならクリアです。

山札の並びは卓を始めるたびに変わります。上流はJR-100のタイマー（`entropy()`）を種にしますが、JR-200版はタイトル曲の再生位置を種にします。

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D`（`W` / `S`） | `HIT`・`STAND`・`DOUBLE`を選ぶ |
| `RETURN` | 決定 |
| `SPACE` | やり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

札が山から飛んでくる演出、ディーラーの追加の札、勝敗の表示が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 12以上で引くと21を超えやすくなります。ディーラーの見えている札が弱いときは早めに止めます。
- 11や10のときの`DOUBLE`は、1回で4増やせる機会です。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 表の札 | 白 | 白い札に数字（A、2〜10、J、Q、K）とスート |
| スペード・クラブ | 白の地に黒 | 数字とスート記号 |
| ハート・ダイヤ | 白の地に赤 | 数字とスート記号 |
| 伏せ札・配っている札 | 青の地に白 | 市松模様 |
| 選んでいる選択肢 | 黄 | 文字と`>` |
| 勝ち・負け・引き分け | 緑、赤、水色 | `YOU WIN! +n`、`BUST! -n`、`DEALER WINS -n`、`PUSH - COINS STAY` |
| 持ち金 | 白。12以上で緑、4未満で赤 | 数字 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ト短調の3声のスウィング（音源F・D・Cを同時に使用、ループ） |
| 札を配る | 短い2音（音源C） |
| 勝ち | 上がる3音（音源C） |
| 負け・ダブルできない | 低いブザー（音源C） |
| 引き分け | 短い2音（音源C） |
| クリア | 3声のト長調アルペジオ |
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
エミュレータから取るのは卓の開始時の種（`origin`、`$4760`に記録）だけで、シャッフルした山札を含むほかの値はすべてモデルの予測です。
選択は、その種に対してモデルの探索（`plan()`）で求めた、7回で12以上になる手順です。全256通りの種でそのような手順があることを確認しています。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、選択肢の移動、最初の3回、7回で12以上のクリア、引き続けて持ち金が尽きる失敗と再挑戦、全面クリア、やり直し確認、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認。7回で12未満の失敗（`SEVEN HANDS ENDED BELOW 12`）はリプレイでは確認していません |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/twenty-one/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/twenty-one/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 11 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `12e2722bdb1149b6674c2810f4934a07cff86fbeff66fc3000e27022b2cca2bf`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/twenty-one)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
