# JR100devからの移植計画

[Home](Home) › 移植計画

JR100devの51作品を、JR-200の色と3和音を使って移植しています。状態は台帳（`docs/porting/jr100-ledger.json`）とリポジトリの作品directoryから作ります。「予定」は着手前の作品で、公開作品や完成した作品として数えていません。

| 状態 | 作品数 |
| --- | ---: |
| 公開 | 51 |
| 開発中（未公開） | 0 |
| 予定 | 0 |

開発中の作品は紹介のみです。CJR/ZIPの配布は、所有ROM/FONTでの通常`MLOAD`/`USR`の確認と公開の承認を経てから行います。

## パズル

| 作品 | JR-200での状態 | 内容 |
| --- | --- | --- |
| FROST STEPS | [公開](Game-frost-steps) | 氷上を止まれず滑り、全結晶を拾う。40面・規定手数と任意ルーンによる3段階評価・パスワード対応。 |
| FUSE BOX | [公開](Game-fuse-box) | 行と列の個数を読んで配線図を復元する |
| GLYPH SHIFT | [公開](Game-glyph-shift) | 物体の通行ルールを書き換えて脱出する。40面・規定手数と任意ルーンによる3段階評価・パスワード対応。 |
| GRAVITY WELL | [公開](Game-gravity-well) | 盤面を傾けて複数の球を同時に収める。40面・規定手数と任意ルーンによる3段階評価・パスワード対応。 |
| LUMEN CROSS | [公開](Game-lumen-cross) | 反転範囲を読み、最短回数を狙う18面の消灯パズル |
| MAGNET VAULT | [公開](Game-magnet-vault) | 押せない金属塊を磁力で引いて収納する。40面・規定手数と任意ルーンによる3段階評価・パスワード対応。 |
| NUMBER VAULT | [公開](Game-number-vault) | 推理の履歴を読み、動く扉を開く暗証番号パズル |
| PEG GARDEN | [公開](Game-peg-garden) | 飛び越しで石を取り除く庭園パズル |
| PHASE PAIRS | [公開](Game-phase-pairs) | 隣り合う数を10にして盤面を消す |
| PRISM TRACE | [公開](Game-prism-trace) | 鏡の向きを変えて光を受光器へ導く |
| SEED MERGE | [公開](Game-seed-merge) | 同じ芽を合成して大樹を育てる |
| TIDE BRIDGE | [公開](Game-tide-bridge) | 潮位の連動する橋を切り替えて渡る |
| TRACE BLADE | [公開](Game-trace-blade) | 一筆の経路を計画して連続撃破する |
| WORD FOUNDRY | [公開](Game-word-foundry) | 中継単語を経由して辿る16の単語迷路 |

## テーブル

| 作品 | JR-200での状態 | 内容 |
| --- | --- | --- |
| CHAIN SUIT | [公開](Game-chain-suit) | 手札交換と役の選択で得点ノルマに挑む |
| CORNER CROWN | [公開](Game-corner-crown) | 挟み取りと角の支配を競う盤面対戦 |
| DICE RELIC | [公開](Game-dice-relic) | 出目を使い、ダイスの面そのものを鍛える |
| FIVE FORGE | [公開](Game-five-forge) | 妨害と四連の脅威を読む五目対戦 |
| MEMORY MOSAIC | [公開](Game-memory-mosaic) | 札の厚みと5段階の反転で遊ぶ10面の神経衰弱 |
| ORBIT DRAFT | [公開](Game-orbit-draft) | 4×4・5種類の天体を、候補2枚と次の3枚を読んで揃える。回転と落下連鎖で得点を伸ばすエンドレスパズル |
| SIGIL DECK | [公開](Game-sigil-deck) | カードを組み合わせて虚空の王を封じる |
| STONE BALANCE | [公開](Game-stone-balance) | 最後の石が勝ちから負けへ変わる10局の取り合い |
| TWENTY ONE | [公開](Game-twenty-one) | 52枚の山札とダブルを使い7勝負の収支を競う |

## タクティクス

| 作品 | JR-200での状態 | 内容 |
| --- | --- | --- |
| CHRONO BREACH | [公開](Game-chrono-breach) | 弾道を読んで突破する20面の時間停止戦術 |
| CIRCUIT WORKS | [公開](Game-circuit-works) | 配線を流れる0/1を見ながら組む22の論理回路 |
| IRON SCRIPT | [公開](Game-iron-script) | 射撃・スイッチ・繰り返しの命令で24の工場を攻略 |
| METRO WEAVE | [公開](Game-metro-weave) | 分岐と信号で複数列車をさばき、混雑を読んで急行を増発する |
| SAND RESCUE | [公開](Game-sand-rescue) | 限られた水を6つの畑へ配分し、安全な収穫と追加の実りを選ぶ |

## アクション

| 作品 | JR-200での状態 | 内容 |
| --- | --- | --- |
| BRICK PULSE | [公開](Game-brick-pulse) | 装甲ブロック・アイテム・ドローンに挑む12面のブロック崩し |
| ECHO PARRY | [公開](Game-echo-parry) | フェイントを見抜き、後退と遅い受け流しを使い分ける |
| GATE RUNNER | [公開](Game-gate-runner) | 横位置を細かく調整し、壁・全幅の穴・低い梁を越える疑似3Dランニング |
| LUNAR TOUCHDOWN | [公開](Game-lunar-touchdown) | 横風と燃料を読み、狭い着陸場の追加点を狙う |
| NIGHT SWARM | [公開](Game-night-swarm) | 補給へ踏み込む判断と装甲戦を加えた6夜の生存戦 |
| ORBIT DODGE | [公開](Game-orbit-dodge) | 2軌道を渡り、同時光線と連続回収に挑む6面 |
| PENDULUM PORT | [公開](Game-pendulum-port) | ロープ長と振りを合わせ、中央着地を狙う6区間 |
| RIBBON SNAKE | [公開](Game-ribbon-snake) | 岩の庭で逃げ道を作り、3回のブレーキを使う |
| STAR LANCE | [公開](Game-star-lance) | 攻撃予告を撃ち落として冷却。回避と熱管理で突破する6波の宇宙戦 |

## 探索

| 作品 | JR-200での状態 | 内容 |
| --- | --- | --- |
| ABYSS SIGNAL | [公開](Game-abyss-signal) | ソナーと酸素計を頼りに海底遺構を観測 |
| COMPASS ROSE | [公開](Game-compass-rose) | 測定する場所を選び、方角と距離帯から探し当てる |
| LOOP TEN | [公開](Game-loop-ten) | 10秒の巻き戻しを越えて12の封印を解く |
| MIRROR RELIC | [公開](Game-mirror-relic) | 左右の鏡回転と位相を合わせる6つの遺跡 |
| QUIET ROUTE | [公開](Game-quiet-route) | 静音歩行の電池を配分し、危険な寄り道で情報を取る |
| RELIC DIVE | [公開](Game-relic-dive) | 64×32マスの迷宮で食料・装備・魔法を使い、最深部の遺物を探す |
| RUIN LEXICON | [公開](Game-ruin-lexicon) | 石板を回し、条件の一致を確かめる20の碑文 |
| SHADOW ARCHIVE | [公開](Game-shadow-archive) | 必要な調書を選び、少ない閲覧で解決する12事件 |

## 経営・運営

| 作品 | JR-200での状態 | 内容 |
| --- | --- | --- |
| AUCTION HOUSE | [公開](Game-auction-house) | 大口入札・有料鑑定・見送りを使う3市場の競り |
| CARGO BALANCE | [公開](Game-cargo-balance) | 先の荷物を読み、外側の高運賃と転覆を考える6航海 |
| HEARTH ZERO | [公開](Game-hearth-zero) | 3夜の予報を読んで食料・薪・暖房を備える |
| ORCHARD DAYS | [公開](Game-orchard-days) | 雨と井戸を読み、早いベリーと高価なリンゴを育てる |
| POTION PATH | [公開](Game-potion-path) | 毒の着地点と限られた4材料を使う20の調合 |
| TIDAL NETS | [公開](Game-tidal-nets) | 深浅の流れを読み、細い網と広い網を使い分ける |

移植の方針は[移植契約](https://github.com/zabaglione/jr200-dev/blob/main/docs/PORTING.md)にあります。
