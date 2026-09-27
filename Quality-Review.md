# 品質と検証範囲

[Home](Home) › 品質と検証範囲

## 検証の方法

- **ROMなし合成実行**: 固定版エミュレータにCJRを直接置き、決まったキー入力を再生して、メモリ・画面hash・音を期待値と照合します。（[runnerの説明](https://github.com/zabaglione/jr200-dev/blob/main/docs/RUNNER.md)）
- **移植作品の期待値**: JR-100版の規則を写したPythonモデルが計算します。エミュレータの出力を期待値にはしません。（[移植契約](https://github.com/zabaglione/jr200-dev/blob/main/docs/PORTING.md)）
- **所有ROM/FONTでの実行**: 利用者が権利を持つROM・フォントで通常の`MLOAD`と`USR`を確かめます。ROM・フォントはリポジトリに含めません。
- **物理JR-200**: どの作品もまだ確認していません。

## 作品別

| 作品 | 状態 | ROMなし合成実行 | 所有ROM/FONT | 物理JR-200 |
| --- | --- | --- | --- | --- |
| [ABYSS SIGNAL](Game-abyss-signal) | 開発中（CJR未公開） | 16 profileの期待値 | profileなし | 未実施 |
| [AUCTION HOUSE](Game-auction-house) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [BRICK PULSE](Game-brick-pulse) | 公開 | 12 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [CARGO BALANCE](Game-cargo-balance) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [CHAIN SUIT](Game-chain-suit) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [CHRONO BREACH](Game-chrono-breach) | 開発中（CJR未公開） | 17 profileの期待値 | profileなし | 未実施 |
| [CIRCUIT WORKS](Game-circuit-works) | 公開 | 12 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [COMPASS ROSE](Game-compass-rose) | 開発中（CJR未公開） | 13 profileの期待値 | profileなし | 未実施 |
| [CORNER CROWN](Game-corner-crown) | 公開 | 14 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [DICE RELIC](Game-dice-relic) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [ECHO PARRY](Game-echo-parry) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [FIVE FORGE](Game-five-forge) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [FROST STEPS](Game-frost-steps) | 開発中（CJR未公開） | 18 profileの期待値 | profileなし | 未実施 |
| [FUSE BOX](Game-fuse-box) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [GATE RUNNER](Game-gate-runner) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [GLYPH SHIFT](Game-glyph-shift) | 開発中（CJR未公開） | 18 profileの期待値 | profileなし | 未実施 |
| [GRAVITY WELL](Game-gravity-well) | 開発中（CJR未公開） | 19 profileの期待値 | profileなし | 未実施 |
| [HEARTH ZERO](Game-hearth-zero) | 公開 | 53 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [IRON SCRIPT](Game-iron-script) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [LOOP TEN](Game-loop-ten) | 開発中（CJR未公開） | 11 profileの期待値 | profileなし | 未実施 |
| [LUMEN CROSS](Game-lumen-cross) | 公開 | 14 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [LUNAR TOUCHDOWN](Game-lunar-touchdown) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [MAGNET VAULT](Game-magnet-vault) | 開発中（CJR未公開） | 19 profileの期待値 | profileなし | 未実施 |
| [MEMORY MOSAIC](Game-memory-mosaic) | 開発中（CJR未公開） | 11 profileの期待値 | profileなし | 未実施 |
| [METRO WEAVE](Game-metro-weave) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [MIRROR RELIC](Game-mirror-relic) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [NIGHT SWARM](Game-night-swarm) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [NUMBER VAULT](Game-number-vault) | 開発中（CJR未公開） | 11 profileの期待値 | profileなし | 未実施 |
| [ORBIT DODGE](Game-orbit-dodge) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [ORBIT DRAFT](Game-orbit-draft) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [ORCHARD DAYS](Game-orchard-days) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [PEG GARDEN](Game-peg-garden) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [PENDULUM PORT](Game-pendulum-port) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [PHASE PAIRS](Game-phase-pairs) | 開発中（CJR未公開） | 13 profileの期待値 | profileなし | 未実施 |
| [POTION PATH](Game-potion-path) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [PRISM TRACE](Game-prism-trace) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [QUIET ROUTE](Game-quiet-route) | 開発中（CJR未公開） | 12 profileの期待値 | ギャラリー撮影記録あり（3画面・動画）、固定パッケージ未作成 | 未実施 |
| [RELIC DIVE](Game-relic-dive) | 公開 | 13 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [RIBBON SNAKE](Game-ribbon-snake) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [RUIN LEXICON](Game-ruin-lexicon) | 開発中（CJR未公開） | 11 profileの期待値 | profileなし | 未実施 |
| [SAND RESCUE](Game-sand-rescue) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [SEED MERGE](Game-seed-merge) | 開発中（CJR未公開） | 10 profileの期待値 | ギャラリー撮影記録あり（3画面・動画）、固定パッケージ未作成 | 未実施 |
| [SHADOW ARCHIVE](Game-shadow-archive) | 開発中（CJR未公開） | 11 profileの期待値 | profileなし | 未実施 |
| [SIDE CATCH](Game-side-catch) | 公開 | 5 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [SIGIL DECK](Game-sigil-deck) | 開発中（CJR未公開） | 18 profileの期待値 | profileなし | 未実施 |
| [STAR LANCE](Game-star-lance) | 開発中（CJR未公開） | 10 profileの期待値 | profileなし | 未実施 |
| [STONE BALANCE](Game-stone-balance) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
| [TIDAL NETS](Game-tidal-nets) | 開発中（CJR未公開） | 11 profileの期待値 | profileなし | 未実施 |
| [TIDE BRIDGE](Game-tide-bridge) | 開発中（CJR未公開） | 11 profileの期待値 | profileなし | 未実施 |
| [TRACE BLADE](Game-trace-blade) | 開発中（CJR未公開） | 14 profileの期待値 | profileなし | 未実施 |
| [TWENTY ONE](Game-twenty-one) | 開発中（CJR未公開） | 11 profileの期待値 | profileなし | 未実施 |
| [WORD FOUNDRY](Game-word-foundry) | 開発中（CJR未公開） | 12 profileの期待値 | profileなし | 未実施 |
