# Shogi_MCP Wiki

**Shogi_MCP** は、MCP（Model Context Protocol）サーバを通じて AI エージェントと自然に対話しながら本将棋を遊べる Windows 向けスタンドアロンデスクトップアプリケーションです。

- **最新リリース（Windows インストーラー / ポータブル版）**: [GitHub Releases](https://github.com/taketonnbo/Shogi_MCP/releases/latest)
- **リポジトリ**: [taketonnbo/Shogi_MCP](https://github.com/taketonnbo/Shogi_MCP)
- **ライセンス**: MIT License（GUI は PySide6 / Qt 6 を LGPL-3.0 動的リンク構成で利用）

---

## Wiki ページ一覧

| ページ | 内容 |
| :--- | :--- |
| [インストール・MCP 接続ガイド](Installation-and-MCP-Setup) | Windows インストーラー / ポータブル版の導入、Streamable HTTP・`stdio` ブリッジ接続、トラブルシューティング |
| [アーキテクチャ設計](Architecture) | 4 レイヤー構造（`domain` / `application` / `mcp_server` / `gui`）、依存境界、Qt × MCP スレッド安全性 |
| [開発ガイド・CLDD 運用](Development-Guide) | 開発環境構築（Python 3.13 / `uv`）、テスト、CLDD 原典保護・異本同期・品質ゲート・ブランチ運用 |
| [MCP ツールリファレンス](MCP-Tools-Reference) | 全 7 MCP ツール仕様、話しかけ不要の自動手番引き継ぎフロー、ローカル閉域セキュリティ制約 |
| [リリース・パッケージング](Release-and-Packaging) | `release/vX.Y.Z` リリースフロー、PyInstaller `--onedir`・Inno Setup 6・ライセンス自動検証・GitHub Releases 自動公開 |

---

## プロジェクト品質・設計ハイライト

- **原典要件（Canon）全 48 要件 ID 100% 適合**: `APP` (8) / `DOM` (5) / `RULE` (13) / `MCP` (12) / `PLAY` (10) の全要件を独立コンテキスト校合で `Matched` 確認済み。
- **純粋 Python 将棋ルールエンジン**: 外部 GPL 将棋ライブラリに依存せず、40 枚保存則・合法手生成・成り／強制成り・二歩・打ち歩詰め・王手放置・千日手／連続王手の千日手判定を厳密に強制。
- **非ブロッキング自動応答対局**: GUI メインスレッド（PySide6）と内蔵 MCP バックグラウンドスレッド（`uvicorn` / `asyncio`）を疎結合に分離し、人間の着手後に話しかけなしで AI エージェントが自動応答。
