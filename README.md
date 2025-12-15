# secure-dotenvx example

この `example/` は、dotenvx + devcontainer + docker-compose で「AI に鍵を渡さない」構成を最小限で再現するためのサンプルです。

## 構成
```
example/
├─ secrets/.env.keys         # 復号鍵（ホストのみ。Project にはマウントしない）
├─ Project/
│  ├─ app/
│  │  ├─ .env                # dotenvx で暗号化した値を置く（サンプルはダミー）
│  │  ├─ .envrc              # ../secrets/.env.keys から鍵を export
│  │  ├─ package.json
│  │  └─ scripts/hello.js
│  ├─ docker-compose.yml
│  └─ .devcontainer/devcontainer.json
└─ bin/
   ├─ claude                 # DOTENV_PRIVATE_KEY_* を削除するラッパー
   └─ codex                  # 同上
```

## 使い方の流れ
1. `cd example/Project/app` で `.env` を用意し、`npx dotenvx encrypt -f .env` を実行して暗号化鍵（`DOTENV_PRIVATE_KEY_*`）を生成する。
2. 生成された鍵を `example/secrets/.env.keys` に記入する（このファイルは Project にはマウントしない）。
3. `cd example/Project/app && direnv allow` でホストシェルに鍵を export。
4. ホストで `npx dotenvx run -f .env -- npm run dev` を実行し、復号できることを確認。
5. `code example/Project` など、鍵を持ったシェルから devcontainer を起動する。
6. `PATH=~/Project/ZennDocs/example/bin:$PATH` のようにラッパーを PATH 先頭に置いてから Claude / Codex を起動する。

### ラッパーのパス調整について
- デフォルトの実体パスは `REAL_CLAUDE="/home/node/.npm-global/bin/claude"`、`REAL_CODEX="/home/node/.npm-global/bin/codex"` にしてあります。環境に合わせて修正してください。

> `.env` はサンプルのダミー値です。実際には `dotenvx encrypt -f .env` を実行して暗号化済みの `.env` と `.env.keys` を自分の鍵で用意してください。
