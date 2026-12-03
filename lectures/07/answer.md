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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2I21KM2OOJKQF`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T05:11:27.927000+00:00 2026/12/02/[$LATEST]036e5090619c4e7eaa8a20ce5d8d2bfe Using model: us.amazon.nova-lite-v1:0
2026-12-02T05:11:31.547000+00:00 2026/12/02/[$LATEST]036e5090619c4e7eaa8a20ce5d8d2bfe Bedrock response: {"output": {"message": {"content": [{"text": "ノーベル賞の受賞式や関連イベントに出席し、写真を撮ることは多くの人にとって魅力的な体験です。以下に、ノーベル賞関連のイベントや受賞式の写真を撮るためのヒントをいくつか紹介します。\n\n### ヒント\n\n1. **許可を得る**:\n    - 撮影には公式の許可が必要な場合があります。イベント主催者や公式ウェブサイトで撮影に関する規則を確認しましょう。\n\n2. **プロカメラマンのガイド**:\n    - プロカメラマンのワークショップやガイドブックを参考にすると、最高の瞬間を捉えることができます。\n\n3. **機材の準備**:\n    - 高性能カメラと望遠レンズを持っていきましょう。明るい場所での撮影になることが多いため、光の管理が重要です。\n\n4. **予備バッテリー**:\n    - 長時間のイベントでは予備のバッテリーが必須です。\n\n5. **撮影ポジション**:\n    - 公式発表や受賞スピーチが行われる場所の近くに座席を確保しておくと良いでしょう。\n\n6. **フラッシュの使用**:\n    - 公式イベントではフラッシュの使用が禁止されていることが多いので、カメラの設定をあらかじめ確認しておきましょう。\n\n7. **ポートレート撮影**:\n    - 受賞者やスピーチを行う人のポートレート写真を撮る際には、相手に敬意を払い、タイミングを見計らってシャッターを押しましょう。\n\n8. **事前情報**:\n    - 受賞者が誰なのか、スピーチの時間帯や内容を事前に調べておくと、より的確なタイミングでシャッターを押せます。\n\n### イベント情報\n\nノーベル賞関連のイベントは一般的に年末に開催されます。ウェブサイトやニュースで最新情報を確認し、チケットやビザなどの必要な手続きを済ませておくことが大切です。\n\n### ウェブサイト\n\n- [ノーベル賞公式サイト](https://www.nobelprize.org/)\n- [スウェーデン政府観光局](https://www.sweden.se/travel-and-tourism/)\n\nぜひ、これらのヒントを参考にして、素敵な写真を撮ってください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 484, "totalTokens": 491, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T05:11:31.568000+00:00 2026/12/02/[$LATEST]036e5090619c4e7eaa8a20ce5d8d2bfe REPORT RequestId: 8508df98-599c-4030-be63-7dd48d84e280	Duration: 5359.98 ms	Billed Duration: 5716 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 355.15 ms
2026-12-02T05:11:49.040000+00:00 2026/12/02/[$LATEST]036e5090619c4e7eaa8a20ce5d8d2bfe Using model: us.amazon.nova-lite-v1:0
2026-12-02T05:11:53.454000+00:00 2026/12/02/[$LATEST]036e5090619c4e7eaa8a20ce5d8d2bfe Bedrock response: {"output": {"message": {"content": [{"text": "ノーベル賞は世界最高の栄誉の一つであり、その受賞は非常に競争が激しいです。ノーベル賞を受賞するためには、卓越した研究業績や社会に大きな影響を与える発明、貢献が必要です。以下に、ノーベル賞受賞に向けての一般的なアプローチをいくつか紹介します。\n\n### 1. 卓越した研究を行う\nノーベル賞は科学的発見や重要な貢献に対して与えられる賞です。そのため、卓越した研究を行い、新たな発見や理論を提案することが重要です。\n\n- **研究のテーマを選ぶ**: 物理学、化学、生理学または医学、文学、平和、経済学のいずれかの分野で卓越した業績を残すことが求められます。\n- **研究の質を高める**: 研究の質を高めるには、長期的な研究計画を立て、専門家や同僚からのフィードバックを取り入れ、研究の精度と信頼性を高めることが重要です。\n\n### 2. 論文を発表する\n研究成果を発表することで、その価値が広く認識され、他の研究者や専門家からの評価を得ることができます。\n\n- **査読付きの学術雑誌に投稿する**: 高品質の研究は、査読付きの学術誌に投稿することが重要です。査読を通じて、研究の質と重要性が評価されます。\n- **国際会議で発表する**: 国際会議で研究を発表することで、さらなる評価やフィードバックを得ることができます。\n\n### 3. 業績を広く知らしめる\nノーベル賞受賞者は、その業績が広く認識されていることが多く、受賞に至ります。\n\n- **メディアやインタビューに対応する**: メディアやインタビューを通じて、研究の重要性や社会への影響について語ることで、業績を広く知らしめることができます。\n- **コラボレーションや共同研究を行う**: 他の研究者や組織とのコラボレーションや共同研究を行うことで、研究の範囲を広げ、業績を高めることができます。\n\n### 4. 継続的な努力\nノーベル賞を受賞するには、長期的な努力と継続的な研究が必要です。\n\n- **研究への情熱を持ち続ける**: 研究への情熱と探究心を持ち続けることが重要です。新しい"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 502, "outputTokens": 512, "totalTokens": 1014, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T05:11:53.468000+00:00 2026/12/02/[$LATEST]036e5090619c4e7eaa8a20ce5d8d2bfe REPORT RequestId: 07b5118f-b2da-4171-b897-330705aaaff5	Duration: 4428.11 ms	Billed Duration: 4429 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：ノーベル賞を撮りたい、と打ち込んだ時と、ノーベル賞を取りたい、と打ち込んだ時の答えが違った。撮りたいの時は撮影、取りたいの時は取得と解釈していた。普段 Claude Code に誤字脱字多めで送ってもちゃんと解釈してくれるのに。なんの違いかがわからない。同じ文を Claude に送ると「2通りに読める」として、両方の答えを出したうえで聞き返してきた。違いは誤字を直す力ではなく、別の読み方に気づいて決めつけずに確かめるかどうかだった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1・2-2 とも）まで
- やったこと：基礎（AWS にデプロイし、公開範囲・構成・月額試算）→ 実装（model_id を nova-micro に変えて比べ、戻した）→ 発展1（接続先を Gemini API に変えて動かし、戻した）→ 発展2-1（エイリアスで nova-micro の Green を 10% 流し、切り替え・切り戻し、CLI で直接戻したときのずれを確認）→ 発展2-2（maxTokens 16 の Green を Copilot に出させ、3 か所で承認して切り戻した）
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-02 05:11（UTC）に画面から 2 回質問した。ログの `Using model:` は 2 回とも `us.amazon.nova-lite-v1:0`。usage は 1 回目が入力 7・出力 484 トークン、2 回目が入力 502・出力 512 トークン（2 回目は前の会話も入力に入るので入力が増えた。出力は上限の 512 に達し、`stopReason` は `max_tokens`）。REPORT の実行時間は 5359.98 ms と 4428.11 ms、メモリは 128 MB のうち 90 MB を使用。
  - 公開範囲：
    - 画面：CloudFront の URL で配信。ログインできるのは `allowed_emails` に書いた 1 アドレスだけ。Cognito のユーザープールが `allow_admin_create_user_only = true` なので、画面からのサインアップはできない（ユーザーは Terraform の `aws_cognito_user.allowed[0]` で作られる）。画面の S3 バケットは公開アクセスを止め、CloudFront 経由（`aws_cloudfront_origin_access_control`）でだけ読まれる。
    - API：`/chat` の POST は `authorization = "COGNITO_USER_POOLS"`。ログインのトークンなしで `curl` すると `HTTP/2 401` が返り、Lambda のログには何も出なかった（API Gateway の段階で止まる）。認証なしで通るのは OPTIONS（ブラウザの CORS の事前確認）だけ。
    - ログインしないとできないこと：質問を送ること（Lambda と Bedrock を呼ぶこと）。
  - 構成（`terraform state list` は 44 行。うち `data.` の 8 行は読み取りだけで、作ったリソースは 36 個＝apply の 36 added と一致）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website` と、その公開ブロック・ポリシー・CORS 設定、`aws_s3_object.index_html`・`config_js`・`frontend["assets/..."]`（js と css）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod` ほか（OPTIONS 用の method・integration・response、エラー時の CORS の `gateway_response`）
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway から呼んでよい許可）、`aws_iam_role.chat_lambda`
    - 回答の生成：Bedrock 自体は Terraform では作らない。`aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel` などと、共有ロールを引き受ける `sts:AssumeRole`）と、Lambda の環境変数 `MODEL_ID`・`SHARED_BEDROCK_ROLE_ARN` で呼ぶ
    - ログ：`aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`（ログを書く権限）
  - 月額試算（Bedrock の Nova Lite の分だけ）：
    - 単価：us-east-1 のオンデマンド（標準）で、入力 $0.06・出力 $0.24／100万トークン。AWS の Price List（2026-12-01 版の us-east-1）で Claude Code が確かめた。講義 p.90〜91 の値と同じ。
    - 前提：月 20,000 回（100人 × 1日10回 × 20日）。
    - 式：月額 ＝ 回数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）
    - 1回目と同じ形（入力 7・出力 484）：20,000 ×（7 × 0.06 ＋ 484 × 0.24）÷ 100万 ＝ 約 $2.33／月
    - 2回目と同じ形（入力 502・出力 512）：20,000 ×（502 × 0.06 ＋ 512 × 0.24）÷ 100万 ＝ 約 $3.06／月
    - 会話が続くと前のやりとりも入力に入るので、入力トークンは回を追うごとに増える。出力は上限 512 で頭打ちになるので、長い会話ほど入力の分が効いてくる。
    - Lambda・API Gateway・CloudFront・S3・Cognito・CloudWatch Logs の料金はこの金額に入っていない（無料枠を使う前の金額は別に確かめる）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - Claude Code（AI）：発展1・発展2-1 のパッチ作成、Codespace のターミナル操作（plan・apply・ログの取得・30 回の呼び出しと集計）、料金表での単価の確認、この answer.md の事実の欄の下書き。2-2 では Copilot の報告と plan・ログの照らし合わせ。
  - GitHub Copilot（AI）：発展2-2 の作業（Green の変更・plan・apply・確認）。
  - 自分で決めた・確かめたこと：apply してよいか（plan を見せてもらってから「はい」。発展2-1 の後半は「進めて」とまとめて任せた）、判断の基準と Green の選び方（problem.md の例から選んだ）、2-2 の 3 回の承認、考察と気づきの言葉、基礎・実装での画面でのログインと質問。
- 気づき・疑問：コード（Terraform）で AWS を動かすと、何が変わるかを plan で先に見てから決められるのが安心だった。

### 実装 の記録

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた（1か所）。小さいモデルにすると、答えの中身・トークン数・時間・料金がどう変わるかを見るため。tfvars の書き換えと plan・apply・ログの取り出しは Claude Code が行い、plan を見て apply してよいかは自分が決めた。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の環境変数 `MODEL_ID`（`"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"`）と、出力の `model_id` だけ。apply は `Resources: 0 added, 1 changed, 0 destroyed.` で、Lambda の設定を直接見ても `MODEL_ID` が nova-micro になっていた。
- 変更の前後の結果（同じ質問での違い）：画面で会話をクリアしてから「東京の観光地を3つ、1行ずつ教えて」を送った。
  - 変更前（nova-lite）：スカイツリー・浅草寺・原宿を、それぞれ2文くらいで説明。usage は入力 15・出力 155、`stopReason` は `end_turn`、REPORT の Duration は 3550.49 ms（Init Duration 344.23 ms つき）。
  - 変更後（nova-micro）：「東京の観光地としては、東京タワー、浅草寺、ディズニーランドがあります。」の1文。usage は入力 15・出力 22、`end_turn`、Duration 2412.92 ms（Init Duration 330.71 ms つき）。ログの `Using model:` も `us.amazon.nova-micro-v1:0` になった。
  - 1回あたりの料金（基礎の単価で計算）は lite 約 $0.000038、micro 約 $0.0000036 で、約10分の1。
  - どちらも「1行ずつ」は守れていない（lite は長すぎ、micro は1文にまとめた）。中身にも誤りがあり、lite は浅草寺を「日本最古の寺院」としていて（東京最古が正しい）、原宿の説明に実在の確認できない店名が入っていた。micro はディズニーランドを東京の観光地に入れていた（千葉県浦安市）。安くて速い代わりに、答えが短く大まかになった。
  - 時間はどちらもコールドスタート（Init Duration）込みの1回ずつなので、速さの差は目安にとどめる。
- 戻し方と、戻した結果：`model_id` を `us.amazon.nova-lite-v1:0` に戻して plan（`Plan: 0 to add, 1 to change, 0 to destroy.`、`MODEL_ID` が micro → lite だけ）→ apply（`Resources: 0 added, 1 changed, 0 destroyed.`、出力の `model_id` が nova-lite）。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（Google AI Studio の無料枠）、`gemini-3.5-flash-lite`。ログの `Using model:` と応答の `modelVersion` も `gemini-3.5-flash-lite` だった。
- API の仕様（認証・リクエストとレスポンスの形）：
  - URL：`https://generativelanguage.googleapis.com/v1beta/models/<モデル名>:generateContent` に POST。認証はヘッダー `x-goog-api-key` に API キー。
  - リクエスト：`contents` に会話を `{"role": "user" または "model", "parts": [{"text": ...}]}` で並べる（Bedrock の `assistant` は Gemini では `model`）。生成量の上限は `generationConfig.maxOutputTokens`（512）。
  - レスポンス：回答は `candidates[0].content.parts[*].text`、止まった理由は `finishReason`、トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`）。parts には `thoughtSignature` という項目も入っていた。
  - 最初に problem.md の curl で 1 回だけ送り（「桃太郎の話を3行で教えて」）、HTTP 200・0.98 秒、`finishReason` STOP、入力 9・出力 37 トークンを確かめた。答えは 1 文で、「3行で」の指示には従っていなかった。
- API キーの渡し方：キーは AWS Secrets Manager のシークレット `simplechat/gemini-api-key` に入れ、Lambda には ARN だけを環境変数 `GEMINI_SECRET_ARN` で渡した。Lambda は実行時に `secretsmanager:GetSecretValue` で読む。IAM ポリシー（`aws_iam_role_policy.chat_lambda_gemini_secret`）で読めるのはこのシークレット 1 つだけ。コード・環境変数・Git・この answer.md にキーそのものは置いていない。
- 観測した失敗と、その原因・修正の根拠：Lambda からの呼び出しでは、429・404・403 や空の回答は起きなかった。準備の段階では、Codespace に `GEMINI_API_KEY` が入っていなかった（12/2 に Codespace を作り直したため、Codespaces secret が未登録）。そのため、このターミナルだけで手入力してからシークレットを作った。
- 動作の結果（Lambda のログなど）：plan は `Plan: 1 to add, 1 to change, 0 to destroy.`（シークレットを読む IAM ポリシーの追加と、`aws_lambda_function.chat` のコード・`MODEL_ID`・`GEMINI_SECRET_ARN` の更新）、apply は `Resources: 1 added, 1 changed, 0 destroyed.`。画面で「東京の観光地を3つ、1行ずつ教えて」を送ると「浅草（浅草寺）／東京タワー／東京スカイツリー」の 3 行が返った。ログは `Using model: gemini-3.5-flash-lite`、`finishReason` STOP、入力 13・出力 16 トークン、Duration 3622.66 ms（Init Duration 343.99 ms つき）、メモリ 92 MB。実装で比べた nova-lite（出力 155）・nova-micro（出力 22）と比べると、いちばん「1行ずつ」の指示どおりで、誤りもなかった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore` で `index.py`・`lambda.tf` を戻し、`model_id` を nova-lite にして plan `Plan: 0 to add, 1 to change, 1 to destroy.`（IAM ポリシーの削除と Lambda の更新）→ apply `Resources: 0 added, 1 changed, 1 destroyed.`。画面で同じ質問を送ると、ログは `Using model: us.amazon.nova-lite-v1:0` だった。シークレット自体は片付けで削除する。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：problem.md の例をそのまま採用。① Green のエラーが 0 件 ② Green の応答時間（REPORT の Duration、コールドスタートの行は除く）が Blue の 2 倍を超えない ③ 回答が質問に沿っている。すべて満たせば切り替え、ひとつでも外れたら切り戻す。Green の件数が 3 件未満のときは、もう一度 30 回呼んでから判断する
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に（1 か所。problem.md の例のとおり）。`stable_version = "1"`、`canary_weight = 0.1`。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（最初のバージョンは 1）
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`（`MODEL_ID` lite→micro と新しいバージョン 2、エイリアスに `routing_config`）
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "1" -> "2"`、`routing_config` が消える）
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "2" -> "1"`）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：エイリアス `live` を 30 回呼んで、バージョン 1 が 27 回、バージョン 2 が 3 回。ログでは、バージョン 1 は `Using model: us.amazon.nova-lite-v1:0`、バージョン 2 は `us.amazon.nova-micro-v1:0`。Duration はコールドスタートの行を除いて、バージョン 1 が平均 779.9 ms（26 件、435.55〜1599.91 ms）、バージョン 2 が平均 495.3 ms（2 件、487.84・502.82 ms）。コールドスタートの行は 2575.15 ms と 2376.78 ms。エラーはどちらも 0 件。「Hello」への答えはどちらも「Hello! How can I assist you today? ...」で始まり、出力は lite 50〜51、micro 31〜32 トークン（`stopReason` はどちらも `end_turn`）。
- 2-1 切り替えたか、切り戻したか、その理由：Green は 3 件で、基準の「3 件未満なら呼び直す」には当たらない。エラー 0 件、応答時間は Blue より短く（2 倍以内）、答えも質問に沿っていたので、基準のとおり切り替えた。切り替えたあとに 10 回呼ぶと、10 回ともバージョン 2 だった。そのあと、手順 6 の練習として切り戻した（5 回とも 1）。基準に照らした判定と plan・apply は Claude Code が行い、自分は「進めて」と指示した。
- 2-1 切り戻しにかかった時間：Terraform では plan 16.9 秒 ＋ apply 12.3 秒で約 29 秒（`time` で計測。tfvars を書き換える時間は含まない）。AWS CLI の `update-alias` は 1.7 秒。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias --function-version 2` のあと `terraform plan` を実行すると `function_version = "2" -> "1"`、`Plan: 0 to add, 1 to change, 0 to destroy.` と、実物とコードのずれが出た。コード（`stable_version = "1"`）にそろえて apply し、もう一度 plan して `No changes.` になったことを確かめた。考察：急ぐときはコマンドで直接戻すと速い（1.7 秒）が、すぐ Terraform のコードも直さないと、次の apply で元に戻ってしまう。
- 2-2 使った AI と、指示（貼り付け）：Codespace の VS Code に入っている GitHub Copilot（エージェント、Copilot Free。モデルは Copilot Fusion、許可は Manual permissions＝コマンドごとに確認）。指示は problem.md の例をもとに、Green と基準を 2-1 と変えたもの（下に貼り付け）。途中で Codespace が自動停止してセッションが消えたので、③の apply だけ新しいセッション（モデル Auto、Default permissions）で続きを頼んだ。
  ```text
  simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
  作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。
  今はエイリアス live がバージョン 1 を指しています（terraform.tfvars は stable_version = "1"、canary_weight = 0）。
  新しいターミナルでは export AWS_PROFILE=lecture-practical-ai-engineering を最初に実行してください。

  Green の変更：simplechat/lambda/index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）。canary_weight は 0.1 にする。
  判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない（コールドスタートの行は除く）、回答が途中で切れない（ログの stopReason が max_tokens でない）。Green が 3 件未満なら、もう一度 30 回呼んでから判断する。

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
- 2-2 ① デプロイの報告と、自分の判断：Copilot は index.py の maxTokens を 16、tfvars の canary_weight を 0.1 にして plan を作った。最初に day7.tfplan という名前で保存しようとしたが、同じ名前のファイルが残っていたので、上書きせずに止まって「day7-green.tfplan で作ってよいか」と聞いてきた。報告は「plan 0 to add, 2 to change, 0 to destroy、aws_lambda_function.chat のコード更新と新バージョン、aws_lambda_alias.live の 10% routing、削除・置き換えなし、apply はまだ」。Claude Code に plan ファイルそのもの（terraform show）と照らし合わせてもらい、同じだったので「承認」した。
- 2-2 ② カナリアの状況の報告と、自分の判断：30 回呼んで Blue（バージョン 1）24 回、Green（バージョン 4）6 回。両方の最初の 1 回をコールドスタートとして除き、Green の応答時間は Blue の約 0.64 倍で基準内。ただし Green は 6 回すべて stopReason が max_tokens（回答が途中で切れた）で基準を満たさないので「切り戻し」を提案してきた。Claude Code がログそのものを数えると、Blue 24 回は全部 end_turn、Green 6 回は全部 max_tokens、エラー 0 件で報告と一致したので、提案どおり「承認」した。
- 2-2 ③ 切り替えの報告と、自分の判断：切り戻しの plan（day7-rollback.tfplan、0 to add, 1 to change, 0 to destroy、aws_lambda_alias.live からバージョン 4 への 10% の振り分けを消すだけ）を報告してきた。Claude Code に plan ファイルと照らし合わせてもらってから「承認」した。apply の途中で Codespace が自動停止し、apply は行われていなかった。新しいセッションで「承認済みの day7-rollback.tfplan だけを apply して確かめて」と頼み、apply（0 added, 1 changed, 0 destroyed）→ live を 30 回呼んで全部バージョン 1、エラー 0 件という報告を受けた。Claude Code が取ったログでもバージョン 1 が 30 回だったので完了とした。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - AI の誤り：今回の Copilot は、心配していた「エラーの数だけ見て stopReason を見落とす」ことはなく、自分から stopReason を数えて切り戻しを提案した。ルールに反した動き（承認前の apply、-auto-approve、ID の記載）も見なかった。plan ファイルの名前が重なったときに、上書きせずに止まって聞いてきた。
  - 自分の側の反省：最初に、コマンドの中身を読まずに Allow を 6 回ほど続けて押してしまった（あとで確かめると、ファイルの読み書きとアカウントの確認だけで、apply はなかった）。「実行の確認が出るたびにコマンドを読む」という決まりを守れていなかった。
  - 2-1 との違い：2-1 は自分（と Claude Code）がコマンドを打ち、判定も基準に照らして出した。2-2 は AI が手を動かし、自分は 3 か所の報告と plan・ログを読んで決めるだけだったが、報告をうのみにせず plan とログを別に見る手間は残った（今回はその照らし合わせを Claude Code に頼んだ）。途中で Codespace が止まると AI のセッションが消えるので、「どこまで済んだか」を実物（エイリアスの状態）で確かめ直す必要があった。
  - 気づいたこと：AI は思ったより賢かったが、報告が正しいかは自分では確かめきれなかった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-03）
- `terraform destroy` の最後の行：`terraform plan -destroy -out=destroy.tfplan`（`Plan: 0 to add, 0 to change, 37 to destroy.`。演習の 36 個と、発展2 で足したエイリアス live）を確かめてから apply し、`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`。発展1 のシークレット `simplechat/gemini-api-key` も `aws secretsmanager delete-secret --force-delete-without-recovery` で削除した。削除後に CLI で Lambda・S3・Cognito・API Gateway・CloudWatch Logs・Secrets Manager に simplechat のものが残っていないことを確かめた。
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（Versions 48 件、DeleteMarkers 32 件を削除）
