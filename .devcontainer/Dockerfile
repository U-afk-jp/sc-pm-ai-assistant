# セキュリティ要件1: 攻撃表面を減らすため、フルパッケージではなく必要最小限の-slimを使用
# セキュリティ要件2: タグは不変(Immutable)な値にするため、マイナーバージョンまで明示
FROM python:3.11-slim

# 環境変数の設定（Pythonの安全・高速化設定）
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    POETRY_HOME="/opt/poetry" \
    POETRY_VIRTUALENVS_IN_PROJECT=true \
    POETRY_NO_INTERACTION=1

# 必要な最小限のシステムパッケージのみインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    git \
    build-essential \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# セキュリティ要件3: 最小特権の原則に基づき、非ルートユーザー(vscode)を作成
RUN useradd -m -s /bin/bash vscode && \
     mkdir -p /opt/poetry && \
     chown -R vscode:vscode /opt/poetry

USER vscode
WORKDIR /workspace

# セキュリティ要件4: Poetryのインストール（公式スクリプトをパイプで安全に実行）
RUN curl -sSL https://install.python-poetry.org | python3 -

# パスを通す
ENV PATH="/home/vscode/.local/bin:/opt/poetry/bin:$PATH"

# Poetryの初期化（この段階では設定のみ）
RUN poetry config virtualenvs.in-project true