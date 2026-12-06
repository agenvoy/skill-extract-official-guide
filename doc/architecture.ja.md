# extract-official-guide - アーキテクチャ

最終更新: 2026-12-07

> [README](./README.ja.md) に戻る

## 概要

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

## Module: Phase A ダウンロード

キーを公式 URL に解決し、完全な markdown を取得して既存のアーカイブと照合します。

```mermaid
graph TB
    subgraph PhaseA[Phase A: ダウンロード]
        R[A1 解決<br>key → URL] --> F[A2 全文取得]
        F --> Q{アーカイブは存在するか?}
        Q -->|いいえ| W[アーカイブ書き込み<br>1行目: 取得日と URL]
        Q -->|はい| DF[A3 diff]
        DF -->|変更なしまたは日付行のみ| S[書き込みスキップ]
        DF -->|内容に差分あり| ASK[変更セクションを要約し確認]
        ASK -->|承認| W
        ASK -->|拒否| S
    end
    REG[ソースレジストリ] --> R
    R -->|未登録| U[ユーザーに URL を確認]
    F -->|ライブ URL が置換済み| WB[Wayback スナップショット]
    WB --> Q
    F -->|取得失敗| FAIL[失敗を報告<br>旧アーカイブを保持]
```

## Module: Phase B base 抽出

異なるソースから、常時インジェクトされる構造ルール、未登録モデルベースライン、ベンダー横断レイヤーを生成します。

```mermaid
graph TB
    subgraph PhaseB[Phase B: base 抽出]
        B1[B1 構造ルール] --> BASE["_base.md<br>Instruction conflicts / Tools"]
        B2[B2 ベンダー共通ルール] --> UNL["_base_unlisted.md<br>Acting / Long inputs / Verification / Scope"]
        B2b[B2b ベンダー概要] --> VEN["_vendor_&lt;vendor&gt;.md"]
        BASE --> B3{B3 重複チェック<br>同一ルールが 3 モデルファイル以上?}
        B3 -->|はい| UNL
        B3 -->|いいえ| B4[B4 出力<br>既存なら diff して確認]
        UNL --> B4
        VEN --> B4
    end
    LOCAL[ハーネスローカル契約] --> B1
    ARCH[(offical_guide/ アーカイブ)] --> B2
    ARCH --> B2b
    PREV[前回のモデルファイル] --> B3
```

## Module: Phase C モデルファイル抽出

各アーカイブ済みガイドを 1 キーずつモデル固有のアンチデフォルト補正ルールへ削減します。

```mermaid
graph TB
    subgraph PhaseC[Phase C: モデルファイル抽出]
        C1["C1 ## セクション棚卸し"] --> C2[C2 セクション選択<br>常時除外リスト]
        C2 --> C3[C3 項目フィルタ<br>削除理由テーブル]
        C3 --> C4[C4 重複排除<br>_base.md のみ対照]
        C4 --> C5[C5 共通レイヤー照合]
        C5 --> C6[C6 出力<br>既存なら diff して確認]
    end
    ARCH[(offical_guide/ アーカイブ)] --> C1
    BASE["_base.md"] --> C4
    SP["system_prompt.md<br>Behavioral Constraints"] --> C5
    GUIDE["configs/prompts/guide/*.md"] --> C5
    TOOLS[ツール記述] --> C5
    C6 --> OUT["&lt;DEST&gt;/&lt;key&gt;.md"]
```

## Module: Phase D 検証

書き込み後に上限、ボキャブラリー、順序、重複、ビルド、インジェクション分岐のチェックを実行します。

```mermaid
graph LR
    subgraph PhaseD[Phase D: 検証]
        V1[行数とセクション数] --> V2[除外セクションの残留]
        V2 --> V3[空セクション]
        V3 --> V4[_base 重複カウント]
        V4 --> V5[見出しボキャブラリー]
        V5 --> V6[見出し順序と Other 数]
        V6 --> V7[省略記号と全角文字]
        V7 --> V8[go build と grep -a embed]
        V8 --> V9[インジェクション分岐テスト]
    end
    V9 --> RPT[レポート]
```

## Module: 階層型インジェクション

`officialGuideSection()` はレイヤーごとに 1 ファイルを選択して積み重ね、同名セクションを統合します。

```mermaid
graph TB
    M[モデル名] --> N[claude プレフィックス<br>. を - に正規化]
    N --> K{モデルファイル一致?<br>最長キー優先}
    N --> VQ{ベンダー名を含むか?}
    BASE["_base.md"] --> G[mergeGuideSections<br>各見出しは1回のみ<br>base → vendor → model<br>完全一致重複を削除]
    K -->|はい| MF["&lt;key&gt;.md"] --> G
    VQ -->|はい| VF["_vendor_&lt;vendor&gt;.md"] --> G
    K -->|いいえ| BOTH{どちらも不一致?}
    VQ -->|いいえ| BOTH
    BOTH -->|はい| UNL["_base_unlisted.md"] --> G
    G --> P[インジェクト内容]
```

## データフロー

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant S as Skill
    participant W as ベンダーサイト
    participant A as offical_guide/
    participant D as DEST
    U->>S: /extract-official-guide [key...]
    S->>W: 完全な .md を取得
    W-->>S: markdown
    S->>A: 既存アーカイブと diff
    A-->>S: 変更サマリー
    S->>U: アーカイブ更新を確認
    U-->>S: 承認
    S->>A: アーカイブ書き込み
    S->>A: 全文読み込み
    S->>D: _base.md と既存出力を読み込み
    S->>U: 出力 diff を表示し確認
    U-->>S: 承認
    S->>D: base / vendor / モデルファイルを書き込み
    S->>D: 検証を実行
    S-->>U: ダウンロード、出力、削除根拠、検証レポート
```

## 状態遷移

アーカイブと出力で共有される上書きゲート。

```mermaid
stateDiagram-v2
    [*] --> 候補
    候補 --> 書き込み: ターゲット不在
    候補 --> 比較: ターゲット存在
    比較 --> スキップ: 変更なしまたは日付行のみ
    比較 --> 保留: 内容に差分あり
    保留 --> 書き込み: ユーザー承認
    保留 --> レポートのみ: ユーザー拒否
    書き込み --> 検証
    スキップ --> [*]
    レポートのみ --> [*]
    検証 --> [*]
```

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
