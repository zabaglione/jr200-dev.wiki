# SIGIL DECK

[Home](Home) › [テーブル](Genre-Tabletop) › SIGIL DECK

手札4枚、エナジー3から始まる10戦のカードバトルです。勝つたびに3枚の報酬から1枚をデッキに加えるか休んで回復し、攻撃・防御・毒・回復を組み合わせて虚空の王を封じます。JR100devの`SIGIL DECK 1.6.1`（`games/sigil_deck`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。上流はJR-100向けの手書きアセンブリで、規則は上流`src/main.asm`と`src/cards.asm`に従います。この版の`tests/model.py`はそれを写した検証用モデルで、カードの計算は上流`replay.py`の`card_result`、境界と順序は上流`check_rules.py`の場面で確かめています。24種のカード、8体の敵と10戦の順番、敵の絵（16×16）は上流の`cards.json`、`enemies.json`、`assets.py`です。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.0` |
| ジャンル | [テーブル](Genre-Tabletop) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/sigil-deck/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `9a0c990fa32d0d0c4c92c2f4b1077c02a020cd43ba351e9df485df35e014f17c` |
| Package SHA-256 | `4c431c1b3ece26f58cac61f5ede53e8ac47666e568a1e09d1880e71cc81dd214` |
| 起動 | `sigil-deck.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-ports-2026-11-22/sigil-deck-0.1.0.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/sigil-deck/0.1.0/sigil-deck.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=sigil-deck&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 最新の画面・動画

[main の f16a800](https://github.com/zabaglione/jr200-dev/commit/f16a8008d1a7ff841906d4cf917b7149bec44c08) のローカル検証ビルドです。

<img src="media/sigil-deck-main-f16a800-title.png" alt="SIGIL DECK — タイトル画面" width="640">

タイトル画面

<img src="media/sigil-deck-main-f16a800-help.png" alt="SIGIL DECK — タイトルから開く操作図解" width="640">

タイトルから開く操作図解

<img src="media/sigil-deck-main-f16a800-play.png" alt="SIGIL DECK — STRIKEで敵に斬りつける場面" width="640">

STRIKEで敵に斬りつける場面

<img src="media/sigil-deck-main-f16a800-reward.png" alt="SIGIL DECK — 勝利後に3枚の報酬から選ぶ画面" width="640">

勝利後に3枚の報酬から選ぶ画面

<img src="media/sigil-deck-main-f16a800-goal.png" alt="SIGIL DECK — 10戦を勝ち抜いた結果画面" width="640">

10戦を勝ち抜いた結果画面

<img src="media/sigil-deck-main-f16a800-video.gif" alt="プレイ動画のプレビュー" width="640">

[最初の敵ASH WRAITHに勝ち、報酬を選ぶ画面へ（等速）](media/sigil-deck-main-f16a800-video.webm)（ダウンロード、音付きWebM、10.4秒、等速）

撮影方法は合成ROMで再現した操作です。

## 配布版の画面・動画

### 画面

<img src="media/sigil-deck-title.png" alt="SIGIL DECK: タイトル画面" width="640">

タイトル画面

<img src="media/sigil-deck-play.png" alt="SIGIL DECK: STRIKEで敵に斬りつける場面" width="640">

STRIKEで敵に斬りつける場面

<img src="media/sigil-deck-reward.png" alt="SIGIL DECK: 勝利後に3枚の報酬から選ぶ画面" width="640">

勝利後に3枚の報酬から選ぶ画面

<img src="media/sigil-deck-goal.png" alt="SIGIL DECK: 10戦を勝ち抜いた結果画面" width="640">

10戦を勝ち抜いた結果画面

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

### 動画

[最初の敵ASH WRAITHに勝ち、報酬を選ぶ画面へ（等速）](media/sigil-deck-goal.webm)（WebM、音付き、10.4秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- HPは最大60。各ターンにエナジーが3へ戻り、空いた枠へ手札を4枚まで引きます。
- `A`/`D`でカード（右端はEND TURN）を選び、`RETURN`で使います。エナジーが足りないカードや空の枠は使えません。`SPACE`でEND TURNへ移ります。
- 使ったカードとターン終了時の残りの手札は捨て札へ。山札が尽きると捨て札を山札に戻します。EXHAUSTのカードはその戦闘から除外され、次の戦闘で戻ります。
- 敵の次の行動を`NEXT`に表示します。攻撃・防御・強攻撃（+2）の順に循環します。
- SHは防御値で、まず防御で攻撃を受け、残りがHPに入ります。自分の防御は次の自分のターンで消え、敵の防御も次の敵行動までです。
- POISONは敵の行動の前に防御を無視してダメージを与え、1ずつ減ります。WEAKは敵の攻撃を3減らし、VULは自分の攻撃を50%増やします（端数切り捨て）。
- STRは戦闘中の攻撃加算、ECHOは次の攻撃を2倍、THORNはそのターンの敵の攻撃への反撃です。
- 勝つと3枚から1枚をデッキに加えるか、RESTでHPを10回復します。どちらも追加でHPが4回復します。10戦目のVOID SOVEREIGNを倒せば成功です。
- HPが0になると失敗です（敵と同時に倒れた場合も失敗）。

### 操作

| 場面 | key | 動作 |
| --- | --- | --- |
| タイトル | `RETURN` | 始める |
| タイトル | そのほか | 説明 |
| 戦闘 | `A` / `D` | カード／END TURNを選ぶ |
| 戦闘 | `RETURN` | 使う／ターンを終える |
| 戦闘 | `SPACE` | END TURNを選ぶ |
| 戦闘 | `W` | デッキを見る（どのキーでも戻る） |
| 報酬 | `A` / `D`、`RETURN` | 3枚かRESTを選び、決定 |
| 成功後 | `RETURN` | 結果画面、もう一度でタイトル |
| 失敗後 | `RETURN` | やり直すか確認（`D`でYES） |
| どこでも | `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

### 最初の目標と序盤のコツ

- 最初の敵ASH WRAITHはHP18、攻撃4です。STRIKE 3枚で倒せます。`NEXT`が強攻撃のターンはWARDで受けます。
- 報酬はデッキを強くするカードを選び、HPが減っているときはRESTで回復します。

### カード24種

| 表示名 | EN | 効果 |
| --- | ---: | --- |
| STRIKE | 1 | 攻撃6 |
| WARD | 1 | 防御5 |
| SPARK | 0 | 攻撃3 |
| MEND | 1 | 回復4 |
| FOCUS | 0 | エナジー+1 |
| VENOM | 1 | 毒+3 |
| CLEAVE | 2 | 攻撃12 |
| AEGIS | 2 | 防御12 |
| HASTE | 1 | 1枚引き、エナジー+1 |
| SIPHON | 2 | 攻撃6、回復3 |
| SCORCH | 1 | 攻撃4、毒+2 |
| THORN | 1 | 防御4、反撃3 |
| BASH | 2 | 攻撃9、その後VULを2ターン |
| ECHO | 1 | 次の攻撃を2倍 |
| FORTFY | 1 | 防御7、残った防御を次ターンへ1回保持 |
| RITUAL | 2 | 戦闘中の攻撃+2 |
| PURGE | 0 | WEAKを2ターン |
| INSIGT | 0 | 2枚引く（手札は4枚まで） |
| SURGE | 0 | エナジー+2、EXHAUST |
| RESTOR | 2 | 回復9、EXHAUST |
| DOOM | 3 | 攻撃20 |
| BARRIR | 3 | 防御22 |
| PLAGUE | 2 | 毒+7 |
| FINISH | 1 | 攻撃4、敵HPが12以下なら攻撃+12 |

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 敵 | 敵ごとの色（被弾で赤、毒で紫） | 16×16の絵を4分割の文字で8×8文字に描く |
| カード | 攻撃は赤、防御は水色、そのほかは紫の枠（エナジーが足りないと青） | 名前、コスト、剣・盾・紋章と値、EXH |
| 引いたカード | 白い枠 | 補充される手札を1枚ずつ表示 |
| 選択 | 黄 | カードの上の矢印、END TURNの前の矢印 |
| 被弾 | 白 | 敵に重なる斬撃 |
| 防御・回復 | 水色・緑 | 自分の値の横の盾と十字 |

上段は自分のHP・防御・エナジー、戦闘番号、山札（DRAW）・捨て札（USED）・除外（X）の枚数です。左右は敵の状態と自分の強化、下段は選んだカードの効果です。
使ったカードの効果（攻撃、防御、回復）、毒、敵の行動、補充される手札を、上流と同じく1段ずつ（16フレーム）見せます。

### 音

| 場面 | 音 |
| --- | --- |
| タイトル・戦闘 | 上流`music.json`の2曲（ニ短調）を3声に編曲（旋律は1オクターブ上で音源F、和音を音源D、低音を音源C、ループ） |
| 選択 | 短い1音（音源C） |
| 攻撃・防御・回復・毒 | 短い音型（音源C） |
| 被弾 | 下がる音（音源C） |
| 使えないカード | 低い1音（音源C） |
| 勝利 | 3声のニ長調の和音 |
| 失敗 | 3声の下降 |

和音と低音は、この版が各小節の和音（`tests/make_data.py`の`CHORDS`）から作った編曲です。

### 乱数

上流は新しい挑戦の開始時にタイマー（`TICK OR 1`）を乱数の種にします。この版は、挑戦を始めたときの曲の位置を種にします（状態の`seed`、`$5659`）。
乱数の更新（左へ1bit、桁あふれで0x1DとXOR）、引く札（山札の枚数で割った余りの位置、空いた位置へ末尾の札を移す）、報酬（24で割った余り、重複は引き直し）は上流と同じです。

### 起動

1. CJRを通常の`MLOAD`で読み込みます。
2. BASICから`A=USR($1000)`を実行します。
3. 終了後はBASICへ戻り、画面・ユーザー文字・文字RAM・キー制御ポートは起動前の状態に戻り、3つの音源は止まります。

ロード先は`$1000-$3FFF`（コードが8KBを超えるため）、作業領域は`$4000-$5FFF`（専用stackを含む）です。

### 開発と検証

ターン制なので、各規則と通しの成功・失敗を固定エミュレータのキーreplayで確かめます。
`tests/expectations.json`の期待値は`tests/model.py`が計算した値で、エミュレータの出力を写したものではありません。
乱数の種はエミュレータが取った値（状態の`seed`）を読み、残りはその種からモデルが計算します。やり直しでは新しい種を取るため、`synthetic-lost-retry`はその種も読みます。
`synthetic-ten-battles`は上流`replay.py`の方針（見えている手札とHUDだけでカードと報酬を選ぶ）で10戦を完走します（232キー）。
キーの間隔は1キー25万cycleに、演出1フレームあたり6万cycleを足します。
`src/data.inc`は`tests/make_data.py`が`tests/data.py`から生成します。
上流の方向＋1ボタンパッド操作と、プレイ中のタイトル移動の確認は、この版にはありません（`ESC`で終了します）。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、カードとEND TURNの選択、攻撃、エナジー切れと空の枠の拒否、デッキ表示と復帰、敵の行動と次のターン、最初の勝利と報酬、カードの獲得とREST、失敗とやり直し、10戦の完走と結果画面、BASIC復帰を確認。タイトル曲、勝利と失敗のジングル、10戦目の勝利でPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、編曲は上流と同じMIT License（`LICENSE`）です。カード、敵、戦闘の順番、敵の絵と曲の旋律は上流の`cards.json`、`enemies.json`、`assets.py`、`music.json`（MIT）から移しました。
CJRに組み込むjr200-dev SDKはBSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/sigil-deck/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/sigil-deck/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 18 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7d6eaabd6b04a818dd4101ccf12437a2d4cbdfff`
- Source snapshot SHA-256: `ca7c757b2f89688bb31638e14d67bd328a987554866e2d6cbdc4bd989540e65e`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/sigil-deck)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
