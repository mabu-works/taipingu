# 更新履歴

更新履歴はこのファイルに記録します。

## v2.0.1（2026-12-09）

### 変更

- コード整形: `.editorconfig` と `.prettierrc.json`（2スペースインデント、LF、末尾改行、ダブルクォート、printWidth 100）を追加し、Web ファイル一式（HTML / CSS / JS / JSON / マニフェスト）を Prettier で統一整形した。挙動・保存形式は変更なし
- ディレクトリ構造: `js/typing-core.js` をルートの `typing-core.js` へ移動し、sabasute・shuchuya と同じフラット構成（ルートに index.html / style.css / app.js / *-core.js / sw.js、icons・tests は役割別フォルダ）に統一した。index.html・sw.js・テスト・package.json・README・DESIGN の参照をすべて追随させた（公開URLは変更なし）
- Service Worker のキャッシュ名を `taipingu-v3` に更新した

## v2.0.0（2026-12-09）

### 変更

- HTML をセマンティック構造へ基礎から再設計（header / nav / main / section / footer、見出し階層、skip link を追加）。見出し・ボタンの絵文字を廃止した
- CSS をデザイントークン→ベース→レイアウト→コンポーネント→ユーティリティの層構成で再構築。配色・雰囲気は維持した
- 未入力文字色 `--rest` のコントラストを調整した（ライト: #8a97a8 2.97:1 → #546a84 5.57:1／ダーク: #7186a0 → #8299b3、カード背景でも 4.5:1 以上）
- テーマ切り替えボタンの絵文字表示を SVG アイコン＋aria-pressed に置き換えた（テーマ保存形式は従来どおり）
- フッターをブランド＋説明＋ナビ構成に統一した
- JavaScript は DOM 接続部分の整理と結果見出しの絵文字除去のみで、判定ロジック・スコア計算・保存形式は変更なし
- Service Worker のキャッシュ名を `taipingu-v2` に更新した


## v1.0.0（2026-11-28）

### 追加

- ユニットテストを追加（Web: `tests/`、node:test で24件。Windows: `windows/tests/`、判定エンジンのコンソールテスト67件）。
- CI に手動実行（workflow_dispatch）とユニットテストのステップを追加。

### 変更

- リポジトリを同名で作り直し、統一開発フロー（Issue → ブランチ → PR → CI → Rebase and merge）を採用。バージョンを日付管理から 1.0.0 にリセット。
- ローマ字判定・お題文・スコア計算の純ロジックを `js/typing-core.js` に分離（挙動と保存形式は従来どおり）。
- Windows 版の判定ロジックを `TypingEngine.cs` に分離（挙動と保存形式は従来どおり）。
- Service Worker のキャッシュ名を `taipingu-v1` にリセット。
- Windows 版 exe は GitHub Release へ添付せず、ビルド手順を README に案内する形に変更。

### 修正

- ベストスコアの保存に失敗する環境でも結果画面が表示されるようにした（従来は保存例外で止まり得た）。
- 壊れたベスト記録を「記録なし」として扱うようにした（従来は形を検証していなかった）。
