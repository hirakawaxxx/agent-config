# agent-config

個人用の [APM (Agent Package Manager)](https://github.com/microsoft/apm) パッケージ。
Claude Code / Codex / Cursor / Antigravity 向けのエージェント設定をまとめて配布する。

## 中身

| ファイル | 内容 |
|---|---|
| `apm.yml` | マニフェスト（対象: `claude`, `codex`, `cursor`, `antigravity`） |
| `plugins/hooks-notify-guard/` | 通知音・ガードレール用の APM サブパッケージ（`claude` / `codex` / `antigravity`） |
| `plugins/hooks-verify/` | 終了前検証フック用の APM サブパッケージ（`claude` のみ） |
| `.apm/instructions/japanese-response.instructions.md` | 日本語で返答するルール |
| `.apm/skills/loop-state/SKILL.md` | ループ用の状態ファイル `.agent/state.json` の書き方と上限（下記） |

## フック

APM 0.42 以降、フックの配布先は JSON ファイル名のサフィックスではなく、各サブパッケージの `apm.yml` の `targets` で決まる。
ルートの `apm.yml` は path 依存で次の2つを取り込む。

| サブパッケージ | `targets` | 内容 |
|---|---|---|
| `hooks-notify-guard` | `claude`, `codex`, `antigravity` | 応答完了時の通知音（`Stop`）と危険操作のガード（`PreToolUse`） |
| `hooks-verify` | `claude` のみ | 終了前にプロジェクトの検証を走らせ、失敗なら差し戻す（`Stop`） |

| ファイル（リポジトリ内） | 内容 |
|---|---|
| `plugins/hooks-notify-guard/.apm/hooks/notify-on-stop.json` | エージェントの応答完了時（`Stop`）に通知音を鳴らす |
| `plugins/hooks-notify-guard/.apm/hooks/scripts/notify-on-stop.sh` | 再生スクリプト。macOS は Glass.aiff、Windows（Git Bash / WSL）は PowerShell、Linux は aplay / paplay / play で wav を鳴らす。音を出せない環境では何もしない |
| `plugins/hooks-notify-guard/.apm/hooks/scripts/on-agent-complete.wav` | 通知音 |
| `plugins/hooks-notify-guard/.apm/hooks/guard.json` / `scripts/guard.sh` | 危険な操作と秘密ファイルへのアクセスを止めるガードレール（下記） |
| `plugins/hooks-verify/.apm/hooks/verify-on-stop.json` / `scripts/verify-on-stop.sh` | 終了前にプロジェクトの検証を走らせ、失敗なら差し戻す（下記） |

- 配置先（インストール後）:
  - Claude Code: `.claude/settings.json` と `.claude/hooks/hooks-notify-guard/` / `hooks-verify/` 以下のスクリプト
  - Codex: `.codex/hooks.json` と `.codex/hooks/hooks-notify-guard/` 以下
  - Antigravity: `.agents/hooks.json` と `.agents/hooks/hooks-notify-guard/` 以下
  - Cursor: ルールとスキルのみ。フックは配らない（Cursor は `.claude/settings.json` のフックも読み込むため、二重に鳴らないよう `hooks-notify-guard` の `targets` に含めていない）
- 再生方法と音源は [pascalporedda/awesome-claude-code](https://github.com/pascalporedda/awesome-claude-code)
  （MIT License, Copyright (c) 2024 Pascal Weinberger）を元にしている。元のフックにある会話ログの保存、
  `npx tsx` での実行、権限設定は取り込んでいない。

### ガードレール（`guard.sh`）

`hooks-notify-guard` の `guard.json` から、ツール実行前（`PreToolUse`）に `guard.sh` を呼ぶ。
止めるときは理由を出して終了コード 2 で終わり、エージェントは操作を中止する。

| 種類 | 止める操作 |
|---|---|
| ファイル削除 | `rm -rf` でルート・ホーム・カレント・親ディレクトリ・`*`・`.git` を消す |
| Git | `reset --hard`、`push --force` / `-f` / `+ref` / `--delete` / `--mirror`、`clean -f`、`checkout --` / `-f`、`switch --discard-changes` / `-f`、`restore`（`--staged` のみは可）、`branch -D`、`stash drop` / `clear` |
| 外部スクリプト | `curl ... \| sh` / `wget ... \| bash` |
| 秘密情報 | `.env` / `.env.*`（`.env.example` などのひな形は可）、SSH 秘密鍵、`.git-credentials`、`.netrc`、`.npmrc`、`.pypirc`、`~/.aws/credentials` の読み書き |

- ルールは [kenryu42/claude-code-safety-net](https://github.com/kenryu42/claude-code-safety-net)
  （MIT License, Copyright (c) 2026 J Liew）のルール一覧から、よく起きる事故に関わるものを選んだ。
- 判定は文字列パターンなので、`bash -c` の入れ子や変数を使った書き方はすり抜けうる。最後の砦ではなく、うっかり防止として使う。
- `git push --force-with-lease` は通す。
- テスト: `sh tests/guard-test.sh`（CI でも実行）

### 検証フック（`verify-on-stop.sh`）

エージェントが応答を終えようとしたとき（`Stop`）に、プロジェクトの `.agent/verify.sh` を実行する。
失敗したら終了コード 2 で止まるのを差し戻し、失敗内容を渡して修正を続けさせる（ループの「完了条件」）。

- **使うプロジェクトだけで有効**: `.agent/verify.sh` が無いプロジェクトでは何もしない
- **変更があるときだけ検証**: 未コミットか未 push の変更があるときだけ実行する。質問に答えただけのときは走らせない
- **差し戻しの上限**: 1 回の依頼の中で 5 回まで（環境変数 `AGENT_VERIFY_MAX` で変更可）。超えたら止めずに人に任せる。
  Claude Code 自体にも、連続 8 回で打ち切る上限がある
- **配布先は Claude Code のみ**（`hooks-verify` の `targets`）。Codex / Cursor / Antigravity で Stop の差し戻しが同じように効くかは未確認
- 通知音フックは Stop のたびに鳴るので、差し戻しが起きると複数回鳴る

`.agent/verify.sh` の例（プロジェクトに合わせて書く）:

```sh
#!/bin/sh
set -e
npm run lint
npm test
```

テスト: `sh tests/verify-on-stop-test.sh`（CI でも実行）

## 自作スキル

### loop-state

ループや長い作業を、セッションをまたいで続きから再開するためのスキル。
状態は `.agent/state.json` 1 ファイルだけに置き（`goal` / `done_when` / `tasks` / `recent` / `lessons`）、毎回「読む → 一つだけ進める → 確かめる → 書いてコミット」の順で進める。

- ファイルを増やさない: `.agent/` には `verify.sh` と `state.json` だけを置く
- 大きさの上限: `recent` 5 件、`lessons` 10 件、`tasks` 15 件。超えたら古いものを消すか、まとめる。過去の詳細は Git の履歴で追う
- 長く残すべき決まりごとは CLAUDE.md / AGENTS.md への追記を提案する
- 目標を達成したら `state.json` を削除してコミットする
- 上限はスキルの指示で守らせるもので、フックのような強制はしていない

## 取り込んでいる外部スキル

`apm.yml` の `dependencies.apm` で、バージョンを固定して取り込んでいる。
Claude Code には `.claude/skills/`、Codex / Cursor / Antigravity には `.agents/skills/` に配置される。

| スキル | 取得元 | ライセンス |
|---|---|---|
| `pdf` / `pptx` / `xlsx` | [anthropics/skills](https://github.com/anthropics/skills)（コミット `c82f95bc…` 固定） | Apache 2.0 |
| `skill-creator` / `mcp-builder` / `webapp-testing` | [anthropics/skills](https://github.com/anthropics/skills)（同上） | Apache 2.0 |
| `ponytail` ほか5種（review / audit / debt / gain / help） | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) `v5.4.0` | MIT |

ponytail はスキルだけを取り込んでいる。本体のフック（セッション開始時に Node スクリプトを
実行するもの）は Claude Code のプラグインとして入れたとき前提の作りなので含めていない。

## 使い方

使いたいプロジェクトで:

```bash
apm init                               # apm.yml がまだ無ければ
apm install hirakawaxxx/agent-config
apm compile -t claude,codex,cursor,antigravity   # 対象に応じてルールを生成
```

Copilot 以外のツールは `apm compile` を実行しないとルールを読み込まない。
インストール時に `-t` で対象を指定するか、プロジェクトの `apm.yml` に targets を書いておく。

生成されるファイル:

- Claude Code: `.claude/rules/japanese-response.md`（`paths` 指定なしなので常に読み込まれる）
- Codex / Antigravity: `AGENTS.md` と `.agents/rules/japanese-response.md`（Antigravity）
- Cursor: `.cursor/rules/japanese-response.mdc` と `AGENTS.md`（Cursor は `AGENTS.md` も常に読む）

ルールは全体に効かせたいので `applyTo` を付けていない。`applyTo: "**"` を付けると、
Claude Code / Cursor では「ファイルを扱うときだけ読み込む」ルールになってしまう。

## CI

`.github/workflows/verify-install.yml` が、空のプロジェクトにこのパッケージを
`apm install` → `apm compile` して、ルール・スキル・フックが期待どおり配置されることを確認する。
`apm-cli` は 0.42.0 を使い、ターゲットに `antigravity` を含める。
private リポジトリ向けに Actions の `GITHUB_TOKEN` を `apm install` に渡している。
