# リリース・パッケージング

## 1. リリースブランチと公開フロー

```mermaid
flowchart LR
    DEV["develop<br/>(開発統合)"] --> REL["release/vX.Y.Z<br/>(リリース検証)"]
    REL -->|"CI / Windows Installer Build PASS<br/>Release PR"| MAIN["main<br/>(本番リリース)"]
    MAIN -->|"git tag -a vX.Y.Z<br/>git push origin vX.Y.Z"| CI["GitHub Actions<br/>installer.yml"]
    CI --> GHREL["GitHub Releases<br/>Setup.exe + win-x64.zip + SHA256SUMS.txt"]
```

### リリース実行手順

1. `pyproject.toml` の `version` と `packaging/installer/shogi_mcp.iss` の既定バージョンが一致していることを確認します（単体テスト `test_packaging_and_licenses.py` でも自動検証されます）。
2. 最新 `origin/develop` から `release/vX.Y.Z` ブランチを作成して Push します。
3. `release/vX.Y.Z` で `CI / verify` および `Windows Installer Build / build-installer` が PASS することを確認し、`main` 向けリリース PR をマージします。
4. `main` のマージコミットに対して注釈付きタグ `vX.Y.Z` を作成・Push します。
   ```powershell
   git tag -a v0.1.0 origin/main -m "Release Shogi_MCP v0.1.0"
   git push origin v0.1.0
   ```
5. `.github/workflows/installer.yml` の `build-installer` ジョブが以下を実行し、合格後に最小権限分離された `publish-release` ジョブが GitHub Releases へ自動公開します。
   - タグ名（`v<version>`）と `pyproject.toml` バージョンの一致検証
   - GPL-only 禁止チェック（`scripts/check_licenses.py`）
   - PyInstaller `--onedir` ビルド（`Shogi_MCP.exe` + `shogi-mcp-bridge.exe`）
   - ライセンス自動収集（`scripts/collect_licenses.py`：`LICENSE` + `THIRD_PARTY_LICENSES.txt` + `licenses/qt-lgpl-3.0/{LGPL-3.0-only.txt,GPL-3.0-only.txt}` + 全ランタイム推移依存）
   - Inno Setup 6 コンパイル → `/VERYSILENT /CURRENTUSER` サイレントインストール → 導入先ライセンス＆exe スモーク検証 → サイレントアンインストール確認
   - ポータブル ZIP（`Shogi_MCP-<version>-win-x64.zip`）および `SHA256SUMS.txt` 生成 → GitHub Release へ添付

---

## 2. ローカルでの配布ビルド

```powershell
# ライセンス収集 + PyInstaller --onedir ビルド + スモーク検証 + (Inno Setup 導入済みなら) インストーラー生成
uv run python scripts/build_installer.py

# Inno Setup 未導入環境でバンドルとライセンス検証のみ実行する場合
uv run python scripts/build_installer.py --skip-inno
```

## 3. ライセンス準拠設計（MIT + LGPL-3.0）

- **ビルド時ツールの分離**: `pyproject.toml` のランタイム／通常開発依存に GPL 系ツールを含めず、PyInstaller はビルド実行時のみ `uv run --with pyinstaller>=6.10.0` で利用します。
- **LGPL-3.0 動的リンク維持**: PyInstaller `--onedir` を採用し、Qt 6 / PySide6 共有ライブラリ（DLL）を `_internal/PySide6/` へ動的リンク配置します。
- **除外モジュール徹底**: `PySide6.QtWebEngine*`・`PySide6.QtPdf*`・`qpdf.dll` を `shogi_mcp.spec` の `excludes` と TOC フィルタで二重除外し、`collect_licenses.py --verify-dir` で相対パス全体への未混入を機械検証します。
