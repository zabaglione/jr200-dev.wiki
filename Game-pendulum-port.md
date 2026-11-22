# PENDULUM PORT

[Home](Home) › [アクション](Genre-Action) › PENDULUM PORT

振り子のロープにつかまって揺れ、手を離して港の足場へ飛び移るアクションゲームです。全6航路です。JR100devの`PENDULUM PORT 2.0.0`（`games/pendulum_port/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。揺れ方（1 tickに1段、0〜15で折り返し）、3段階のロープの長さ、着地点の予測、足場の位置と幅、得点、残りロープ（ライフ）は上流と同じで、上流の1 tickをこの版の1 tickとして移しています。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.2` |
| ジャンル | [アクション](Genre-Action) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/pendulum-port/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `b037dc418c097386efc5998b71b0a23e3b7dc6b522e407a3a5a2e700c57f16ed` |
| Package SHA-256 | `ac7bfdbfdaa1b782eca9d14f2ff2158e6f3ecbca95727073184c1d788f1c61d3` |
| 起動 | `pendulum-port.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-play-border-2026-11-22/pendulum-port-0.1.2.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/pendulum-port/0.1.2/pendulum-port.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=pendulum-port&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 画面

<img src="media/pendulum-port-title.png" alt="PENDULUM PORT: タイトル画面" width="640">

タイトル画面

<img src="media/pendulum-port-play.png" alt="PENDULUM PORT: 自動デモで振り子が揺れる場面" width="640">

自動デモで振り子が揺れる場面

<img src="media/pendulum-port-clear.png" alt="PENDULUM PORT: 6回目の着地で1つ目の航路をクリア" width="640">

6回目の着地で1つ目の航路をクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

## 動画

[1つ目の航路の自動デモ（6回着地してクリア）](media/pendulum-port-goal.webm)（WebM、音付き、8.0秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 振り子は左右に揺れ続けます。`RETURN`で手を離すと、揺れの勢いのまま飛び、下の`V`印の位置に着地します。
- `A`でロープを短く、`D`で長くします（1〜3）。長いほど遠くへ飛びます。
- 足場（黄）に着地すれば1点、中央（緑）なら2点で、次の足場が出ます。6回＋（航路番号−1）回着地すると航路のクリアです。
- 足場を外すと海に落ちてロープを1本失います。3本とも失うと失敗です。
- 後半の航路（4つ目から）では3回に1回、中央だけの狭い足場になります。
- 6つ目の航路をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 1つ目の航路から始める |
| タイトル | `P` | 1つ目の航路の自動デモ（`DEMO`表示） |
| タイトル | `T` | 開発用の自己試験（下記） |
| タイトル | そのほか | 説明 |
| 航路 | `A` / `D` | ロープを短く／長く |
| 航路 | `RETURN` | 手を離して飛ぶ |
| 航路 | `SPACE` | やり直し（確認あり） |
| クリア後 | `RETURN` | 次の航路 |
| 失敗後 | `RETURN` | やり直し確認 |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- `V`印が足場の中央に重なった瞬間に`RETURN`を押します。
- 揺れの向き（上の`>`／`<`）で着地点が変わります。戻り側では印が振り子の手前に出ます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 支点 | 水色 | 滑車 |
| ロープ | 黄 | 鎖 |
| 飛び手 | 白 | 人 |
| 足場 | 黄 | 桟橋 |
| 足場の中央 | 緑（着地で黄の地に光る） | 桟橋と的 |
| 着地の予測 | 赤 | `V` |
| 海 | 青の地に水色 | 波 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ニ短調の3声の舟歌（音源F・D・Cを同時に使用、ループ） |
| ロープの長さ・飛ぶ | 短い音（音源C） |
| 着地 | 上がる4音（音源C） |
| 海に落ちる | 下がる3音（音源C） |
| クリア | 3声のニ長調のファンファーレ |
| 失敗 | 3声の下降 |

### 速さ

上流は6/60秒（0.1秒）に1 tickです。この版は、固定エミュレータで1 tickが約15万cycle（約0.11秒、描画を含む）です。
飛んでいる間と着地の演出の間はtickが止まります。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$5FFF`（専用stackと自己試験の結果を含む）です。

### 開発と自己試験

tickとキーの時間関係はcycleに依存するため、ルールの一致はプログラム内の自己試験で確かめます
（`sdk/selftest.inc`）。タイトルで`T`を押すと、`tests/selftest.py`の19件のfixture（状態を置いて1 tickまたは1操作）と、
6つの航路それぞれの入力スクリプト（tickに同期した操作列）での通し遊びを実行し、結果を`$5000`以降へ書き出します。
`tests/expectations.json`の期待値は`tests/model.py`（上流`rules.py`のPythonモデル）と`tests/selftest_model.py`が計算した値です。
スクリプトはモデル上の探索（予測位置が中央に重なったら離す）で作り、6つの航路すべてをクリアします。
`P`の自動デモは1つ目の航路のスクリプトを通常の速さで再生します。
`src/selftest.inc`は`python3 tests/make_selftest.py pendulum-port`で生成します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始直後の状態、ロープの短縮、3回の着地失敗と原因表示、やり直し、自己試験（19件のfixtureと6航路の通し遊び）、自動デモでの1つ目の航路のクリア、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/pendulum-port/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/pendulum-port/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 10 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `57ea6a25c2a955cbeb6cb005de6ef27ca1ef792b`
- Source snapshot SHA-256: `adcbc5965f9a320c508efda9c91268f09aae23d6c5b139640f7496f75003a323`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/pendulum-port)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
