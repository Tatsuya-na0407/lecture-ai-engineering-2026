# 第7回 解答

## 演習
# 演習

- STEP 3 の plan の最後の行：

  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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
      + source_code_hash               = "ViUGuAuVGZr3M5rOjdYeXB0JTR2TFVdsZfFalmfvEOc="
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
              + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：

- STEP 4 の `cloudfront_distribution_id`：

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：

```text
HTTP/2 401
```

- STEP 5 の Lambda のログ：

以下は `aws logs tail` および `aws logs filter-log-events` で取得したログの抜粋・整形である。回答本文およびリクエストIDは省略した。

```text
Using model: us.amazon.nova-lite-v1:0
Using model: us.amazon.nova-lite-v1:0
Using model: us.amazon.nova-lite-v1:0

Bedrock response:
stopReason: end_turn
usage: {"inputTokens": 2, "outputTokens": 32, "totalTokens": 34}

Bedrock response:
stopReason: end_turn
usage: {"inputTokens": 42, "outputTokens": 125, "totalTokens": 167}

Bedrock response:
stopReason: max_tokens
usage: {"inputTokens": 22, "outputTokens": 512, "totalTokens": 534}

REPORT
Duration: 4027.97 ms
Billed Duration: 4028 ms
Memory Size: 128 MB
Max Memory Used: 90 MB
```

- 気づき・疑問：

今回の演習では、Terraformを利用して複数のAWSサービスを組み合わせたLLMアプリケーションを構築した。

AWSのSSO認証やCognitoのパスワード設定でエラーが発生したが、AIツールを利用しながら原因の切り分けを行った。Cognitoについては、初回ログイン時のパスワード変更がうまくいかなかったため、AWS CLIの `admin-set-user-password` を利用してパスワードを設定し、ユーザーの状態が `CONFIRMED` になったことを確認した。

その後、チャットアプリにログインし、Amazon Bedrockを利用した回答生成が正常に行われることを確認した。また、認証情報を付与せずにAPIへアクセスするとHTTP 401が返されることから、未認証アクセスが拒否されることを確認できた。

CloudWatchのログからは、使用モデル、入力・出力トークン数、Lambdaの処理時間、メモリ使用量などを確認できた。LLMアプリケーションの開発では、回答を生成する機能だけでなく、認証、アクセス制御、ログ管理、運用コストなども考慮する必要があることを学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

<!-- 実装に取り組んだ場合だけ書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方（実際に戻した場合はその結果）：

### 発展1 の記録

<!-- 発展1 に取り組んだ場合だけ書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：

### 発展2 の記録

<!-- 発展2 に取り組んだ場合だけ書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます）。 -->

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
