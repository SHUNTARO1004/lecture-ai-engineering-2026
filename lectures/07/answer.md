# 第7回 解答

## 演習

`lec07` で Codespace を起動。AWS 上の動作は未確認。

## 宿題（基礎・途中）

- 公開範囲：ログイン画面は誰でも開ける。チャットは招待された利用者のみ。自己登録は無効。
- 構成：CloudFront が S3 の画面を配信する。API Gateway が Cognito のトークンを確認し、Lambda が Bedrock を呼ぶ。実行ログは CloudWatch Logs に残る。
- 推論費の仮試算：月2万回、1回あたり入力200・出力100トークンなら、Nova Lite は月0.72 USD。入力・出力とも仮定値。単価は100万トークンあたり入力0.06 USD、出力0.24 USD。[AWSの単価説明](https://aws.amazon.com/blogs/machine-learning/customizing-text-content-moderation-with-amazon-nova/)
- AI利用：構成の読み取りと試算に Codex を使用。本人による動作確認は未実施。
