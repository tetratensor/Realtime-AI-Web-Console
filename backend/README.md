# realtime-api-web-console（バックエンド）

AI とのリアルタイムなやり取りを行う為の実験用リポジトリのバックエンド側の実装です。

主に WebSocket でリアルタイムに AI とやり取りをする為のエンドポイントが実装されています。

## Getting Started

MacOS を利用する前提の手順になります。

### 環境変数の設定

環境変数の設定を行います。

[direnv](https://github.com/direnv/direnv) を利用すると既存の環境変数に影響を与えないので便利です。

```bash
export GEMINI_API_KEY="https://aistudio.google.com/ で発行したAPIキー"
export NIJIVOICE_API_KEY="https://platform.nijivoice.com/ で発行したAPIキー"
export OPENAI_API_KEY="https://platform.openai.com/settings/organization/api-keys で発行したAPIキー"
```

### uv のインストール

Homebrew でインストールを実施します。

```bash
brew install uv
```

### 依存 package のインストール & 仮想環境の作成

```bash
uv sync --frozen
```

### IDE に Python のインタープリターを設定（任意）

開発を効率的に進める為にご自身がお使いの IDE やエディタに Python インタープリターを設定します。

uv は Python のインタープリターも含めてバージョン管理を行う事が可能なのでローカル環境で別途 Python をインストールする必要はなく `./venv/bin/python` を指定すれば OK です。

### アプリケーションの起動

以下のコマンドを実行してアプリケーションサーバーを起動します。

```bash
make run
```

`make` コマンドが利用出来ない場合は以下を実行します。

```bash
brew install make
```

ここまで出来たら [フロントエンドのアプリケーション](https://github.com/tetratensor/realtime-api-web-console/tree/main/frontend) を起動して動作確認をします。

フロント側の環境変数は以下の通りに設定します。

```
NEXT_PUBLIC_GEMINI_REALTIME_API_SERVER_URL=ws://localhost:8000/realtime-apis/gemini
```

フロント側で正常にレスポンスが表示されれば問題なく動作しています。

## コンテナでの環境構築

[Docker Desktop](https://www.docker.com/products/docker-desktop/) もしくは [OrbStack](https://orbstack.dev/) がインストールされている場合は Docker による環境構築も可能です。

以下のコマンドでコンテナを起動します。

```bash
docker compose up --build -d
```

※ 2 回目以降は `docker compose up -d` だけで大丈夫です。

[フロントエンドのアプリケーション](https://github.com/tetratensor/realtime-api-web-console/tree/main/frontend) の `NEXT_PUBLIC_GEMINI_REALTIME_API_SERVER_URL` を以下のように設定します。

```
NEXT_PUBLIC_GEMINI_REALTIME_API_SERVER_URL=ws://localhost:5555/realtime-apis/gemini
```

フロント側で正常にレスポンスが表示されれば問題なく動作しています。

コンテナの中に入る場合は以下を実行します。

```bash
docker compose exec realtime-api-web-console-backend bash
```

これでコンテナ内でテスト等のコマンドを実行可能です。

### コンテナ内での `make` コマンド利用の注意点

一点注意点があります。

コンテナ内のカレントディレクトリは `/src` になっています。

その為、ここで `make test` 等を実行しても上手く行きません。

以下のコマンドで `/` に移動します。

```bash
cd /
```

その上で `make test` 等を実行する必要があります。

これは結構面倒だと思うのでコンテナ内で各タスクを実行する為のタスクを用意しました。

```bash
# コンテナ内でLinterを実行
make lint-container

# コンテナ内でFormatterを実行
make format-container

# コンテナ内でtestを実行
make test-container

# コンテナ内でtypecheckを実行
make typecheck-container
```

## 各コマンドの説明

`Makefile` に定義されているコマンドについて説明します。

### Linter を実行

```bash
make lint
```

コンテナ内では `make lint-container`

### Formatter を実行

```bash
make format
```

コンテナ内では `make format-container`

### テストコードの実行

```bash
make test
```

コンテナ内では `make test-container`

### typecheck の実行

```bash
make typecheck
```

コンテナ内では `make typecheck-container`
