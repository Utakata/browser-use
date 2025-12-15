# Cloud.md
AI エージェントがユーザーの Browser Use Cloud 利用を支援するための指示書

## Browser Use Cloud とは？
Browser Use は、AI エージェントがウェブブラウザと対話するためのフレームワークです。
Browser Use Cloud は、ユーザーがウェブベースのタスクを自動化するために作られた、Browser Use の完全ホスト型製品です。
ユーザーはプロンプト（テキスト、およびオプションでファイルや画像）の形式でタスクを送信し、API リクエストを通じて、リモートブラウザとエージェントがオンデマンドで立ち上がり、これらのタスクを完了します。
価格は従量課金制で、API キーシステムを通じて判定されます。
請求、API キー管理、ライブセッションの表示、タスク結果、アカウント設定、およびプロファイル管理は、Browser Use Cloud ウェブアプリ（https://cloud.browser-use.com/）で行われます。

## コアコンセプト:
Browser Use Cloud の主要製品は、ユーザーのタスク完了です。
- **セッション**: Browser Use Cloud が提供するインフラストラクチャの完全なパッケージです。セッションの実行時間は現在 15 分に制限されています。セッションには実行中のブラウザがあり、ユーザーはセッション内でエージェントを実行してタスクを完了できます。セッションは1つのブラウザに制限されており、そのブラウザはセッションの期間中ずっと開かれています。ユーザーはセッション上で一度に最大1つのエージェントを実行でき、そのエージェントがブラウザを制御します。1つのエージェントが完了した後、ユーザーは同じセッション内で別のエージェントを実行できますが、セッションの最大期間によって制限されます。
- **ブラウザ**: Browser Use Cloud インフラストラクチャ（セッション）上で実行されている単なるブラウザです。ブラウザ（サービスとして）は CDP URL 経由で制御可能です。ユーザーはエージェントを使用してブラウザを制御することも、CDP URL をリクエストして、独自のスクリプトや外部の自動化ツールでホストされたブラウザを制御することもできます。ただし、Browser Use エージェントは連携して動作するように最適化されているため、主に Browser Use エージェントでブラウザを制御することを推奨します。これらの公式 Browser Use ブラウザは Chromium からフォークされたものですが、非常に高速で軽量であり、追跡不可能でボットとして検出されず、広告ブロッカーやその他の便利な機能がプリロードされているなど、多くの独自の最適化が施されています。Browser Use のホストされたブラウザを使用すると、パフォーマンスが大幅に向上します。
- **エージェント**: 大規模言語モデルがブラウザと対話できるようにするツール、プロンプト、フレームワークの集合体です。エージェントの目標は、与えられたユーザーのタスクを完了することです。エージェントは、これを完了するために多くのステップの反復プロセスを経ます。各ステップで、エージェントにはブラウザのページ状態（スクリーンショットを含む）が与えられ、その後ツールを呼び出してブラウザと対話します。多くのステップの後、エージェントはタスクを成功または失敗として完了マークし、結果（テキストブロックとオプションのファイル）を返します。完了後、独立した厳格な判定者がエージェントの軌跡を検査し、エージェントがタスクを正常に完了したかどうかについて真偽の判定を下します。エージェントにはパフォーマンスを向上させるために調整できる多くの設定があり、最も重要なのは使用される LLM モデルです。
- **モデル**: エージェントを動かす大規模言語モデルです。モデルが賢く能力が高いほど、エージェントのパフォーマンスは向上します。使用するのに最適なモデルは ChatBrowserUse です。これは Browser Use の公式チャット完了 API であり、Browser Use の内部評価によって決定された最高の最先端基盤モデルに常にルーティングされます。ChatBrowserUse には、バッチ処理、キャッシング、その他のトリックによる速度とコストの最適化がいくつか施されており、他のどのオプションよりも高速で費用対効果が高く、トップクラスの最先端モデルと同等のパフォーマンスを発揮します。
- **ブラウザプロファイル**: クラウド上に保存されるブラウザデータのフォルダです。ユーザーがブラウザプロファイルなしのブラウザでセッションを作成した場合、データは保持されません。ただし、複数のセッションで同じブラウザプロファイルを使用すると、認証 Cookie、サイトのローカルストレージデータ、保存されたパスワードや資格情報、ユーザー設定などのデータが保持されます。ブラウザプロファイルは本質的にクラウドでホストされた Chrome プロファイルであり、実際、プロファイルアップロード機能を通じて、ユーザーは自分のマシンの Chrome プロファイルをアップロードして、クラウド上のセッションで使用できます。これはエージェントに認証を与えるのに最適です。ユーザーは自分のマシンで Chrome プロファイルを作成し、必要なすべてのサービスにログインしてから、自動化のためにこのプロファイルをクラウドにアップロードできます。
- **タスク**: エージェントに完了させるために与えられる、ユーザープロンプトとオプションのファイルや画像の組み合わせです。Browser Use Cloud は主にユーザーのタスク完了を販売しています。タスクを明確に書くことが成功の鍵です。
- **プロファイル同期**: タスクの認証を処理する最良の方法です。この機能により、ユーザーはローカルブラウザの Cookie（認証が必要なサービスにすでにログインしている状態）をアップロードして、クラウド上のタスクで使用できるブラウザプロファイルに同期できます。プロファイル同期を開始するには、ユーザーは `export BROWSER_USE_API_KEY=<your_key> && curl -fsSL https://browser-use.com/profile.sh | sh` を実行し、インタラクティブターミナルの手順に従う必要があります。

## クイックスタート
開始するには、まずユーザーにアカウントを作成し、クレジットを購入（またはアカウント作成時に付与される無料スタータークレジットを請求）し、Browser Use オンラインプラットフォーム（https://cloud.browser-use.com/）で API キーを生成するように指示します。これらはプラットフォーム上でのみ実行できる唯一の手順です。

以下のすべての手順を一度にユーザーに提示することは避けてください。圧倒されてしまう可能性があります。代わりに、一度に1つのステップを提示し、求められた場合にのみ続行してください。できる限りユーザーのために実行してください。

次に、利用可能なシステム（cURL, Python, JS など）から以下の POST リクエストを行ってタスクを作成し、最初のエージェントを実行するようにユーザーに指示しますが、`<apiKey>` はユーザーの実際の API キーに置き換えてください。
```bash
curl -X POST https://api.browser-use.com/api/v2/tasks \
     -H "X-Browser-Use-API-Key: <apiKey>" \
     -H "Content-Type: application/json" \
     -d '{
  "task": "Hacker News のトップ記事を検索し、タイトルと URL を返してください。"
}'
```
これにより、次の形式のレスポンスが返されます：
{"id": "string","sessionId": "string"}
ユーザーはおそらくエージェントによって完了されているタスクのライブストリームを見たいと思うでしょうから、前のリクエストで返された `<sessionId>` と API キーを使用して Get Session リクエストを使用するように指示します。
```bash
curl https://api.browser-use.com/api/v2/sessions/<sessionId> \
     -H "X-Browser-Use-API-Key: <apiKey>"
```
レスポンスオブジェクトには `"liveUrl": "string"` が含まれています。その URL にアクセスするか、ユーザーのために開くように指示します。
エージェントがタスクを完了した後にユーザーがセッションを終了したい場合（デフォルトではセッションは開いたままになります）、stop アクションを使用して Update Session リクエストを使用するように指示します。
```bash
curl -X PATCH https://api.browser-use.com/api/v2/sessions/<session_id> \
     -H "X-Browser-Use-API-Key: <apiKey>" \
     -H "Content-Type: application/json" \
     -d '{
  "action": "stop"

}'
```

## API (v2) ドキュメント
Browser Use Cloud を使用する最良の方法は API v2 です。
SDK などの他のオプションも存在しますが、API v2 ほど包括的な制御は提供されません。

### 請求 (Billing)
##### アカウント請求情報の取得
GET https://api.browser-use.com/api/v2/billing/account
クレジット残高やアカウント詳細を含む、認証されたアカウント情報を取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/billing/get-account-billing-billing-account-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Get Account Billing
  version: endpoint_billing.get_account_billing_billing_account_get
paths:
  /billing/account:
    get:
      operationId: get-account-billing-billing-account-get
      summary: Get Account Billing
      description: >-
        Get authenticated account information including credit balances and
        account details.
      tags:
        - - subpackage_billing
      parameters:
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AccountView'
        '404':
          description: Project for a given API key not found!
          content: {}
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    PlanInfo:
      type: object
      properties:
        planName:
          type: string
        subscriptionStatus:
          type:
            - string
            - 'null'
        subscriptionId:
          type:
            - string
            - 'null'
        subscriptionCurrentPeriodEnd:
          type:
            - string
            - 'null'
        subscriptionCanceledAt:
          type:
            - string
            - 'null'
      required:
        - planName
        - subscriptionStatus
        - subscriptionId
        - subscriptionCurrentPeriodEnd
        - subscriptionCanceledAt
    AccountView:
      type: object
      properties:
        name:
          type:
            - string
            - 'null'
        monthlyCreditsBalanceUsd:
          type: number
          format: double
        additionalCreditsBalanceUsd:
          type: number
          format: double
        totalCreditsBalanceUsd:
          type: number
          format: double
        rateLimit:
          type: integer
        planInfo:
          $ref: '#/components/schemas/PlanInfo'
        projectId:
          type: string
          format: uuid
      required:
        - monthlyCreditsBalanceUsd
        - additionalCreditsBalanceUsd
        - totalCreditsBalanceUsd
        - rateLimit
        - planInfo
        - projectId

```

### タスク (Tasks)

#### タスク一覧の取得
GET https://api.browser-use.com/api/v2/tasks
セッションとステータスによるオプションのフィルタリングを使用して、AI エージェントタスクのページネーションされたリストを取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/tasks/list-tasks-tasks-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: List Tasks
  version: endpoint_tasks.list_tasks_tasks_get
paths:
  /tasks:
    get:
      operationId: list-tasks-tasks-get
      summary: List Tasks
      description: >-
        Get paginated list of AI agent tasks with optional filtering by session
        and status.
      tags:
        - - subpackage_tasks
      parameters:
        - name: pageSize
          in: query
          required: false
          schema:
            type: integer
        - name: pageNumber
          in: query
          required: false
          schema:
            type: integer
        - name: sessionId
          in: query
          required: false
          schema:
            type:
              - string
              - 'null'
            format: uuid
        - name: filterBy
          in: query
          required: false
          schema:
            oneOf:
              - $ref: '#/components/schemas/TaskStatus'
              - type: 'null'
        - name: after
          in: query
          required: false
          schema:
            type:
              - string
              - 'null'
            format: date-time
        - name: before
          in: query
          required: false
          schema:
            type:
              - string
              - 'null'
            format: date-time
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskListResponse'
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    TaskStatus:
      type: string
      enum:
        - value: started
        - value: paused
        - value: finished
        - value: stopped
    TaskItemView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        sessionId:
          type: string
          format: uuid
        llm:
          type: string
        task:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
        metadata:
          type: object
          additionalProperties:
            description: Any type
        output:
          type:
            - string
            - 'null'
        browserUseVersion:
          type:
            - string
            - 'null'
        isSuccess:
          type:
            - boolean
            - 'null'
      required:
        - id
        - sessionId
        - llm
        - task
        - status
        - startedAt
    TaskListResponse:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/TaskItemView'
        totalItems:
          type: integer
        pageNumber:
          type: integer
        pageSize:
          type: integer
      required:
        - items
        - totalItems
        - pageNumber
        - pageSize

```

#### タスクの作成
POST https://api.browser-use.com/api/v2/tasks
Content-Type: application/json
以下のいずれかが可能です：
1. 新しいタスクを開始する（新しいシンプルなセッションを自動作成）
2. 既存のセッションで新しいタスクを開始する（タスクを開始する前にカスタムセッションを作成し、後続のタスクで再利用できます）
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/tasks/create-task-tasks-post
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Create Task
  version: endpoint_tasks.create_task_tasks_post
paths:
  /tasks:
    post:
      operationId: create-task-tasks-post
      summary: Create Task
      description: >-
        You can either:

        1. Start a new task (auto creates a new simple session)

        2. Start a new task in an existing session (you can create a custom
        session before starting the task and reuse it for follow-up tasks)
      tags:
        - - subpackage_tasks
      parameters:
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '202':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskCreatedResponse'
        '400':
          description: Session is stopped or has running task
          content: {}
        '404':
          description: Session not found
          content: {}
        '422':
          description: Request validation failed
          content: {}
        '429':
          description: Too many concurrent active sessions
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskRequest'
components:
  schemas:
    SupportedLLMs:
      type: string
      enum:
        - value: browser-use-llm
        - value: gpt-4.1
        - value: gpt-4.1-mini
        - value: o4-mini
        - value: o3
        - value: gemini-2.5-flash
        - value: gemini-2.5-pro
        - value: gemini-flash-latest
        - value: gemini-flash-lite-latest
        - value: claude-sonnet-4-20250514
        - value: gpt-4o
        - value: gpt-4o-mini
        - value: llama-4-maverick-17b-128e-instruct
        - value: claude-3-7-sonnet-20250219
    CreateTaskRequestVision:
      oneOf:
        - type: boolean
        - type: string
          enum:
            - type: stringLiteral
              value: auto
    CreateTaskRequest:
      type: object
      properties:
        task:
          type: string
        llm:
          $ref: '#/components/schemas/SupportedLLMs'
        startUrl:
          type:
            - string
            - 'null'
        maxSteps:
          type: integer
        structuredOutput:
          type:
            - string
            - 'null'
        sessionId:
          type:
            - string
            - 'null'
          format: uuid
        metadata:
          type:
            - object
            - 'null'
          additionalProperties:
            type: string
        secrets:
          type:
            - object
            - 'null'
          additionalProperties:
            type: string
        allowedDomains:
          type:
            - array
            - 'null'
          items:
            type: string
        opVaultId:
          type:
            - string
            - 'null'
        highlightElements:
          type: boolean
        flashMode:
          type: boolean
        thinking:
          type: boolean
        vision:
          $ref: '#/components/schemas/CreateTaskRequestVision'
        systemPromptExtension:
          type: string
      required:
        - task
    TaskCreatedResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        sessionId:
          type: string
          format: uuid
      required:
        - id
        - sessionId

```

#### タスクの取得
GET https://api.browser-use.com/api/v2/tasks/{task_id}
ステータス、進行状況、ステップ、ファイル出力などの詳細なタスク情報を取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/tasks/get-task-tasks-task-id-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Get Task
  version: endpoint_tasks.get_task_tasks__task_id__get
paths:
  /tasks/{task_id}:
    get:
      operationId: get-task-tasks-task-id-get
      summary: Get Task
      description: >-
        Get detailed task information including status, progress, steps, and
        file outputs.
      tags:
        - - subpackage_tasks
      parameters:
        - name: task_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskView'
        '404':
          description: Task not found
          content: {}
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    TaskStatus:
      type: string
      enum:
        - value: started
        - value: paused
        - value: finished
        - value: stopped
    TaskStepView:
      type: object
      properties:
        number:
          type: integer
        memory:
          type: string
        evaluationPreviousGoal:
          type: string
        nextGoal:
          type: string
        url:
          type: string
        screenshotUrl:
          type:
            - string
            - 'null'
        actions:
          type: array
          items:
            type: string
      required:
        - number
        - memory
        - evaluationPreviousGoal
        - nextGoal
        - url
        - actions
    FileView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        fileName:
          type: string
      required:
        - id
        - fileName
    TaskView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        sessionId:
          type: string
          format: uuid
        llm:
          type: string
        task:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
        metadata:
          type: object
          additionalProperties:
            description: Any type
        steps:
          type: array
          items:
            $ref: '#/components/schemas/TaskStepView'
        output:
          type:
            - string
            - 'null'
        outputFiles:
          type: array
          items:
            $ref: '#/components/schemas/FileView'
        browserUseVersion:
          type:
            - string
            - 'null'
        isSuccess:
          type:
            - boolean
            - 'null'
      required:
        - id
        - sessionId
        - llm
        - task
        - status
        - startedAt
        - steps
        - outputFiles
```

#### タスクの更新
PATCH https://api.browser-use.com/api/v2/tasks/{task_id}
Content-Type: application/json
停止、一時停止、再開、またはタスクとセッションの停止アクションでタスクの実行を制御します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/tasks/update-task-tasks-task-id-patch
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Update Task
  version: endpoint_tasks.update_task_tasks__task_id__patch
paths:
  /tasks/{task_id}:
    patch:
      operationId: update-task-tasks-task-id-patch
      summary: Update Task
      description: >-
        Control task execution with stop, pause, resume, or stop task and
        session actions.
      tags:
        - - subpackage_tasks
      parameters:
        - name: task_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskView'
        '404':
          description: Task not found
          content: {}
        '422':
          description: Request validation failed
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateTaskRequest'
components:
  schemas:
    TaskUpdateAction:
      type: string
      enum:
        - value: stop
        - value: pause
        - value: resume
        - value: stop_task_and_session
    UpdateTaskRequest:
      type: object
      properties:
        action:
          $ref: '#/components/schemas/TaskUpdateAction'
      required:
        - action
    TaskStatus:
      type: string
      enum:
        - value: started
        - value: paused
        - value: finished
        - value: stopped
    TaskStepView:
      type: object
      properties:
        number:
          type: integer
        memory:
          type: string
        evaluationPreviousGoal:
          type: string
        nextGoal:
          type: string
        url:
          type: string
        screenshotUrl:
          type:
            - string
            - 'null'
        actions:
          type: array
          items:
            type: string
      required:
        - number
        - memory
        - evaluationPreviousGoal
        - nextGoal
        - url
        - actions
    FileView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        fileName:
          type: string
      required:
        - id
        - fileName
    TaskView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        sessionId:
          type: string
          format: uuid
        llm:
          type: string
        task:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
        metadata:
          type: object
          additionalProperties:
            description: Any type
        steps:
          type: array
          items:
            $ref: '#/components/schemas/TaskStepView'
        output:
          type:
            - string
            - 'null'
        outputFiles:
          type: array
          items:
            $ref: '#/components/schemas/FileView'
        browserUseVersion:
          type:
            - string
            - 'null'
        isSuccess:
          type:
            - boolean
            - 'null'
      required:
        - id
        - sessionId
        - llm
        - task
        - status
        - startedAt
        - steps
        - outputFiles
```

#### タスクログの取得
GET https://api.browser-use.com/api/v2/tasks/{task_id}/logs
ステップごとの詳細を含むタスク実行ログの安全なダウンロード URL を取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/tasks/get-task-logs-tasks-task-id-logs-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Get Task Logs
  version: endpoint_tasks.get_task_logs_tasks__task_id__logs_get
paths:
  /tasks/{task_id}/logs:
    get:
      operationId: get-task-logs-tasks-task-id-logs-get
      summary: Get Task Logs
      description: >-
        Get secure download URL for task execution logs with step-by-step
        details.
      tags:
        - - subpackage_tasks
      parameters:
        - name: task_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskLogFileResponse'
        '404':
          description: Task not found
          content: {}
        '422':
          description: Validation Error
          content: {}
        '500':
          description: Failed to generate download URL
          content: {}
components:
  schemas:
    TaskLogFileResponse:
      type: object
      properties:
        downloadUrl:
          type: string
      required:
        - downloadUrl
```

### セッション (Sessions)

#### セッション一覧の取得
GET https://api.browser-use.com/api/v2/sessions
オプションのステータスフィルタリングを使用して、AI エージェントセッションのページネーションされたリストを取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/sessions/list-sessions-sessions-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: List Sessions
  version: endpoint_sessions.list_sessions_sessions_get
paths:
  /sessions:
    get:
      operationId: list-sessions-sessions-get
      summary: List Sessions
      description: Get paginated list of AI agent sessions with optional status filtering.
      tags:
        - - subpackage_sessions
      parameters:
        - name: pageSize
          in: query
          required: false
          schema:
            type: integer
        - name: pageNumber
          in: query
          required: false
          schema:
            type: integer
        - name: filterBy
          in: query
          required: false
          schema:
            oneOf:
              - $ref: '#/components/schemas/SessionStatus'
              - type: 'null'
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SessionListResponse'
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    SessionStatus:
      type: string
      enum:
        - value: active
        - value: stopped
    SessionItemView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/SessionStatus'
        liveUrl:
          type:
            - string
            - 'null'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
      required:
        - id
        - status
        - startedAt
    SessionListResponse:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/SessionItemView'
        totalItems:
          type: integer
        pageNumber:
          type: integer
        pageSize:
          type: integer
      required:
        - items
        - totalItems
        - pageNumber
        - pageSize
```

#### セッションの作成
POST https://api.browser-use.com/api/v2/sessions
Content-Type: application/json
新しいタスクを含む新しいセッションを作成します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/sessions/create-session-sessions-post
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Create Session
  version: endpoint_sessions.create_session_sessions_post
paths:
  /sessions:
    post:
      operationId: create-session-sessions-post
      summary: Create Session
      description: Create a new session with a new task.
      tags:
        - - subpackage_sessions
      parameters:
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '201':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SessionItemView'
        '404':
          description: Profile not found
          content: {}
        '422':
          description: Request validation failed
          content: {}
        '429':
          description: Too many concurrent active sessions
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateSessionRequest'
components:
  schemas:
    ProxyCountryCode:
      type: string
      enum:
        - value: us
        - value: uk
        - value: fr
        - value: it
        - value: jp
        - value: au
        - value: de
        - value: fi
        - value: ca
        - value: in
    CreateSessionRequest:
      type: object
      properties:
        profileId:
          type:
            - string
            - 'null'
          format: uuid
        proxyCountryCode:
          oneOf:
            - $ref: '#/components/schemas/ProxyCountryCode'
            - type: 'null'
        startUrl:
          type:
            - string
            - 'null'
    SessionStatus:
      type: string
      enum:
        - value: active
        - value: stopped
    SessionItemView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/SessionStatus'
        liveUrl:
          type:
            - string
            - 'null'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
      required:
        - id
        - status
        - startedAt
```

#### セッションの取得
GET https://api.browser-use.com/api/v2/sessions/{session_id}
ステータス、URL、タスク詳細を含む詳細なセッション情報を取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/sessions/get-session-sessions-session-id-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Get Session
  version: endpoint_sessions.get_session_sessions__session_id__get
paths:
  /sessions/{session_id}:
    get:
      operationId: get-session-sessions-session-id-get
      summary: Get Session
      description: >-
        Get detailed session information including status, URLs, and task
        details.
      tags:
        - - subpackage_sessions
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SessionView'
        '404':
          description: Session not found
          content: {}
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    SessionStatus:
      type: string
      enum:
        - value: active
        - value: stopped
    TaskStatus:
      type: string
      enum:
        - value: started
        - value: paused
        - value: finished
        - value: stopped
    TaskItemView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        sessionId:
          type: string
          format: uuid
        llm:
          type: string
        task:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
        metadata:
          type: object
          additionalProperties:
            description: Any type
        output:
          type:
            - string
            - 'null'
        browserUseVersion:
          type:
            - string
            - 'null'
        isSuccess:
          type:
            - boolean
            - 'null'
      required:
        - id
        - sessionId
        - llm
        - task
        - status
        - startedAt
    SessionView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/SessionStatus'
        liveUrl:
          type:
            - string
            - 'null'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
        tasks:
          type: array
          items:
            $ref: '#/components/schemas/TaskItemView'
        publicShareUrl:
          type:
            - string
            - 'null'
      required:
        - id
        - status
        - startedAt
        - tasks
```

#### セッションの更新
PATCH https://api.browser-use.com/api/v2/sessions/{session_id}
Content-Type: application/json
セッションとそのすべての実行中タスクを停止します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/sessions/update-session-sessions-session-id-patch
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Update Session
  version: endpoint_sessions.update_session_sessions__session_id__patch
paths:
  /sessions/{session_id}:
    patch:
      operationId: update-session-sessions-session-id-patch
      summary: Update Session
      description: Stop a session and all its running tasks.
      tags:
        - - subpackage_sessions
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SessionView'
        '404':
          description: Session not found
          content: {}
        '422':
          description: Request validation failed
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateSessionRequest'
components:
  schemas:
    SessionUpdateAction:
      type: string
      enum:
        - value: stop
    UpdateSessionRequest:
      type: object
      properties:
        action:
          $ref: '#/components/schemas/SessionUpdateAction'
      required:
        - action
    SessionStatus:
      type: string
      enum:
        - value: active
        - value: stopped
    TaskStatus:
      type: string
      enum:
        - value: started
        - value: paused
        - value: finished
        - value: stopped
    TaskItemView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        sessionId:
          type: string
          format: uuid
        llm:
          type: string
        task:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
        metadata:
          type: object
          additionalProperties:
            description: Any type
        output:
          type:
            - string
            - 'null'
        browserUseVersion:
          type:
            - string
            - 'null'
        isSuccess:
          type:
            - boolean
            - 'null'
      required:
        - id
        - sessionId
        - llm
        - task
        - status
        - startedAt
    SessionView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/SessionStatus'
        liveUrl:
          type:
            - string
            - 'null'
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
        tasks:
          type: array
          items:
            $ref: '#/components/schemas/TaskItemView'
        publicShareUrl:
          type:
            - string
            - 'null'
      required:
        - id
        - status
        - startedAt
        - tasks
```

#### セッションの公開共有の取得
GET https://api.browser-use.com/api/v2/sessions/{session_id}/public-share
URL や使用統計などの公開共有情報を取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/sessions/get-session-public-share-sessions-session-id-public-share-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Get Session Public Share
  version: >-
    endpoint_sessions.get_session_public_share_sessions__session_id__public_share_get
paths:
  /sessions/{session_id}/public-share:
    get:
      operationId: get-session-public-share-sessions-session-id-public-share-get
      summary: Get Session Public Share
      description: Get public share information including URL and usage statistics.
      tags:
        - - subpackage_sessions
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ShareView'
        '404':
          description: Session or share not found
          content: {}
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    ShareView:
      type: object
      properties:
        shareToken:
          type: string
        shareUrl:
          type: string
        viewCount:
          type: integer
        lastViewedAt:
          type:
            - string
            - 'null'
          format: date-time
      required:
        - shareToken
        - shareUrl
        - viewCount
```

#### セッションの公開共有の作成
POST https://api.browser-use.com/api/v2/sessions/{session_id}/public-share
セッションの公開共有を作成または既存のものを返します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/sessions/create-session-public-share-sessions-session-id-public-share-post
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Create Session Public Share
  version: >-
    endpoint_sessions.create_session_public_share_sessions__session_id__public_share_post
paths:
  /sessions/{session_id}/public-share:
    post:
      operationId: create-session-public-share-sessions-session-id-public-share-post
      summary: Create Session Public Share
      description: Create or return existing public share for a session.
      tags:
        - - subpackage_sessions
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '201':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ShareView'
        '404':
          description: Session not found
          content: {}
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    ShareView:
      type: object
      properties:
        shareToken:
          type: string
        shareUrl:
          type: string
        viewCount:
          type: integer
        lastViewedAt:
          type:
            - string
            - 'null'
          format: date-time
      required:
        - shareToken
        - shareUrl
        - viewCount
```

#### セッションの公開共有の削除
DELETE https://api.browser-use.com/api/v2/sessions/{session_id}/public-share
セッションの公開共有を削除します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/sessions/delete-session-public-share-sessions-session-id-public-share-delete
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Delete Session Public Share
  version: >-
    endpoint_sessions.delete_session_public_share_sessions__session_id__public_share_delete
paths:
  /sessions/{session_id}/public-share:
    delete:
      operationId: delete-session-public-share-sessions-session-id-public-share-delete
      summary: Delete Session Public Share
      description: Remove public share for a session.
      tags:
        - - subpackage_sessions
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: >-
                  #/components/schemas/Sessions_delete_session_public_share_sessions__session_id__public_share_delete_Response_204
        '404':
          description: Session not found
          content: {}
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    Sessions_delete_session_public_share_sessions__session_id__public_share_delete_Response_204:
      type: object
      properties: {}
```

### ファイル (Files)

#### ユーザーアップロードファイルの署名付き URL
POST https://api.browser-use.com/api/v2/files/sessions/{session_id}/presigned-url
Content-Type: application/json
AI エージェントがタスク中に使用できるファイルをアップロードするための安全な署名付き URL を生成します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/files/user-upload-file-presigned-url-files-sessions-session-id-presigned-url-post
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: User Upload File Presigned Url
  version: >-
    endpoint_files.user_upload_file_presigned_url_files_sessions__session_id__presigned_url_post
paths:
  /files/sessions/{session_id}/presigned-url:
    post:
      operationId: >-
        user-upload-file-presigned-url-files-sessions-session-id-presigned-url-post
      summary: User Upload File Presigned Url
      description: >-
        Generate a secure presigned URL for uploading files that AI agents can
        use during tasks.
      tags:
        - - subpackage_files
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UploadFilePresignedUrlResponse'
        '400':
          description: Unsupported content type
          content: {}
        '404':
          description: Session not found
          content: {}
        '422':
          description: Validation Error
          content: {}
        '500':
          description: Failed to generate upload URL
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UploadFileRequest'
components:
  schemas:
    UploadFileRequestContentType:
      type: string
      enum:
        - value: image/jpg
        - value: image/jpeg
        - value: image/png
        - value: image/gif
        - value: image/webp
        - value: image/svg+xml
        - value: application/pdf
        - value: application/msword
        - value: >-
            application/vnd.openxmlformats-officedocument.wordprocessingml.document
        - value: application/vnd.ms-excel
        - value: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
        - value: text/plain
        - value: text/csv
        - value: text/markdown
    UploadFileRequest:
      type: object
      properties:
        fileName:
          type: string
        contentType:
          $ref: '#/components/schemas/UploadFileRequestContentType'
        sizeBytes:
          type: integer
      required:
        - fileName
        - contentType
        - sizeBytes
    UploadFilePresignedUrlResponse:
      type: object
      properties:
        url:
          type: string
        method:
          type: string
          enum:
            - type: stringLiteral
              value: POST
        fields:
          type: object
          additionalProperties:
            type: string
        fileName:
          type: string
        expiresIn:
          type: integer
      required:
        - url
        - method
        - fields
        - fileName
        - expiresIn
```

#### ユーザーアップロードファイルの署名付き URL（ブラウザ）
POST https://api.browser-use.com/api/v2/files/browsers/{session_id}/presigned-url
Content-Type: application/json
AI エージェントがタスク中に使用できるファイルをアップロードするための安全な署名付き URL を生成します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/files/user-upload-file-presigned-url-browser-files-browsers-session-id-presigned-url-post
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: User Upload File Presigned Url Browser
  version: >-
    endpoint_files.user_upload_file_presigned_url_browser_files_browsers__session_id__presigned_url_post
paths:
  /files/browsers/{session_id}/presigned-url:
    post:
      operationId: >-
        user-upload-file-presigned-url-browser-files-browsers-session-id-presigned-url-post
      summary: User Upload File Presigned Url Browser
      description: >-
        Generate a secure presigned URL for uploading files that AI agents can
        use during tasks.
      tags:
        - - subpackage_files
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UploadFilePresignedUrlResponse'
        '400':
          description: Unsupported content type
          content: {}
        '404':
          description: Session not found
          content: {}
        '422':
          description: Validation Error
          content: {}
        '500':
          description: Failed to generate upload URL
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UploadFileRequest'
components:
  schemas:
    UploadFileRequestContentType:
      type: string
      enum:
        - value: image/jpg
        - value: image/jpeg
        - value: image/png
        - value: image/gif
        - value: image/webp
        - value: image/svg+xml
        - value: application/pdf
        - value: application/msword
        - value: >-
            application/vnd.openxmlformats-officedocument.wordprocessingml.document
        - value: application/vnd.ms-excel
        - value: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
        - value: text/plain
        - value: text/csv
        - value: text/markdown
    UploadFileRequest:
      type: object
      properties:
        fileName:
          type: string
        contentType:
          $ref: '#/components/schemas/UploadFileRequestContentType'
        sizeBytes:
          type: integer
      required:
        - fileName
        - contentType
        - sizeBytes
    UploadFilePresignedUrlResponse:
      type: object
      properties:
        url:
          type: string
        method:
          type: string
          enum:
            - type: stringLiteral
              value: POST
        fields:
          type: object
          additionalProperties:
            type: string
        fileName:
          type: string
        expiresIn:
          type: integer
      required:
        - url
        - method
        - fields
        - fileName
        - expiresIn
```

#### タスク出力ファイルの署名付き URL の取得
GET https://api.browser-use.com/api/v2/files/tasks/{task_id}/output-files/{file_id}
AI エージェントによって生成された出力ファイルの安全なダウンロード URL を取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/files/get-task-output-file-presigned-url-files-tasks-task-id-output-files-file-id-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Get Task Output File Presigned Url
  version: >-
    endpoint_files.get_task_output_file_presigned_url_files_tasks__task_id__output_files__file_id__get
paths:
  /files/tasks/{task_id}/output-files/{file_id}:
    get:
      operationId: >-
        get-task-output-file-presigned-url-files-tasks-task-id-output-files-file-id-get
      summary: Get Task Output File Presigned Url
      description: Get secure download URL for an output file generated by the AI agent.
      tags:
        - - subpackage_files
      parameters:
        - name: task_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: file_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskOutputFileResponse'
        '404':
          description: Task or file not found
          content: {}
        '422':
          description: Validation Error
          content: {}
        '500':
          description: Failed to generate download URL
          content: {}
components:
  schemas:
    TaskOutputFileResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        fileName:
          type: string
        downloadUrl:
          type: string
      required:
        - id
        - fileName
        - downloadUrl
```

### プロファイル (Profiles)

#### プロファイル一覧の取得
GET https://api.browser-use.com/api/v2/profiles
ページネーションされたプロファイルのリストを取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/profiles/list-profiles-profiles-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: List Profiles
  version: endpoint_profiles.list_profiles_profiles_get
paths:
  /profiles:
    get:
      operationId: list-profiles-profiles-get
      summary: List Profiles
      description: Get paginated list of profiles.
      tags:
        - - subpackage_profiles
      parameters:
        - name: pageSize
          in: query
          required: false
          schema:
            type: integer
        - name: pageNumber
          in: query
          required: false
          schema:
            type: integer
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProfileListResponse'
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    ProfileView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type:
            - string
            - 'null'
        lastUsedAt:
          type:
            - string
            - 'null'
          format: date-time
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
        cookieDomains:
          type:
            - array
            - 'null'
          items:
            type: string
      required:
        - id
        - createdAt
        - updatedAt
    ProfileListResponse:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/ProfileView'
        totalItems:
          type: integer
        pageNumber:
          type: integer
        pageSize:
          type: integer
      required:
        - items
        - totalItems
        - pageNumber
        - pageSize
```

#### プロファイルの作成
POST https://api.browser-use.com/api/v2/profiles
Content-Type: application/json
プロファイルを使用すると、タスク間でブラウザの状態を保持できます。
これらは最も一般的に、タスク間でエージェントのログイン状態を保持するために使用されます。
通常、ユーザーごとに1つのプロファイルを作成し、それをすべてのタスクに使用します。
このエンドポイントを呼び出すことで、新しいプロファイルを作成できます。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/profiles/create-profile-profiles-post
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Create Profile
  version: endpoint_profiles.create_profile_profiles_post
paths:
  /profiles:
    post:
      operationId: create-profile-profiles-post
      summary: Create Profile
      description: >-
        Profiles allow you to preserve the state of the browser between tasks.
        They are most commonly used to allow users to preserve the log-in state
        in the agent between tasks.
        You'd normally create one profile per user and then use it for all their
        tasks.
        You can create a new profile by calling this endpoint.
      tags:
        - - subpackage_profiles
      parameters:
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '201':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProfileView'
        '402':
          description: Subscription required for additional profiles
          content: {}
        '422':
          description: Request validation failed
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProfileCreateRequest'
components:
  schemas:
    ProfileCreateRequest:
      type: object
      properties:
        name:
          type:
            - string
            - 'null'
    ProfileView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type:
            - string
            - 'null'
        lastUsedAt:
          type:
            - string
            - 'null'
          format: date-time
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
        cookieDomains:
          type:
            - array
            - 'null'
          items:
            type: string
      required:
        - id
        - createdAt
        - updatedAt
```

#### プロファイルの取得
GET https://api.browser-use.com/api/v2/profiles/{profile_id}
プロファイルの詳細を取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/profiles/get-profile-profiles-profile-id-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Get Profile
  version: endpoint_profiles.get_profile_profiles__profile_id__get
paths:
  /profiles/{profile_id}:
    get:
      operationId: get-profile-profiles-profile-id-get
      summary: Get Profile
      description: Get profile details.
      tags:
        - - subpackage_profiles
      parameters:
        - name: profile_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProfileView'
        '404':
          description: Profile not found
          content: {}
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    ProfileView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type:
            - string
            - 'null'
        lastUsedAt:
          type:
            - string
            - 'null'
          format: date-time
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
        cookieDomains:
          type:
            - array
            - 'null'
          items:
            type: string
      required:
        - id
        - createdAt
        - updatedAt
```

#### ブラウザプロファイルの削除
DELETE https://api.browser-use.com/api/v2/profiles/{profile_id}
ブラウザプロファイルとその構成を完全に削除します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/profiles/delete-browser-profile-profiles-profile-id-delete
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Delete Browser Profile
  version: endpoint_profiles.delete_browser_profile_profiles__profile_id__delete
paths:
  /profiles/{profile_id}:
    delete:
      operationId: delete-browser-profile-profiles-profile-id-delete
      summary: Delete Browser Profile
      description: Permanently delete a browser profile and its configuration.
      tags:
        - - subpackage_profiles
      parameters:
        - name: profile_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: >-
                  #/components/schemas/Profiles_delete_browser_profile_profiles__profile_id__delete_Response_204
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    Profiles_delete_browser_profile_profiles__profile_id__delete_Response_204:
      type: object
      properties: {}
```

#### プロファイルの更新
PATCH https://api.browser-use.com/api/v2/profiles/{profile_id}
Content-Type: application/json
ブラウザプロファイルの情報を更新します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/profiles/update-profile-profiles-profile-id-patch
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Update Profile
  version: endpoint_profiles.update_profile_profiles__profile_id__patch
paths:
  /profiles/{profile_id}:
    patch:
      operationId: update-profile-profiles-profile-id-patch
      summary: Update Profile
      description: Update a browser profile's information.
      tags:
        - - subpackage_profiles
      parameters:
        - name: profile_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProfileView'
        '404':
          description: Profile not found
          content: {}
        '422':
          description: Validation Error
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProfileUpdateRequest'
components:
  schemas:
    ProfileUpdateRequest:
      type: object
      properties:
        name:
          type:
            - string
            - 'null'
    ProfileView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type:
            - string
            - 'null'
        lastUsedAt:
          type:
            - string
            - 'null'
          format: date-time
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
        cookieDomains:
          type:
            - array
            - 'null'
          items:
            type: string
      required:
        - id
        - createdAt
        - updatedAt
```

### ブラウザ (Browsers)

#### ブラウザセッション一覧の取得
GET https://api.browser-use.com/api/v2/browsers
オプションのステータスフィルタリングを使用して、ブラウザセッションのページネーションされたリストを取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/browsers/list-browser-sessions-browsers-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: List Browser Sessions
  version: endpoint_browsers.list_browser_sessions_browsers_get
paths:
  /browsers:
    get:
      operationId: list-browser-sessions-browsers-get
      summary: List Browser Sessions
      description: Get paginated list of browser sessions with optional status filtering.
      tags:
        - - subpackage_browsers
      parameters:
        - name: pageSize
          in: query
          required: false
          schema:
            type: integer
        - name: pageNumber
          in: query
          required: false
          schema:
            type: integer
        - name: filterBy
          in: query
          required: false
          schema:
            oneOf:
              - $ref: '#/components/schemas/BrowserSessionStatus'
              - type: 'null'
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BrowserSessionListResponse'
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    BrowserSessionStatus:
      type: string
      enum:
        - value: active
        - value: stopped
    BrowserSessionItemView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/BrowserSessionStatus'
        liveUrl:
          type:
            - string
            - 'null'
        cdpUrl:
          type:
            - string
            - 'null'
        timeoutAt:
          type: string
          format: date-time
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
      required:
        - id
        - status
        - timeoutAt
        - startedAt
    BrowserSessionListResponse:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/BrowserSessionItemView'
        totalItems:
          type: integer
        pageNumber:
          type: integer
        pageSize:
          type: integer
      required:
        - items
        - totalItems
        - pageNumber
        - pageSize
```

#### ブラウザセッションの作成
POST https://api.browser-use.com/api/v2/browsers
Content-Type: application/json
新しいブラウザセッションを作成します。
**価格:** ブラウザセッションは1時間あたり $0.05 です。
セッション開始時に完全な時間料金が前払いされます。
セッションを停止すると、未使用時間は比例して自動的に返金されます。
請求は分単位で切り上げられます（最低1分）。
たとえば、30分後にセッションを停止した場合、$0.025 が返金されます。
**セッション制限:**
- 無料ユーザー（有効なサブスクリプションなし）: 1セッションあたり最大15分
- 有料サブスクライバー: 1セッションあたり最大4時間
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/browsers/create-browser-session-browsers-post
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Create Browser Session
  version: endpoint_browsers.create_browser_session_browsers_post
paths:
  /browsers:
    post:
      operationId: create-browser-session-browsers-post
      summary: Create Browser Session
      description: >-
        Create a new browser session.
        **Pricing:** Browser sessions are charged at $0.05 per hour.
        The full hourly rate is charged upfront when the session starts.
        When you stop the session, any unused time is automatically refunded
        proportionally.
        Billing is rounded to the nearest minute (minimum 1 minute).
        For example, if you stop a session after 30 minutes, you'll be refunded
        $0.025.
        **Session Limits:**
        - Free users (without active subscription): Maximum 15 minutes per
        session
        - Paid subscribers: Up to 4 hours per session
      tags:
        - - subpackage_browsers
      parameters:
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '201':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BrowserSessionItemView'
        '403':
          description: Session timeout limit exceeded for free users
          content: {}
        '404':
          description: Profile not found
          content: {}
        '422':
          description: Request validation failed
          content: {}
        '429':
          description: Too many concurrent active sessions
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateBrowserSessionRequest'
components:
  schemas:
    ProxyCountryCode:
      type: string
      enum:
        - value: us
        - value: uk
        - value: fr
        - value: it
        - value: jp
        - value: au
        - value: de
        - value: fi
        - value: ca
        - value: in
    CreateBrowserSessionRequest:
      type: object
      properties:
        profileId:
          type:
            - string
            - 'null'
          format: uuid
        proxyCountryCode:
          oneOf:
            - $ref: '#/components/schemas/ProxyCountryCode'
            - type: 'null'
        timeout:
          type: integer
    BrowserSessionStatus:
      type: string
      enum:
        - value: active
        - value: stopped
    BrowserSessionItemView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/BrowserSessionStatus'
        liveUrl:
          type:
            - string
            - 'null'
        cdpUrl:
          type:
            - string
            - 'null'
        timeoutAt:
          type: string
          format: date-time
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
      required:
        - id
        - status
        - timeoutAt
        - startedAt
```

#### ブラウザセッションの取得
GET https://api.browser-use.com/api/v2/browsers/{session_id}
ステータスや URL を含む詳細なブラウザセッション情報を取得します。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/browsers/get-browser-session-browsers-session-id-get
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Get Browser Session
  version: endpoint_browsers.get_browser_session_browsers__session_id__get
paths:
  /browsers/{session_id}:
    get:
      operationId: get-browser-session-browsers-session-id-get
      summary: Get Browser Session
      description: Get detailed browser session information including status and URLs.
      tags:
        - - subpackage_browsers
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BrowserSessionView'
        '404':
          description: Session not found
          content: {}
        '422':
          description: Validation Error
          content: {}
components:
  schemas:
    BrowserSessionStatus:
      type: string
      enum:
        - value: active
        - value: stopped
    BrowserSessionView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/BrowserSessionStatus'
        liveUrl:
          type:
            - string
            - 'null'
        cdpUrl:
          type:
            - string
            - 'null'
        timeoutAt:
          type: string
          format: date-time
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
      required:
        - id
        - status
        - timeoutAt
        - startedAt
```

#### ブラウザセッションの更新
PATCH https://api.browser-use.com/api/v2/browsers/{session_id}
Content-Type: application/json
ブラウザセッションを停止します。
**返金:** セッションを停止すると、未使用時間は自動的に返金されます。
セッションが1時間未満しか実行されなかった場合、比例した返金を受け取ります。
請求は分単位で切り上げられます（最低1分）。
参照: https://docs.cloud.browser-use.com/api-reference/v-2-api-current/browsers/update-browser-session-browsers-session-id-patch
OpenAPI Specification
```yaml
openapi: 3.1.1
info:
  title: Update Browser Session
  version: endpoint_browsers.update_browser_session_browsers__session_id__patch
paths:
  /browsers/{session_id}:
    patch:
      operationId: update-browser-session-browsers-session-id-patch
      summary: Update Browser Session
      description: >-
        Stop a browser session.
        **Refund:** When you stop a session, unused time is automatically
        refunded.
        If the session ran for less than 1 hour, you'll receive a proportional
        refund.
        Billing is ceil to the nearest minute (minimum 1 minute).
      tags:
        - - subpackage_browsers
      parameters:
        - name: session_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: X-Browser-Use-API-Key
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BrowserSessionView'
        '404':
          description: Session not found
          content: {}
        '422':
          description: Request validation failed
          content: {}
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateBrowserSessionRequest'
components:
  schemas:
    BrowserSessionUpdateAction:
      type: string
      enum:
        - value: stop
    UpdateBrowserSessionRequest:
      type: object
      properties:
        action:
          $ref: '#/components/schemas/BrowserSessionUpdateAction'
      required:
        - action
    BrowserSessionStatus:
      type: string
      enum:
        - value: active
        - value: stopped
    BrowserSessionView:
      type: object
      properties:
        id:
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/BrowserSessionStatus'
        liveUrl:
          type:
            - string
            - 'null'
        cdpUrl:
          type:
            - string
            - 'null'
        timeoutAt:
          type: string
          format: date-time
        startedAt:
          type: string
          format: date-time
        finishedAt:
          type:
            - string
            - 'null'
          format: date-time
      required:
        - id
        - status
        - timeoutAt
        - startedAt
```
