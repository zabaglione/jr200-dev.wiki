# JR-200ゲーム開発 Wiki

JR-200向けに作った・移植したゲームの遊び方と開発情報です。検証済みの公開ゲームを作品一覧から選べます。

## はじめての人へ

1. [Webエミュレータでの実行手順](Play)で、ROM・フォントの用意とCJRの読み込み方を確認します。
2. [操作](Controls)で作品ごとのキーを確認します。作品によって使うキーが違います。
3. 下のジャンルか[全作品の一覧](All-Games)から作品を選びます。

## ジャンル

| ジャンル | 公開作品 | 内容 |
| --- | ---: | --- |
| [パズル](Genre-Puzzle) | 1 | 盤面の規則を読み、少ない手数で目標の形を作る作品です。時間制限はなく、考える時間は進みません。 |
| [テーブル](Genre-Tabletop) | 1 | コンピューターと交互に手を指す、盤上ゲームや札の作品です。 |
| [タクティクス](Genre-Tactics) | 1 | 限られた資源や手順で、配置と順番を組み立てて課題を解く作品です。 |
| [アクション](Genre-Action) | 2 | 時間が流れ、キーを押すタイミングや押し続ける長さで結果が変わる作品です。 |
| [探索](Genre-Exploration) | 1 | 迷宮や地図を少しずつ明らかにしながら、目的の場所や品物を目指す作品です。 |
| [経営・運営](Genre-Management) | 1 | 日や季節の区切りごとに資源を配分し、長く続く変化を乗り切る作品です。 |

## 公開作品

### [BRICK PULSE](Game-brick-pulse)

<a href="Game-brick-pulse"><img src="media/brick-pulse.png" alt="BRICK PULSEのゲーム画面" width="320"></a>

A／Dを押し続けてパドルを動かし、ボールで12面のブロックを崩すアクションゲームです。

- ジャンル: [アクション](Genre-Action) / 版: `0.1.1` / 状態: 公開
- [遊び方と画面](Game-brick-pulse) / [遊ぶ](https://zabaglione.github.io/jr200-web-emulator/?game=brick-pulse&launch=1)

### [CIRCUIT WORKS](Game-circuit-works)

<a href="Game-circuit-works"><img src="media/circuit-works.png" alt="CIRCUIT WORKSのゲーム画面" width="320"></a>

3段につないだ論理ゲートの種類を変えて、3入力の全8通りで目標の出力Wと一致させる全22問のパズルです。

- ジャンル: [タクティクス](Genre-Tactics) / 版: `0.1.0` / 状態: 公開
- [遊び方と画面](Game-circuit-works) / [遊ぶ](https://zabaglione.github.io/jr200-web-emulator/?game=circuit-works&launch=1)

### [CORNER CROWN](Game-corner-crown)

<a href="Game-corner-crown"><img src="media/corner-crown.png" alt="CORNER CROWNのゲーム画面" width="320"></a>

8×8の盤で相手の石を自分の石で挟んで裏返し、双方が置けなくなったときに石が多ければ勝つ対戦ボードゲームです。

- ジャンル: [テーブル](Genre-Tabletop) / 版: `0.1.0` / 状態: 公開
- [遊び方と画面](Game-corner-crown) / [遊ぶ](https://zabaglione.github.io/jr200-web-emulator/?game=corner-crown&launch=1)

### [HEARTH ZERO](Game-hearth-zero)

<a href="Game-hearth-zero"><img src="media/hearth-zero.png" alt="HEARTH ZEROのゲーム画面" width="320"></a>

最後の炉を守り、薪・食料・暖かさをやりくりして寒波の12夜を生き延びる経営・サバイバルゲームです。

- ジャンル: [経営・運営](Genre-Management) / 版: `0.1.0` / 状態: 公開
- [遊び方と画面](Game-hearth-zero) / [遊ぶ](https://zabaglione.github.io/jr200-web-emulator/?game=hearth-zero&launch=1)

### [LUMEN CROSS](Game-lumen-cross)

<a href="Game-lumen-cross"><img src="media/lumen-cross.png" alt="LUMEN CROSSのゲーム画面" width="320"></a>

選んだ場所と上下左右の明かりを反転し、5×5の盤をすべて消灯する全18面のパズルです。

- ジャンル: [パズル](Genre-Puzzle) / 版: `0.1.0` / 状態: 公開
- [遊び方と画面](Game-lumen-cross) / [遊ぶ](https://zabaglione.github.io/jr200-web-emulator/?game=lumen-cross&launch=1)

### [RELIC DIVE](Game-relic-dive)

<a href="Game-relic-dive"><img src="media/relic-dive.png" alt="RELIC DIVEのゲーム画面" width="320"></a>

自動生成される迷宮を1ターンずつ降り、最下層の遺物を持ち帰るターン制ローグライクです。

- ジャンル: [探索](Genre-Exploration) / 版: `0.1.1` / 状態: 公開
- [遊び方と画面](Game-relic-dive) / [遊ぶ](https://zabaglione.github.io/jr200-web-emulator/?game=relic-dive&launch=1)

### [SIDE CATCH](Game-side-catch)

<a href="Game-side-catch"><img src="media/side-catch.png" alt="SIDE CATCHのゲーム画面" width="320"></a>

32×24文字画面の隣り合うtargetを捕まえる、短い自作reaction gameです。

- ジャンル: [アクション](Genre-Action) / 版: `0.1.3` / 状態: 公開
- [遊び方と画面](Game-side-catch) / [遊ぶ](https://zabaglione.github.io/jr200-web-emulator/?game=side-catch&launch=1)

## もっと知る

- [全作品の一覧](All-Games)
- [映像と音](Presentation)
- [品質と検証範囲](Quality-Review)
- [ライセンスと配布境界](Licenses)
- [JR-200の色と3和音](JR-200-Features)
- [JR100devからの移植計画](Porting-Plan)
- [ゲーム一覧（旧ページ）](Games)

## 開発者向け

- [開発環境と作業の流れ](https://github.com/zabaglione/jr200-dev/blob/main/docs/DEVELOPMENT.md)
- [jrasm（外部アセンブラ）の導入](https://github.com/zabaglione/jr200-dev/blob/main/docs/JRASM.md)
- [作品プロジェクトの構成とbuild](https://github.com/zabaglione/jr200-dev/blob/main/docs/PROJECTS.md)
- [固定エミュレータrunnerと期待値](https://github.com/zabaglione/jr200-dev/blob/main/docs/RUNNER.md)
- [JR-100作品の移植契約](https://github.com/zabaglione/jr200-dev/blob/main/docs/PORTING.md)
- [JR-200の規則データ](https://github.com/zabaglione/jr200-dev/blob/main/rules/README.md)
- [SDKのサンプル](https://github.com/zabaglione/jr200-dev/tree/main/samples)

[JR-200 Web Emulatorを開く](https://zabaglione.github.io/jr200-web-emulator/)
