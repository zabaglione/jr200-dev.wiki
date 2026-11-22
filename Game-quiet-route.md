# QUIET ROUTE

[Home](Home) › [探索](Genre-Exploration) › QUIET ROUTE

JR100devの同名ステルスゲームをJR-200用に再実装した第2弾の候補作品です。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [探索](Genre-Exploration) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `f8f89697a5ed0e255c4ff3f392b216853ec82d2306deb48287f90446229bf574` |
| Package SHA-256 | `bbe29dc05f58c03ffb011a46439159e2d7188c3ab3db7c6ef4d974fe803a0aae` |
| 起動 | `quiet-route.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/quiet-route-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/quiet-route/0.1.0/quiet-route.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=quiet-route&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/quiet-route-main-f16a800-title.png" alt="QUIET ROUTE — 所有ROM/FONTで通常MLOAD/USR後のタイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後のタイトル画面（画面全体・無加工）

<img src="media/quiet-route-main-f16a800-help.png" alt="QUIET ROUTE — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/quiet-route-main-f16a800-play.png" alt="QUIET ROUTE — 所有ROM/FONTで通常MLOAD/USR後、1経路目の開始画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、1経路目の開始画面（画面全体・無加工）

<img src="media/quiet-route-main-f16a800-clear.png" alt="QUIET ROUTE — 所有ROM/FONTで通常MLOAD/USR後、1経路目の機密取得と脱出（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、1経路目の機密取得と脱出（画面全体・無加工）

<img src="media/quiet-route-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[所有ROM/FONTで通常MLOAD/USR後、機密取得と1経路目の脱出までを音付きで記録（画面全体・無加工）](media/quiet-route-main-f16a800-video.webm)（ダウンロード、音付きWebM、15.2秒、4倍速）

動画の撮影方法はローカル実ROMで通常カセット起動です。操作図解には合成ROMによる撮影を含みます。

## 配布版の画面・動画

### 画面

<img src="media/quiet-route-title.png" alt="QUIET ROUTE: 所有ROM/FONTで通常MLOAD/USR後のタイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後のタイトル画面（画面全体・無加工）

<img src="media/quiet-route-play.png" alt="QUIET ROUTE: 所有ROM/FONTで通常MLOAD/USR後、1経路目の開始画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、1経路目の開始画面（画面全体・無加工）

<img src="media/quiet-route-clear.png" alt="QUIET ROUTE: 所有ROM/FONTで通常MLOAD/USR後、1経路目の機密取得と脱出（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、1経路目の機密取得と脱出（画面全体・無加工）

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

### 動画

[所有ROM/FONTで通常MLOAD/USR後、機密取得と1経路目の脱出までを音付きで記録（画面全体・無加工）](media/quiet-route-goal.webm)（WebM、音付き、15.2秒、4.0倍速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

全6経路で機密`F!`を拾い、門`EX`から脱出します。任意の補給箱`B+`は追加情報と
電池6を与えます（上限50）。毎歩のあと警備員`GG`が反応します。通常歩行は電池1で
距離5未満、静音歩行は電池2で距離2未満の足音が聞こえます。警備員に捕まるか、
移動時に電池が必要量以下なら失敗です。失敗後は同じ経路の再挑戦確認ができます。

### 操作

- `W/A/S/D`: 上・左・下・右へ1マス移動。
- `RETURN`: 通常／静音歩行を切り替え。タイトルから開始し、クリア後は次の経路へ進みます。
- `SPACE`: その経路のやり直し確認。初期選択はNO。`A/D`で選んで`RETURN`で確定。
- `CTRL+C`: BASICへ戻ります。エミュレータのEscはBREAK/NMIと衝突するため案内しません。

壁`##`、空き道`. `、主人公`PP`、警備員`GG`、機密`F!`、補給箱`B+`、門`EX`を
文字と属性色の両方で区別します。画面に電池・歩行状態・機密・情報を表示します。
移動、取得、成功、失敗には音を付けています。

### 起動

所有ROM/FONTをエミュレータへ選択し、CJRをセットしてBASICで`MLOAD`、続いて
`A=USR($1000)`を入力します。ROM/FONTファイルは本作品に含まれません。

```sh
JRASM=/absolute/path/to/jrasm make -C games/quiet-route build
RUNNER_BUNDLE=/absolute/path/to/fixed/runner make -C games/quiet-route run
```

### 紹介画像と音付き動画

![タイトル画面](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/media/title.png)
![最初の経路](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/media/play.png)
![1経路目の脱出](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/media/clear.png)

[1経路目の脱出までの音付き動画](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/media/goal.webm)は、所有ROM/FONTを用いた通常
MLOAD/USR後の画面全体を無加工で記録しました。メーカーFONTの字形が映る場合も
削除していません。媒体と実行reportの対応は[media/gallery.json](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/media/gallery.json)です。

### 検証の範囲

固定jrasmでCJRを生成し、固定WASM runnerで合成起動と所有ROM/FONTによる通常
MLOAD/USRを分けて実施しました。全6経路のクリア、補給、電池切れ、発見失敗の
RAM状態を独立ルールモデルと照合しました。合成profileではやり直しのNO/YES、
CTRL+C後の画面・属性・FONT・PCG・stack guardも照合しました。所有ROM/FONTを
使ったローカルブラウザでは通常MLOAD/USR、移動、BASIC復帰、画面復元と外部要求0件を
確認。物理JR-200は未確認です。

### ライセンス

仕様の固定元は`jr100dev@9a3921c4371d84c55fc468879dbed2f00fe42960`の
`games/quiet_route/rules.py` 2.0.0です。JR-100のPRGやI/Oは流用していません。
SHA-256は[UPSTREAM.md](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/UPSTREAM.md)、移植固有コードのMIT全文は[LICENSE](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/LICENSE)、
共通SDKのBSD-3-Clause表示は[THIRD_PARTY_NOTICES.md](https://github.com/zabaglione/jr200-dev/blob/main/games/quiet-route/THIRD_PARTY_NOTICES.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `116343efd82a9dbc34e035ebe9b8f049196596893e78748fe3066be3b72d3452`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/quiet-route)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
