# 第7回 解答

## 演習

`Student` ロールで Nova Lite に `Hello` を送り、回答を確認した。画面のビルド、state 用 S3 バケットの作成、`terraform init`・`fmt -check`・`validate` まで完了。

## 宿題（基礎・途中）

- 公開範囲：ログイン画面は誰でも開ける。チャットは招待された利用者のみ。自己登録は無効。
- 構成：CloudFront が S3 の画面を配信する。API Gateway が Cognito のトークンを確認し、Lambda が Bedrock を呼ぶ。実行ログは CloudWatch Logs に残る。
- 推論費の仮試算：月2万回、1回あたり入力200・出力100トークンなら、Nova Lite は月0.72 USD。入力・出力とも仮定値。単価は100万トークンあたり入力0.06 USD、出力0.24 USD。[AWSの単価説明](https://aws.amazon.com/blogs/machine-learning/customizing-text-content-moderation-with-amazon-nova/)
- AI利用：AWS の本人認証は自分で行った。コマンド操作、構成の確認、試算には Codex を使用。
