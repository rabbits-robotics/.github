# ROS 2 ワークスペース

`rabbits_ws` は、ROS 2 パッケージを 1 つのワークスペースに集めるリポジトリです。
パッケージの一覧（`.repos`）と環境構築の手順を持つだけで、コードは置きません。
各パッケージの役割は `rabbits_ws` の README に一覧でまとめ、詳細は各パッケージの README に書きます（[ros2-package.md](./ros2-package.md)）。

## `.repos`

| ファイル | 置き場 | 内容 |
|---|---|---|
| `default_package_list.repos` | `rabbits_ws` | 開発用。全パッケージの `main` を追います |
| `ci.repos` | `rabbits_ws` | 同じ内容の HTTPS 版。CI が使います |
| `機体名.repos` | `rabbits_bringup` | その機体を動かすのに必要なパッケージを、実機で動いたコミットで固定したもの |

- `機体名.repos` の更新は機体のマイルストーンごとに行います（`vcs export --exact src` の出力を写します）
- 共通ライブラリは、その機体のファームウェアが submodule で参照しているものと同じコミットを指すようにします
- `beta.repos` だけは `rabbits_ws` にあります。`rabbits_bringup` ができる前の構成（パッケージ名が `attracts_*`）を保全したものです

## README テンプレート

````markdown
# rabbits_ws
[![CI](https://github.com/rabbits-robotics/rabbits_ws/actions/workflows/ci.yml/badge.svg)](https://github.com/rabbits-robotics/rabbits_ws/actions/workflows/ci.yml)

1〜2 行の説明。

## パッケージ

| パッケージ | 役割 |
|---|---|

## 使い方

clone → `vcs import` → `colcon build`。`.repos` の種類。

## 開発環境

Dev Container の準備と使い方。

## 運用上の注意

動かすときに知らないと困ること。

## ライセンス

MIT。[LICENSE](./LICENSE) を参照。
````

## ライセンス

MIT です。最も短く、著作権表示の保持だけを求めるライセンスです。
LICENSE ファイルには MIT の公式テキストをそのまま置き、著作権表示は `Rabbits Robotics` にします。
