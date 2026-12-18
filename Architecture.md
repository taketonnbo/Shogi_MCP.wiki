# アーキテクチャ設計

Shogi_MCP は、将棋ルール強制の一貫性・スレッド安全性・ライセンス整合性を担保するため、厳格な **4 レイヤー + エントリポイント** 構造を採用しています。

## 1. レイヤー依存構造

```mermaid
flowchart LR
    Main["main.py<br/>起動・DI・終了管理"] --> GUI["gui<br/>(PySide6 デスクトップ UI)"]
    Main --> MCP["mcp_server<br/>(Streamable HTTP / stdio ブリッジ)"]
    Main --> App["application<br/>(対局進行・対話管理)"]
    GUI --> App
    MCP --> App
    App --> Domain["domain<br/>(純粋 Python 将棋ルールエンジン)"]
    GUI --> Domain
    MCP --> Domain
```

## 2. 各レイヤーの責務と依存制約

| レイヤー | パス | 主な責務 | 許可される依存先 |
| :--- | :--- | :--- | :--- |
| **Domain** | `src/shogi_mcp/domain/` | 盤面・駒・持ち駒・40 枚保存則・合法手生成・反則禁止・終局判定・SFEN/USI 変換 | **Python 標準ライブラリのみ**（AST テストで強制） |
| **Application** | `src/shogi_mcp/application/` | 対局ライフサイクル・排他着手・手番待機通知・対話履歴管理・イベント配信 | `domain` + Python 標準ライブラリ |
| **MCP Server** | `src/shogi_mcp/mcp_server/` | MCP SDK v2 (`MCPServer`) 全 7 ツール・内蔵 `uvicorn` ランナー・`stdio` ブリッジ | `application`, `domain`, `mcp`, `uvicorn`, `httpx` |
| **GUI** | `src/shogi_mcp/gui/` | 9×9 将棋盤・持ち駒・成り選択・チャット・MCP 状態パネル・セマンティック QSS (`theme.py`) | `application`, `domain`, `PySide6`（`mcp_server` への直接依存禁止） |
| **Entrypoint** | `src/shogi_mcp/main.py` | 各レイヤーの DI 組立・内蔵 MCP サーバ自動起動・値オブジェクト `McpConnectionInfo` 注入・安全停止 | 全レイヤー |

## 3. スレッド安全性とイベント配信設計

- **排他と直列配信（`GameApplicationService`）**:
  - `threading.RLock` + `threading.Condition` により同時着手・状態取得・新規対局の競合を排除。
  - 状態変化ごとに単調増加する `revision` を採番し、イベントをロック内で FIFO キュー（`deque`）へ積んだのち、ロック外の単一ドレインループでリスナーへ直列配信します（デッドロックと順序逆転の双方を防止）。
- **Qt メインスレッド保護（`GameSignalBridge`）**:
  - バックグラウンドの MCP スレッドから Qt ウィジェットを直接操作せず、`Qt.ConnectionType.QueuedConnection` 経由でメインスレッドへイベント転送します。
  - `_BridgeLifetime`（`self` 非強参照）による排他破棄・`QObject.destroyed` 自動購読解除・`revision` / `game_id` 照合ガードにより、旧対局イベントの遅延混入や破棄競合を防止します。
- **デザインシステム一元化（`theme.py`）**:
  - カラー定義は `src/shogi_mcp/gui/theme.py` の `THEME_TOKENS` のみに集約し、他 GUI ファイルへの Hex 直書きがないことを自動テストで継続検証しています。

詳細はリポジトリ内の [全体アーキテクチャ設計書](https://github.com/taketonnbo/Shogi_MCP/blob/main/設計/詳細設計/アーキテクチャ/全体アーキテクチャ設計書.md) を参照してください。
