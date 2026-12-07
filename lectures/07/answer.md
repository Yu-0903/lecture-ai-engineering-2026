# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E15PPFD8DP7A28"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T01:27:14.112000+00:00 2026/12/07/[$LATEST]e1782802826b4f049ad61b0643074080 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？何か質問や話したいことがあれば、遠慮なく教えて下さいね。元気で過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 40, "totalTokens": 42, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T01:27:14.123000+00:00 2026/12/07/[$LATEST]e1782802826b4f049ad61b0643074080 REPORT RequestId: 4192959f-2aee-4375-8154-c5a929997bf2       Duration: 2759.72 ms    Billed Duration: 3113 ms  Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 352.85 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイを行い、ブラウザから質問して回答を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：モデルは us.amazon.nova-lite-v1:0。ログでは入力2 tokens、出力40 tokens、実行時間2759.72 msだった。
公開範囲：画面はCloudFrontで配信。ログインできるのはallowed_emailsに登録した利用者のみ。
構成：画面配信はS3とCloudFront、認証はCognito、APIはAPI Gateway、処理はLambda、実行ログはCloudWatch Logs。
月額試算：利用者100人が1日10回、月20日質問すると仮定すると、月の質問数は100人 × 10回 × 20日 = 20,000回。今回のログの1回あたり入力2 tokens・出力40 tokensが毎回同じと仮定すると、月間は入力40,000 tokens・出力800,000 tokensとなる。Amazon BedrockのNova Liteオンデマンド単価を入力 $0.06／100万tokens、出力 $0.24／100万tokensとして計算すると、入力は40,000 ÷ 1,000,000 × $0.06 = $0.0024、出力は800,000 ÷ 1,000,000 × $0.24 = $0.192、合計約 $0.19／月。短い質問1回のログを使った概算であり、会話が続くと入力tokensは増える。この金額は推論料金のみで、Lambda・API Gateway・CloudFront・S3・CloudWatch Logsなどの料金は含まず、無料利用枠を差し引く前。単価は[Amazon Bedrockの料金ページ](https://aws.amazon.com/bedrock/pricing/)を参照。

- AI ツールを使った箇所と、自分で確かめた範囲：手順やログの読み方の確認にAIを使った。plan、apply、未ログイン時の401、ログイン後の回答とLambdaログは自分で確認した。
- 気づき・疑問：未ログインのAPI呼び出しでは401になり、ログイン後は回答が返ることを確認した。会話を続けると過去の会話も入力に含まれるため、質問1回分のログだけを使った月額試算より、実際の費用は増える可能性があるのかと思った。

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
