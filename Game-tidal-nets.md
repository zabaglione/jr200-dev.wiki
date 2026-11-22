# TIDAL NETS

[Home](Home) › [経営・運営](Genre-Management) › TIDAL NETS

潮の流れを読んで網を投げ、9回の投網と12本のロープで漁獲の目標（QUOTA）を目指す漁のゲームです。全3回の漁です。JR100devの`TIDAL NETS 3.0.0`（`games/tidal_nets/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。潮の向きと強さ、浅い群れと深い群れの流され方、網の幅とロープ、目標の数は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [経営・運営](Genre-Management) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/tidal-nets/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `75a46f287d4e132dddf3513fac8b610bef9cb33c370150539f4a0bff9abaabbb` |
| Package SHA-256 | `7c03c7426f32e6881bdc5d0634242a9bb667ac91c85de46ecf1b6b11f00420ec` |
| 起動 | `tidal-nets.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/tidal-nets-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/tidal-nets/0.1.0/tidal-nets.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=tidal-nets&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/tidal-nets-main-f16a800-title.png" alt="TIDAL NETS — タイトル画面。波と2つの群れ" width="640">

タイトル画面。波と2つの群れ

<img src="media/tidal-nets-main-f16a800-help.png" alt="TIDAL NETS — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/tidal-nets-main-f16a800-play.png" alt="TIDAL NETS — 広い網で最初の投網をした後" width="640">

広い網で最初の投網をした後

<img src="media/tidal-nets-main-f16a800-clear.png" alt="TIDAL NETS — 漁獲が目標に届いて1回目のクリア" width="640">

漁獲が目標に届いて1回目のクリア

<img src="media/tidal-nets-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1回目の漁で9回の投網で目標30に届き、3声のジングルが鳴るまで（音付き）](media/tidal-nets-main-f16a800-video.webm)（ダウンロード、音付きWebM、21秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/tidal-nets-title.png" alt="TIDAL NETS: タイトル画面。波と2つの群れ" width="640">

タイトル画面。波と2つの群れ

<img src="media/tidal-nets-play.png" alt="TIDAL NETS: 広い網で最初の投網をした後" width="640">

広い網で最初の投網をした後

<img src="media/tidal-nets-clear.png" alt="TIDAL NETS: 漁獲が目標に届いて1回目のクリア" width="640">

漁獲が目標に届いて1回目のクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1回目の漁で9回の投網で目標30に届き、3声のジングルが鳴るまで（音付き）](media/tidal-nets-goal.webm)（WebM、音付き、21.0秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 網を置く列を選んで投げると、浅い群れ（SHOAL）は潮の分だけ、深い群れ（DEEP）は2倍流されてから網に掛かります。
- 網の下に来た浅い群れは+2、深い群れは+4、両方なら+6です。
- 細い網（FINE NET）は1列でロープ1、広い網（WIDE NET）は隣の2列でロープ2です。
- 漁獲が目標（1回目30、2回目33、3回目36）に達するとクリアです。9回投げ終えるかロープが0になると
  失敗（`THE FISHING TRIP MISSED QUOTA`）です。
- 3回の漁をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D` | 網を置く列を選ぶ（8列で循環） |
| `W` / `S` | 細い網と広い網を切り替える（次の投網でも続く） |
| `RETURN` | 網を投げる |
| `SPACE` | この漁のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

網が沈み、2つの群れが流され、漁獲が引き上げられる演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- TIDEの矢印（`>`は右、`<`は左）と数字（強さ）から、群れが止まる列を先に計算します。
- 2つの群れが隣り合う列に来る投網では、広い網で両方（+6）を狙います。
- ロープは12本です。広い網ばかりだと6回で尽きます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 浅い群れ（SHOAL +2） | 黄 | 魚 |
| 深い群れ（DEEP +4） | 紫 | 魚 |
| 海 | 青の地に水色 | 波 |
| 網 | 白 | 網目。広い網は2列 |
| 潮 | 水色 | `>`／`<`と強さの数字 |
| 漁獲 | 緑 | `CAUGHT +n` |
| ロープ不足 | 赤 | `NOT ENOUGH ROPE` |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ニ長調の3声の舟歌（音源F・D・Cを同時に使用、ループ） |
| 網を投げる・幅を変える | 水音（音源C） |
| 漁獲 | 3音の効果音（音源C） |
| 空振り・ロープ不足 | 低い2音（音源C） |
| クリア | 3声のニ長調アルペジオ |
| 失敗 | 3声の下がるニ短調の音型 |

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
各漁の投網は、目標に届く手順をモデルの探索で求めています。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、網の位置と幅、最初の投網、1回目のクリア、ロープ切れの失敗と再挑戦、全3回のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1回目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/tidal-nets/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/tidal-nets/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 11 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `e19d672e61be92186b2b6acecb5b3234cbd8a220eb67bb779077a92bbe18b4df`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/tidal-nets)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
