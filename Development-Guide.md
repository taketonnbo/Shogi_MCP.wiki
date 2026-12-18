# 開発ガイド・CLDD 運用

## 1. 開発環境のセットアップ

- **必要ツール**: Python 3.13+、`uv`、Git、GitHub CLI (`gh`)、Windows（インストーラー実ビルド時は Inno Setup 6）

```powershell
# 1. リポジトリのクローン
git clone https://github.com/taketonnbo/Shogi_MCP.git
cd Shogi_MCP

# 2. 依存パッケージの同期
uv sync --frozen

# 3. デスクトップアプリの起動（開発モード）
uv run shogi-mcp
```

## 2. 品質チェック・テストコマンド

### 統合検証ループ（PR 作成前に必須）

```powershell
python .cldd/tools/verify_loop.py --full --base "develop" --prefer-origin-base
```

以下の **全 8 ゲート** を一括検証します。

| ゲート | 検証内容 |
| :--- | :--- |
| `canon-guard` | 確定済み原典（`設計/原典/`）の無断改変禁止・3 桁要件 ID 整合検証 |
| `spec-sync` | `設計/spec_map.json` に基づく異本仕様書の同期確認・リンク切れ検証 |
| `commit-messages` | Conventional Commits + Issue 番号 `(#<N>)` 記載チェック |
| `ruff-check` | Python 静的 Lint（`E, F, I, UP, B, SIM, W`） |
| `ruff-format` | コードフォーマット一致検証 |
| `mypy` | `strict = true` 静的型チェック（`src` / `tests` / `scripts`） |
| `pytest` | 単体・MCP 結合・GUI E2E テスト一式（`QT_QPA_PLATFORM=offscreen` ヘッドレス実行） |
| `license-check` | `scripts/check_licenses.py` による GPL-only / AGPL / SSPL 依存排除検証（`CN-APP-004`） |

### 個別コマンド例

```powershell
$env:QT_QPA_PLATFORM = "offscreen"
uv run pytest tests/unit
uv run pytest tests/integration
uv run pytest tests/gui
uv run ruff check .
uv run mypy src tests scripts
```

---

## 3. CLDD（校合駆動開発）運用ルール

本プロジェクトは **CLDD（Collation-Driven Development）** で開発・保守されています。

1. **原典（Canon：`設計/原典/`）は Read-Only**:
   - 要件定義・不変条件の正本であり、AI エージェントや通常 PR での直接改変は禁止されています（`canon-guard` で強制）。
   - 要件改定が必要な場合は `設計/原典_draft/` へ RFC を出力し、開発オーナーの承認を経て昇格します。
2. **異本（Variant：`設計/基本設計/`・`設計/詳細設計/`）は常に As-Is 同期**:
   - コード変更時は `設計/spec_map.json` に対応する基本設計・詳細設計・UI 仕様書を実実装と一致させます。
3. **ブランチ戦略とワークツリー運用**:
   - 開発統合ブランチは `develop`、本番リリースブランチは `main` です（`develop` での直接開発は禁止）。
   - 作業時は専用ワークツリーを作成します：
     ```powershell
     python .cldd/tools/worktree_manager.py create --issue <Issue番号> --branch "feat/<Issue番号>-<desc>" --base "develop"
     ```
   - 大規模機能は `epic/<Epic番号>-<desc>` 統合ブランチ配下で子 Issue PR を直列マージし、統合検証・独立レビュー・CI PASS を経て `develop` へ統合します。
   - リリース時は `develop` から `release/vX.Y.Z` を切って検証し、`main` へマージ後に `vX.Y.Z` タグを発行します。
