最終更新: 2026-12-07

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。<br>
> この skill の実装はすべて agent によって生成され、開発者は input / output の調整のみを行いました。

***

<p align="center">
<strong>DISTILL VENDOR PROMPTING GUIDES INTO PER-TURN MODEL STEERS!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-extract-official-guide?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a>
</p>

***

> ベンダーの公式プロンプトガイド原文アーカイブ、統一されたシステムプロンプト抽出ルール、階層型ターン毎インジェクションを備えたエージェントスキル

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `git clone https://github.com/agenvoy/skill-extract-official-guide ~/.claude/skills/extract-official-guide` · [ドキュメント](./doc.ja.md)

- **公式原文アーカイブ** — Anthropic、OpenAI、Google の完全な markdown ガイドを取得日・取得元 URL 付きで取得し、取得失敗時は記憶で補完せず失敗を報告します。
- **ベンダー横断の統一抽出ルール** — すべてのベンダーとモデルで単一の除外リスト、削除理由テーブル、行数／セクション上限を共有し、ベンダーごとの例外を設けません。
- **ベース分割を伴う階層型インジェクション** — 構造・ベンダー・モデルの各レイヤーがターン毎に積み重なって同名セクションを統合し、未登録のオープンモデルには専用の agentic ベースラインを適用するため、フロンティアモデルが二重に誘導されることはありません。
- **追跡可能な削除** — 削除されたすべてのルールには重複・競合する元の記述の引用が必須であり、アーカイブや出力の上書きには毎回 diff の提示と明示的な承認が必要です。
- **固定見出しボキャブラリー** — 14 個の順序付きカテゴリにより、ファイル横断の重複チェックを手動比較から 1 行の grep へと変換します。

## アーキテクチャ

> [詳細アーキテクチャ](./architecture.ja.md)

```mermaid
graph TB
    V[ベンダーサイト<br>Anthropic / OpenAI / Google] --> A[Phase A: ダウンロード]
    A --> O[(offical_guide/ アーカイブ)]
    O --> B[Phase B: base 抽出]
    B --> BF["_base / _base_unlisted / _vendor_*"]
    O --> C[Phase C: モデルファイル抽出]
    BF -->|重複排除参照| C
    C --> MF["&lt;key&gt;.md"]
    BF --> D[Phase D: 検証と報告]
    MF --> D
    D --> I[officialGuideSection 階層型インジェクション]
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) の下で公開されています。

## Author

Just [open an issue](https://github.com/agenvoy/skill-extract-official-guide/issues/new) to share an idea.

<a href="https://github.com/agenvoy/skill-extract-official-guide/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=agenvoy/skill-extract-official-guide&cache_bust=2026-12-07" alt="skill-extract-official-guide contributors" />
</a>

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
