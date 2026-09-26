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
| [BRICK PULSE](Game-brick-pulse) | 公開 | 12 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [CIRCUIT WORKS](Game-circuit-works) | 公開 | 12 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [CORNER CROWN](Game-corner-crown) | 公開 | 14 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [HEARTH ZERO](Game-hearth-zero) | 公開 | 53 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [LUMEN CROSS](Game-lumen-cross) | 公開 | 14 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [RELIC DIVE](Game-relic-dive) | 公開 | 13 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
| [SIDE CATCH](Game-side-catch) | 公開 | 5 profileの期待値 | 固定パッケージに実行記録あり | 未実施 |
