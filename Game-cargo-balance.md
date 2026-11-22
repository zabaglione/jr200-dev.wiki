# CARGO BALANCE

[Home](Home) › [経営・運営](Genre-Management) › CARGO BALANCE

12個の荷物を4つの船倉へ積み、船を傾けずに出航させるゲームです。全6航海です。JR100devの`CARGO BALANCE 2.0.0`（`games/cargo_balance/rules.py`）を仕様として、JR-200向けにM6800アセンブリで作り直しました。荷物の順番、船倉ごとの力（トルク）、風、許容差（LIMIT）、運賃は上流と同じです。

| 項目 | 内容 |
| --- | --- |
| 状態 | 公開 |
| 版 | `0.1.1` |
| ジャンル | [経営・運営](Genre-Management) |
| ライセンス | [MIT](https://github.com/zabaglione/jr200-dev/blob/main/games/cargo-balance/LICENSE)。組み込むSDKはBSD-3-Clause |
| CJR SHA-256 | `0497b08d13b85786a0ddf6eef8591558c69578133c56f0f2a332f25b39c5f2f7` |
| Package SHA-256 | `aa55afec4719c1135bb6acf0ab3eb0e69a5e4e6dafe7c8b19df772a89f5997f7` |
| 起動 | `cargo-balance.cjr`を`MLOAD`し、`A=USR($1000)` |

## 遊ぶ

[固定パッケージをダウンロード](https://github.com/zabaglione/jr200-dev/releases/download/jr200-title-artwork-2026-11-22/cargo-balance-0.1.1.zip)

[CJRをダウンロード](https://zabaglione.github.io/jr200-web-emulator/games/cargo-balance/0.1.1/cargo-balance.cjr)

[遊ぶ（起動支援）](https://zabaglione.github.io/jr200-web-emulator/?game=cargo-balance&launch=1)
保存済みの対応ROM・フォントがあれば、通常MLOADと作品固有USRを自動入力します。初回は手元のROM・フォントを選択してください。未対応ROMや失敗時は手動実行できます。[詳しい手順](Play)。

## 画面

<img src="media/cargo-balance-title.png" alt="CARGO BALANCE: タイトル画面。重さ別の色の木箱とクレーン" width="640">

タイトル画面。重さ別の色の木箱とクレーン

<img src="media/cargo-balance-play.png" alt="CARGO BALANCE: 最初の4個を外側の船倉へ積んだ後" width="640">

最初の4個を外側の船倉へ積んだ後

<img src="media/cargo-balance-clear.png" alt="CARGO BALANCE: 12個を積み終えて1航海目のクリア" width="640">

12個を積み終えて1航海目のクリア

固定エミュレータのROMなし合成実行から取得した320×224の画面です。物理JR-200での表示は未確認です。

## 動画

[1航海目の12個を積み終えて出航するまで](media/cargo-balance-goal.webm)（WebM、音付き、15.1秒、等速）

映像と音は固定エミュレータが同じreplayで出力したもので、後から描き足したり音を差し替えたりしていません。

## 遊び方

### 目的と勝敗

- クレーンを4つの船倉の上へ動かし、次の荷物（重さ1〜3）を落とします。1つの船倉には4個まで積めます。
- 外側の船倉（左端・右端）は運賃（FARE）が2倍ですが、船を傾ける力は内側の3倍です。
- 左舷（PORT）の力に風（WIND）を足した値と右舷（STARBOARD）の力の差がLIMITを超えると転覆して失敗
  （`THE LOAD TIPPED THE SHIP`）です。
- 風は航海ごとに0・1・2の順、LIMITは10から2航海ごとに1ずつ下がります。
- 12個を積み終えるとクリアです。6航海をクリアすると`ALL STAGES CLEAR - THANK YOU`で終わります。

### 操作

| key | 動作 |
| --- | --- |
| `A` / `D` | クレーンを動かす（4つの船倉で循環） |
| `RETURN` | 荷物を落とす |
| `SPACE` | この航海のやり直し確認。初期選択はNO、`A`/`D`で選び`RETURN`で確定 |
| `ESC` / `CTRL+C` | ゲームを終えてBASICへ戻る |

荷物が落ちて船が揺れる演出が終わってから次のキーを押してください。

### 最初の目標と序盤のコツ

- NEXTに次の2個の重さが出ます。重い荷物が続くときは、先に内側で釣り合いを取っておきます。
- 外側に積むと運賃は増えますが、1個で3倍の力がかかります。左右の外側を交互に使うと釣り合いを保ちやすくなります。
- 風のある航海では、はじめから左舷側が重い扱いです。右舷を少し重くしておきます。

### 画面（色と記号）

| もの | 色 | 形 |
| --- | --- | --- |
| 重さ1の荷物 | 緑 | 木箱と数字 |
| 重さ2の荷物 | 黄 | 木箱と数字 |
| 重さ3の荷物 | 赤 | 木箱と数字 |
| 甲板 | 左舷は赤、中央は白、右舷は緑 | `_`。重い側が1行沈む |
| クレーン | 黄 | `V` |
| 釣り合い | 緑。差が6以上で赤 | `BALANCE`の目盛りと`^` |
| 船倉が満杯 | 赤 | `HOLD FULL` |

### 音

| 場面 | 音 |
| --- | --- |
| タイトル | ト長調の3声の舟歌（音源F・D・Cを同時に使用、ループ） |
| 荷物を落とす | 短い2音（音源C） |
| 積み込み | 2音の効果音（音源C） |
| 船倉が満杯 | 低い2音（音源C） |
| クリア | 3声のト長調アルペジオ |
| 失敗 | 3声の下がる音型 |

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
各航海の積み方は、転覆しない手順をモデルの探索（`plan()`）で求めています。

### 検証の範囲

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | タイトル、説明、開始、クレーン移動、最初の4個の積み込み、満杯の船倉の拒否、1航海目のクリア、転覆の失敗と再挑戦、全6航海のクリア、やり直し確認、BASIC復帰を確認。タイトル曲と1航海目のクリアのジングルでPCMのpeak 21000（3系統の同時発音）を確認 |
| 所有ROM/FONTでの通常`MLOAD`/`USR`（固定エミュレータ） | タイトル画面と開始入力後のプレイ画面を確認 |
| 物理JR-200 | 未実施 |

### ライセンス

移植固有のソース、絵、曲は上流と同じMIT License（`LICENSE`）です。CJRに組み込むjr200-dev SDKは
BSD-3-Clauseで、[`THIRD_PARTY_NOTICES.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/cargo-balance/THIRD_PARTY_NOTICES.md)に記載します。
上流の由来は[`UPSTREAM.md`](https://github.com/zabaglione/jr200-dev/blob/main/games/cargo-balance/UPSTREAM.md)を参照してください。

## 版と検証

| 区分 | 状態 |
| --- | --- |
| ROMなし合成実行（固定エミュレータ） | 12 profileの期待値 |
| 所有ROM/FONTでの通常MLOAD/USR | 固定パッケージに実行記録あり |
| 物理JR-200 | 未実施 |

- Source commit: `7f65a87ada7d620db1b360b94123aa68d8d095e1`
- Source snapshot SHA-256: `00482bef9f3a9b71b6197dfa70c4372aacc78febffc65350fb8eeaf5777e7ec3`
- Runner: `0.3.0`
- Emulator source: `c4c0c30f98c5878480c31af8595b6307e66b8ef0`

## ソース

[作品のソース](https://github.com/zabaglione/jr200-dev/tree/main/games/cargo-balance)・[品質と検証範囲](Quality-Review)・[ライセンス](Licenses)
