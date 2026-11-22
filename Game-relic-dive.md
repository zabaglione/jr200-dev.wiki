# RELIC DIVE

[Home](Home) › [探索](Genre-Exploration) › RELIC DIVE

自動生成される迷宮を1ターンずつ降り、最下層の遺物を持ち帰るターン制ローグライクです。JR100devの`RELIC DIVE 1.6.1`（JR-100標準16 KB版）を、ゲーム規則・乱数・迷宮生成・敵・品物を変えずにJR-200へ移植しました。JR-200の属性RAMで、壁・床・階段・品物・主人公・敵を8色で色分けします。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.1` |
| ジャンル | [探索](Genre-Exploration) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/relic-dive/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `16261dd1350a6b3b8b4ec76f4253039daa56f29bbe90f4ebe93b80449364c399` |
| Package SHA-256 | `45c04f06b116ca9866a4513a249521a6d05d14fbe0442beb30a44e9bdcf43c6f` |
| 起動 | `relic-dive.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/games-2026-09-25/relic-dive-0.1.1.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/relic-dive/0.1.1/relic-dive.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=relic-dive&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/relic-dive-main-f16a800-title.png" alt="RELIC DIVE — 所有ROM/FONTでMLOAD/USRしたタイトルと難易度選択。文字はゲーム内の自作字形" width="640">

所有ROM/FONTでMLOAD/USRしたタイトルと難易度選択。文字はゲーム内の自作字形

<img src="media/relic-dive-main-f16a800-help.png" alt="RELIC DIVE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/relic-dive-main-f16a800-play.png" alt="RELIC DIVE — 1階開始直後。緑の主人公と紫の敵を形と色で識別できる" width="640">

1階開始直後。緑の主人公と紫の敵を形と色で識別できる

<img src="media/relic-dive-main-f16a800-combat.png" alt="RELIC DIVE — 序盤に最初の敵を倒した直後。全階クリアの画面ではない" width="640">

序盤に最初の敵を倒した直後。全階クリアの画面ではない

<img src="media/relic-dive-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[通常MLOAD/USR後の序盤の移動と最初の戦闘（実ゲームPCM付き、全階クリアではない）](media/relic-dive-main-f16a800-video.webm)（ダウンロード、音付きWebM、27.5秒、等速）

動画の撮影方法はローカル実ROMで通常カセット起動です。操作図解には合成ROMによる撮影を含みます。

## 配布版の画面・動画

### 画面

<img src="media/relic-dive-title.png" alt="RELIC DIVE: 所有ROM/FONTでMLOAD/USRしたタイトルと難易度選択。文字はゲーム内の自作字形" width="640">

所有ROM/FONTでMLOAD/USRしたタイトルと難易度選択。文字はゲーム内の自作字形

<img src="media/relic-dive-play.png" alt="RELIC DIVE: 1階開始直後。緑の主人公と紫の敵を形と色で識別できる" width="640">

1階開始直後。緑の主人公と紫の敵を形と色で識別できる

<img src="media/relic-dive-combat.png" alt="RELIC DIVE: 序盤に最初の敵を倒した直後。全階クリアの画面ではない" width="640">

序盤に最初の敵を倒した直後。全階クリアの画面ではない

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

### 動画

[通常MLOAD/USR後の序盤の移動と最初の戦闘（実ゲームPCM付き、全階クリアではない）](media/relic-dive-goal.webm)（WebM、音付き、15.6秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 階段から次の階へ降り、最下層に置かれた遺物を拾うとクリアです。
- HPが0になると冒険は失敗です。食料が0になると2ターンごとにHPを失います。
- 難易度（EASY 5階、NORMAL 10階、HARD 20階）をタイトルで選びます。
- 考えている間やメニュー操作中は時間が進みません。

敵15種・品物の効果・難易度ごとの数値は上流と同じです。一覧は上流の説明
（[RELIC DIVE for JR-100](https://github.com/zabaglione/jr100dev/blob/9a3921c4371d84c55fc468879dbed2f00fe42960/games/relic_dive/README.md)）
を参照してください。JR-100版のプレイURL、PRG、パッド操作はこの版には当てはまりません。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `X` / `A` / `D` | 上／下／左／右へ移動。敵の方向へ移動すると攻撃 |
| `Q` / `E` / `Z` / `C` | 斜め4方向へ移動 |
| `S` | その場で1ターン待つ |
| `RETURN` | メニューを開く、決定 |
| `SPACE` | 戻る |
| `ESC` または `CTRL+C` | ゲームを終了してBASICへ戻る |

JR-200の移植版はキーボードだけで操作します。ジョイスティックは、JR-100版とJR-200で配線の
契約が異なるため未対応です。

### 最初の目標と序盤のコツ

- 最初の目標は、1階を探索して下り階段を見つけ、メニューの`DESCEND`で2階へ進むことです。
- 敵とは通路で1体ずつ戦います。HPが減ったら`S`で待つより、先に安全な場所へ下がります。
- 食料は拾っただけでは食べません。持ち物（`INVENTORY`）から使います。

### 画面

上2行が階層・HP・食料・レベル・攻撃力・防御力・金、下2行がメッセージと操作案内です。
64×32マスの迷宮を32×20マスの範囲でスクロール表示します。壁は水色、主人公は緑、敵は赤系など、
上流の絵柄（PCG）に属性色を加えました。色だけに頼らず、絵柄でも見分けられます。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了時はcaller stack、割り込み状態、Key-On mask、PCG bank 1、画面コード・属性・フォントRAMを起動前に戻します。

### 開発

```sh
JRASM=/absolute/path/to/jrasm make build
RUNNER_BUNDLE=/absolute/path/to/emulator/bundle make run
```

利用権のあるROM／FONTでの通常`MLOAD`・起動・スクロール確認は`local-rom-scroll`、
終了後のBASIC復帰と再呼び出しは`local-rom-basic-return`で行います。後者の診断用
`A=USR($4A63)`はゲームの起動命令ではありません。
`local-rom-screen-restore`はBASICの`POKE`で画面の上・中・下に既知の文字を置き、
ESC終了の最終`RTS`直前に3領域の退避値と復元値が一致することを確認します。
ROMとFONTはリポジトリへ追加しません。

```sh
python3 ../../tools/emulator_runner.py run --project . \
  --bundle /absolute/path/to/emulator/bundle --profile local-rom-scroll \
  --rom /absolute/local/path/to/JR200.rom --font /absolute/local/path/to/FONT.bin
```

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、1階の移動と待機、メニュー操作、SUSPEND／再開、戦闘、縦横スクロールと画面コード・属性、階段到達・2階への遷移、敗北・再挑戦、音（channel C）、ESCでの復帰と資源の復元を状態値で確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR` | Macのローカル資産でタイトル・開始・最初の敵1体の討伐を撮影。横スクロール操作、ESC終了後のBASICからの再呼び出し、画面上・中・下の非ゼロ文字、PCG・属性・フォントRAM・Key-On mask復元を確認。ROM/FONTは保存・配布しない |
| 物理JR-200 | 未実施 |

ROMなし合成実行は補助的な回帰テストです。公開ギャラリーは通常`MLOAD`/`USR`の
ROM/FONTありで撮影し、ゲーム内の自作字形だけを使ったことを検査しています。

### ライセンス

移植固有のソースはMIT License（`LICENSE`）です。CJRへ組み込む共通SDKはBSD-3-Clauseで、
[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/relic-dive/THIRD_PARTY_NOTICES.md)に記載します。上流revision、ファイルhash、
変換内容は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/relic-dive/UPSTREAM.md)に記録します。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 13 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `25c50409af8e8f4909c9dbb9bb64cdb71bb3c4ae`
- Source snapshot SHA-256: `b08720a9119587cde8a63848031d9d78ee1e613b15ab36dfb3f4baea66c1293b`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/relic-dive)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
