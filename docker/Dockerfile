# ─── ビルドステージ (Stage 1) ───
FROM node:20-bookworm AS builder

# 必要なビルドツール（Rustコンパイラなど）をインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    build-essential \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Rustツールチェーンのインストール (Rust製クローラービルド用)
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
ENV PATH="/root/.cargo/bin:${PATH}"

# pnpmのインストール
RUN npm install -g pnpm

WORKDIR /app

# Puppeteerのダウンロード先をコンテナ内で持ち運べるように指定
ENV PUPPETEER_CACHE_DIR=/app/.puppeteer_cache

# 依存パッケージ情報のコピーとインストール
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile

# pnpmの制限（allowBuilds）により自動インストールがブロックされるため、手動でChromiumをダウンロードする
RUN pnpm dlx puppeteer browsers install chrome


# ソースコード全体のコピーとビルド
COPY tsconfig.json ./
COPY src/ ./src/

# ビルド実行 (TypeScriptコンパイル、Rustクローラービルド、アセットコピー)
RUN pnpm build

# 本番用のnode_modulesのみを残すためにprune
RUN pnpm prune --prod

# ─── 実行（本番）ステージ (Stage 2) ───
FROM node:20-bookworm-slim AS runner

# Puppeteer/Chromiumが動作するために必要なDebian共有ライブラリおよび日本語フォントのインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    fonts-ipafont-gothic \
    libasound2 \
    libatk-bridge2.0-0 \
    libatk1.0-0 \
    libcairo2 \
    libcups2 \
    libdbus-1-3 \
    libdrm2 \
    libexpat1 \
    libfontconfig1 \
    libgbm1 \
    libglib2.0-0 \
    libgtk-3-0 \
    libnspr4 \
    libnss3 \
    libpango-1.0-0 \
    libpangocairo-1.0-0 \
    libx11-6 \
    libx11-xcb1 \
    libxcb1 \
    libxcomposite1 \
    libxcursor1 \
    libxdamage1 \
    libxext6 \
    libxfixes3 \
    libxi6 \
    libxrandr2 \
    libxrender1 \
    libxshmfence1 \
    libxtst6 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Puppeteerが実行ステージでも同じキャッシュディレクトリを参照するように設定
ENV PUPPETEER_CACHE_DIR=/app/.puppeteer_cache

# 本番実行に必要なファイルのみをコピー
COPY --from=builder /app/package.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
# コード内の PUBLIC_DIR 参照用 ("src/public")
COPY --from=builder /app/src/public ./src/public
# ダウンロード済みの Chromium キャッシュをコピー
COPY --from=builder /app/.puppeteer_cache ./.puppeteer_cache

# データベースマウント用のディレクトリ作成と所有権変更
RUN mkdir -p /app/data && chown -R node:node /app

# 実行ユーザーを非ルートユーザーに変更
USER node

# 環境変数設定
ENV NODE_ENV=production
ENV PORT=7854

# ポート開放
EXPOSE 7854

# 起動コマンド
CMD ["node", "dist/index.js"]
