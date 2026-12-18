# インストール・MCP 接続ガイド

## 1. 動作環境

- **OS**: Windows 10 / 11（64bit）
- **前提ソフトウェア**: 不要（Python や開発ツールの手動構築は不要です）

---

## 2. インストール方法

### 方法 A: Windows インストーラー（推奨）

1. [GitHub Releases（最新版）](https://github.com/taketonnbo/Shogi_MCP/releases/latest) から `Shogi_MCP-Setup-<version>.exe` をダウンロードします。
2. ダウンロードしたインストーラーを実行します。
   - **SmartScreen 警告が出た場合**: 未署名のオープンソース配布物のため警告が表示されることがあります。「詳細情報」→「実行」で続行できます。
3. ウィザードに従ってインストールします（既定では一般ユーザー権限で `%LOCALAPPDATA%\Programs\Shogi_MCP` へ導入されます）。
4. スタートメニューの **Shogi_MCP** からアプリを起動します。

### 方法 B: ポータブル ZIP 版（インストール不要）

1. [GitHub Releases](https://github.com/taketonnbo/Shogi_MCP/releases/latest) から `Shogi_MCP-<version>-win-x64.zip` をダウンロードします。
2. 任意のフォルダへ展開し、`Shogi_MCP.exe` を起動します。

### SHA-256 チェックサム検証（任意）

```powershell
Get-FileHash .\Shogi_MCP-Setup-0.1.0.exe -Algorithm SHA256
```

出力されたハッシュ値が、同リリースの `SHA256SUMS.txt` に記載された値と一致することを確認してください。

---

## 3. MCP クライアント接続設定

Shogi_MCP を起動すると内蔵 MCP サーバが既定で `http://127.0.0.1:8765/mcp` に自動起動し、画面右下の **「MCP 接続状態」** パネルに稼働状態・接続 URL・`stdio` ブリッジコマンドが表示されます。

### Streamable HTTP 対応クライアント

```json
{
  "mcpServers": {
    "shogi-mcp": {
      "url": "http://127.0.0.1:8765/mcp"
    }
  }
}
```

### `stdio` 専用クライアント（Claude Desktop 等）

```json
{
  "mcpServers": {
    "shogi-mcp": {
      "command": "C:\Users\<UserName>\AppData\Local\Programs\Shogi_MCP\shogi-mcp-bridge.exe",
      "args": ["--url", "http://127.0.0.1:8765/mcp"]
    }
  }
}
```

---

## 4. トラブルシューティング

| 症状 | 原因と対処 |
| :--- | :--- |
| MCP 接続状態が「停止中（ポート使用中）」になる | 既に別プロセスがポート `8765` を使用しています。`Shogi_MCP.exe --port 8766` のように別ポートを指定して起動し、クライアント側 URL も合わせてください。 |
| `shogi-mcp-bridge.exe` が即終了する | `Shogi_MCP.exe` が未起動、または指定 URL のポートが異なっています。先に `Shogi_MCP.exe` を起動して画面右下の接続先 URL を確認してください。 |
| ループバック以外のホスト指定がエラー（終了コード 2）になる | セキュリティ保護（`CN-APP-INV-002`）により、既定では `127.0.0.1` / `localhost` / `::1` のみ許可されています。明示的に外部バインドが必要な場合のみ `--allow-external` を併用してください。 |
