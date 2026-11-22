# SIDE CATCH

[Home](Home) › [アクション](Genre-Action) › SIDE CATCH

32×24文字画面の隣り合うtargetを捕まえる、短い自作reaction gameです。最初のroundはplayerの右隣にtargetが出ます。`D` で捕まえ、`R` で再開すると左隣に出るので`A` で捕まえます。`Q` でいつでも終了し、画面・文字RAM・PCGを復元してBASICへ戻ります。playerは緑、targetは黄で表示し、両者は字形でも区別できます。捕獲後の結果行には、そのプレイ中の累計捕獲数を3桁で表示します（000〜255、以後000に戻ります）。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.3` |
| ジャンル | [アクション](Genre-Action) |
| ライセンス | [BSD-3-Clause](https://github.com/zabaglione/jr200-dev/blob/main/LICENSE) |
| CJR SHA-256 | `afb7532fb0add608acc147e1c8c96600357e455fe9ae183a61484493f691816b` |
| Package SHA-256 | `37e8f21714585990f730f1a53ddbef9717fcd47cf2bfe783165aa5bce13945ce` |
| 起動 | `side-catch.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/side-catch-0.1.3/side-catch-0.1.3.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/side-catch/0.1.3/side-catch.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=side-catch&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/side-catch-main-f16a800-title.png" alt="SIDE CATCH — 所有ROM/FONTでMLOAD/USRした最初のラウンド。文字はゲーム内の自作字形" width="640">

所有ROM/FONTでMLOAD/USRした最初のラウンド。文字はゲーム内の自作字形

<img src="media/side-catch-main-f16a800-play.png" alt="SIDE CATCH — 右のtargetを捕獲し、Rで左targetのラウンドに進んだ場面" width="640">

右のtargetを捕獲し、Rで左targetのラウンドに進んだ場面

<img src="media/side-catch-main-f16a800-goal.png" alt="SIDE CATCH — Dで最初の右targetを捕獲し、累計001を表示した場面" width="640">

Dで最初の右targetを捕獲し、累計001を表示した場面

<img src="media/side-catch-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[通常MLOAD/USR後の最初の捕獲と累計表示（実ゲームPCM付き、起動中のBASIC画面と音は除外）](media/side-catch-main-f16a800-video.webm)（ダウンロード、音付きWebM、0.9秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/side-catch-title.png" alt="SIDE CATCH: 所有ROM/FONTでMLOAD/USRした最初のラウンド。文字はゲーム内の自作字形" width="640">

所有ROM/FONTでMLOAD/USRした最初のラウンド。文字はゲーム内の自作字形

<img src="media/side-catch-play.png" alt="SIDE CATCH: 右のtargetを捕獲し、Rで左targetのラウンドに進んだ場面" width="640">

右のtargetを捕獲し、Rで左targetのラウンドに進んだ場面

<img src="media/side-catch-goal.png" alt="SIDE CATCH: Dで最初の右targetを捕獲し、累計001を表示した場面" width="640">

Dで最初の右targetを捕獲し、累計001を表示した場面

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

### 動画

[通常MLOAD/USR後の最初の捕獲と累計表示（実ゲームPCM付き、起動中のBASIC画面と音は除外）](media/side-catch-goal.webm)（WebM、音付き、0.9秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 操作

| key | 動作 |
| --- | --- |
| `D` | 1回目の右targetを捕まえる |
| `A` | 再開後の左targetを捕まえる |
| `R` | 捕獲後に次のroundを開始する |
| `Q` | ゲームを終了してBASICへ戻る |

同じkeyを連打する方式ではなく、roundごとに必要なkeyを切り替えます。direct key latchはreleaseで
自動的に0へ戻る契約ではないため、この作品は異なる操作eventの遷移を処理します。

### Build and run

```sh
export JRASM=/absolute/path/to/jrasm
export RUNNER_BUNDLE=/absolute/path/to/emulator/bundle
make build
make run
python3 ../../tools/emulator_runner.py run \
  --project . --bundle "$RUNNER_BUNDLE" --profile synthetic-screenshot
python3 ../../tools/emulator_runner.py run \
  --project . --bundle "$RUNNER_BUNDLE" --profile local-rom-basic-return \
  --rom /absolute/local/path/to/JR200.rom \
  --font /absolute/local/path/to/FONT.bin
python3 ../../tools/emulator_runner.py run \
  --project . --bundle "$RUNNER_BUNDLE" --profile local-rom-title \
  --rom /absolute/local/path/to/JR200.rom \
  --font /absolute/local/path/to/FONT.bin \
  --screenshot media/title.png --self-font ../../sdk/font_data.inc
make package
```

CJRを通常 `MLOAD` した場合は、BASICから `A=USR($1000)` で開始します。
固定runnerのdefault profileはROMなし直接注入です。`local-rom-basic-return` は利用者が権利を確認した
ローカルROM／FONTを明示し、通常MLOAD、2 round、Q終了、BASIC復帰後のprobeまで確認します。
`synthetic-screenshot` は合成回帰専用です。Wiki媒体は`local-rom-title`／`goal`／`play`で
所有ROM/FONTの通常MLOAD/USRから撮影し、自作字形を照合します。動画は起動中のBASICを
除外した実ゲーム画面・PCMです。撮影済みの同名fileは上書きしないため、上記の撮影commandは
出力先がない場合の例です。候補packageには全合成・所有ROM/FONT profileの合格reportが必要です。
対象は`--profile synthetic-count`、`--profile synthetic-count-tens`、
`--profile synthetic-sound`、`--profile local-rom-goal`、
`--profile local-rom-play`も含みます。`synthetic-count`と`synthetic-count-tens`は
累計の2回目と10回目の表示を実CJRで検査します。`synthetic-sound`は音声の回帰試験であり、
所有ROM/FONTでの合否判定は`local-rom-*`を基準にします。
ROM／FONTは本リポジトリやpackageへコピーしません。

自作PCG patternは `src/glyphs.inc`、自作文字は共通SDKの`font_data.inc`にあり、外部素材はありません。
固定エミュレータでの表示・入力・
PCMとローカルROMでのBASIC復帰は確認対象ですが、物理JR-200、実カセット、実機音声は未確認です。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 5 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `f548b0d92dedd4cdcbb3bc78cd05702baf37718f`
- Source snapshot SHA-256: `77b53a36eefa05721b8283fb90099b294d64ec6a2158ad40cec82616cddd654e`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/side-catch)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
