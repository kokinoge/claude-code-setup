# Claude Code 最適セットアップ - 完全実装プロンプト v2.0

> **ブラッシュアップ履歴**:
> - MCPの正式名称を修正（Model Context Protocol）
> - Hooks設定の正確な構造を反映
> - Skills/Subagents/Pluginsの最新仕様に対応
> - 依存関係を考慮した実装順序に再構成
> - 各ステップに検証基準と前提条件を追加
> - セキュリティ考慮事項を強化

---

## 概要

このプロンプトは、Boris ChernyのXスレッド（Claude Code開発者）を参考に、Claude Codeの最適なセットアップを実装します。公式ドキュメント（https://code.claude.com/docs/）に準拠した正確な設定を行います。

---

## フェーズ0: 事前準備と環境確認

### 0.1 前提条件の確認

```bash
# Claude Codeのバージョン確認
claude --version

# 必要なツールの確認
which jq && jq --version
which ripgrep || which rg

# 既存設定のバックアップ
mkdir -p ~/.claude/backup/$(date +%Y%m%d)
cp ~/.claude/settings.json ~/.claude/backup/$(date +%Y%m%d)/ 2>/dev/null || echo "No existing settings"
cp ~/.claude.json ~/.claude/backup/$(date +%Y%m%d)/ 2>/dev/null || echo "No existing config"
```

### 0.2 プロジェクトディレクトリ構造の作成

```bash
# プロジェクト用ディレクトリ構造
mkdir -p .claude/{commands,skills,agents,hooks,scripts}
touch .claude/settings.json
touch .claude/settings.local.json
touch .mcp.json
touch CLAUDE.md

# ユーザー用ディレクトリ構造
mkdir -p ~/.claude/{commands,skills,agents,hooks,scripts}
```

### 検証基準
- [ ] `claude --version` が正常に実行される
- [ ] 上記ディレクトリがすべて作成されている
- [ ] バックアップが存在する

---

## フェーズ1: CLAUDE.md の設定（プロジェクトメモリ）

### 1.1 プロジェクトルートの CLAUDE.md

CLAUDE.mdはClaude Codeがセッション開始時に自動的に読み込むプロジェクト固有の指示書です。

```markdown
# プロジェクト: [プロジェクト名]

## コードスタイル規約
- Early returnsを使用してネストを減らす
- 関数は単一責任の原則に従う
- TypeScript: strict modeを使用
- コメントは「なぜ」を説明する（「何を」ではない）

## 開発コマンド
- テスト実行: `pnpm test`
- リント: `pnpm lint`
- ビルド: `pnpm build`
- 開発サーバー: `pnpm dev`

## プロジェクト構造
- `src/` - ソースコード
- `tests/` - テストファイル
- `docs/` - ドキュメント

## 重要なファイル
- `.env.example` - 環境変数テンプレート（.envは読まないこと）
- `package.json` - 依存関係

## 禁止事項
- .envファイルへのアクセス
- secrets/ディレクトリへのアクセス
- rm -rf コマンドの実行

## ミス履歴（発生時に追記）
<!-- Claudeがミスした場合、ここに記録して再発防止 -->

## 更新日: YYYY-MM-DD
```

### 1.2 ユーザーグローバル CLAUDE.md

`~/.claude/CLAUDE.md` に配置（全プロジェクト共通）:

```markdown
# 個人設定

## 作業スタイル
- 日本語でコミュニケーション
- コミットメッセージは英語
- 変更前に必ず計画を提示

## 共通ツール
- パッケージマネージャー: pnpm優先
- Git: 意味のある単位でコミット
- コードフォーマット: Prettier + ESLint

## セキュリティ
- APIキーは環境変数経由
- 機密ファイルへのアクセス禁止
```

### 検証基準
- [ ] `cat CLAUDE.md` で内容が確認できる
- [ ] `cat ~/.claude/CLAUDE.md` でユーザー設定が確認できる

---

## フェーズ2: 基本設定（settings.json）

### 2.1 プロジェクト設定 `.claude/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Read(*.md)",
      "Read(*.json)",
      "Read(*.ts)",
      "Read(*.tsx)",
      "Read(*.js)",
      "Read(*.jsx)",
      "Bash(pnpm test)",
      "Bash(pnpm test:*)",
      "Bash(pnpm lint)",
      "Bash(pnpm lint:*)",
      "Bash(pnpm build)",
      "Bash(pnpm format)",
      "Bash(git status)",
      "Bash(git diff)",
      "Bash(git diff:*)",
      "Bash(git log:*)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git branch *)",
      "Bash(git checkout *)",
      "Bash(ls *)",
      "Bash(cat *)",
      "Bash(head *)",
      "Bash(tail *)",
      "Bash(wc *)",
      "Bash(grep *)",
      "Bash(rg *)",
      "Bash(find *)",
      "Bash(echo *)"
    ],
    "ask": [
      "Bash(git push:*)",
      "Bash(pnpm install *)",
      "Bash(npm install *)",
      "Write(*)",
      "Edit(*)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Read(./**/credentials*)",
      "Read(./**/*.pem)",
      "Read(./**/*.key)",
      "Bash(rm -rf:*)",
      "Bash(curl:*)",
      "Bash(wget:*)",
      "Bash(sudo:*)"
    ]
  },
  "env": {
    "NODE_ENV": "development"
  }
}
```

### 2.2 ローカル設定 `.claude/settings.local.json`

（gitignoreに追加、個人用）

```json
{
  "permissions": {
    "allow": [
      "mcp__slack",
      "mcp__github"
    ]
  },
  "env": {
    "DEBUG": "true"
  }
}
```

### 2.3 ユーザーグローバル設定 `~/.claude/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Bash(code *)",
      "Bash(open *)"
    ]
  },
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

### 検証基準
- [ ] `/permissions` コマンドで設定が表示される
- [ ] `cat .claude/settings.json | jq .` でJSON構文エラーがない

---

## フェーズ3: Hooks の設定

### 3.1 Hooks 概要

Hooksはツール実行の前後にカスタムコマンドを実行する機能です。

**イベント種類**:
- `PreToolUse` - ツール実行前（ブロック可能）
- `PostToolUse` - ツール実行後
- `Notification` - 通知時
- `UserPromptSubmit` - プロンプト送信時
- `Stop` - エージェント停止時
- `SubagentStop` - サブエージェント停止時
- `SessionStart` - セッション開始時
- `SessionEnd` - セッション終了時
- `PreCompact` - コンパクト実行前

### 3.2 実用的なHooks設定

`.claude/settings.json` の hooks セクション:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-code.sh",
            "timeout": 30
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/validate-bash.py"
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "python3 -c \"import json, sys; data=json.load(sys.stdin); path=data.get('tool_input',{}).get('file_path',''); sys.exit(2 if any(p in path for p in ['.env', 'package-lock.json', '.git/']) else 0)\""
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/notify-permission.sh"
          }
        ]
      },
      {
        "matcher": "idle_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/notify-idle.sh"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Evaluate if all tasks are complete. Check: 1) User's original request fulfilled 2) No errors remain 3) Tests pass if applicable. Respond with JSON: {\"decision\": \"approve\" or \"block\", \"reason\": \"explanation\"}",
            "timeout": 30
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/session-init.sh"
          }
        ]
      }
    ]
  }
}
```

### 3.3 Hookスクリプトの作成

#### `.claude/hooks/format-code.sh`
```bash
#!/bin/bash
set -e

# 入力を読み取り
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.filePath // ""')

if [ -z "$file_path" ]; then
  exit 0
fi

# 拡張子に応じてフォーマット
case "$file_path" in
  *.ts|*.tsx|*.js|*.jsx|*.json)
    if command -v prettier &> /dev/null; then
      prettier --write "$file_path" 2>/dev/null || true
    fi
    ;;
  *.py)
    if command -v black &> /dev/null; then
      black "$file_path" 2>/dev/null || true
    fi
    ;;
esac

exit 0
```

#### `.claude/hooks/validate-bash.py`
```python
#!/usr/bin/env python3
import json
import sys
import re

DANGEROUS_PATTERNS = [
    (r'\brm\s+-rf\s+/', "Dangerous: rm -rf on root"),
    (r'\bsudo\b', "Requires sudo - please confirm"),
    (r'\bcurl\b.*\|\s*bash', "Piping curl to bash is dangerous"),
    (r'\bwget\b.*-O\s*-\s*\|', "Piping wget output is dangerous"),
]

PREFER_ALTERNATIVES = [
    (r'\bgrep\b(?!.*\|)', "Prefer 'rg' (ripgrep) for better performance"),
    (r'\bfind\s+\S+\s+-name\b', "Consider 'fd' or 'rg --files' for faster search"),
]

try:
    input_data = json.load(sys.stdin)
except json.JSONDecodeError:
    sys.exit(0)

tool_name = input_data.get("tool_name", "")
tool_input = input_data.get("tool_input", {})
command = tool_input.get("command", "")

if tool_name != "Bash" or not command:
    sys.exit(0)

# 危険なパターンをチェック
for pattern, message in DANGEROUS_PATTERNS:
    if re.search(pattern, command):
        print(f"BLOCKED: {message}", file=sys.stderr)
        sys.exit(2)

# 推奨代替案を提案（警告のみ、ブロックしない）
for pattern, message in PREFER_ALTERNATIVES:
    if re.search(pattern, command):
        print(f"Suggestion: {message}", file=sys.stderr)

sys.exit(0)
```

#### `.claude/hooks/notify-permission.sh` (macOS)
```bash
#!/bin/bash
osascript -e 'display notification "Permission required" with title "Claude Code" sound name "Ping"'
```

#### `.claude/hooks/notify-idle.sh` (macOS)
```bash
#!/bin/bash
osascript -e 'display notification "Waiting for your input" with title "Claude Code" sound name "Purr"'
```

#### `.claude/hooks/session-init.sh`
```bash
#!/bin/bash
# セッション開始時のコンテキスト追加

# 環境変数をセット
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export PROJECT_INITIALIZED=true' >> "$CLAUDE_ENV_FILE"
fi

# 追加コンテキストをJSON形式で出力
cat << 'EOF'
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Session initialized. Current directory structure scanned. Ready for commands."
  }
}
EOF

exit 0
```

### 3.4 スクリプトに実行権限を付与

```bash
chmod +x .claude/hooks/*.sh
chmod +x .claude/hooks/*.py
```

### 検証基準
- [ ] `/hooks` コマンドで設定されたhooksが表示される
- [ ] ファイル編集後にフォーマットが自動実行される
- [ ] 危険なコマンドがブロックされる

---

## フェーズ4: MCP（Model Context Protocol）の設定

### 4.1 MCP 概要

MCPはClaude Codeを外部ツールと接続するためのプロトコルです（「Model Context Protocol」の略）。

**スコープ**:
- `local` (デフォルト): 現在のプロジェクトのみ
- `project`: `.mcp.json`でチーム共有
- `user`: 全プロジェクトで使用可能

### 4.2 MCPサーバーの追加

```bash
# GitHub MCP（Issue/PR操作）
claude mcp add --transport http github https://mcp.github.com/mcp

# Sentry MCP（エラー監視）
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp

# Puppeteer MCP（ブラウザ自動化）
claude mcp add puppeteer -- npx @anthropic-ai/puppeteer-mcp@latest

# ファイルシステム拡張
claude mcp add filesystem -- npx @modelcontextprotocol/server-filesystem

# PostgreSQL（データベース）
claude mcp add postgres -- npx @modelcontextprotocol/server-postgres

# Slack
claude mcp add --transport http slack https://mcp.slack.com/mcp
```

### 4.3 プロジェクト共有用 `.mcp.json`

チーム全員で共有する設定（git管理）:

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["@anthropic-ai/puppeteer-mcp@latest"],
      "env": {
        "PUPPETEER_HEADLESS": "true"
      }
    },
    "github": {
      "type": "http",
      "url": "https://mcp.github.com/mcp"
    },
    "sentry": {
      "type": "http",
      "url": "https://mcp.sentry.dev/mcp"
    },
    "database": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL:-postgresql://localhost:5432/dev}"
      }
    }
  }
}
```

### 4.4 環境変数の展開

`.mcp.json`では環境変数が使用可能:
- `${VAR}` - 変数を展開
- `${VAR:-default}` - 変数が未設定の場合デフォルト値を使用

### 4.5 MCPサーバーの管理

```bash
# サーバー一覧
claude mcp list

# 特定サーバーの詳細
claude mcp get github

# サーバーの削除
claude mcp remove github

# サーバーの有効化/無効化
/mcp enable github
/mcp disable github

# OAuth認証（リモートサーバー用）
/mcp
```

### 検証基準
- [ ] `claude mcp list` で追加したサーバーが表示される
- [ ] `/mcp` でサーバーのステータスが確認できる
- [ ] MCPツールが使用可能（例: `mcp__github__...`）

---

## フェーズ5: Slash Commands（カスタムコマンド）

### 5.1 概要

Slash Commandsは `.claude/commands/` に配置するMarkdownファイルで定義します。`$ARGUMENTS` プレースホルダーでパラメータを受け取れます。

### 5.2 基本的なコマンド

#### `.claude/commands/commit.md`
```markdown
---
description: Git commit with conventional message
allowed-tools: Bash, Read
---

1. Run `git status` to see changes
2. Run `git diff --staged` to review staged changes
3. Create a conventional commit message based on the changes
4. Run `git commit -m "<message>"`
5. Show the commit result

Commit type guidelines:
- feat: New feature
- fix: Bug fix
- docs: Documentation
- style: Formatting
- refactor: Code restructuring
- test: Adding tests
- chore: Maintenance
```

#### `.claude/commands/review.md`
```markdown
---
description: Code review for staged changes
allowed-tools: Bash, Read, Grep
---

Perform a thorough code review of staged changes:

1. Run `git diff --staged` to get all changes
2. Analyze for:
   - Security vulnerabilities
   - Performance issues
   - Code style violations
   - Logic errors
   - Missing error handling
3. Provide actionable feedback with line numbers
4. Rate severity: Critical, High, Medium, Low
```

#### `.claude/commands/fix-issue.md`
```markdown
---
description: Analyze and fix a GitHub issue
allowed-tools: Bash, Read, Write, Edit, mcp__github
---

Fix GitHub issue: $ARGUMENTS

1. Fetch issue details using GitHub MCP
2. Analyze the problem described
3. Search codebase for related files
4. Implement the fix
5. Add/update tests if needed
6. Create a commit with reference to the issue
```

#### `.claude/commands/test-and-fix.md`
```markdown
---
description: Run tests and fix failures
allowed-tools: Bash, Read, Write, Edit
---

1. Run `pnpm test` and capture output
2. If tests fail:
   - Analyze failure messages
   - Identify root cause
   - Implement fix
   - Re-run tests
3. Repeat until all tests pass
4. Report summary of fixes made
```

#### `.claude/commands/pr.md`
```markdown
---
description: Create PR with description
allowed-tools: Bash, Read, mcp__github
---

Create a pull request for current branch:

1. Run `git log main..HEAD --oneline` to see commits
2. Run `git diff main...HEAD --stat` for file changes
3. Generate PR title and description based on:
   - Commit messages
   - Changed files
   - Any linked issues
4. Create the PR using GitHub MCP or CLI
5. Output the PR URL
```

### 5.3 サブディレクトリによるコマンド整理

```
.claude/commands/
├── git/
│   ├── commit.md      -> /git:commit
│   ├── pr.md          -> /git:pr
│   └── sync.md        -> /git:sync
├── test/
│   ├── run.md         -> /test:run
│   └── coverage.md    -> /test:coverage
└── debug/
    ├── logs.md        -> /debug:logs
    └── profile.md     -> /debug:profile
```

### 検証基準
- [ ] `/` を入力するとカスタムコマンドが表示される
- [ ] `/commit` などが正常に実行される

---

## フェーズ6: Skills（エージェントスキル）

### 6.1 概要

Skillsはモデルが自動的に呼び出す拡張機能です（Slash Commandsはユーザーが手動で呼び出す）。`.claude/skills/` に配置します。

### 6.2 Skills の構造

```
.claude/skills/
├── browser-testing/
│   ├── SKILL.md          # スキル定義（必須）
│   └── helpers/          # 補助スクリプト
│       └── selectors.json
├── api-design/
│   └── SKILL.md
└── code-quality/
    └── SKILL.md
```

### 6.3 Skill定義ファイル

#### `.claude/skills/browser-testing/SKILL.md`
```markdown
---
name: browser-testing
description: Automated browser testing with Puppeteer MCP. Use when task involves UI testing, visual verification, or browser automation.
tools: mcp__puppeteer, Bash, Read
---

# Browser Testing Skill

## When to use
- UI component testing
- Visual regression checks
- End-to-end user flow testing
- Screenshot comparison

## Workflow
1. Launch browser with Puppeteer MCP
2. Navigate to target URL
3. Perform interactions (click, type, scroll)
4. Take screenshots for verification
5. Check DOM state and console for errors
6. Report results with evidence

## Best Practices
- Wait for elements before interacting
- Use data-testid attributes for selectors
- Capture before/after screenshots
- Log all console errors
```

#### `.claude/skills/code-quality/SKILL.md`
```markdown
---
name: code-quality
description: Ensures code meets quality standards. Activates when writing or editing code files.
tools: Bash, Read, Write, Edit
---

# Code Quality Skill

## Checks performed
1. **Linting**: Run appropriate linter for file type
2. **Type checking**: For TypeScript files
3. **Formatting**: Apply Prettier
4. **Complexity**: Flag overly complex functions

## Auto-corrections
- Import organization
- Trailing whitespace
- Missing semicolons (based on project style)
- Unused variable warnings

## Quality gates
- No linting errors
- No type errors
- All tests pass
```

#### `.claude/skills/api-design/SKILL.md`
```markdown
---
name: api-design
description: REST API design and implementation guidance. Use when creating or modifying API endpoints.
tools: Read, Write, Edit, Bash
---

# API Design Skill

## Principles
- RESTful conventions
- Consistent naming
- Proper HTTP status codes
- Comprehensive error handling

## Checklist
- [ ] Endpoint follows REST conventions
- [ ] Request validation implemented
- [ ] Error responses are structured
- [ ] Authentication/authorization checked
- [ ] Rate limiting considered
- [ ] Documentation updated

## Response format
```json
{
  "data": {},
  "meta": {
    "timestamp": "ISO8601",
    "requestId": "uuid"
  }
}
```
```

### 検証基準
- [ ] Skills関連のタスクでスキルが自動適用される
- [ ] `cat .claude/skills/*/SKILL.md` で定義が確認できる

---

## フェーズ7: Subagents（サブエージェント）

### 7.1 概要

Subagentsは専門的なタスクを分離して実行するエージェントです。Taskツールで呼び出され、メインコンテキストを汚染しません。

### 7.2 Subagent定義

#### `.claude/agents/code-simplifier.yaml`
```yaml
name: code-simplifier
description: Simplifies and refactors complex code while maintaining functionality
prompt: |
  You are a code simplification specialist. Your goal is to make code more readable
  and maintainable without changing its behavior.
  
  Principles:
  - Reduce nesting with early returns
  - Extract complex conditions into named variables
  - Split large functions into smaller ones
  - Remove dead code
  - Improve naming
  
  Always verify changes don't break functionality by suggesting test commands.
tools:
  - Read
  - Edit
  - Bash(pnpm test)
```

#### `.claude/agents/security-auditor.yaml`
```yaml
name: security-auditor
description: Audits code for security vulnerabilities
prompt: |
  You are a security expert reviewing code for vulnerabilities.
  
  Check for:
  - Injection vulnerabilities (SQL, XSS, command)
  - Authentication/authorization issues
  - Sensitive data exposure
  - Insecure dependencies
  - Hardcoded secrets
  
  For each finding, provide:
  - Severity (Critical/High/Medium/Low)
  - Location (file:line)
  - Description
  - Recommended fix
tools:
  - Read
  - Grep
  - Bash(npm audit)
```

#### `.claude/agents/verify-app.yaml`
```yaml
name: verify-app
description: End-to-end application verification
prompt: |
  Verify the application works correctly:
  
  1. Run the test suite
  2. Check for runtime errors
  3. Verify critical user flows
  4. Report any issues found
  
  Continue testing until all critical paths are verified.
tools:
  - Bash
  - Read
  - mcp__puppeteer
```

### 7.3 Subagentの呼び出し

Claudeは自動的にTaskツールでサブエージェントを呼び出します。または明示的に:

```
@code-simplifier このファイルを簡略化して
```

### 検証基準
- [ ] `@` でエージェント名がオートコンプリートされる
- [ ] サブエージェントが独立して動作する

---

## フェーズ8: Plugins（プラグイン）

### 8.1 概要

Pluginsは commands, hooks, skills, MCPサーバーをバンドルして配布可能にする機能です。

### 8.2 プラグインのインストール

```bash
# マーケットプレイスからインストール
/plugin marketplace add fcakyon/claude-codex-settings

# 特定プラグインをインストール
/plugin install notification-tools@claude-settings
/plugin install github-dev@claude-settings
/plugin install general-dev@claude-settings

# プラグインのセットアップ
/github-dev:setup
```

### 8.3 カスタムプラグインの作成

#### ディレクトリ構造
```
my-plugin/
├── plugin.json           # プラグイン定義
├── commands/             # カスタムコマンド
│   └── my-command.md
├── hooks/
│   └── hooks.json        # Hook設定
├── skills/
│   └── my-skill/
│       └── SKILL.md
├── agents/
│   └── my-agent.yaml
└── .mcp.json             # MCPサーバー設定
```

#### `plugin.json`
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Custom plugin for project-specific workflows",
  "author": {
    "name": "Your Name"
  },
  "commands": "./commands/",
  "agents": "./agents/",
  "skills": "./skills/",
  "hooks": "./hooks/hooks.json",
  "mcpServers": "./.mcp.json"
}
```

### 検証基準
- [ ] `/plugin list` でインストール済みプラグインが表示される
- [ ] プラグインの機能が動作する

---

## フェーズ9: GitHub Action連携

### 9.1 GitHub Action のインストール

```bash
/install-github-action
```

### 9.2 Action設定のカスタマイズ

`.github/workflows/claude-code.yml`:

```yaml
name: Claude Code Review

on:
  pull_request:
    types: [opened, synchronize]
  issues:
    types: [labeled]

jobs:
  claude-review:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request' || contains(github.event.label.name, 'claude')
    steps:
      - uses: actions/checkout@v4
      - name: Run Claude Code
        uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            Review this PR for:
            - Code quality
            - Security issues
            - Performance concerns
            Provide actionable feedback.
```

### 検証基準
- [ ] PRでClaude Codeが自動レビューを実行
- [ ] ラベル付きIssueで自動対応が開始

---

## フェーズ10: 運用とワークフロー

### 10.1 日常的なワークフロー

```bash
# 1. Planモードで開始（Shift+Tab x2）
# 2. タスクの計画を確認
# 3. auto-accept editsで実行

# 複数インスタンス運用
# ターミナル5つ + ウェブ5-10 + モバイル

# セッション間の切り替え
claude --teleport

# バックグラウンド実行
claude --background "長時間タスク"
```

### 10.2 設定の同期

```bash
# .gitignoreに追加
echo ".claude/settings.local.json" >> .gitignore
echo ".claude/hooks/*.log" >> .gitignore

# 設定をコミット
git add .claude/
git add .mcp.json
git add CLAUDE.md
git commit -m "chore: add Claude Code configuration"
```

### 10.3 トラブルシューティング

```bash
# 診断
claude doctor

# デバッグモード
claude --debug

# 設定リセット（注意: 全設定が消える）
rm -rf ~/.claude
rm ~/.claude.json
rm -rf .claude/
rm .mcp.json
```

---

## 検証チェックリスト（全体）

### 基本設定
- [ ] CLAUDE.md が読み込まれる
- [ ] settings.json の権限設定が有効
- [ ] .gitignoreに適切な除外設定

### Hooks
- [ ] PostToolUse でフォーマットが実行される
- [ ] PreToolUse で危険なコマンドがブロックされる
- [ ] Notification で通知が届く

### MCP
- [ ] 必要なMCPサーバーが接続済み
- [ ] 環境変数が正しく展開される
- [ ] OAuth認証が完了している

### Commands & Skills
- [ ] カスタムコマンドが呼び出せる
- [ ] スキルが自動適用される
- [ ] サブエージェントが動作する

### 運用
- [ ] チーム全員が同じ設定を使用可能
- [ ] バックグラウンド実行が機能する
- [ ] 通知が適切に届く

---

## 参考リンク

- [Claude Code公式ドキュメント](https://code.claude.com/docs/)
- [Hooks リファレンス](https://code.claude.com/docs/en/hooks)
- [MCP ガイド](https://code.claude.com/docs/en/mcp)
- [Plugins リファレンス](https://code.claude.com/docs/en/plugins-reference)
- [ベストプラクティス](https://www.anthropic.com/engineering/claude-code-best-practices)

---

**最終更新**: 2026-01-05
**対応Claude Codeバージョン**: 2.x
