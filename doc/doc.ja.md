# extract-official-guide - ドキュメント

最終更新: 2026-12-07

> [README](./README.ja.md) に戻る

## 前提条件

- skill を読み込めるエージェント実行環境（本ガイドでは `~/.claude/skills/` へのインストールを想定）
- `platform.claude.com`、`developers.openai.com`、`ai.google.dev`、`web.archive.org` へのネットワークアクセス
- `configs/prompts/system_prompt/official_guides/` を含むターゲットリポジトリ（デフォルトは Agenvoy、他のリポジトリには `--to` を指定）
- Go ツールチェーン（Verify フェーズで `go build -tags fts5 ./...` を実行）
- Python 3（Verify フェーズの見出し順序チェック用）

## インストール

### ソースからインストール

```bash
git clone https://github.com/agenvoy/skill-extract-official-guide.git ~/.claude/skills/extract-official-guide
```

### 読み込みの確認

```bash
ls ~/.claude/skills/extract-official-guide/SKILL.md
```

skill を再読み込みすると、skill 一覧に `extract-official-guide` が表示されます。

## 設定

この skill は環境変数を読み込まず、コマンド引数と下記のパスによってすべての動作が制御されます。`{skill_dir}` はこの skill の `SKILL.md` が置かれているディレクトリです。

| 項目 | パス | 説明 |
|------|------|------|
| ソースアーカイブ | `{skill_dir}/offical_guide/<key>.md` | ベンダー原文テキスト。1行目は `Retrieved <YYYY-MM-DD> from <url>` |
| デフォルト出力先 | `<repo>/configs/prompts/system_prompt/official_guides/` | 存在しない場合、自動作成せずユーザーに確認 |

## 使い方

### 基本

ソースレジストリ内のすべてのキーに対して、ダウンロード、ベース抽出、モデル抽出を実行します:

```text
/extract-official-guide
```

### モデル指定

指定したキーのみを処理します。キーを指定した場合、常時インジェクトされるベースファイルを変更しないよう、デフォルトで Phase B はスキップされます:

```text
/extract-official-guide claude-opus-5-5 gpt-5.6
```

### ダウンロードのみ／抽出のみ

```text
# 抽出を行わずアーカイブのみ更新
/extract-official-guide gemini --download-only

# ダウンロードをスキップし、ローカルアーカイブから抽出
/extract-official-guide gpt-5.4 --extract-only
```

### 高度な使い方

```text
# 別リポジトリの出力ディレクトリへ書き込み
/extract-official-guide claude-sonnet-5 --to ~/Desktop/git/other-repo/prompts/official_guides

# _base.md と _base_unlisted.md のみ再抽出
/extract-official-guide --base-only
```

アーカイブまたは出力ファイルがすでに存在する場合、skill は diff サマリーを表示して上書き前に確認を求めます。承認なしに書き込まれることはありません。

## CLI リファレンス

### コマンド

| コマンド | 構文 | 説明 |
|---------|------|------|
| `/extract-official-guide` | `/extract-official-guide [<key>...] [--to <DEST>] [--download-only] [--extract-only] [--base-only] [--skip-base]` | 公式プロンプトガイドをダウンロードし、モデルガイドファイルへ抽出 |

### フラグ

| フラグ | 説明 |
|------|------|
| `<key>...` | 指定したキーのみを処理（例: `claude-opus-5`、`gpt-5.4`、`gemini`）。省略時はすべて処理 |
| `--to <DEST>` | 出力ディレクトリ。省略時は Agenvoy パスをデフォルト使用 |
| `--download-only` | ダウンロード後に停止し、抽出を行わない |
| `--extract-only` | ダウンロードをスキップし、ローカルアーカイブから抽出 |
| `--base-only` | Phase B のみ実行し、モデルファイルは変更しない |
| `--skip-base` | Phase B をスキップ。`<key>` 指定時はデフォルト |

### ソースレジストリ

| ベンダー | key | ソース |
|--------|-----|--------|
| Anthropic | `_vendor_claude`（概要、`claude` としてアーカイブ） | `platform.claude.com/.../claude-prompting-best-practices.md` |
| Anthropic | `claude-<model>` | 同パスの `prompting-claude-<model>.md`。URL は概要ページの model-specific guidance テーブルから取得 |
| OpenAI | `gpt-<ver>` | `developers.openai.com/api/docs/guides/latest-model/gpt-<ver>.md` |
| OpenAI | 現行ファミリー | `developers.openai.com/api/docs/guides/latest-model.md` |
| OpenAI | Cookbook 補足 | `openai/openai-cookbook` の raw `gpt-<ver with dashes>_prompting_guide.ipynb` |
| Google | `gemini` | `ai.google.dev/gemini-api/docs/prompting-strategies`（HTML `<article>` 領域を markdown に変換） |

新しいファミリーページが古いモデルの URL を置き換えた場合、skill は Wayback にフォールバックし、アーカイブの1行目にスナップショットのタイムスタンプを記録します。

### 出力ファイル

| ファイル | 上限 | インジェクト条件 |
|------|------|---------------|
| `_base.md` | 25 行 / 4 セクション | 常時（指示の競合、推測パラメータ禁止、データ依存順序、状態変更報告） |
| `_vendor_<vendor>.md` | 35 行 / 5 セクション | モデル名にベンダー名が含まれる場合 |
| `<key>.md` | 55 行 / 6 セクション | モデルが一致する場合（最長キー優先、1ファイルのみ） |
| `_base_unlisted.md` | 25 行 / 4 セクション | モデルファイルもベンダーファイルも一致しない場合 |

`mergeGuideSections()` はレイヤー間で同名セクションを統合します。各見出しは1回のみ出現し、項目は base → vendor → model の順で並び、完全に一致する重複は削除されます。

### 見出しボキャブラリー

次の見出しのみをこの順序で使用します: `Acting`、`Scope`、`Instructions`、`Tools`、`Delegation`、`Grounding`、`Verification`、`Review`、`Long context`、`Long horizon`、`Progress`、`Output`、`Code`、`Other`。

### 削除理由

| 理由 | 基準 |
|------|------|
| `_base.md` と重複 | 完全一致またはほぼ完全一致する同一ルール |
| 共通レイヤーと重複または矛盾 | `system_prompt.md` §Behavioral Constraints が優先。ニュアンスが追加された版は保持 |
| ローカル契約と矛盾 | ローカル契約が優先 |
| ファイル内の自己矛盾 | より具体的なルールを保持 |
| 思考ガイダンス | どの程度深く・慎重に考えるかに関する記述 |
| プロセス手順 | ステップバイステップの SOP |
| ツールの使い方 | 該当ツールの description へ移動 |
| プロンプト作成アドバイス | モデルを誘導するのではなく開発者にプロンプトの書き方を教える内容 |
| 固有の例 | 具体的なフォント名、企業名、バージョン番号 |

### アーカイブ済みキー

| ベンダー | key |
|--------|-----|
| Anthropic | `claude`、`claude-fable-5`、`claude-fable-5-1`、`claude-opus-4-8`、`claude-haiku-5-5`、`claude-opus-5`、`claude-opus-5-5`、`claude-sonnet-5`、`claude-sonnet-5-5` |
| OpenAI | `gpt-4.1`、`gpt-5`、`gpt-5.1`、`gpt-5.2`、`gpt-5.3`、`gpt-5.4`、`gpt-5.5`、`gpt-5.6`、`gpt-6`、`gpt-6-astra` |
| Google | `gemini` |

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
