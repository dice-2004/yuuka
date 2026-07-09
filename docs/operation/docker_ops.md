# Yuuka Dockerコンテナ 運用マニュアル

本ドキュメントは、Discord 秘書 Bot & Web 管理ダッシュボード『Yuuka』を Docker / Docker Compose 環境で本番運用するシステム管理者向けのマニュアルです。

---

## 1. ディレクトリ構造とファイル配置

プロジェクトの Docker 関連ファイルおよび本番データは、以下の構造で配置・管理します。

```
yuuka/
├── compose.yml           # コンテナオーケストレーション定義
├── docker/
│   └── Dockerfile        # 運用ビルド用マルチステージDockerfile
├── config.yaml           # 一般設定 (ホスト側・マウント対象)
├── .env                  # 機密設定 (ホスト側・マウント対象)
├── data/                 # SQLite データベースの保存先 (永続化用・マウント対象)
│   └── yuuka.db          # ユーザーデータSQLiteファイル (起動時に自動作成)
```

---

## 1.1 ネットワークスタック共有について (重要)

本プロジェクトのソースコード（`src/config.ts`）は、環境変数よりも `config.yaml` 内の設定を最優先で読み込む実装になっています。そのため、ホスト側にある `config.yaml` に `REDIS_URL: "redis://127.0.0.1:6379"` と書かれている場合、コンテナ内でも `127.0.0.1:6379` への接続が強制されます。

このコード・設定を変更せずにコンテナ化でそのまま動作させるため、`compose.yml` では **`network_mode: "service:redis"`** を採用しています。
*   **影響**: `yuuka` コンテナと `redis` コンテナは、同じネットワーク空間（`localhost / 127.0.0.1`）を共有します。
*   **注意**: アプリの公開ポート `7854` は `yuuka` 側ではなく、**`redis` サービス側の `ports` セクションに定義**されています。

---

## 2. 前提条件と初期セットアップ

### ① 必要なホスト環境
*   **Docker Engine**: v20.10 以上
*   **Docker Compose**: v2.0 以上

### ② 設定ファイルの準備
コンテナを起動する前に、プロジェクトルートに設定ファイルを配置します。

*   **`config.yaml`**: `example.yaml` からコピーして作成します。
    *   **【重要】** Docker環境で外部（ホストマシンなど）からアクセスできるようにするため、`HOST` の項目を `"0.0.0.0"` に設定してください（デフォルト値の `"127.0.0.1"` のままだと、コンテナ外からの接続が遮断され `ERR_EMPTY_RESPONSE` になります）。
    *   **【重要】** ローカル環境（`localhost`）で動作確認・検証を行う場合は、`BASE_URL` の設定を空（`""`）にするか、または `"http://localhost:7854"` に設定してください。ダミーの外部ドメイン（例: `https://example.com`）が指定されたままだと、CSRF防御機能によってBot登録などのデータ変更時に「クロスサイトからのリクエストは許可されていません。」とエラーになり拒否されます。
*   **`.env`**: `.env.example` からコピーして作成します。
    *   マスターキー `YUUKA_ENCRYPTION_SECRET` は必ず十分に長いランダムな文字列を設定してください。未設定、または空文字の場合、コンテナ起動時にプロセスが即時停止します。

### ③ データ保存ディレクトリの作成
SQLite のデータを永続化するため、ホスト側にデータ保存ディレクトリを作成します。

```bash
mkdir -p data
```
> [!IMPORTANT]
> コンテナ内のプロセスは非ルートユーザー `node`（UID: 1000, GID: 1000）で実行されます。Docker Compose はマウント時にディレクトリが存在しない場合、root 所有で自動作成してしまい、コンテナ内から書き込めずパーミッションエラー (`EACCES: permission denied`) が発生します。必ず事前にホスト側でディレクトリを作成してください。

---

## 3. 日常のコンテナ操作

すべての操作は、プロジェクトルート（`compose.yml` があるディレクトリ）で実行します。

### 起動 (バックグラウンド実行)
```bash
docker compose up -d
```

### 停止
```bash
docker compose down
```
※ `down` を行っても、マウントされた `data/` ディレクトリ内の SQLite データベースや、Redis の `redis_data` ボリュームのデータは削除されません。

### 再起動
```bash
docker compose restart
```

### ステータス確認
```bash
docker compose ps
```

### ログの監視 (リアルタイム)
```bash
# アプリケーションおよびRedisのログを同時に追う
docker compose logs -f

# アプリケーションコンテナのみのログを表示
docker compose logs -f yuuka
```

---

## 4. メンテナンスとアップデート

リポジトリから最新のソースコードを取り込み、システムをアップデートする手順です。

```bash
# 1. 最新のコードをプル
git pull origin main

# 2. イメージの再ビルドとコンテナの再起動（ダウンタイムを最小限に抑える）
docker compose up -d --build
```
> [!NOTE]
> `docker compose up -d --build` は、イメージの再ビルドが成功した後にコンテナを入れ替えて起動するため、ビルド中の停止時間をゼロに抑えることができます。

---

## 5. データのバックアップとリストア

運用において最も重要なデータのバックアップ手順です。本システムには以下の2つのデータストレージがあります。

1.  **SQLite データベース (`data/yuuka.db`)**: ユーザーの会話履歴、ToDo、家計、パスワードマネージャなど全データが含まれる最重要ファイル。
2.  **Redis キャッシュ / セッション**: 会話の直近コンテキストやWebセッション。

### ① SQLite のバックアップ (コールドバックアップ)
安全にバックアップを採取するため、一時的にコンテナを停止してコピーします。

```bash
# 1. コンテナを一時停止
docker compose stop yuuka

# 2. DBファイルを退避 (日付を付与)
cp data/yuuka.db data/yuuka.db.backup_$(date +%Y%m%d_%H%M%S)

# 3. コンテナを起動
docker compose start yuuka
```

### ② SQLite のバックアップ (オンラインバックアップ)
サービスを停止させずにバックアップを取りたい場合は、コンテナ内で SQLite の `.backup` コマンドを実行します。

```bash
docker compose exec yuuka sqlite3 data/yuuka.db ".backup 'data/yuuka_backup.db'"
# 生成されたファイルをホスト側の安全な場所に退避
mv data/yuuka_backup.db /path/to/backup/yuuka.db.$(date +%Y%m%d)
```

### ③ SQLite のリストア (復元手順)
```bash
# 1. アプリコンテナを停止
docker compose stop yuuka

# 2. 破損した/古い DB ファイルをバックアップから差し替え
cp /path/to/backup/yuuka.db.xxxx data/yuuka.db

# 3. データベースファイルの所有権を UID 1000 (node) に設定
# (root所有になっているとコンテナ起動後に書き込めずクラッシュします)
chown 1000:1000 data/yuuka.db

# 4. アプリコンテナを起動
docker compose start yuuka
```

---

## 6. トラブルシューティング

### ① `EACCES: permission denied, open 'data/yuuka.db'` エラーで起動しない
*   **原因**: ホストの `./data` ディレクトリ、または `./data/yuuka.db` ファイルの所有権・権限が適切でなく、コンテナ内の `node` ユーザー (UID: 1000) が書き込めなくなっています。
*   **対策**: ホスト側で以下のコマンドを実行し、所有権を調整します。
    ```bash
    sudo chown -R 1000:1000 ./data
    ```

### ② Puppeteer (Chromium) の動作エラー / ブラウザ自動操作が失敗する
*   **原因**: コンテナ環境の制約や、必要な共有ライブラリがロードできていない、もしくは Chrome のサンドボックス制限に引っかかっています。
*   **対策**:
    *   `docker compose logs yuuka` で `No usable sandbox` などのエラーが出ている場合、Docker ホスト側で非特権ユーザーのユーザーネームスペースが制限されている可能性があります。
    *   システムを一時的に `--no-sandbox` オプションで動かす必要がある場合、Puppeteer起動オプションを調整するか、Dockerホストのカーネル設定を確認します。

### ③ Redis 接続エラーで起動がループする
*   **原因**: Redis コンテナが起動していない、あるいはヘルスチェックが通っていません。
*   **対策**:
    *   `docker compose ps` で `yuuka-redis` が `healthy` になっているか確認します。
    *   Redis 側のログを確認します: `docker compose logs redis`
    *   Redis の永続化データファイルが破損している場合は、一度ボリュームを削除して再作成します（セッションは切れますが、SQLite側のデータは無事です）。
        ```bash
        docker compose down
        docker volume rm yuuka_redis_data
        docker compose up -d
        ```

### ④ `YUUKA_ENCRYPTION_SECRET` 関連の起動エラー
*   **原因**: `.env` ファイルにマスターキーが定義されていない、または環境変数がコンテナに渡されていません。
*   **対策**:
    *   `.env` 内に `YUUKA_ENCRYPTION_SECRET=...` の行が存在し、コメントアウトされていないか確認してください。
    *   `compose.yml` 内の `volumes` のバインド指定で、正しいパスの `.env` が `/app/.env` にマウントされているか確認してください。
