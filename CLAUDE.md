# プロジェクト: Claude Code Setup

Claude Code の最適なセットアップ設定を管理するプロジェクト

## コードスタイル規約
- Early returns を使用してネストを減らす
- 関数は単一責任の原則に従う
- TypeScript: strict mode を使用
- コメントは「なぜ」を説明する（「何を」ではない）

## 開発コマンド
- テスト実行: `pnpm test`
- リント: `pnpm lint`
- ビルド: `pnpm build`
- 開発サーバー: `pnpm dev`

## プロジェクト構造
- `.claude/` - Claude Code 設定
- `claude-code-setup-prompt-v2.md` - セットアップガイド

## 重要なファイル
- `.env.example` - 環境変数テンプレート（.env は読まないこと）
- `package.json` - 依存関係

## 禁止事項
- .env ファイルへのアクセス
- secrets/ ディレクトリへのアクセス
- rm -rf コマンドの実行

## ミス履歴（発生時に追記）
<!-- Claude がミスした場合、ここに記録して再発防止 -->

## 更新日: 2026-01-06
