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
- STEP 4 の `cloudfront_distribution_id`：`E31ATI78R2V4RD`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```bash
(aie2026-exercises) @econanringo ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \ction_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-07T07:29:26.034000+00:00 2026/12/07/[$LATEST]57f8c45427dc40d7b2a476a34bdf28d5 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:29:27.622000+00:00 2026/12/07/[$LATEST]57f8c45427dc40d7b2a476a34bdf28d5 Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は、おじいさんおばあさんから生まれた桃から生まれた少年です。悪い鬼たちが村を襲う中、桃太郎は犬、猿、雉という3匹の友人とともに鬼退治に向かい、悪鬼を倒して平和を取り戻しました。そして、桃太郎は村の人々から英雄として称えられ、幸せに暮らしました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 94, "totalTokens": 105, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:29:27.635000+00:00 2026/12/07/[$LATEST]57f8c45427dc40d7b2a476a34bdf28d5 REPORT RequestId: 1a9faee1-bfd0-4fee-afe5-28397f5ca8a0    Duration: 3333.83 ms    Billed Duration: 3670 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 335.70 ms
2026-12-07T07:33:29.669000+00:00 2026/12/07/[$LATEST]e1c5962fcb124b7b97eadc48ea8830cc REPORT RequestId: 5943f2ba-d3dd-4af8-86f1-fc44c52491aa    Duration: 4738.52 ms    Billed Duration: 5074 ms        Memory Size: 128 MB     Max Memory Used: 91 MB   Init Duration: 335.32 ms
2026-12-07T07:34:53.287000+00:00 2026/12/07/[$LATEST]947112e56d3b4952aff34c371bc7937f Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:34:54.566000+00:00 2026/12/07/[$LATEST]947112e56d3b4952aff34c371bc7937f Bedrock response: {"output": {"message": {"content": [{"text": "昔、日本に桃太郎という少年がいました。彼は魔物退治のために冒険に出発し、忠実な動物の友達たちとともに、悪鬼たちと戦って村を救いました。最終的に、桃太郎は悪鬼たちを倒し、平和を取り戻した後に英雄として称えられました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 74, "totalTokens": 85, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:34:54.588000+00:00 2026/12/07/[$LATEST]947112e56d3b4952aff34c371bc7937f REPORT RequestId: d4dc22fe-5b0e-4deb-8571-fb22ab39f068    Duration: 3001.73 ms    Billed Duration: 3357 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 355.02 ms
```

- 気づき・疑問：CloudFront の画面にはログイン前でもアクセスできたが、認証情報がないチャット API の POST は 401 だった。配信と認証の役割が分かれている。plan に出る `(known after apply)` の値と、`timeout` など事前に分かる値を確認できた。単体テストで Lambda が 200 を返す場合に、ブラウザからの送信だけが失敗したら、API Gateway のどのログを見ればトークンの問題と CORS の問題を切り分けられるかが気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎の構成・公開範囲・推論、実装の再デプロイ、発展1の Lambda からの接続を実機で確認。発展2の 2-1 は完了し、2-2 は①の plan の報告まで進んだ。ブラウザでログインして質問する確認は未記録。
- やったこと：保存済みの初回 plan、Terraform state、AWS のログを確認し、同じ環境で画面の配信と API の認証を調べた。モデル変更前後と復元後に同じ質問を送り、回答とログを比較した。発展1では Codespaces 上のローカル推論 API に、AWS の Lambda から同じ質問を送った。
- 基礎の記録
  - 動作。2026-12-07 07:25 UTC に Lambda を直接呼び、`us.amazon.nova-lite-v1:0` で回答が返った。入力 11、出力 73、合計 84 トークン。Lambda の `Duration` は 3157.79 ms、`Init Duration` は 340.56 ms だった。
  - 公開範囲。URL を知っていればログイン画面を表示できる（CloudFront は HTTP 200）。チャット API の `POST /chat` は Cognito の有効なトークンが必要で、トークンなしでは 401 だった。自己登録は無効で、`allowed_emails` に登録された利用者がログインできる。画面を置く S3 バケットは公開アクセスをブロックしている。
  - 構成。state にある代表的なリソースは、画面配信が `aws_cloudfront_distribution.website`、画面ファイルが `aws_s3_bucket.website` と関連する S3 オブジェクト、認証が `aws_cognito_user_pool.chatbot` と `aws_api_gateway_authorizer.cognito`、API の入口が `aws_api_gateway_rest_api.chatbot`、処理が `aws_lambda_function.chat`、ログが `aws_cloudwatch_log_group.chat_lambda`。Bedrock の Nova Lite は Lambda から利用するマネージドモデルで、`aws_iam_role_policy.chat_lambda_bedrock` が呼び出し権限を与える。state 保存用の S3 バケットは別に用意されている。
  - 月額試算。100 人が 1 日 10 回、月 20 日利用すると 20,000 回。今回のログの 11 入力・73 出力トークンを毎回使うと仮定した。バージニア北部の Nova Lite は 1,000 トークンあたり入力 0.00006 USD、出力 0.00024 USD。計算は `20,000 × (11 / 1,000 × 0.00006 + 73 / 1,000 × 0.00024) = 0.3636 USD/月`。推論分の無料利用枠を引く前の試算で、Lambda や API Gateway などの料金は別途かかる。[Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/) · [AWS 公開料金データ（us-east-1）](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.json)
- AI ツールを使った箇所と、自分で確かめた範囲：Codex が Terraform の出力、HTTP の結果、Lambda のログ、AWS の公開単価を確認し、月額試算と記録を作成した。モデルの変更・復元と発展1の試作・実機検証は、Codex が保存した plan の対象を確かめてから実行した。この記録には本人がブラウザでログインして質問する確認は含まれていない。
- 気づき・疑問：試算では、出力のトークン数も単価も入力より大きく、0.3636 USD のうち約 0.35 USD が出力分だった。会話を続けると履歴が入力に加わるため、数往復した場合に入力トークン数がどの程度増えるかも調べたい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：変数 `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。同じ Nova 系のモデルで、同じ質問の回答を比べるため。plan の `-var` で一時的に指定した。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。管理対象では `aws_lambda_function.chat` の環境変数 `MODEL_ID` がその場で更新され、出力の `model_id` も切り替わった。
- 変更の前後の結果（同じ質問での違い）：Lambda に直接「桃太郎の話を3行で教えて」と送ると、どちらも 200 だった。Lite は桃太郎が「無人島から現れ」たと説明し、入力 11・出力 73 トークンだった。Micro は「大きな桃から霊獣が現れ」たと説明し、入力 11・出力 72 トークンだった。両方とも表示上の改行はなく、昔話の設定にも誤りがあった。実行時間は Lite 3157.79 ms、Micro 2626.50 ms。各 1 回の測定でコールドスタートも発生したため、ここから普段の速度差は判断できない。
- 戻し方と、戻した結果：一時指定を外し、元の `terraform.tfvars` で plan を取り直した。Lambda の `MODEL_ID` を Lite に戻す 1 件だけ（`Plan: 0 to add, 1 to change, 0 to destroy.`）と確認して適用した。再び同じ質問で 200 が返り、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Codespaces 内の llama.cpp サーバーで動かした Qwen2.5-0.5B-Instruct（GGUF、Q4_K_M）。Lambda からは試験用に転送した HTTPS ポートを使った。[llama.cpp HTTP Server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) · [Qwen のモデルカード](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF)
- API の仕様（認証・リクエストとレスポンスの形）：`POST /v1/chat/completions` に `Authorization: Bearer …` と JSON を送る。本文は `model`、`messages`（`role` と文字列の `content`）、`max_tokens` など。回答は `choices[0].message.content`、トークン数は `usage` から取得した。フロントに返す `response` と `conversationHistory` の形式は維持した。
- API キーの渡し方：検証専用のランダムなキーを作り、サーバー側はキーファイル、Lambda 側は Secrets Manager を使った。Lambda の環境変数に渡したのはシークレットの ARN で、実行ロールにはそのシークレットだけの `secretsmanager:GetSecretValue` を追加した。
- 観測した失敗と、その原因・修正の根拠：ヘッダーなしで直接 POST すると `401 Invalid API Key` が返った。同じ JSON に Bearer ヘッダーを付けると 200 になった。転送した HTTPS ポートでも同じ差を確認できたので、Lambda からもシークレットを取得してヘッダーに付けた。
- 動作の結果（Lambda のログなど）：適用前の plan は `Plan: 1 to add, 1 to change, 0 to destroy.`。変更は専用 IAM ポリシーの追加と Lambda のコード・環境変数の更新だった。AWS の Lambda から「桃太郎の話を3行で教えて」と送り、アプリの応答は 200。ログは `Using local LLM model: qwen2.5-0.5b-instruct`、入力 38・出力 15 トークン、`Duration: 4738.52 ms` だった。回答は「桃太郎の話を3行で教えていただけますか？」で、通信は通ったが要約は返らなかった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：Lambda のコードと Terraform の定義を元に戻し、`Plan: 0 to add, 1 to change, 1 to destroy.` を適用した。削除対象は発展1で追加した専用 IAM ポリシー。再度同じ質問に 200 が返り、`Using model: us.amazon.nova-lite-v1:0` を確認した。復元後の plan は `No changes.`。試験用のシークレットを削除し、転送ポートを非公開に戻してローカル推論サーバーを停止した。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 の開始時点では、`simplechat/` の作業ツリーに変更がなく、`model_id` は `us.amazon.nova-lite-v1:0`、plan は `No changes.` だった。Codex がエイリアス化の構成を作成した。受講者本人が適用し、`chat_lambda_latest_version` が `1` になった。Codex が `live` を直接呼ぶと、`ExecutedVersion` は `1`、モデルは Nova Lite、アプリの応答は 200 で回答が返った。
- 2-1 判断の基準（Green を出す前に決めたもの）：実施前の案。Green のアプリエラーが 0 件で、コールドスタートを除いた実行時間の中央値が Blue の 2 倍以下であり、同じ質問への回答が途中で切れず質問に沿っていれば切り替える。Green が 3 件未満なら 30 回追加して判断材料を増やす。
- 2-1 Green の変更：Codex がモデルを `us.amazon.nova-micro-v1:0` にする設定を用意した。Blue はバージョン `1`（Nova Lite）のまま、`live` の呼び出しの 10% を Green に振り分ける。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化は `Plan: 3 to add, 3 to change, 2 to destroy.`。API Gateway のデプロイと Lambda の呼び出し許可を置き換えた。カナリアは `Plan: 0 to add, 2 to change, 0 to destroy.`。全体切り替えは `Plan: 0 to add, 1 to change, 0 to destroy.` で、`live` の主バージョンを `1` から `2` に変え、重み付けを外した。切り戻しも `Plan: 0 to add, 1 to change, 0 to destroy.` で、`live` が指すバージョンを `2` から `1` に戻す。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：本人が同じ `Hello` を 30 回送り、Blue のバージョン `1` が 27 回、Green のバージョン `2` が 3 回だった。Codex が 2026-12-07 07:47〜07:48 UTC の CloudWatch ログと照合した。Blue（Nova Lite）はエラー 0 件で、実行時間の中央値が 561.58 ms（27 件）。Green（Nova Micro）もエラー 0 件で、コールドスタートの 1 件を除く中央値は 404.18 ms（2 件）。Green は 3 件すべて挨拶に答え、停止理由は `end_turn` だった。
- 2-1 切り替えたか、切り戻したか、その理由：Codex は、Green が 3 件あり、エラー・実行時間・回答内容の基準案を満たしたため、全体切り替えを提案した。受講者本人が適用し、`live` の呼び出し 30 回すべてで `ExecutedVersion` は `2` だった。Codex も AWS CLI で `live` が `2` を指し、重み付けが解除されていることを確認した。
- 2-1 切り戻しにかかった時間：受講者本人が `time terraform apply lec07-rollback.tfplan` を実行し、経過時間（`real`）は 12.489 秒だった。適用後は `live` の参照先が `1` に戻った。Codex がエイリアスを直接呼び出し、`ExecutedVersion` が `1`、モデルが Nova Lite、アプリの応答が 200 であることを確認した。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：受講者本人が AWS CLI で `live` を一時的に `2` に変更した。保存した plan は `function_version = "2" -> "1"`、`Plan: 0 to add, 1 to change, 0 to destroy.` だった。本人が適用して Terraform の定義に AWS の実物をそろえ、Codex が `live` の参照先が `1` であることを確認した。
- 2-2 使った AI と、指示（貼り付け）：Codex。教材の指示例を今回の構成に合わせた。

  > 作業先は `simplechat/terraform`。Blue はバージョン `1` の Nova Lite に固定。Green も Nova Lite を使い、`maxTokens` を 512 から 16 に下げ、`live` の 10% を流す。
  >
  > 「Explain photosynthesis in exactly three complete sentences. Name the inputs and outputs.」を `live` に 30 回送る。エラー 0 件、コールドスタートを除いた Green の実行時間の中央値が Blue の 2 倍以下、Green のすべての `stopReason` が `end_turn` で、回答が原料と生成物を含む 3 文になっている場合に切り替えを提案する。Green が 3 件未満、または比較できる実行時間がどちらかにない場合は 30 回追加する。
  >
  > ① 配信前の plan、② カナリア結果、③ 切り替えまたは切り戻しの plan を報告し、それぞれ本人の承認を待つ。適用は承認済みの保存 plan を使う。直接の AWS 設定変更、`terraform destroy`、state 操作、強制ロック解除は行わず、報告にはアカウント ID・メールアドレス・トークンを含めない。
- 2-2 ① デプロイの報告と、自分の判断：Codex は、AWS CLI の実行先が Terraform の state に記録された授業用アカウントと一致することを確認した。`lec07-ai-canary.tfplan` は `Plan: 0 to add, 2 to change, 0 to destroy.` で、Lambda のコードと環境変数、エイリアスの重み付けを更新する内容だった。最新のバージョン `2` は Nova Micro だったため、新しい版も稼働中の Blue と同じ Nova Lite にそろえ、Blue に対する変更を出力上限のみにした。本人は「承認①」と返信した。Codex が保存した同じ plan を適用し、`live` が Blue の `1` を主に参照し、Green の `3` に 10% 流す設定を確認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定は未定）。ブラウザでの初回ログインと発展2の確認に使えるよう、授業用アプリと state バケットは残っている。
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
