# 第9回 解答

## 使った環境

- 実行環境：GitHub Codespaces（`open-quri` の fork）
- プロバイダ / モデル：`LLM_PROVIDER=gemini`、`ANSWER_AGENT_MODEL_NAME=gemini-3.5-flash-lite`（トレースの `model=` を確認）
- インデックス：`apps/demo-api/data/index.sqlite`（配布 zip を解凍）
- トレース設定：`QURI_TRACE=1`、`QURI_TRACE_FILE=data/traces.jsonl`

## 質問と判定

演習（STEP 2）の3問と追加の7問、合計10問を判定しました。

| # | 質問 | 判定 | 一言メモ | 分類 |
|---|---|---|---|---|
| 1 | 第1回の演習で、Codespaces を停止するときに左下のメニューから選ぶ操作名は何ですか？ | ○ | `Stop Current Codespace` を正しく回答。演習 STEP 3 の比較対象にも使用 | — |
| 2 | 第1回・第2回の資料で、コードやログ、スクリーンショットに書いてはいけない秘密情報は何ですか？ | ○ | API キーを正しく回答 | — |
| 3 | 第3回の AI エージェントと第6回の MCP で、ツールや権限を扱うときの役割の違いは何ですか？ | ○ | 第3回のモデル＋ハーネス基本構成と、第6回の MCP サーバー側での権限管理・最小権限化を対比して回答 | — |
| 4 | 第1回の演習で、作業ブランチとして作成するブランチ名は何ですか？ | ○ | `lec01` と正しく回答 | — |
| 5 | 第1回の演習資料で、Codespaces のマシンとして推奨されているコア数はいくつですか？ | ○ | 2-core（無料枠消費の理由も含め）と正しく回答 | — |
| 6 | 第2回の演習資料で、環境変数を使ってモデルを切り替えるときの変数名は？ | △ | `AIE_MODEL` は正解だが、引用元表記が「第1回 演習資料」となっている | 引用元表記のズレ |
| 7 | API のレート制限を超えたときに返る代表的な HTTP ステータスコードは何ですか？ | ○ | 429（`RESOURCE_EXHAUSTED`）と正しく回答 | — |
| 8 | 第3回の講義資料で、LLM が前の会話を自前では覚えていない性質を表す言葉は何ですか？ | ○ | 「ステートレス（状態を持たない）」と正しく回答 | — |
| 9 | 出力の「書き方の正しさ」と「答えの正しさ」を分けたときの2つの指標名は何ですか？ | △ | 判定方法（ルール/LLM採点）の解説は的確だが、指標名（`format_rate` / `content_rate`）の明示が抜けた | 指標名の欠落 |
| 10 | PR の base repository は講座リポジトリと自分の fork のどちらに向けるべきですか？ | ○ | 自分の fork（の `main`）に向ける旨と誤送信注意を正しく回答 | — |

- ○：8件（Q1, Q2, Q3, Q4, Q5, Q7, Q8, Q10）
- △：2件（Q6, Q9）
- ×：0件
- 分類内訳：
  - 引用元表記のズレ：1件（Q6）
  - 指標名の欠落：1件（Q9）

## 変更と前後の比較

- 変えた1か所：`packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py` の `_ANSWER_RULES` にある `If only partial or indirect evidence ...` の末尾に、次の1文を追記しました。演習 STEP 4 で元に戻して保存済みです。
  - `Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.`
- 比べた質問：第1回の演習で、Codespaces を停止するときに左下のメニューから選ぶ操作名は何ですか？
- 変更前の回答（要点）とトレースの `prompt=`：「AIエンジニアリング実践講座2026」の講義資料（演習資料など）によると、Codespaces を停止するときに左下のメニューから選ぶ操作名は「Stop Current Codespace」です。`prompt=` は未確認です。
- 変更後の回答（要点）とトレースの `prompt=`：コース資料を確認したところ、Codespaces を停止する際の操作として、画面左下のメニューから「Codespaces」を押し、「Stop Current Codespace」を選ぶ手順が案内されています。`apps/demo-api/data/traces.jsonl` を `grep -n "general-knowledge supplement"` で確認しましたがヒットせず、スライド13ページ目に記載の `prompt=` 表記も未確認です。
- 違い：前置き表現が変化したものの、指定ラベルは出力されませんでした。

## 宿題

- 取り組んだレベル：基礎
- 仮説（実装・発展）：講義資料の用語・ルール・概念比較に関する質問であれば検索で根拠を拾えて正答できる一方、指標名などの固有名詞が抜けることや、引用元の回番号がズレることがある。
- 結果（発展は、秒数かトークン数の前後も）：全10問中、○が8問（Q1〜Q5, Q7, Q8, Q10）、△が2問（Q6, Q9）、×が0問でした。演習 STEP 3 のシステムプロンプト1文追記では前置きが変化したものの、指定ラベルは出力されませんでした。
- 気づき・疑問：`data/traces.jsonl` に `prompt=` が見当たらなかったため、トレースのログ出力形式を確認したいです。
