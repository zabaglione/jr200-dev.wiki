# GATE RUNNER

[Home](Home) › [アクション](Genre-Action) › GATE RUNNER

奥から迫る門（壁・穴・低い梁）を左右の移動とジャンプでかわし、結晶を拾いながら走り抜けるアクションゲームです。全6コースです。JR100devの`GATE RUNNER 3.0.0`（`games/gate_runner/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。門の種類と位置・結晶の表（上流`game.json`の`dataTables`）、偶数コースの左右反転、1歩移動と押し続けの走り、ジャンプの高さの変化、当たり判定、3回の被弾、金・銀・銅の結果は上流と同じで、上流の1 tickをこの版の1 tickとして移しています。道路の遠近の描き方はこの版独自です（上流の`widths`／`floors`表を使います）。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [アクション](Genre-Action) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/gate-runner/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `6a909e8b42ed3f151afa6ab809a582fe3247209947d814e6d418a3d75a94cbf8` |
| Package SHA-256 | `c349aa958aabf8d1f21b4d49273fcf3d36324269c13b2be535fe72d90cd26f91` |
| 起動 | `gate-runner.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/gate-runner-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/gate-runner/0.1.0/gate-runner.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=gate-runner&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/gate-runner-main-f16a800-title.png" alt="GATE RUNNER — タイトル画面" width="640">

タイトル画面

<img src="media/gate-runner-main-f16a800-help.png" alt="GATE RUNNER — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/gate-runner-main-f16a800-play.png" alt="GATE RUNNER — 自動デモで門へ走る場面" width="640">

自動デモで門へ走る場面

<img src="media/gate-runner-main-f16a800-clear.png" alt="GATE RUNNER — 9つの門を越えて金の走りで1つ目のコースをクリア" width="640">

9つの門を越えて金の走りで1つ目のコースをクリア

<img src="media/gate-runner-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1つ目のコースの自動デモ（9つの門を越え、結晶をすべて取る）](media/gate-runner-main-f16a800-video.webm)（ダウンロード、音付きWebM、19.1秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/gate-runner-title.png" alt="GATE RUNNER: タイトル画面" width="640">

タイトル画面

<img src="media/gate-runner-play.png" alt="GATE RUNNER: 自動デモで門へ走る場面" width="640">

自動デモで門へ走る場面

<img src="media/gate-runner-clear.png" alt="GATE RUNNER: 9つの門を越えて金の走りで1つ目のコースをクリア" width="640">

9つの門を越えて金の走りで1つ目のコースをクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1つ目のコースの自動デモ（9つの門を越え、結晶をすべて取る）](media/gate-runner-goal.webm)（WebM、音付き、19.1秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 門は道路の奥から近づき、20 tickに1つ走者の位置に来ます。そのとき走者の位置と高さで判定します。
- `A` / `D`を押すと1歩、押し続けると毎tick 1歩ずつ走ります（列2〜28）。`W`または`RETURN`でジャンプします（着地するまで次は跳べません）。
- 壁（赤）はよけます。穴（青）は跳び越えます（道幅いっぱいの穴もあります）。低い梁（紫）は地面にいればくぐれ、跳ぶと当たります。
- 当たると船体（HULL）の`*`を1つ失い、3つ失うと失敗です。
- 結晶（水色）は門の危ない側や空中にあります。1列以内で、地上か空中かが合えば取れます。
- コース1は9門、以降は12門を越えるとクリアです。取り逃しが2つ以下なら`GOLD RUN`、半分以上なら`SILVER RUN`、それ以外は`BRONZE RUN`です。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 1つ目のコースから始める |
| タイトル | `P` | 1つ目のコースの自動デモ（`DEMO`表示） |
| タイトル | `T` | 開発用の自己試験（下記） |
| タイトル | そのほか | 説明 |
| コース | `A` / `D` | 1歩（押し続けで走る） |
| コース | `W` / `RETURN` | ジャンプ |
| コース | `SPACE` | やり直し（確認あり） |
| クリア後 | `RETURN` | 次のコース |
| 失敗後 | `RETURN` | やり直し確認 |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

押し続けの判定はキーボードMCUの走査（BRICK PULSEと同じ`sdk/keyscan.inc`）で読みます。キーを離すと次のtickで止まります。

### 最初の目標と序盤のコツ

- 門が画面の下に来る少し前に位置を決めます。ジャンプは門の2〜5 tick前に押すと、門の位置で空中にいます。
- 奥にある次の門を見て、先に動いておきます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 道路の縁 | 白 | 斜めの線 |
| 路面の流れ | 水色 | 点線 |
| 壁 | 赤 | レンガ |
| 穴 | 青の地 | 暗い穴 |
| 低い梁 | 紫 | 横木 |
| 結晶 | 水色 | ひし形 |
| 走者 | 白（被弾で黄の地に赤、結晶で緑の地に水色） | 走る人、跳ぶ人 |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ニ音ミクソリディアの3声の疾走曲（音源F・D・Cを同時に使用、ループ） |
| ジャンプ | 上がる3音（音源C） |
| 門を通過 | 短い音（音源C） |
| 結晶 | 上がる3音（音源C） |
| 被弾 | 崩れる3音（音源C） |
| クリア | 3声のニ長調の上昇 |
| 失敗 | 3声の下降 |

### 速さ

上流は6/60秒（0.1秒）に1 tickです。この版は、固定エミュレータで1 tickが約17万cycle（約0.125秒、描画とキー走査を含む）です。
被弾と結晶の演出の間はtickが止まります。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$5FFF`（専用stackと自己試験の結果を含む）です。
ROMなしの固定エミュレータでは、キー走査の初期化（MCUのフォント転送の読み捨て）に約130万cycleかかるため、試験の操作はその後に始めます。

### 開発と自己試験

tickとキーの時間関係はcycleに依存するため、ルールの一致はプログラム内の自己試験で確かめます
（`sdk/selftest.inc`）。タイトルで`T`を押すと、`tests/selftest.py`の26件のfixture（状態を置いて1 tickまたは1操作）と、
6コースそれぞれの入力スクリプト（tickに同期した操作列。押し続けの向きも含む）での通し遊びを実行し、結果を`$5000`以降へ書き出します。
`tests/expectations.json`の期待値は`tests/model.py`（上流`rules.py`のPythonモデル）と`tests/selftest_model.py`が計算した値です。
スクリプトはモデル上で門ごとの深さ優先探索で作り、6コースすべてを被弾なし・結晶をすべて取ってクリアします。
`P`の自動デモは1つ目のコースのスクリプトを通常の速さで再生します。
`src/selftest.inc`は`python3 tests/make_selftest.py gate-runner`で生成します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始直後の状態、`D`押し続けでの右端までの走り、無操作での穴への落下と原因表示、やり直し、自己試験（26件のfixtureと6コースの通し遊び）、自動デモでの1つ目のコースのクリア（金）、BASIC復帰を確認。タイトル曲とクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施（キーボードMCUの走査手順は固定エミュレータの実装に基づく） |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/gate-runner/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/gate-runner/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 10 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `41236202563d2e410837dd013ab20fdf39d28da861f62e2f658b0a928ecb7ec8`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/gate-runner)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
