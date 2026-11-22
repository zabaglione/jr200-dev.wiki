# SEED MERGE

[Home](Home) › [パズル](Genre-Puzzle) › SEED MERGE

JR100devの同名パズルをJR-200用に再実装した第2弾の候補作品です。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [パズル](Genre-Puzzle) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `79497def55904a480333db39554a8f7147472f3ae72751e67ff08f6ccdaede44` |
| Package SHA-256 | `004dd6f2402e97c239f2663c36ea1a1f6e47524e1a03d0c82b87922dc326fb79` |
| 起動 | `seed-merge.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/seed-merge-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/seed-merge/0.1.0/seed-merge.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=seed-merge&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/seed-merge-main-f16a800-title.png" alt="SEED MERGE — 所有ROM/FONTで通常MLOAD/USR後のタイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後のタイトル画面（画面全体・無加工）

<img src="media/seed-merge-main-f16a800-help.png" alt="SEED MERGE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/seed-merge-main-f16a800-play.png" alt="SEED MERGE — 所有ROM/FONTで通常MLOAD/USR後、4×4盤面の2個の種から開始（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、4×4盤面の2個の種から開始（画面全体・無加工）

<img src="media/seed-merge-main-f16a800-clear.png" alt="SEED MERGE — 所有ROM/FONTで通常MLOAD/USR後、35手で64に到達した盤面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、35手で64に到達した盤面（画面全体・無加工）

<img src="media/seed-merge-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[所有ROM/FONTで通常MLOAD/USR後、35手で64に到達するまでを音付きで記録（画面全体・無加工）](media/seed-merge-main-f16a800-video.webm)（ダウンロード、音付きWebM、28.3秒、4倍速）

動画の撮影方法はローカル実ROMで通常カセット起動です。操作図解には合成ROMによる撮影を含みます。

## 配布版の画面・動画

### 画面

<img src="media/seed-merge-title.png" alt="SEED MERGE: 所有ROM/FONTで通常MLOAD/USR後のタイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後のタイトル画面（画面全体・無加工）

<img src="media/seed-merge-play.png" alt="SEED MERGE: 所有ROM/FONTで通常MLOAD/USR後、4×4盤面の2個の種から開始（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、4×4盤面の2個の種から開始（画面全体・無加工）

<img src="media/seed-merge-clear.png" alt="SEED MERGE: 所有ROM/FONTで通常MLOAD/USR後、35手で64に到達した盤面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、35手で64に到達した盤面（画面全体・無加工）

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

### 動画

[所有ROM/FONTで通常MLOAD/USR後、35手で64に到達するまでを音付きで記録（画面全体・無加工）](media/seed-merge-goal.webm)（WebM、音付き、28.3秒、4.0倍速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

4×4盤面の種を滑らせ、同じ数字を合わせて64を作ります。盤面が動いた手だけ新しい2が出現します。
1手で合成された種は、同じ手でもう一度合成されません。空きと合成可能な隣接組が
なくなると失敗です。

### 操作

- `W/A/S/D`: 上・左・下・右へ盤面を滑らせる（方向はW=上、S=下、A=左、D=右）。
- `RETURN`: タイトルから開始、結果画面を次へ進める。
- `SPACE`: その局のやり直し確認。初期選択はNO。`A/D`で選んで`RETURN`で確定。
- `CTRL+C`: BASICへ戻る。エミュレータのEscはBREAK/NMIと衝突するため案内しません。

表示には各セルの数字と属性色、最大値と手数を使います。数字は色だけに依存しません。
操作時の移動・合成・出現に効果音を付けました。元の種の出現式
`seed = (seed * 5 + 1) & 255`と、そこからの空きセル探索順を維持しています。

### 起動

所有ROM/FONTをエミュレータへ選択し、CJRをセットしてBASICで`MLOAD`、続いて
`A=USR($1000)`を入力します。ROM/FONTファイルは本作品には含まれません。

```sh
JRASM=/absolute/path/to/jrasm make -C games/seed-merge build
RUNNER_BUNDLE=/absolute/path/to/fixed/runner make -C games/seed-merge run
```

### 紹介画像と音付き動画

![タイトル画面](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/media/title.png)
![最初の2個の種](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/media/play.png)
![64到達](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/media/clear.png)

[64到達までの音付き動画](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/media/goal.webm)は、所有ROM/FONTを用いた通常MLOAD/USR後の
画面全体を無加工で記録したものです。メーカーFONTの字形が映る場合も画像から削除しません。
媒体の固定hashと実行reportの対応は[media/gallery.json](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/media/gallery.json)を参照してください。

### 検証の範囲

固定jrasmでCJRを生成し、固定WASM runnerで合成起動と所有ROM/FONTによる通常
MLOAD/USRを分けて実施しました。4方向の1列625通りずつを独立規則モデルと比較し、
35手の64到達、24手の手詰まり、やり直しのNO/YES、CTRL+C後の画面・属性・フォント・
PCG復元を試験しています。PCMの非ゼロ出力も固定runnerで確認しています。
物理JR-200は未確認です。
合成実行やCJR生成を実機の証拠とはしません。

### ライセンス

仕様の固定元は`jr100dev@9a3921c4371d84c55fc468879dbed2f00fe42960`の
`games/seed_merge/rules.py` 1.5.1です。JR-100のプログラムやI/Oは流用していません。
SHA-256は[UPSTREAM.md](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/UPSTREAM.md)、移植固有コードの全文ライセンスは[LICENSE](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/LICENSE)、
共通SDKのBSD-3-Clause表示は[THIRD_PARTY_NOTICES.md](https://github.com/zabaglione/jr200-dev/blob/main/games/seed-merge/THIRD_PARTY_NOTICES.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 10 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `700a268ecbe6bd9132fc6cbf22d698a8748d53f4f8351503b33d95afece52760`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/seed-merge)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
