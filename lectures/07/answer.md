# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<355867115592>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-685935f5018a1af1609fe3b3af"
- STEP 4 の `cloudfront_distribution_id`：EG6753MQ5631V
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T06:41:07.057000+00:00 2026/12/05/[$LATEST]be18cc0e513c4159a2680613f919909b Using model: us.amazon.nova-lite-v1:0
2026-12-05T06:41:07.808000+00:00 2026/12/05/[$LATEST]be18cc0e513c4159a2680613f919909b Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがありましたら、どうぞお知らせください。元気ですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 33, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T06:41:07.819000+00:00 2026/12/05/[$LATEST]be18cc0e513c4159a2680613f919909b REPORT RequestId: 04aff50b-93c0-4bc8-9fcf-5ab21c13a161    Duration: 2510.42 ms    Billed Duration: 2864 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 352.65 ms
```

- 気づき・疑問：STEP 3 の plan で 36 個のリソースが作成のみであることと、Lambda の実行環境・モデル ID を確認してから apply できた。STEP 5 では未ログインの API 呼び出しが 401 となり、ログイン後の質問には Bedrock が回答することを確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraform の plan を確認してチャットアプリを AWS にデプロイし、ログイン前の API が HTTP/2 401 を返すことと、Lambda が Bedrock の Nova Lite で回答することをログで確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-05 06:41 UTC のログで、`us.amazon.nova-lite-v1:0` の応答を確認した。1 回の質問は入力 2・出力 33 トークン（合計 35）、Lambda の実行時間は 2.51 秒、最大メモリ使用量は 90 MB。
  - 公開範囲：画面は CloudFront 経由で配信されるが、ログインできるのは `allowed_emails` に登録した利用者のみ。サインアップは不可。チャット API の `POST /chat` は Cognito 認証が必要で、未ログインの呼び出しは HTTP 401 となり、チャット機能は利用できない。
  - 構成：画面配信は CloudFront、画面ファイル保存は S3、認証は Cognito、API は API Gateway REST API、処理は Python 3.14 の Lambda、回答生成は Amazon Bedrock（Nova Lite）、ログは CloudWatch Logs。Terraform の state は別の S3 バケットに保存。
  - 月額試算（推論分のみ）：月 20,000 回（利用者 100 人 × 1 日 10 回 × 20 日）、毎回ログと同じ入力 2・出力 33 トークンと仮定。確認した Nova Lite の単価（入力 $0.06／100 万トークン、出力 $0.24／100 万トークン）で計算すると、20,000 × (2 × 0.06 + 33 × 0.24) ÷ 1,000,000 = 約 $0.1608／月。会話履歴による入力増加は含まず、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金と無料利用枠も含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：AI ツールに推論費の試算を依頼した。自分では、plan と apply の結果、未ログイン API の HTTP/2 401、CloudWatch Logs の使用モデル・トークン数・実行時間を確認した。
- 気づき・疑問：未ログイン時は API が 401 を返し、ログインした場合は Lambda が Bedrock を呼び出して回答するため、認証と回答生成が別の AWS サービスで担われていると分かった。月額試算は 1 回分のログを毎回に当てはめた推定で、会話履歴による入力トークンの増加や Lambda など他サービスの料金を含めていないため、実際の総額を見積もるには利用状況も確認する必要がある。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
