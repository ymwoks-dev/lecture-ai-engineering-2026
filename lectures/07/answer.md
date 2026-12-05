# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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


- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1APMTCIS6TJ8W
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```- STEP 5 の Lambda のログ（STEP 5 の手順7のコマンドで表示された行）：

```text
2026-12-05T15:50:40.565000+00:00 2026/12/05/[$LATEST]7ec5daacb2be4e49925480e06b529001 Using model: us.amazon.nova-lite-v1:0
2026-12-05T15:50:41.814000+00:00 2026/12/05/[$LATEST]7ec5daacb2be4e49925480e06b529001 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。東京は日本政府の所在地であり、政治、経済、文化の中心地となっています。東京は世界有数の大都市で、歴史的な場所から現代的な都市景観まで幅広い魅力があります。首相官邸、国会議事堂、皇居など重要な政府機関が集中しており、世界中の都市と比べてもその重要性は際立っています。また、東京は国際的な観光地としても知られており、多くの観光客が訪れています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 112, "totalTokens": 119, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T15:50:41.826000+00:00 2026/12/05/[$LATEST]7ec5daacb2be4e49925480e06b529001 REPORT RequestId: 830ca476-bb3d-4927-b3fa-81ba399dd5c9        Duration: 3389.45 ms        Billed Duration: 3758 ms        Memory Size: 128 MBMax Memory Used: 90 MB   Init Duration: 367.84 ms
```

```

- 気づき・疑問：Terraformのplanで作成予定のリソースを確認してからデプロイし、ブラウザ上の質問とLambdaの実行ログを対応づけて確認できた。チャットの回答が表示されるだけでなく、使用モデル、トークン数、処理時間、メモリ使用量まで確認できることが分かった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：Terraformを用いてAWS上にチャットアプリケーションを構築し、ブラウザからのログイン、質問と回答、認証前のAPIアクセス、Lambdaログを確認した。また、実際のトークン使用量と実行時間を用いて月額費用を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：1. 動作

ブラウザからログインし、「日本の首都はどこですか？」と質問したところ、東京についての回答が返った。Lambdaログでも使用モデル、Bedrockの応答、実行時間を確認できた。

2. 公開範囲

CloudFrontの公開URLからログイン画面へアクセスできた。チャット機能はCognitoによる認証を必要とする構成であり、認証なしでAPIにアクセスした結果は HTTP/2 401 であった。したがって、Web画面自体は公開されているが、チャットAPIへのアクセスは認証によって制限されていることを確認した。

3. システム構成

CloudFrontとS3でフロントエンドを配信し、Amazon Cognitoによる認証、API Gateway、AWS Lambdaを経由してAmazon BedrockのNova Liteを利用する構成とした。

Terraformのplanでは36リソースの新規作成が予定され、apply後に実際のチャット動作を確認した。Lambdaの設定はPython 3.14、メモリ128MB、タイムアウト30秒であった。

4. 月額費用の試算

1日100回、月3,000回の質問を想定した。

実測ログでは、1回の質問で入力7トークン、出力112トークン、Lambdaの課金対象時間3.758秒であった。

AWSの公表料金を用い、無料枠を考慮せずに以下のように試算した。

Amazon Bedrock：$0.0819／月

AWS Lambda：$0.0241／月

API Gateway：$0.0105／月

3サービス合計：約$0.1165／月

CloudFront、S3、CloudWatch Logs、Cognito、データ転送などの費用は含まない。また、1回の実測値をすべてのリクエストに当てはめた概算であり、実際の利用状況や請求額とは異なる。

- AI ツールを使った箇所と、自分で確かめた範囲：AWS CLIやTerraformの実行手順の確認、月額費用の試算にAIを利用した。実際のデプロイ、ブラウザでのログインと質問、認証前のAPIアクセス、Lambdaログの取得は自分で実行して確認した。
- 気づき・疑問：AIアプリケーションの公開には、モデルの呼び出しだけでなく、認証、API、サーバーレス処理、Web配信など複数のサービスが関わることが分かった。また、モデルの利用料金は入力・出力トークン数に依存するため、回答の長さや利用回数が費用に影響することを確認した。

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

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
