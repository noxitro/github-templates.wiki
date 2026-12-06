# github-templates

個人開発のリポジトリで使い回す **GitHub 設定の置き場**です。
ブランチ保護・公開前の検査・共通の CI・各リポジトリに置く雛形を、ここ 1 か所で直して全リポジトリに効かせます。

> ここに置いたファイルは保管用で、GitHub が自動で読んで適用することはありません。
> 各リポジトリの画面か、手元のスクリプトで取り込んで使います。
> 正確な仕様は本体の [README](https://github.com/noxitro/github-templates#readme) が正です。この wiki は「全体像を図で掴む」ための案内です。

## 全体像

```mermaid
flowchart LR
    T["github-templates<br/>(このリポジトリ)"]

    subgraph dist["配る・取り込む"]
        RS["rulesets<br/>ブランチ保護の定義"]
        TP["templates<br/>各リポジトリの薄い設定"]
    end

    subgraph local["手元で守る"]
        GH["git-hooks<br/>commit / push の前の検査"]
    end

    subgraph ci["CI で守る (共通ワークフロー)"]
        WF["secret-scan / file-format<br/>workflow-lint / dependency-review<br/>claude-agent"]
    end

    T --> RS
    T --> TP
    T --> GH
    T --> WF

    RS -->|"apply-ruleset (Actions)"| R1["各リポジトリ"]
    TP -->|"apply-templates.sh (PR)"| R1
    GH -->|"core.hooksPath"| PC["手元の全リポジトリ"]
    WF -->|"呼び出すだけ"| R1
```

要点は 3 つです。

1. **守る**: 直接 push・force-push・ブランチ削除を禁止し、変更は PR と CI を通す (ルールセット)。
2. **漏らさない**: 秘密情報・個人情報・外部資料の名前を、公開される前 (push の前) に手元で止める (git-hooks)。
3. **使い回す**: CI の本体はここに 1 つだけ置き、各リポジトリは呼び出す数行だけ持つ (共通ワークフローと雛形)。

## やりたいこと別の入口

| やりたいこと | 読むページ |
|---|---|
| 何ができるのか一覧で見たい | [[機能一覧]] |
| 新しい PC を設定したい / 新しいリポジトリを始めたい / 雛形を配りたい | [[使い方]] |
| push の前の検査がどう動くか知りたい | [[push前の検査の仕組み]] |
| フックや CI に止められて困った | [[トラブルシュート]] |

## 中身 (リポジトリの構成)

| パス | 役目 |
|---|---|
| `rulesets/` | 既定ブランチを守るルールセットの定義 |
| `git-hooks/` | commit / push の前に走る検査 (全リポジトリ共通) |
| `.github/workflows/` | 共通ワークフロー (CI の本体) と、ルールセットを配る Actions |
| `templates/` | 各リポジトリに置く設定の雛形 |
| `scripts/` | 雛形を配るスクリプト、ファイル形式検査の本体など |
| `tests/` | フックとガードのテスト |
