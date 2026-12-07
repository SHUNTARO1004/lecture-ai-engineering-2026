# 第7回 解答

## 演習

`Student` ロールで Nova Lite に `Hello` を送り、回答を確認した。画面のビルド、state 用 S3 バケットの作成、`terraform init`・`fmt -check`・`validate` まで完了。

- 変更計画：`Plan: 36 to add, 0 to change, 0 to destroy.`
- 適用結果：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- CloudFront ID：`E4CHXFMZT70CO`
- ログイン前の POST /chat：`HTTP/1.1 401 Unauthorized`

<details><summary>Lambda の作成計画</summary>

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

</details>


- 質問「日本の首都を都市名だけで答えてください。」への回答は「東京（とうきょう）です。」。

<details><summary>実行ログ（UTC、ログストリーム名省略）</summary>

```text
2026-12-07T06:26:29.715000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:26:30.372000+00:00 Bedrock response: {"output": {"message": {"content": [{"text": "東京（とうきょう）です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 10, "totalTokens": 21, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:26:30.376000+00:00 REPORT RequestId: 52bd0e67-a2b4-4a28-83de-7c5dd151b740	Duration: 2420.03 ms	Billed Duration: 2757 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 336.14 ms
```

</details>

## 宿題（基礎）

- 公開範囲：ログイン画面は誰でも開ける。チャットは招待された利用者のみ。自己登録は無効。
- 構成：CloudFront が S3 の画面を配信する。API Gateway が Cognito のトークンを確認し、Lambda が Bedrock を呼ぶ。実行ログは CloudWatch Logs に残る。
- 動作：12月7日 15:26（日本時間）。Nova Lite の入力は11、出力は10トークン。Lambda の実行時間は2420.03 ms。
- 推論費：今回と同じ長さの質問と回答を月2万回（100人 × 10回 × 20日）とすると、2万 ×（11 × 0.06 ＋ 10 × 0.24）÷ 100万 ＝ 月0.0612 USD。単価は100万トークンあたり。無料枠適用前、推論分のみ。[AWSの単価説明](https://aws.amazon.com/blogs/machine-learning/customizing-text-content-moderation-with-amazon-nova/)
- AI利用：AWSとチャットの初回ログインは本人が実施。デプロイ、質問送信、ログ確認、試算は Codex を使用。

## 片付け

削除済み。

```text
Apply complete! Resources: 0 added, 0 changed, 36 destroyed.
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
```
