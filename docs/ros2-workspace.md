# ROS 2 ワークスペース

ROS 2 パッケージは `rabbits_役割` の名前でリポジトリを分け（例: `rabbits_bridge`、`rabbits_msgs`）、`rabbits_ws` で 1 つのワークスペースに集めます。
`rabbits_ws` はパッケージの一覧（`.repos`）と環境構築の手順を持つだけで、コードは置きません。
各パッケージの役割と責務は `rabbits_ws` の README に一覧でまとめ、詳細は各パッケージの README に書きます。

## `.repos`

| ファイル | 置き場 | 内容 |
|---|---|---|
| `default_package_list.repos` | `rabbits_ws` | 開発用。全パッケージの `main` を追います |
| `ci.repos` | `rabbits_ws` | 同じ内容の HTTPS 版。CI が使います |
| `機体名.repos` | `rabbits_bringup` | その機体を動かすのに必要なパッケージを、実機で動いたコミットで固定したもの |

- `機体名.repos` の更新は機体のマイルストーンごとに行います（`vcs export --exact src` の出力を写します）
- 共通ライブラリは、その機体のファームウェアが submodule で参照しているものと同じコミットを指すようにします
- `beta.repos` だけは `rabbits_ws` にあります。`rabbits_bringup` ができる前の構成（パッケージ名が `attracts_*`）を保全したものです

## 機体固有の設定

機体管理リポジトリには置かず、ROS 2 パッケージの側に機体名を付けて置きます。

| 内容 | 置き場 |
|---|---|
| URDF、メッシュ | `rabbits_description`（`urdf/機体名/`、`meshes/機体名/`） |
| 各ノードのパラメータ | そのノードを持つパッケージの `config/`（例: `rabbits_bridge` の `config/gamma.yaml`） |
| パッケージを組み合わせて機体を動かす launch | `rabbits_bringup`（`機体名.launch.py`） |

各パッケージは自分の役割に閉じ、組み合わせは `rabbits_bringup` が持ちます。

## ライセンス

MIT です。最も短く、著作権表示の保持だけを求めるライセンスです。
LICENSE ファイルには MIT の公式テキストをそのまま置き、著作権表示は `Rabbits Robotics` にします。
