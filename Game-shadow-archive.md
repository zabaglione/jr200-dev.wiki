# SHADOW ARCHIVE

[Home](Home) › [探索](Genre-Exploration) › SHADOW ARCHIVE

6人の容疑者から、帽子・眼鏡・ネクタイの調書を読んで犯人を1人だけ見つける推理ゲームです。全12件です。JR100devの`SHADOW ARCHIVE 2.1.0`（`games/shadow_archive/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。12件の容疑者と犯人、調書と告発の規則は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [探索](Genre-Exploration) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/shadow-archive/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `3539c47ee6caf0ebe87b38ba63dbd78cc23a3f2f0547c8bf8deaf3979ed8689c` |
| Package SHA-256 | `a7431860ed8be42ae3889a94ccc549aada55781fd25864767d598fb6a5fbac56` |
| 起動 | `shadow-archive.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/shadow-archive-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/shadow-archive/0.1.0/shadow-archive.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=shadow-archive&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/shadow-archive-main-f16a800-title.png" alt="SHADOW ARCHIVE — タイトル画面。帽子・眼鏡・ネクタイの組み合わせの6つの顔" width="640">

タイトル画面。帽子・眼鏡・ネクタイの組み合わせの6つの顔

<img src="media/shadow-archive-main-f16a800-help.png" alt="SHADOW ARCHIVE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/shadow-archive-main-f16a800-play.png" alt="SHADOW ARCHIVE — 調書を2冊開き、食い違う容疑者が赤くなった場面" width="640">

調書を2冊開き、食い違う容疑者が赤くなった場面

<img src="media/shadow-archive-main-f16a800-clear.png" alt="SHADOW ARCHIVE — 犯人を告発してGOLD DETECTIVEで解決" width="640">

犯人を告発してGOLD DETECTIVEで解決

<img src="media/shadow-archive-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[1件目で調書を2冊開き、犯人を告発してGOLDで解決し、3声のジングルが鳴るまで（音付き）](media/shadow-archive-main-f16a800-video.webm)（ダウンロード、音付きWebM、3.1秒、等速）

撮影方法はローカル実ROMで通常カセット起動です。

## 配布版の画面・動画

### 画面

<img src="media/shadow-archive-title.png" alt="SHADOW ARCHIVE: タイトル画面。帽子・眼鏡・ネクタイの組み合わせの6つの顔" width="640">

タイトル画面。帽子・眼鏡・ネクタイの組み合わせの6つの顔

<img src="media/shadow-archive-play.png" alt="SHADOW ARCHIVE: 調書を2冊開き、食い違う容疑者が赤くなった場面" width="640">

調書を2冊開き、食い違う容疑者が赤くなった場面

<img src="media/shadow-archive-clear.png" alt="SHADOW ARCHIVE: 犯人を告発してGOLD DETECTIVEで解決" width="640">

犯人を告発してGOLD DETECTIVEで解決

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[1件目で調書を2冊開き、犯人を告発してGOLDで解決し、3声のジングルが鳴るまで（音付き）](media/shadow-archive-goal.webm)（WebM、音付き、3.1秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 調書は3冊（1 帽子、2 眼鏡、3 ネクタイ）で、開くと犯人がその特徴を持つか（YES/NO）が分かります。
- 開いた調書と食い違う容疑者は赤くなり、`X`が付きます。
- 犯人を告発するとクリア、別の人を告発すると失敗（`THE SUSPECT DOES NOT FIT`）です。
- 調書2冊以内で解くと`GOLD DETECTIVE`、3冊なら`CASE CLOSED`と表示します。
- 12件をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `W` / `S` | 調書を開くモードと告発のモードを切り替える |
| `A` / `D` | 調書または容疑者を選ぶ（循環）。2つのモードの選択位置は別々に残る |
| `RETURN` | 調書を開く、または選んだ容疑者を告発する |
| `SPACE` | この件のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- どの件も、調書2冊で犯人が1人に絞れます（GOLD）。
- 容疑者の下の3文字は、帽子・眼鏡・ネクタイの順にY（あり）とN（なし）です。
  残る容疑者を最も分ける調書から開きます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 容疑者 | 白 | 顔の絵。帽子・眼鏡・ネクタイが絵にも描かれる |
| 食い違う容疑者 | 赤 | 名前の横に`X` |
| 特徴あり／なし | 緑のY／赤のN | 顔の下の3文字 |
| 調書の答え | 緑のYES／赤のNO | 右の調書の欄 |
| 選択 | 黄 | `>` |
| 告発した相手 | 赤 | 顔の右に`!` |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ロ短調の3声の曲（音源F・D・Cを同時に使用、ループ） |
| 調書をめくる・告発 | 短いクリック（音源C） |
| 調書を読み終える | 2音の効果音（音源C） |
| 解決 | 3声のロ長調アルペジオ |
| 誤認 | 3声の下がるロ短調の音型 |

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
失敗の表示は、画面の状態行に収まるように上流より短くしています。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、選択、調書（同じ調書の再度の選択を含む）、1件目の解決とGOLD表示、誤認と再挑戦、全12件の解決、やり直し確認、BASIC復帰を確認。タイトル曲と1件目の解決のジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。容疑者と犯人のデータは上流の
`game.json`の値です。CJRに組み込むjr200-dev SDKはBSD-3-Clauseで、
[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/shadow-archive/THIRD_PARTY_NOTICES.md)に記載します。上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/shadow-archive/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 11 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `211a94c153b3b1588bd6c0a89457e83c6775fed2f631479646934b7e2ab3dcc6`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/shadow-archive)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
