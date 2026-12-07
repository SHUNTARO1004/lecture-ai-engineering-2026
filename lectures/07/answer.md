# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎の途中。以下は教材のコードを読んで確認した内容。AWS での動作確認は未実施。
- 公開範囲：CloudFront の URL を開くと、誰でもログイン画面を表示できる。画面ファイルを保存する S3 は一般公開せず、CloudFront に読み取りを許可している。利用者は管理者が登録し、画面からは新規登録できない。`POST /chat` では API Gateway が Cognito のトークンを検証する。ログイン前のリクエストに対する 401 は、デプロイ後に確認する。

| 役割 | 教材の Terraform 定義 |
|---|---|
| 画面の保存・配信 | `aws_s3_bucket.website` に画面を置き、`aws_cloudfront_distribution.website` から配信する。 |
| ログイン | `aws_cognito_user_pool.chatbot` で利用者を管理し、`aws_cognito_user.allowed` で招待対象を登録する。 |
| 質問の受付 | `aws_api_gateway_method.chat_post` が `aws_api_gateway_authorizer.cognito` による認証を要求する。 |
| 回答の生成 | `aws_lambda_function.chat` が質問と会話履歴を Bedrock に送り、回答を返す。モデルは Lambda の環境変数 `MODEL_ID` で指定する。 |
| ログ | `aws_cloudwatch_log_group.chat_lambda` にモデル名、Bedrock の応答、Lambda の実行時間が記録される設定。 |

- 月額試算の前提：100 人が 1 日 10 回、月 20 日使うと月 20,000 回。Nova Lite v1 の参考単価を 100 万トークンあたり入力 0.06 USD、出力 0.24 USD とすると、1 回あたりの平均入力を I、平均出力を O として、推論費は月 `20,000 × (I × 0.06 + O × 0.24) / 1,000,000` USD。例えば入力 200・出力 100 と仮定すれば月 0.72 USD。これは仮の計算例で、実測後にログの `usage` の値で計算し直す。会話履歴も入力に含む。無料枠は差し引かず、配信・API・Lambda・ログ等の料金は別途かかる。[AWS の単価説明](https://aws.amazon.com/blogs/machine-learning/customizing-text-content-moderation-with-amazon-nova/) ／ [Bedrock 料金表](https://aws.amazon.com/bedrock/pricing/)
- AI の利用範囲：Codex が Terraform と Lambda のコードを読み、構成と試算を整理した。本人による AWS 上の確認結果は未記入。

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
