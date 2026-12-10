
# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。 -->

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

その後、チャットアプリにログインし、Amazon Bedrockを利用した回答生成が行われることを確認した。また、認証情報を付与せずにAPIへアクセスするとHTTP 401が返されることから、未認証アクセスが拒否されることを確認できた。

CloudWatchのログからは、使用モデル、入力・出力トークン数、Lambdaの処理時間、メモリ使用量などを確認できた。LLMアプリケーションの開発では、回答を生成する機能だけでなく、認証、アクセス制御、ログ管理、運用コストなども考慮する必要があることを学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：

Terraformを利用してAWS上にLLMチャットアプリケーションを構築し、動作確認、公開範囲の確認、AWSリソースの構成の整理、月額利用料金の試算を行った。また、高校化学の教材としての利用を想定した質問を行い、回答の正確性についても検討した。

- 基礎の記録（動作・公開範囲・構成・月額試算）：

**（1）動作**

2026年12月9日にチャットアプリケーションの動作確認を行った。

使用モデル：Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）

CloudWatchから取得したトークン使用量は以下のとおりである。

| 質問内容 | 入力トークン数 | 出力トークン数 | 合計 |
|---|---:|---:|---:|
| 挨拶 | 2 | 32 | 34 |
| 日常会話 | 42 | 125 | 167 |
| メタン分子の構造 | 22 | 512 | 534 |
| 合計 | 66 | 669 | 735 |
| 平均 | 22 | 223 | 245 |

また、Lambdaの実行ログから以下の値を確認した。

- 処理時間：4027.97 ms
- 課金対象時間：4028 ms
- 割当メモリ：128 MB
- 最大使用メモリ：90 MB

なお、取得した処理時間がどの質問に対応するかについては照合していない。

メタン分子に関する質問では、出力トークン数が512に達し、`stopReason` が `max_tokens` となった。ソースコードを確認したところ、最大出力トークン数が512に設定されていた。

**（2）公開範囲**

CloudFrontを通じてWebアプリケーションが配信されているが、チャット機能を利用するにはCognitoによるユーザー認証が必要である。

実際に認証済みのユーザーとしてログインし、チャット機能が利用できることを確認した。一方、認証情報を付与せずにcurlでAPIへアクセスしたところ、HTTP 401が返された。

Terraformの管理対象には、Cognitoのユーザープール、ユーザープールクライアント、登録済みユーザーが含まれていた。

以上から、未認証のAPIアクセスを拒否する仕組みが機能していることを確認した。

さらに、`cognito.tf` の設定を確認したところ、`allow_admin_create_user_only = true` となっていた。この設定により、利用者自身による新規登録は禁止され、管理者によるユーザー登録のみが許可される構成となっている。

なお、第三者による新規登録操作そのものは検証していない。

**（3）構成**

2026年12月10日に `terraform state list` を実行した結果、44項目が登録されていた。内訳は管理対象リソース36個、データソース8個であった。

管理対象リソースの数は、演習時のplanで示された作成予定数と一致した。

| AWSサービス | 管理対象数 | 主な役割 |
|---|---:|---|
| API Gateway | 17 | APIの受付・認証・Lambdaとの連携 |
| CloudFront | 2 | Webアプリケーションの配信 |
| CloudWatch | 1 | 実行ログの記録 |
| Cognito | 3 | ユーザー管理・認証 |
| IAM | 3 | AWSサービス間のアクセス権限管理 |
| Lambda | 2 | バックエンド処理・Bedrockの呼び出し |
| S3 | 8 | フロントエンドファイルの保存・アクセス制御 |
| 合計 | 36 | |

BedrockはLambdaから呼び出されるサービスであり、今回のTerraformではモデル自体を新規作成していない。

このように、複数のAWSサービスを組み合わせることで、認証機能を備えたLLMアプリケーションを構築できることを理解した。

**（4）月額試算**

高校での教育利用を想定し、生徒100人が1人あたり1日10回、月20日間利用する場合の料金を試算した。

- 利用者数：100人
- 1人あたりの質問数：1日10回
- 月間利用日数：20日
- 月間リクエスト数：20,000回

実測した平均トークン数を利用すると、月間のトークン使用量は以下のようになる。

入力：20,000 × 22 = 440,000トークン

出力：20,000 × 223 = 4,460,000トークン

Amazon Nova Liteの参考単価を、100万入力トークンあたり0.06ドル、100万出力トークンあたり0.24ドルとした。

入力料金：

440,000 ÷ 1,000,000 × 0.06 = 0.0264ドル

出力料金：

4,460,000 ÷ 1,000,000 × 0.24 = 1.0704ドル

合計：

0.0264 + 1.0704 = 1.0968ドル／月

1ドル150円と仮定すると、月額約165円となる。

参考資料：

https://aws.amazon.com/bedrock/pricing/

https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/

料金単価はAIツールが提示した参考値を使用した。最新の適用単価については、公式料金表で別途確認が必要である。

なお、この試算は無料枠適用前のBedrockの利用料金のみであり、Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatchなどの利用料金は含まれていない。

また、実測値は3回の質問に基づくものであるため、実際の教育利用では、質問の長さや会話履歴、回答の長さなどによって料金が変動すると考えられる。

- AI ツールを使った箇所と、自分で確かめた範囲：

ChatGPTを利用し、AWS CLIやTerraformのコマンドの確認、エラーの原因の切り分け、ログの取得方法、AWSリソースの役割の整理、月額料金の試算、提出文章の作成を行った。

AWS CLIおよびTerraformのコマンドは自分で実行し、planの結果、アプリケーションへのログイン、回答生成、未認証APIアクセス時のHTTP 401、CloudWatchのログ、Terraformの管理対象リソース数、Cognitoの設定を確認した。

また、化学に関する回答の正確性については、理科教員としての専門知識に基づいて検討した。

料金単価の最新情報については独自に確認していない。

- 気づき・疑問：

高校化学の教材への応用を想定し、「メタン分子が正四面体構造になる理由を高校生向けに説明してください」という質問を行った。

回答は生成されたものの、炭素の族番号を4族とする記述や、sp³混成軌道が180度離れているという誤った説明が含まれていた。現在の周期表では炭素は14族であり、メタン分子の結合角は約109.5度である。

また、最大出力トークン数に達したため、回答が途中で終了していた。

このことから、LLMアプリケーションを教育現場で活用するためには、システムの正常動作だけでなく、生成された回答の科学的な正確性、説明の適切さ、出力トークン数の設定などについても評価する必要があると考えた。

さらに、CloudWatchには質問と回答の全文が記録されていた。教育現場で利用する場合には、生徒の個人情報の入力、ログの保存期間、閲覧権限などについても十分に検討する必要がある。

今回の演習を通じて、LLMを利用したアプリケーションの開発には、インフラ構築、認証、セキュリティ、運用コスト、回答品質の評価といった複数の観点が必要であることを学んだ。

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

<!-- 発展2 に取り組んだ場合だけ書きます。 -->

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

- 片付けの状況：済
- `terraform destroy` の最後の行：

  Destroy complete! Resources: 36 destroyed.

- state 用のバケットの削除（アカウント ID は伏せ字）：

  バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。
