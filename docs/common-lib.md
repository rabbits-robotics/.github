# 共通ライブラリ

機体をまたいで使うライブラリのリポジトリです。`rabcl` はファームウェアと ROS 2 の両方から、`rabcl_esp32` は ESP32 のファームウェアから、`rabcl_m5` は M5Stack の製品を使うファームウェアから使います。
機体をまたいで使うものだけを入れます。機体固有の設定値（CAN ID、ゲインなど）は機体側に置きます。

## 置くもの

| 内容 | 置き場 |
|---|---|
| ライブラリ本体 | `include/` / `src/` |
| テスト | `test/` |
| 設計判断の記録 | `docs/` |

## 依存の形

機体やマイコンが変わっても同じコードを使い、開発を速くし、直す場所を 1 か所にするために、コードを 3 段に分けます。

- 機体が変わっても、上の 2 段はそのまま使えます。書くのは固有のコードだけです
- マイコンが変わっても、`rabcl` はそのまま使えます
- `rabcl` は PC のテストと偽ファームでも動くので、実機なしで確かめられます

いちばん上が `rabcl`、その下が `rabcl_*`、いちばん下が固有のコード（各ファームウェアと ROS 2 のパッケージ）です。矢印は依存の向きです。

```
rabcl
  ▲
rabcl_esp32 / rabcl_m5 / rabcl_ros2
  ▲
各ファームウェア / ROS 2 のパッケージ
```

| 段 | 内容 |
|---|---|
| `rabcl` | マイコンにも OS にも依らない計算と判断 |
| `rabcl_*` | マイコン、製品、ROS 2 に合わせた部分 |
| 各ファームウェアと ROS 2 のパッケージ | 固有のコード |

- 依存は下から上への一方向です。`rabcl` は、ほかのどれにも依存しません
- `rabcl_*` は `rabcl` に依存してかまいません。`rabcl_ros2` は、メッセージの定義だけを持つ `rabbits_msgs` にも依存します
- 固有のコードは `rabcl_*` と `rabcl` の両方を使えます。`rabcl_*` を通さず、`rabcl` に直接依存してもかまいません

コードを足すときは、次の表で置き場所を決めます。

| 内容 | 置き場 |
|---|---|
| 計算、判断、通信の中身の組み立てと解釈 | `rabcl` |
| FreeRTOS や ESP-IDF を使うもの | `rabcl_esp32` |
| M5Stack の製品の配線と IC に依るもの | `rabcl_m5` |
| ROS 2 のメッセージとの変換 | `rabcl_ros2` |
| 機体の値、関節の一覧、その機体だけの制御 | 各ファームウェア |

## テスト

共通ライブラリ（rabcl、rabcl_ros2、rabcl_esp32、rabcl_m5 など）には必ずユニットテストを書き、CI で実行します。
複数の機体・ファームウェア・ROS 2 から使われるため、1 つの変更の影響範囲が大きいからです。
マイコンの API に依存する部分は `test/fakes/` に偽物を置いて差し替え、実機なしで論理を検証します（rabcl_esp32 が例）。実機でしか確認できないことは `examples/` に動作確認用のプロジェクトを置きます。

README の 2 行目（タイトルの直下）に CI のステータスバッジを置きます。

## 参照のされ方

| 参照元 | 参照方法 |
|---|---|
| ファームウェア | git submodule |
| ROS 2 | `rabbits_ws` の `default_package_list.repos`（`main` を追う）と、`rabbits_bringup` の `機体名.repos` |

submodule と `機体名.repos` はコミットを固定して参照します。タグを打つかどうかは参照側の都合で決めます。

## README テンプレート

````markdown
# ライブラリ名

ライブラリの 1〜2 行の説明。

## 構成

| ディレクトリ | 内容 |
|---|---|
| `component/` | モータ、センサのドライバ |
| `controller/` | 制御器 |
| `interface/` | 通信のフレーム定義 |
| `utils/` | |

## 使い方

### ファームウェアから

```bash
git submodule add https://github.com/rabbits-robotics/ライブラリ名.git lib/ライブラリ名
```

### ROS 2 から

`rabbits_ws` の `default_package_list.repos` と、`rabbits_bringup` の `機体名.repos` に追加する。

## ビルド・テスト

```bash
colcon build --packages-select ライブラリ名
colcon test --packages-select ライブラリ名
```

## 設計方針

現在の方針と、その理由。

- 機体固有の値は持たない。機体をまたいで使うため

## ライセンス

MIT。[LICENSE](./LICENSE) を参照。
````

## ライセンス

MIT です。最も短く、著作権表示の保持だけを求めるライセンスです。
LICENSE ファイルには MIT の公式テキストをそのまま置き、著作権表示は `Rabbits Robotics` にします。
