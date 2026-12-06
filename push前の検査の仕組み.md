# push の前の検査の仕組み

## なぜ「push の前」なのか

公開リポジトリでは、push した時点で中身が世界に公開されます。push の後に走る CI では間に合いません。
個人アカウント (Free) の Push protection が止めるのは、提携している発行元のトークン形式などに限られます。個人メールやローカルの絶対パスのような個人情報は見ません。そのため、**手元の git の段階で止める**設計にしています。

## 流れ

```mermaid
sequenceDiagram
    actor Me as 自分
    participant G as git
    participant H as 共通フック (pre-push)
    participant S as scan.sh / gitleaks
    participant GH as GitHub

    Me->>G: git push
    G->>H: push する範囲を渡す
    H->>H: Python があるか確認
    H->>S: push する範囲のファイルとメールアドレスを検査
    alt 問題なし
        S-->>H: OK
        H-->>G: 通す
        G->>GH: push
    else 問題あり、または検査できない
        S-->>H: NG
        H-->>G: 止める
        G-->>Me: 理由を表示 (push されない)
    end
```

「判定できないときは通さない」のが重要な点です。検査に必要な Python が無い場合は、通さず止めます。

## どの経路で push すると検査されるか

```mermaid
flowchart TD
    P["push しようとする"] --> Q{"どの経路?"}
    Q -->|"手元の git (gh pr create も内部で git push)"| OK1["pre-push が走る ✅"]
    Q -->|"Claude Code (手元・web)"| OK2["pre-push が走る ✅<br/>+ push-guard が迂回を止める"]
    Q -->|"Actions の Claude"| NG1["push させない 🚫<br/>(トークンを Read にして禁止)"]
    Q -->|"ブラウザ編集・API・MCP の GitHub ツール"| NG2["検査が走らない ⚠️<br/>使わない / push-guard が止める"]
    Q -->|"マージボタン・Dependabot など"| NG3["検査が走らない ⚠️<br/>中身は PR の段階で検査済みのもの"]
```

| 経路 | push の前の検査 | 扱い |
|---|---|---|
| 手元の git | 走る | 共通フックを入れておく |
| Claude Code (手元・web) | 走る | 雛形の `.claude/` を置く。`push-guard` が迂回を止める |
| Claude (Actions) | 走らない | push させない |
| Copilot coding agent (クラウド) | 確かめていない | 公開リポジトリには割り当てない |
| ブラウザ編集、Contents / Git Data API、`gh api`、MCP | 走らない | 使わない (エージェントからは `push-guard` が止める) |
| マージボタン、Dependabot、`GITHUB_TOKEN` で push する workflow | 走らない | 中身は手元から push した PR。メッセージは手で確かめる |
| PR・Issue の本文、Release、Gist | 対象外 | 書く前に人が確かめる |

## push-guard とは

Claude Code の push が、検査を通らずに外へ出るのを止める仕組みです (`.claude/hooks/push-guard.sh`)。

- 止めるもの: フックの入っていない環境からの push、`--no-verify`、決まった形でない push、API での書き込み、特定の MCP ツール。
- 通す push の形: 単独の 1 行の `git push` で、使えるオプションが決まっています。`git add ... && git commit ... && git push` のように **つなげたものは止める** ので、push は別に実行します。
- 限界: これは **事故を防ぐ**ためのもので、わざと抜けようとする相手への境界ではありません。

## 手元と CI の違い

| | 手元 (pre-push) | CI (Secret scan) |
|---|---|---|
| タイミング | push の前 | push の後 |
| 公開を防げるか | **防げる** | 防げない (気付くための予備) |
| ユーザー名・ホスト名 | 見る | 見ない (ランナーのものになるため) |
| 手元だけの非公開リスト | 見る | 見ない |

それでも CI を必須チェックにしておくのは、フックを入れ忘れた環境からの push や、検査が走らない経路に気付くためです。
