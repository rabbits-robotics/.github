# ROS 2 パッケージ

ROS 2 パッケージは `rabbits_役割` の名前でリポジトリを分けます（例: `rabbits_bridge`、`rabbits_msgs`）。
`rabbits_ws` で 1 つのワークスペースに集めて使います（[ros2-workspace.md](./ros2-workspace.md)）。

## 機体固有の設定

機体管理リポジトリには置かず、ROS 2 パッケージの側に機体名を付けて置きます。

| 内容 | 置き場 |
|---|---|
| URDF、メッシュ | `rabbits_description`（`urdf/機体名/`、`meshes/機体名/`） |
| 各ノードのパラメータ | そのノードを持つパッケージの `config/`（例: `rabbits_bridge` の `config/gamma.yaml`） |
| パッケージを組み合わせて機体を動かす launch | `rabbits_bringup`（`機体名.launch.py`） |

各パッケージは自分の役割に閉じ、組み合わせは `rabbits_bringup` が持ちます。

## README テンプレート

ノードを持たないパッケージは「インターフェース」を省きます。
「構成」の表の 1 列目は、パッケージが持つものに合わせて「ノード」「launch」「メッセージ」などに替えます。

````markdown
# パッケージ名
[![CI](https://github.com/rabbits-robotics/パッケージ名/actions/workflows/ci.yml/badge.svg)](https://github.com/rabbits-robotics/パッケージ名/actions/workflows/ci.yml)

パッケージの 1〜2 行の説明。

## 構成

| ノード | 役割 |
|---|---|

## インターフェース

### ノード名

| 向き | トピック | 型 | 内容 |
|---|---|---|---|

| パラメータ | 既定 | 内容 |
|---|---|---|

## 使い方

launch のコマンドと引数。

## ビルド・テスト

```bash
colcon build --packages-up-to パッケージ名
colcon test --packages-select パッケージ名
colcon test-result --verbose
```

## 運用上の注意

動かすときに知らないと困ること。

## 設計方針

現在の方針と、その理由。

## ライセンス

MIT。[LICENSE](./LICENSE) を参照。
````

## ライセンス

MIT です。最も短く、著作権表示の保持だけを求めるライセンスです。
LICENSE ファイルには MIT の公式テキストをそのまま置き、著作権表示は `Rabbits Robotics` にします。
