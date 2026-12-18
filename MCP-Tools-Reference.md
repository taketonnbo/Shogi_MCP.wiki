# MCP ツールリファレンス

Shogi_MCP は MCP Python SDK v2（`mcp.server.mcpserver.MCPServer`）を用いて、AI エージェント向けに **7 つのツール** を公開しています。盤面改ざん・手番スキップ・強制勝利・進行中対局の無断リセットを行うツールは一切公開していません（`CN-MCP-INV-001`）。

## 1. 公開ツール一覧

| ツール名 | 主な引数 | 概要 |
| :--- | :--- | :--- |
| `get_game_state` | なし | 人間可読盤面（`board_text`）・標準 `sfen`・双方持ち駒・手番・経過手数・直前手・ステータス・終局結果・直近対話履歴を返却 |
| `get_legal_moves` | なし | 現在局面の全合法手を決定論的ソート済み USI 配列（`legal_moves`）および件数（`count`）で返却（終局後は 0 件） |
| `make_move` | `move_usi: str`, `comment: str = ""` | エージェント手番で USI 指し手を検証・適用。非合法手・手番違反・終局後は局面を変えず `accepted: false`・拒否理由・`error_code`・現在局面の全合法手一覧を返却（ガイド付き再試行） |
| `resign` | `comment: str = ""` | エージェントが投了し、エージェントの負けとして終局を確定 |
| `wait_for_turn` | `timeout_sec: float = 120.0`, `expected_game_id: int \| None = None` | エージェントの手番到来まで非ブロッキング待機。人間の着手直後またはエージェント先手開始時に最新局面・全合法手・直前の人間コメントを自動返却 |
| `send_chat_message` | `text: str` | 対話チャットへメッセージを送信（局面・持ち駒・手番・結果には一切非干渉） |
| `get_chat_messages` | `limit: int = 20` | 対話履歴を時系列順で取得 |

## 2. 話しかけ不要の自動応答対局フロー

```mermaid
sequenceDiagram
    participant Human as 利用者 (GUI)
    participant App as GameApplicationService
    participant MCP as EmbeddedMcpServer
    participant Agent as AI エージェント

    Agent->>MCP: wait_for_turn(timeout_sec=120)
    MCP->>App: wait_for_agent_turn()（非ブロッキング待機）
    Human->>App: 盤面クリックで合法手を着手
    App-->>MCP: Condition.notify_all() -> TURN_ARRIVED
    MCP-->>Agent: 最新局面 + 全合法手 + 人間の直前発言を自動返却
    Agent->>MCP: make_move(move_usi="3c3d", comment="3四歩と角道を開けます。")
    MCP->>App: apply_move(AGENT, "3c3d", comment=...)
    App-->>Human: GameSignalBridge 経由で盤面・手番・チャットを追加操作なし自動更新
    Agent->>MCP: 次の wait_for_turn() へ即座に移行
```

## 3. `wait_for_turn` の安全解除ステータス

待機中に以下の事象が発生した場合、ハングせず即座に明確なステータスで解除されます（`CN-MCP-008`, `CN-MCP-INV-004`）。

- `turn_arrived`: エージェントの手番が到来（人間の着手またはエージェント先手開始）
- `game_finished`: 待機中に対局が終局
- `game_restarted`: 待機中に新規対局が開始
- `server_shutdown`: アプリ／内蔵 MCP サーバが終了
- `cancelled`: クライアントから待機キャンセル
- `timeout`: 指定 `timeout_sec`（上限 300 秒）に到達

## 4. ネットワーク閉域セキュリティ境界

- 内蔵サーバ（`EmbeddedMcpServer`）および `stdio` ブリッジ（`shogi-mcp-bridge`）は既定でローカルループバック（`127.0.0.1` / `localhost` / `::1`）のみを許可し、外部ホストへの無断バインド・接続を拒否します（`CN-APP-002`, `CN-APP-INV-002`）。
- Windows 環境では `SO_EXCLUSIVEADDRUSE` により同一ポートの重複バインドを防止します。
