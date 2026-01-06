# My Developer Dotfiles & AI Rules

このリポジトリには、私の開発環境設定と、AIアシスタント（Claude, Cursor, VSCode等）へ指示するためのルールファイルが含まれています。

## 📁 構成

- **`.cursorrules`**: 
    - AIエージェントがプロジェクトを開く際に自動的に読み込むルールファイルです。
    - 使用ツール（`uv`, `Volta`, `OrbStack`）や禁止事項（`pip`, `nvm`の不使用）を定義しています。
    - 各プロジェクトのルートディレクトリに配置するか、シンボリックリンクを張って使用します。

## 🛠 環境・ツール

- **OS**: macOS (Apple Silicon)
- **Language Management**: Python (`uv`), Node.js (`Volta`)
- **Container**: OrbStack (Docker compatible)
- **CLI Tools**: `jq`, `tree`, `yt-dlp`, `ffmpeg`, `gh`, `tesseract`
- **AI/LLM**: Claude, ChatGPT, Ollama, LM Studio

## 🚀 使い方

新しくプロジェクトを開始する際、以下の手順で設定を適用します。

### A. シンボリックリンクを張る（推奨）
リポジトリを `~/dotfiles` にクローンした場合、プロジェクトのルートで以下を実行してください。

```bash
# プロジェクトのルートディレクトリにいる状態で実行
ln -s ~/dotfiles/.cursorrules .cursorrules
```
※ これで、GitHubのファイルを更新すれば、すべてのプロジェクトで一斉にルールを変更できます。

### B. コピーする
特定のプロジェクトだけルールを変えたい場合は、単にコピーします。
```bash
cp ~/dotfiles/.cursorrules .
```

## 📝 更新履歴

- **v1.0** (2026-01-07): Initial commit. Added uv, Volta, and OrbStack rules.
