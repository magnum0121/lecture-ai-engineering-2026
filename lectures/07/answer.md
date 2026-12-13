# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2EH0XR2WXGN6Y`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T07:26:59.200000+00:00 2026/12/13/[$LATEST]ff48058f45824ae585a4c2d22a2e5da9 Using model: us.amazon.nova-lite-v1:0
2026-12-13T07:27:00.470000+00:00 2026/12/13/[$LATEST]ff48058f45824ae585a4c2d22a2e5da9 Bedrock response: {"output": {"message": {"content": [{"text": "AWSを始める人への一言の助言：\n\n**「基礎から始め、実践を通じて学ぼう」**\n\nAWSは多機能で複雑なサービスが豊富にあるので、基礎的な概念から学び、実際にサービスを試しながら経験を積むことが重要です。まずは公式ドキュメントや入門書から学び、できるだけ早く自分の手でプロジェクトに取り組んでみましょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 16, "outputTokens": 96, "totalTokens": 112, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T07:27:00.482000+00:00 2026/12/13/[$LATEST]ff48058f45824ae585a4c2d22a2e5da9 REPORT RequestId: 5cedb313-e6a5-4ee2-876b-3bfc0cf43842	Duration: 3080.47 ms	Billed Duration: 3421 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 340.11 ms
```

- 気づき・疑問：CloudFront の画面自体は誰でも開けますが、API は Cognito のトークンがないと 401 で止まり、Lambda まで届きません。ログにはメールアドレスや認証トークンを出さない設計になっている一方で、質問とモデル応答は出るため、個人情報を送らない運用が必要だと感じました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：初回デプロイと動作確認、生成設定変更と復元、Gemini API への切り替えと復元、Lambda バージョン/エイリアスによるカナリア・切り戻し、AI への作業委譲と 3 か所の人的承認まで行いました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-13 07:27 UTC 前後のログで `Using model: us.amazon.nova-lite-v1:0`、入力 16 tokens、出力 96 tokens、合計 112 tokens、`Duration: 3080.47 ms`（初回のため `Init Duration: 340.11 ms` あり）を確認しました。headless ブラウザでも Cognito ログイン後に `Hello。短く返答してください。` を送り、`こんにちは。どうされましたか？` が表示されることを確認しました。なお、画面確認用に Cognito のテスト用パスワード再設定へ同意を得た上で、パスワードは記録せず自動ログインしました。
  - 公開範囲：画面の静的ファイルは CloudFront 経由で公開されますが、サインアップはできず、ログインできるのは `allowed_emails` に登録したアドレスだけです。API は Cognito 認証が必要で、未ログインの POST は `HTTP/1.1 401 Unauthorized` でした。
  - 構成：CloudFront が CDN、S3 が画面ファイル保存、Cognito が認証、API Gateway が画面からの API 呼び出しを受け付け、Lambda（`simplechat-chat`）がアプリ処理、Bedrock（`us.amazon.nova-lite-v1:0`）が回答生成、CloudWatch Logs（`/aws/lambda/simplechat-chat`）がログです。Terraform state は専用の S3 バケットにあります。`terraform state list` では、主に `aws_cloudfront_distribution.website`、`aws_s3_bucket.website`、`aws_cognito_user_pool.chatbot`、`aws_api_gateway_rest_api.chatbot`、`aws_lambda_function.chat`、`aws_lambda_alias.live`、`aws_cloudwatch_log_group.chat_lambda` として管理されていました。
  - 月額試算：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月と仮定しました。STEP 5 の 1 回あたり入力 16 tokens、出力 96 tokens、公式価格は us-east-1 の Nova Lite で入力 `$0.00006/1K tokens`、出力 `$0.00024/1K tokens` です。1 回あたり `16/1000*0.00006 + 96/1000*0.00024 = $0.000024`、月額は `20,000 * $0.000024 = $0.48` です。会話履歴が増えると入力 tokens が増えます。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金と無料利用枠は含めていません。
- AI ツールを使った箇所と、自分で確かめた範囲：Devin（SWE-2.1 Medium）に AWS CLI/Terraform 実行、ログ整理、Gemini 接続コード、発展2の Terraform 変更、カナリア集計を手伝ってもらいました。自分は plan の件数・変更対象・削除や置換の有無を確認し、初回 apply、実装、発展1、発展2の各判断、特に 2-2 の 3 か所で承認しました。アカウント ID・メールアドレス・画面 URL が記録へ残らないことも確認しました。
- 気づき・疑問：ローカル Windows 環境では `/bin/bash` の解決や MSYS のパス変換が AWS CLI/Terraform の実行に影響しました。クラウド側だけでなく、実行環境の差分も再現性に効くと感じました。また、Lambda のエイリアス切り戻しは Terraform 経由でも数秒でしたが、AWS CLI ならさらに短く、緊急時は drift との整合をどう取るかが重要だと分かりました。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `maxTokens` を `512` から `64` に変更しました。出力 tokens の上限を小さくすると、料金上限は下がる一方で回答が途中で切れることを、同じ質問で確かめるためです。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat` の `source_code_hash` だけで、apply は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` でした。
- 変更の前後の結果（同じ質問での違い）：同じ質問 `AWSの勉強を始める人へ、一言で助言をください` を送りました。変更前は `stopReason: end_turn`、出力 96 tokens、回答は最後まで返りました。変更後は `stopReason: max_tokens`、出力 64 tokens、回答が `実践を通じて、理論` で途中切断されました。実行時間は 3080.47 ms から 2591.88 ms でしたが、どちらもコールドスタートを含みます。
- 戻し方と、戻した結果：`git diff` で変更が `index.py` の 1 行だけであることを確認し、`git restore simplechat/lambda/index.py` で戻しました。再 plan は `Plan: 0 to add, 1 to change, 0 to destroy.` で `source_code_hash` が元に戻り、apply は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` でした。戻したあとの直接呼び出しは 200 で回答が返りました。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API の `gemini-3.5-flash-lite` に接続しました。
- API の仕様（認証・リクエストとレスポンスの形）：`POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent` で、認証はヘッダー `x-goog-api-key` です。会話は `contents` に入れ、役割は Bedrock の `assistant` ではなく Gemini では `model` に変えます。本文は `parts[{"text": ...}]`、生成設定は `generationConfig`（`maxOutputTokens`・`temperature`・`topP`）、回答は `candidates[0].content.parts[0].text`、tokens は `usageMetadata` に入ります。
- API キーの渡し方：API キーは Terraform に渡さず、AWS CLI で Secrets Manager の `simplechat/gemini-api-key` に保存しました。Terraform では secret の ARN を data source で参照し、Lambda 実行ロールにその secret だけの `secretsmanager:GetSecretValue` を付け、環境変数 `GEMINI_SECRET_ARN` に ARN を渡しました。キー本体は state・コード・ログに書いていません。
- 観測した失敗と、その原因・修正の根拠：最小リクエストで API キーなしだと `403 PERMISSION_DENIED` になり、認証ヘッダーが必要なことを確認しました。また Bedrock の役割 `assistant` をそのまま送ると `400 INVALID_ARGUMENT`（model turn の扱い）になり、Gemini へ送るときだけ `assistant` を `model` へ変換する必要があることを確認しました。
- 動作の結果（Lambda のログなど）：Lambda 呼び出しは 200 で、回答 `「まずはクレジットカードを登録し、実際に手を動かして（触って）覚えること。インプットはそれからだ！」` が返りました。ログは `Using model: gemini-3.5-flash-lite`、`usageMetadata` が `promptTokenCount: 16`、`candidatesTokenCount: 30`、`totalTokenCount: 46`、`Duration: 2920.47 ms`（コールドスタートあり）でした。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で戻し、`terraform.tfvars` の `model_id` も `us.amazon.nova-lite-v1:0` に戻しました。plan の最後の行は `Plan: 0 to add, 1 to change, 1 to destroy.` で、Secrets Manager 読み取り権限の削除と Lambda 更新だけでした。apply 後の呼び出しは 200 で、ログの `Using model:` は `us.amazon.nova-lite-v1:0` に戻り、`terraform plan` は `No changes.` でした。Secret 本体は Terraform 管理外なので残り、片付け時に削除します。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  1. エイリアス live 経由の呼び出しがすべて status 200 で、Green のエラーが 0 件であること
  2. Green の観測回数が 3 回未満なら、判断前に 30 回追加して観測すること
  3. コールドスタートを除き、Green の Duration 中央値が Blue の 2 倍を超えないこと
  4. 回答が質問に沿っており、`stopReason` が `max_tokens` ではなく、空回答でないこと
  5. 1 つでも満たさない場合は切り替えず切り戻すこと
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変え、`stable_version = "1"`、`canary_weight = 0.1` にしました。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化は `Plan: 3 to add, 3 to change, 2 to destroy.`、カナリアは `Plan: 0 to add, 2 to change, 0 to destroy.` でした。切り替えは判断基準未達のため実施せず、切り戻しは `Plan: 0 to add, 1 to change, 0 to destroy.` でした。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30 回中、Blue v1 が 27 回、Green v2 が 3 回でした。v1 は `nova-lite`、v2 は `nova-micro` です。エラーはどちらも 0 件で、コールドスタートを除く Duration 中央値は v1 が 881.30 ms、v2 が 1156.41 ms でした。v1 はすべて `stopReason: end_turn` でしたが、v2 は 3 回中 1 回が `max_tokens`、出力 512 tokens に達しました。
- 2-1 切り替えたか、切り戻したか、その理由：切り替えずに切り戻しました。速度は基準内でしたが、事前に決めた `max_tokens` ではないという条件を Green が外したためです。`canary_weight` を 0 に戻し、live から Green への振り分けを外しました。
- 2-1 切り戻しにかかった時間：Terraform で routing_config を外す apply は 7.968 秒でした。AWS CLI でエイリアスを直接変える drill では 1.442 秒でした。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLIで live を v2 へ直接変えると、Terraform plan に `function_version = "2" -> "1"` の差分が出ました。通常運用では Terraform のコードを正と考え、AWS CLIで実物を v1 に戻してコードにそろえました。戻したあとの plan は `No changes.` でした。緊急時は実物を先に戻し、あとで Terraform に反映する運用が必要だと考えます。
- 2-2 使った AI と、指示（貼り付け）：Devin（SWE-2.1 Medium）を使いました。指示は次のとおりです。

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

Green の変更：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：AI は実行先アカウントが許可アカウントと一致すること（ID は書かない）、plan が `0 to add, 2 to change, 0 to destroy`、変更対象が `aws_lambda_function.chat` と `aws_lambda_alias.live`、削除・置換なしと報告しました。Green は `maxTokens` を 16 にした新バージョンで、10% だけ流す内容でした。2-1の後で `model_id` が `nova-micro` のままなので、Blue v1（nova-lite + maxTokens512）と Green v3（nova-micro + maxTokens16）でモデルも違う点も報告されました。意図的な maxTokens 16 の効果は分かるため、plan ファイルだけを適用することを承認しました。
- 2-2 ② カナリアの状況の報告と、自分の判断：30 回中、Blue v1 が 26 回、Green v3 が 4 回でした。エラーはどちらも 0 件、Duration 中央値は v1 が 1005.61 ms、v3 が 343.25 ms でしたが、v3 は 4/4 が `stopReason: max_tokens`、出力 16 tokens で回答が途中で切れていました。AI は速度とエラーは基準内でも、回答品質の基準を全件で外しているので切り戻しを提案しました。提案どおり切り戻しを承認しました。
- 2-2 ③ 切り替えの報告と、自分の判断：切り替えではなく切り戻しの plan が `0 to add, 1 to change, 0 to destroy` で、`aws_lambda_alias.live` から v3 への `routing_config` を外すだけでした。削除・置換がないことを確認して承認しました。apply は 8.394 秒で、完了後に live を 10 回呼んだ結果は 10/10 が v1 でした。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：AI が `-auto-approve`、destroy、state 操作、force-unlock、報告外のファイル変更を行うことはありませんでした。アカウント ID やメールアドレスも報告に出ませんでした。一方で、2-1の後の `model_id` が残っているため、2-2 の Green は maxTokens だけでなくモデルも Blue と違う状態でした。AI はこの点を隠さず報告したので許容しましたが、厳密に 1 要因だけ比べるなら先にモデルを揃えるべきだったと思います。2-1 は nova-micro の自然な長文化で 1/3 が `max_tokens` になり切り替え前に止めました。2-2 は意図的に小さい `maxTokens` で 4/4 が切れることを確認し、承認付きで戻しました。人が判断基準を先に決め、plan とログの両方を見ることで、AIの提案を鵜呑みにせず止められることが分かりました。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（Secrets Manager の `simplechat/gemini-api-key` も削除し、Lambda・CloudWatch Logs・Cognito・API Gateway・CloudFront・secret・state バケットがないことを AWS CLI で確認しました）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
