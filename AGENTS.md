

## 📄 `AGENTS.md` — StrategyQuant MoneyManagement スニペット → MT4 MQL4 変換仕様

````markdown
# AGENTS.md: StrategyQuant資金管理スニペットのMT4 MQL変換ガイド

## 🧩 目的

このプロジェクトは、StrategyQuant X (SQX) 用に設計された Money Management スニペット（Javaコード）を、MetaTrader 4 (MT4) プラットフォームで動作する Expert Advisor（EA）のロジックに変換することを目的とする。

## ⚙️ 対象スニペット仕様

- クラスベース： `MoneyManagementMethod` を継承
- メソッド： `getPositionSize()` を中心としたロジック
- パラメータ： `@Parameter` アノテーションにより定義（例：`BaseLot`）
- 入力：勝敗履歴、ドローダウン、連勝数など
- 出力：Lot数（double）

## 🔁 変換ルール：Java → MQL4

### 1. クラス構造

- Javaクラス → MQL4 `.mqh` ファイルに変換
- クラスは使わず、関数＋グローバル変数形式で構成
- ファイル名は `XXXMM.mqh` 形式に統一

### 2. パラメータ（@Parameter）

- Java側の `@Parameter` → MQL4では `extern` もしくは `input` 宣言に変換
- 例：
  ```java
  @Parameter(defaultValue="0.01", name="BaseLot")
  public double baseLot;
````

↓

```mq4
input double BaseLot = 0.01;
```

### 3. ロジック（getPositionSize）

* Javaの `getPositionSize(...)` → MQL4関数 `double XXXMM_GetLotSize()` に変換
* 勝敗履歴は `Array` または `固定長リングバッファ` で管理
* 勝敗フラグは `true/false` または `1/0` に変換

### 4. ロット倍率、ストリーク処理

* Javaの `winStreak++` などの処理は `int winStreak` 変数で代用
* 連勝数によるロット倍率ロジックは `if-else` または `switch` に展開

### 5. ログ出力

* Javaの `Logging.info()` → MQLの `Print()` に置換
* DebugフラグでON/OFF制御可能にする（`bool EnableLog = true;`）

### 6. その他ルール

| Java要素                 | MQL4変換ルール                       |
| ---------------------- | ------------------------------- |
| List<Double>           | double配列または固定長変数で代替             |
| `this.baseLot`         | グローバル変数 `BaseLot`               |
| `random.nextDouble()`  | `MathRand()/32767.0`            |
| `Math.min/max/round`   | MQL標準の `MathMin/Max/Round()` 使用 |
| `Enum`                 | 使用せず、intやboolで代替                |
| `@Description / @Help` | コメントとして先頭に記述                    |

## 📦 ファイル構成テンプレート

| ファイル名              | 用途                           |
| ------------------ | ---------------------------- |
| `XXXMM.mqh`        | ロジック本体。勝敗記録、ロット計算関数含む        |
| `XXXMM_TestEA.mq4` | 単体テスト用のEA。サイン波的に勝敗を与えてロジック確認 |
| `XXXMM_Config.mqh` | 入力パラメータと設定フラグを分離管理（任意）       |

## 🧠 コーディング指針

* コメントは必ず日本語で記述（// 勝利時は連勝数+1 など）
* 変数名・関数名はロジックに対応させ、意味のある命名を行う
* 計算ロジックが複雑な場合は、各ブロックにコメントで「段階名」をつける

## ✅ 出力条件

* 出力形式は MQL4 構文
* ファイル分割せず、1ファイルに収めて出力しても構わない
* 変換対象のJavaコードがある場合、忠実な機能対応を優先する
* ロジックチェックに用いる `Print()` 文はコメントアウトで残す

```

---

必要に応じて、このテンプレートに**特定ロジック（例：単数列分解モンテカルロ法、連勝倍率系、Goodman式など）**を盛り込むことも可能です。  
変換対象のJavaコードや方式の詳細があれば、それに合わせた `AGENTS.md` に**カスタマイズして納品可能**です。コードを貼っていただけますか？
```
