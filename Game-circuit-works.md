# CIRCUIT WORKS

[Home](Home) › [タクティクス](Genre-Tactics) › CIRCUIT WORKS

3段につないだ論理ゲートの種類を変えて、3入力の全8通りで目標の出力Wと一致させる全22問のパズルです。JR100devの`CIRCUIT WORKS 2.1.0`（`games/circuit_works/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。ゲートの計算、22問の目標、試験の手順、TESTSの回数は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [タクティクス](Genre-Tactics) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/circuit-works/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `6c51881031bf87f4bfc22ea3576e0256d56defe6beb95fd2bdbb8d49726cada9` |
| Package SHA-256 | `5da600f016ba9b3fdec7aa894af2402a3185c903a49a28fe18a4efafc63e5f11` |
| 起動 | `circuit-works.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/games-2026-09-25/circuit-works-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/circuit-works/0.1.0/circuit-works.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=circuit-works&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/circuit-works-main-f16a800-title.png" alt="CIRCUIT WORKS — 所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）

<img src="media/circuit-works-main-f16a800-help.png" alt="CIRCUIT WORKS — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/circuit-works-main-f16a800-play.png" alt="CIRCUIT WORKS — 所有ROM/FONTで通常MLOAD/USR後、ステージ2の試験中。信号が配線を流れ、真理値表に結果が並ぶ（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、ステージ2の試験中。信号が配線を流れ、真理値表に結果が並ぶ（画面全体・無加工）

<img src="media/circuit-works-main-f16a800-clear.png" alt="CIRCUIT WORKS — 所有ROM/FONTで通常MLOAD/USR後、ステージ1で8行すべてが一致（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、ステージ1で8行すべてが一致（画面全体・無加工）

<img src="media/circuit-works-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[所有ROM/FONTで通常MLOAD/USR後、ステージ1の8行試験で全一致するまで（音付き）（画面全体・無加工）](media/circuit-works-main-f16a800-video.webm)（ダウンロード、音付きWebM、6.5秒、等速）

動画の撮影方法はローカル実ROMで通常カセット起動です。操作図解には合成ROMによる撮影を含みます。

## 配布版の画面・動画

### 画面

<img src="media/circuit-works-title.png" alt="CIRCUIT WORKS: 所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）

<img src="media/circuit-works-play.png" alt="CIRCUIT WORKS: 所有ROM/FONTで通常MLOAD/USR後、ステージ2の試験中。信号が配線を流れ、真理値表に結果が並ぶ（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、ステージ2の試験中。信号が配線を流れ、真理値表に結果が並ぶ（画面全体・無加工）

<img src="media/circuit-works-clear.png" alt="CIRCUIT WORKS: 所有ROM/FONTで通常MLOAD/USR後、ステージ1で8行すべてが一致（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、ステージ1で8行すべてが一致（画面全体・無加工）

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

### 動画

[所有ROM/FONTで通常MLOAD/USR後、ステージ1の8行試験で全一致するまで（音付き）（画面全体・無加工）](media/circuit-works-goal.webm)（WebM、音付き、6.5秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 回路は`G1 = A op B`、`G2 = G1 op C`、`G3 = G2 op A`です。opはAND／OR／XORのどれかです。
- 右の表の`W`は目標の出力、`NOW`は試験した出力です。`RETURN`で全8行を試験し、8行すべてが
  一致（`MATCHED 08/8`）すれば次の問題へ進めます。失敗や回数の上限はありません。
- 22問を解くと`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `S` | ゲートG1〜G3を選ぶ（上下で循環） |
| `A` / `D` | 選んだゲートの種類を AND → OR → XOR の順に切り替える（循環） |
| `RETURN` | 全8入力を試験。タイトルでは開始、正解後は次の問題 |
| `SPACE` | やり直し確認（初期選択NO） |
| `CTRL+C` | ゲームの終了処理を通してBASICへ戻る。Webエミュレータでは`CTRL+SHIFT+C`で送る |

試験中は、処理中のゲートに`*`、流れる0/1が配線上に表示され、表の`>`が試験中の行を示します。
一致した行は緑の`*`、違う行は赤の`X`です。値は0が水色、1が黄色で、色と文字の両方で読めます。
演出中に押したキーは捨てられます。ジョイスティックには対応していません。
Webエミュレータの`Escape`キーはJR-200の`BREAK`（NMI）です。ゲームの終了処理を通らず、
画面が復元されないため、終了操作には使わないでください。

### 最初の目標と序盤のコツ

- 第1問は全ゲートがAND（初期状態）で正解です。まず`RETURN`で試験の流れを見てください。
- 表の読み方: 各行は左からA、B、Cの入力と、目標W、今の出力NOWです。
- `W`が1になる行と0になる行を比べ、最後のG3（相手はA）から逆にたどると考えやすくなります。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAMは起動前の状態に戻ります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$4FFF`（専用stackを含む）です。

### 開発

`tests/expectations.json`のRAM期待値は`tests/model.py`が計算した値です。`synthetic-all-stages`は
22問すべての正解の組合せを入力して試験します。`tests/test_circuit_works.py`は27通りのゲートの
組合せ×8入力を別の論理式で照合し、全問に解があることを確認します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、試験途中、部分一致、正解、選択の循環、やり直し確認、22問、BASIC復帰を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR` | ローカルWebエミュレータで起動し、第1問を8行一致でクリア。`CTRL+SHIFT+C`でBASIC復帰し、終了前後のPCG・画面コード・属性・フォントの比較対象各256バイトは一致 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソースと絵は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/circuit-works/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/circuit-works/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `25c50409af8e8f4909c9dbb9bb64cdb71bb3c4ae`
- Source snapshot SHA-256: `dbb11b67ab87df9623c96a5222274caca5c27831b82819a11136e1ab84fc1a9f`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/circuit-works)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
