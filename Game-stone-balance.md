# STONE BALANCE

[Home](Home) › [テーブル](Genre-Tabletop) › STONE BALANCE

3つの山から、交互に1〜3個の石を取るライバルとの対戦ゲームです。全10面で、1〜5面は「最後の石を取った方が勝ち」、6〜10面は「最後の石を取った方が負け」です。JR100devの`STONE BALANCE 2.0.0`（`games/stone_balance/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。山の数、勝ち局面の表、ライバルの手の選び方は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [テーブル](Genre-Tabletop) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/stone-balance/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `5c4b304073510d0acebc66c9ed6753bff6eaed964a31ebf1f4d59e4d1052009a` |
| Package SHA-256 | `16fb7418102dfadb029aef02a1b1249b30207b3e2549802a01f1156227fc78a9` |
| 起動 | `stone-balance.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/stone-balance-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/stone-balance/0.1.0/stone-balance.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=stone-balance&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/stone-balance-main-f16a800-title.png" alt="STONE BALANCE — タイトル画面。3つの山の石" width="640">

タイトル画面。3つの山の石

<img src="media/stone-balance-main-f16a800-help.png" alt="STONE BALANCE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/stone-balance-main-f16a800-play.png" alt="STONE BALANCE — 左の山から2個取り、ライバルが1個取った後" width="640">

左の山から2個取り、ライバルが1個取った後

<img src="media/stone-balance-main-f16a800-clear.png" alt="STONE BALANCE — 最後の石を取って1面クリア" width="640">

最後の石を取って1面クリア

<img src="media/stone-balance-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1面で5手を指し、最後の石を取ってクリアし、3声のジングルが鳴るまで（音付き）](media/stone-balance-main-f16a800-video.webm)（ダウンロード、音付きWebM、13.9秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/stone-balance-title.png" alt="STONE BALANCE: タイトル画面。3つの山の石" width="640">

タイトル画面。3つの山の石

<img src="media/stone-balance-play.png" alt="STONE BALANCE: 左の山から2個取り、ライバルが1個取った後" width="640">

左の山から2個取り、ライバルが1個取った後

<img src="media/stone-balance-clear.png" alt="STONE BALANCE: 最後の石を取って1面クリア" width="640">

最後の石を取って1面クリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1面で5手を指し、最後の石を取ってクリアし、3声のジングルが鳴るまで（音付き）](media/stone-balance-goal.webm)（WebM、音付き、13.9秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 自分の番に、1つの山から1〜3個の石を取ります。複数の山から同時には取れません。
- ライバルは、自分が勝てる形を残す手を表から探して取ります。見つからなければ1個だけ取ります。
- 1〜5面（`LAST STONE WINS`）: 最後の石を取ればクリア、ライバルに取られると失敗です。
- 6〜10面（`LAST STONE LOSES`）: 最後の石を取ると失敗、ライバルに取らせればクリアです。
- 10面をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `S` | 山を選ぶ（上下で循環） |
| `A` / `D` | 取る数を1〜3で選ぶ（`A`で増やし、`D`で減らす。循環） |
| `RETURN` | 黄色の石を取る |
| `SPACE` | この面のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

石が1個ずつ飛んでいく演出が終わってから次のキーを押してください。演出中のキーは捨てられます。

### 最初の目標と序盤のコツ

- 1面の山は2・3・7個です。最初の手で左の山の2個を取ると、ライバルに勝ち筋が残りません。
- 取った後の3つの山を、ライバルが番の時に「負けの形」にするのが基本です。
- 6面からは勝敗の条件が逆になります。画面上の`LAST STONE WINS`／`LOSES`の色（緑／赤）を確かめてください。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 石 | 白 | 丸い石 |
| 次に取る石 | 黄 | 下に`^` |
| 選んだ山の棚 | 黄 | 棚の縁、左端に`>` |
| ほかの棚 | 青 | 棚の縁 |
| 自分が取った石 | 黄 | 右下へ飛ぶ |
| ライバルが取った石 | 赤 | 右下へ飛ぶ |
| 勝敗の条件 | 緑（勝ち）／赤（負け） | 上の文字 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ヘ長調の3声の曲（音源F・D・Cを同時に使用、ループ） |
| 石を取る | 1個ごとのクリック（音源C） |
| ライバルの手の後 | 2音の効果音（音源C） |
| クリア | 3声のヘ長調アルペジオ |
| 失敗 | 3声の下がるヘ短調の音型 |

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
上流の勝ち局面の表（通常・逆）は、全1,024局面で独立したゲーム木探索と一致することを試験しています。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、山と数の選択、多すぎる数の無視、最初の手、1面クリア、ライバルの勝ち、6面（逆の条件）のクリア、全10面のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1面クリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。山と勝ち局面の表は上流の
`game.json`の値です。CJRに組み込むjr200-dev SDKはBSD-3-Clauseで、
[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/stone-balance/THIRD_PARTY_NOTICES.md)に記載します。上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/stone-balance/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `c38c26f0c9c83336d4037da323df342bd627a157a4ea0147fec39ea6e1c09319`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/stone-balance)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
