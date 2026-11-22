# CORNER CROWN

[Home](Home) › [テーブル](Genre-Tabletop) › CORNER CROWN

8×8の盤で相手の石を自分の石で挟んで裏返し、双方が置けなくなったときに石が多ければ勝つ対戦ボードゲームです。JR100devの`CORNER CROWN 1.5.1`（`games/corner_crown/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。合法手、8方向の石返し、パス、相手の思考、終局判定は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [テーブル](Genre-Tabletop) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/corner-crown/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `33b3d153974fc652d151431adb2f4eae72fa604b89471005a34d138c32180ead` |
| Package SHA-256 | `7054c34084a44cedd69eec47eca1ad423e9b9fd0a26ff8472ec7782ec36ef565` |
| 起動 | `corner-crown.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/games-2026-09-25/corner-crown-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/corner-crown/0.1.0/corner-crown.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=corner-crown&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/corner-crown-main-f16a800-title.png" alt="CORNER CROWN — 所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）

<img src="media/corner-crown-main-f16a800-help.png" alt="CORNER CROWN — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/corner-crown-main-f16a800-play.png" alt="CORNER CROWN — 所有ROM/FONTで通常MLOAD/USR後、6手目まで進めた盤面。黄色の◆が角（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、6手目まで進めた盤面。黄色の◆が角（画面全体・無加工）

<img src="media/corner-crown-main-f16a800-clear.png" alt="CORNER CROWN — 所有ROM/FONTで通常MLOAD/USR後、角を4つ取り39対25で勝利（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、角を4つ取り39対25で勝利（画面全体・無加工）

<img src="media/corner-crown-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[所有ROM/FONTで通常MLOAD/USR後、30手の勝ち筋で角を4つ取り39対25で勝つまで（音付き、3倍速に短縮）（画面全体・無加工）](media/corner-crown-main-f16a800-video.webm)（ダウンロード、音付きWebM、50.6秒、3倍速）

動画の撮影方法はローカル実ROMで通常カセット起動です。操作図解には合成ROMによる撮影を含みます。

## 配布版の画面・動画

### 画面

<img src="media/corner-crown-title.png" alt="CORNER CROWN: 所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）

<img src="media/corner-crown-play.png" alt="CORNER CROWN: 所有ROM/FONTで通常MLOAD/USR後、6手目まで進めた盤面。黄色の◆が角（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、6手目まで進めた盤面。黄色の◆が角（画面全体・無加工）

<img src="media/corner-crown-clear.png" alt="CORNER CROWN: 所有ROM/FONTで通常MLOAD/USR後、角を4つ取り39対25で勝利（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、角を4つ取り39対25で勝利（画面全体・無加工）

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

### 動画

[所有ROM/FONTで通常MLOAD/USR後、30手の勝ち筋で角を4つ取り39対25で勝つまで（音付き、3倍速に短縮）（画面全体・無加工）](media/corner-crown-goal.webm)（WebM、音付き、50.6秒、3倍速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- あなたは白（`O`、塗りつぶし）、相手は黒（`@`、中央に穴）です。
- 相手の石を縦・横・斜めに挟める場所にだけ置けます。挟んだ石はすべて裏返ります。
- 置ける場所がないときは`RETURN`でパスし、相手が続けて打ちます。
- 双方とも置けなくなったら終局です。石が多ければ勝ち、同数または少なければ負けです。
- 相手は「最も多く返せる場所」を選び、同数なら盤の左上から近い方を選びます。乱数は使いません。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `A` / `S` / `D` | 置く場所を選ぶ（端では止まる） |
| `RETURN` | 石を置く／置けないときはパス。置けない場所なら警告音だけで何も変わらない |
| `SPACE` | やり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定、`SPACE`で取消 |
| `CTRL+C` | ゲームの終了処理を通してBASICへ戻る。Webエミュレータでは`CTRL+SHIFT+C`で送る |

石は1枚ずつ、面が細くなって側面を見せ、反対の面が開く5段階で裏返ります。相手の手番と演出の
あいだに押したキーは捨てられるか1回分にまとまるため、盤が止まってから次のキーを押してください。
ジョイスティックには対応していません。
Webエミュレータの`Escape`キーはJR-200の`BREAK`（NMI）です。ゲームの終了処理を通らず、
画面が復元されないため、終了操作には使わないでください。

### 最初の目標と序盤のコツ

- 盤の四隅（黄色の`◆`）に置いた石は二度と裏返りません。角を取ることが最初の目標です。
- 相手は目先の枚数だけを見るので、角のすぐ隣に相手を誘うと角を取れる機会が生まれます。
- 序盤は返す枚数を少なく抑え、相手が置ける場所を減らすと終盤に有利です。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAMは起動前の状態に戻ります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$4FFF`（専用stackを含む）です。

### 開発

```sh
JRASM=/absolute/path/to/jrasm make build
RUNNER_BUNDLE=/absolute/path/to/emulator/bundle make run
```

`tests/expectations.json`のRAM期待値は`tests/model.py`（上流ルールのPythonモデル）が計算した値です。
`synthetic-win`は決定的な相手に対して探索で見つけた30手の勝ち筋（角4つ、39対25）、
`synthetic-pass-lose`は2回のパスを含む負け筋（10対54）を最後まで打ちます。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、序盤、置けない場所、端、やり直し確認、勝ち・パスを含む負けの全局、BASIC復帰を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR` | ローカルWebエミュレータで起動し、固定勝ち筋の全対局で39対25の勝利画面まで操作。`CTRL+SHIFT+C`でBASIC復帰し、終了前後のPCG・画面コード・属性・フォントの比較対象各256バイトは一致 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソースと絵は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/corner-crown/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/corner-crown/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 14 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `25c50409af8e8f4909c9dbb9bb64cdb71bb3c4ae`
- Source snapshot SHA-256: `b65f6d527b07009d5d14cd823196ef753b9165cf4606183c5f01c4dbabdcd177`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/corner-crown)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
