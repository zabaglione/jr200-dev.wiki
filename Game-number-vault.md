# NUMBER VAULT

[Home](Home) › [パズル](Genre-Puzzle) › NUMBER VAULT

4つのダイヤル（数字1〜4）の暗証番号を、EXACTとNEARの手がかりから10回以内に当てて金庫を開けるパズルです。全10面です。JR100devの`NUMBER VAULT 2.1.0`（`games/number_vault/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。番号の作り方、EXACT/NEARの数え方、直近6回の記録、10回の上限は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/number-vault/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `41b262a5ddebbe2b54886ff04db7accdb957db69a7b244ed2f1f5d2cc73f1881` |
| Package SHA-256 | `e2c31e40d2b0b1366a5d257fba29a21f5b84c5901632991dd055b07c5d66e8f4` |
| 起動 | `number-vault.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/number-vault-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/number-vault/0.1.0/number-vault.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=number-vault&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/number-vault-main-f16a800-title.png" alt="NUMBER VAULT — タイトル画面。金庫の扉" width="640">

タイトル画面。金庫の扉

<img src="media/number-vault-main-f16a800-help.png" alt="NUMBER VAULT — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/number-vault-main-f16a800-play.png" alt="NUMBER VAULT — 2回試した記録。EXACTとNEARが右に並ぶ" width="640">

2回試した記録。EXACTとNEARが右に並ぶ

<img src="media/number-vault-main-f16a800-clear.png" alt="NUMBER VAULT — 4桁が合って扉が開き、1面クリア" width="640">

4桁が合って扉が開き、1面クリア

<img src="media/number-vault-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1面で矛盾しない番号を順に試し、扉を開けて3声のジングルが鳴るまで（音付き）](media/number-vault-main-f16a800-video.webm)（ダウンロード、音付きWebM、9.4秒、等速）

撮影方法は合成ROMで再現した操作です。

## 配布版の画面・動画

### 画面

<img src="media/number-vault-title.png" alt="NUMBER VAULT: タイトル画面。金庫の扉" width="640">

タイトル画面。金庫の扉

<img src="media/number-vault-play.png" alt="NUMBER VAULT: 2回試した記録。EXACTとNEARが右に並ぶ" width="640">

2回試した記録。EXACTとNEARが右に並ぶ

<img src="media/number-vault-clear.png" alt="NUMBER VAULT: 4桁が合って扉が開き、1面クリア" width="640">

4桁が合って扉が開き、1面クリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1面で矛盾しない番号を順に試し、扉を開けて3声のジングルが鳴るまで（音付き）](media/number-vault-goal.webm)（WebM、音付き、9.4秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- ダイヤルを合わせて`RETURN`で試すと、EXACT（数字も位置も合っている数）とNEAR（数字は合っているが
  位置が違う数）が出ます。番号の同じ1桁を二重には数えません。
- 4桁すべてが合う（EXACT 4）と扉が開いてクリアです。
- 10回試しても開かないと失敗（`TEN CODES DID NOT OPEN VAULT`）です。
- 10面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

各面の番号は、面が始まった時点のタイトル曲の進み具合（上流の`entropy()`に当たる値）と面の番号から決まります。

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D` | ダイヤルを選ぶ（左右で循環） |
| `W` / `S` | 数字を1〜4で回す（循環） |
| `RETURN` | 今の番号を試す |
| `SPACE` | この面のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

判定が1桁ずつ進む演出と、扉が開く演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- 最初に1122のように2種類の数字を試すと、どの数字が含まれるかが絞れます。
- 以前の結果と矛盾しない番号だけを試すと、どの番号も6回以内に開けられます。
- 画面の記録（LAST SIX CODES）は直近6回です。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 数字1／2／3／4 | 赤／緑／黄／水色 | ダイヤルと記録の数字 |
| 選んだダイヤル | 黄 | 上に`V` |
| 回している途中 | 数字の色 | `-` |
| 判定中の桁 | 黄 | 下に`*` |
| EXACT | 緑 | 記録の右の数 |
| NEAR | 黄 | 記録の右端の数 |
| 金庫の扉 | 黄 | 3段階で細くなって開き、`VAULT OPEN` |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ハ短調の3声の曲（音源F・D・Cを同時に使用、ループ） |
| ダイヤル・判定 | 短いクリック（音源C） |
| 判定の結果 | 2音の効果音（音源C） |
| クリア | 3声のハ長調アルペジオ |
| 失敗 | 3声の下がるハ短調の音型 |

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

`tests/model.py`は上流`rules.py`を写したPythonモデルです。面の開始時に取った値（origin）だけは
エミュレータの実行から`$4720`の記録として受け取り、それ以外のRAM期待値はすべてモデルが計算します
（上流の検査と同じ扱い）。解答は、矛盾しない最初の番号を試す方法で、全256通りを6回以内に開けます。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、ダイヤル操作、最初の判定、記録、1面クリア、10回の失敗、全10面のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1面クリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/number-vault/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/number-vault/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 11 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `dfa9f2ba60afafde38a0d05ecae7873c6850f9cf2782dc1525b87f5efde4b201`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/number-vault)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
