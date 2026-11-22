# HEARTH ZERO

[Home](Home) › [経営・運営](Genre-Management) › HEARTH ZERO

最後の炉を守り、薪・食料・暖かさをやりくりして寒波の12夜を生き延びる経営・サバイバルゲームです。寒波は3種類あり、それぞれ12日間です。JR100devの`HEARTH ZERO 2.1.0`（`games/hearth_zero/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。資源の増減・上限、断熱、天候表、1日の処理順、2種類の敗北は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.1` |
| ジャンル | [経営・運営](Genre-Management) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/hearth-zero/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `748726ea4d4d63b4bb20cb72025661814bad3f29373ca0112604ca64b7eb2ab7` |
| Package SHA-256 | `05981b43ba57ee2662ca10b93937d6e2822b90aa75e60d2ca3bb6ec7d3cab8c5` |
| 起動 | `hearth-zero.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-title-artwork-2026-11-22/hearth-zero-0.1.1.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/hearth-zero/0.1.1/hearth-zero.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=hearth-zero&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 画面

<img src="media/hearth-zero-title.png" alt="HEARTH ZERO: 所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、タイトル画面（画面全体・無加工）

<img src="media/hearth-zero-play.png" alt="HEARTH ZERO: 所有ROM/FONTで通常MLOAD/USR後、1日目に壁を作った夜。雪が降り、3夜の予報が見える（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、1日目に壁を作った夜。雪が降り、3夜の予報が見える（画面全体・無加工）

<img src="media/hearth-zero-clear.png" alt="HEARTH ZERO: 所有ROM/FONTで通常MLOAD/USR後、最初の寒波の12夜を生き延びた（画面全体・無加工）" width="640">

所有ROM/FONTで通常MLOAD/USR後、最初の寒波の12夜を生き延びた（画面全体・無加工）

所有ROM/FONTをローカルで読み込み、通常MLOAD/USRで実行した固定エミュレータの320×224画面を加工せず記録しました。メーカーFONTの字形が映る場合がありますが、ROM/FONTファイル自体は配布していません。物理JR-200での表示は未確認です。

## 動画

[所有ROM/FONTで通常MLOAD/USR後、最初の寒波の12夜を越えるまで（音付き）（画面全体・無加工）](media/hearth-zero-goal.webm)（WebM、音付き、28.2秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- 毎日1つ仕事を選びます。夜には食料を2つ食べ、その夜の寒さ（から断熱を引いた値）だけ暖かさが減ります。
- 12夜を越えると寒波をしのぎ、次の寒波へ進みます。3つの寒波を越えるとクリアです。
- 夜に食料が2つ未満なら`NO FOOD LEFT FOR THE NIGHT`、暖かさが寒さ以下なら
  `THE NIGHT EXTINGUISHED THE HEARTH`で失敗します（食料の判定が先）。

| 仕事 | 効果 |
| --- | --- |
| `WOOD` | 薪+7（上限30） |
| `FOOD` | 食料+7（上限30） |
| `FIRE` | 薪3を使い暖かさ+9（上限24）。薪が3未満だと`FIRE NEEDS THREE WOOD` |
| `WALL` | 薪4を使い断熱+1（最大2）。毎晩の寒さが1減る。条件外は`WALL: FOUR WOOD, MAX TWO` |

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D`（`W` / `S`も可） | 仕事を選ぶ（左右で循環） |
| `RETURN` | 選んだ仕事で1日を進める。タイトルでは開始、寒波を越えた後は次の寒波 |
| `SPACE` | やり直し確認（初期選択NO） |
| `CTRL+C` | ゲームの終了処理を通してBASICへ戻る。Webエミュレータでは`CTRL+SHIFT+C`で送る |

1日の演出中の方向入力は、次の仕事を選べるようになってから反映します。
ジョイスティックには対応していません。
Webエミュレータの`Escape`キーはJR-200の`BREAK`（NMI）です。ゲームの終了処理を通らず、
画面が復元されないため、終了操作には使わないでください。

### 最初の目標と序盤のコツ

- `COLD NOW/NEXT`は今夜と次の2夜、合わせて3夜の寒さの予報です（ゲームの長さは12日）。
- 最初の目標は最初の寒波の12夜を越えることです。薪が8あるうちに壁を2つ作ると、以後の毎晩の
  寒さが2ずつ軽くなります。
- 暖かさの残りが次の夜の寒さを下回りそうなら、その日のうちに`FIRE`で備えます。食料は
  1日2ずつ減るので、5日に1回ほどの`FOOD`で足ります。

### 画面

左上の炉と下の炎の列が暖かさ（2につき1つ）、右に食料・薪・暖かさ・断熱の数値、予報、日数を
表示します。仕事の名前は下の行、選択中の仕事の下に`>`が付きます。資源は色（食料は緑、薪は赤、
暖かさは黄、断熱は白）と名前の両方で示します。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAMは起動前の状態に戻ります。

標準のRAM構成で、ロード先は`$1000-$2FFF`、作業領域は`$3000-$4FFF`（専用stackを含む）です。

### 開発

`tests/expectations.json`のRAM期待値は`tests/model.py`が計算した値です。`synthetic-all-waves`は
3つの寒波を12夜ずつ越え、`synthetic-day-w*-d*`の36個のreplay-prefixでは各日終了時の
食料・薪・暖かさ・断熱・日数を実CJRと照合します。`synthetic-lose-heat`と
`synthetic-lose-food`は2種類の敗北を再現します。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、予報、夜の演出、拒否の通知、寒さと飢えの敗北と再挑戦、選択の循環、やり直し確認、3つの寒波と各日資源、BASIC復帰を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR` | 固定runnerで3寒波×12夜の生存と、寒さによる敗北・再挑戦を確認。ローカルWebで初日行動と敗北・再挑戦・`CTRL+SHIFT+C`でのBASIC復帰を確認し、終了前後のPCG・画面コード・属性・フォントの比較対象各256バイトは一致 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソースと絵は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/hearth-zero/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/hearth-zero/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 53 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7f65a87ada7d620db1b360b94123aa68d8d095e1`
- Source snapshot SHA-256: `19c1df29e693afeabbb7bfa9b100e789529cc6d4f00891ce12d95493ee4e5723`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/hearth-zero)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
