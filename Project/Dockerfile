FROM node:20-bullseye

# ripgrep を同梱しない設定（警告回避用）
ENV USE_BUILTIN_RIPGREP=0

# npm のグローバルプレフィックスを node ユーザーのホーム配下に移動
RUN mkdir -p /home/node/.npm-global && chown -R node:node /home/node/.npm-global

# PATH はラッパー優先: ~/.local/bin を先頭に置き、次に npm-global
ENV PATH="/home/node/.local/bin:/home/node/.npm-global/bin:${PATH}"

USER node

# グローバルインストールをユーザー権限で実行
RUN npm config set prefix /home/node/.npm-global
RUN npm install -g @anthropic-ai/claude-code@latest || true

RUN npm install -g @openai/codex@latest

WORKDIR /project
