# 開発環境構築

## 概要

- dirac_caspt2では4種類の環境構築の方法を用意しています
- どの環境構築でも以下の手順は共通で行う必要があります
  - リポジトリをフォークする
  - トピックブランチを作る

### GitHubのCodespacesを用いる方法
 - GitHubアカウント以外は必要なものはありません
 - 以下の手順を踏めば使用できます
    - リポジトリをフォークする
    - トピックブランチを作る
    - トピックブランチに移動する
    - Code → Codespacesから新しいCodespacesを作成する
    - 数分待つ

https://github.com/RQC-HU/dirac_caspt2/assets/103017367/36874fea-e47e-4afd-a7f9-6458782c8a39

### VSCodeのdevcontainerを用いる方法
  - Docker, docker compose, VSCodeが必要です。詳しくは[VSCode公式チュートリアル](https://code.visualstudio.com/docs/devcontainers/containers#_getting-started)を参照してください
  - 以下の手順を踏めば使用できます
    - リポジトリをフォークする
    - トピックブランチを作る
    - フォークしたリポジトリをcloneする
    - トピックブランチに移動する
    - Code → Codespacesから新しいCodespacesを作成する
    - 数分待つ

https://github.com/RQC-HU/dirac_caspt2/assets/103017367/8e98e1d2-8ef2-45b4-9852-023b035867cc

### docker composeを用いる方法
  - [Docker](https://www.docker.com/), docker-compose が必要です。[docker composeの公式インストールマニュアル](https://docs.docker.com/compose/install/)を参照してください
  - 以下の手順を踏めば使用できます
    - リポジトリをフォークする
    - トピックブランチを作る
    - フォークしたリポジトリをcloneする
    - トピックブランチに移動する
    - .devcontainerディレクトリに移動する
    - docker compose up -d build でコンテナをビルドする
    - docker exec -it dirac-caspt2 /bin/bash でコンテナに入る
    - 適当なエディタをインストールする

https://github.com/RQC-HU/dirac_caspt2/assets/103017367/9e4bf3fc-8047-4aa3-b523-723ef99d112e

### 開発環境を手動で用意する方法
  - [README.mdのrequirements](https://github.com/RQC-HU/dirac_caspt2?tab=readme-ov-file#prerequisites-for-build)すべてのセットアップが必要です
