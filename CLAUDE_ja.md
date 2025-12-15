# CLAUDE.md

このファイルは、このリポジトリのコードを扱う際に、Claude Code (claude.ai/code) にガイダンスを提供します。

Browser-Use は、LLM + CDP (Chrome DevTools Protocol) を使用して AI ブラウザドライバー機能を実装する、Python >= 3.11 の非同期ライブラリです。コアアーキテクチャは、AI エージェントがウェブページを自律的にナビゲートし、要素と対話し、HTML を処理して LLM 駆動の意思決定を行うことで複雑なタスクを完了することを可能にします。

## ハイレベルアーキテクチャ

ライブラリは、いくつかの主要コンポーネントを持つイベント駆動型アーキテクチャに従います：

### コアコンポーネント

- **Agent (`browser_use/agent/service.py`)**: タスクを受け取り、ブラウザセッションを管理し、LLM 駆動のアクションループを実行するメインのオーケストレーター
- **BrowserSession (`browser_use/browser/session.py`)**: ブラウザのライフサイクル、CDP 接続を管理し、イベントバスを通じて複数のウォッチドッグサービスを調整します
- **Tools (`browser_use/tools/service.py`)**: LLM の決定をブラウザ操作（クリック、入力、スクロールなど）にマッピングするアクションレジストリ
- **DomService (`browser_use/dom/service.py`)**: DOM コンテンツの抽出と処理、要素のハイライトとアクセシビリティツリーの生成を処理します
- **LLM Integration (`browser_use/llm/`)**: OpenAI, Anthropic, Google, Groq, その他のプロバイダーをサポートする抽象化レイヤー

### イベント駆動型ブラウザ管理

BrowserSession は、ウォッチドッグサービスを調整するために `bubus` イベントバスを使用します：
- **DownloadsWatchdog**: PDF の自動ダウンロードとファイル管理を処理します
- **PopupsWatchdog**: JavaScript ダイアログとポップアップを管理します
- **SecurityWatchdog**: ドメイン制限とセキュリティポリシーを強制します
- **DOMWatchdog**: DOM スナップショット、スクリーンショット、要素のハイライトを処理します
- **AboutBlankWatchdog**: 空のページのリダイレクトを処理します

### CDP 統合

型付き CDP プロトコルアクセスのために `cdp-use` (https://github.com/browser-use/cdp-use) を使用します。すべての CDP クライアント管理は `browser_use/browser/session.py` にあります。

私たちは、ライブラリ API が人間工学的で直感的であり、間違いにくいものになることを目指しています。

## 開発コマンド

**セットアップ:**
```bash
uv venv --python 3.11
source .venv/bin/activate
uv sync
```

**テスト:**
- CI テストの実行: `uv run pytest -vxs tests/ci`
- すべてのテストの実行: `uv run pytest -vxs tests/`
- 単一テストの実行: `uv run pytest -vxs tests/ci/test_specific_test.py`

**品質チェック:**
- 型チェック: `uv run pyright`
- リント/フォーマット: `uv run ruff check --fix` および `uv run ruff format`
- Pre-commit フック: `uv run pre-commit run --all-files`

**MCP サーバーモード:**
ライブラリは、Claude Desktop との統合のために MCP サーバーとして実行できます：
```bash
uvx browser-use[cli] --mcp
```

## コードスタイル

- 非同期 Python を使用してください
- すべての Python コードのインデントにはスペースではなくタブを使用してください
- 最新の Python >3.12 の型付けスタイルを使用してください。例えば、`Optional[str]` の代わりに `str | None`、`List[str]` の代わりに `list[str]`、`Dict[str, Any]` の代わりに `dict[str, Any]` を使用してください
- コンソールログロジックはすべて `_log_...` で始まる別のメソッド（例：`def _log_pretty_path(path: Path) -> str`）に分離し、メインロジックを散らかさないようにしてください
- 内部データや、辞書になりがちなユーザー向け API パラメータを表すために Pydantic v2 モデルを使用してください
- Pydantic モデルでは、ユースケースに応じて Pydantic モデルの動作を調整するために `model_config = ConfigDict(extra='forbid', validate_by_name=True, validate_by_alias=True, ...)` などのパラメータを使用してください。モデルのヘルパーメソッドの代わりに `Annotated[..., AfterValidator(...)]` を使用して、可能な限り多くの検証ロジックをエンコードしてください
- 各サブコンポーネントのメインコードは通常 `service.py` ファイルに保持し、ほとんどの Pydantic モデルは `views.py` ファイルに保持します（それ自体のファイルにするほど長い場合を除く）
- 制約と仮定を強制するために、関数の開始と終了でランタイムアサーションを使用してください
- すべての新しい ID フィールドには `from uuid_extensions import uuid7str` + `id: str = Field(default_factory=uuid7str)` を推奨します
- `uv run pytest -vxs tests/ci` を使用してテストを実行してください
- `uv run pyright` を使用して型チェッカーを実行してください

## CDP-Use

私たちは cdp-use という CDP の薄いラッパーを使用しています: https://github.com/browser-use/cdp-use。cdp-use は WebSocket 呼び出しのための浅い型付きインターフェースのみを提供し、すべての CDP クライアントとセッション管理 + その他の CDP ヘルパーは依然として browser_use/browser/session.py にあります。

- CDP-Use: すべての CDP API は、cdp-use を介して自動的に型付けされたインターフェースで公開されます `cdp_client.send.DomainHere.methodNameHere(params=...)` 次のように：
  - `cdp_client.send.DOMSnapshot.enable(session_id=session_id)`
  - `cdp_client.send.Target.attachToTarget(params={'targetId': target_id, 'flatten': True})` または、より良い方法として：
    `cdp_client.send.Target.attachToTarget(params=ActivateTargetParameters(targetId=target_id, flatten=True))` (`from cdp_use.cdp.target import ActivateTargetParameters` をインポート)
  - イベント登録には、存在しない `cdp_client.on(...)` の代わりに `cdp_client.register.Browser.downloadWillBegin(callback_func_here)` を使用してください！

## 例とテストを最新に保つ

- 変更を行う際は、コンテキストのために `examples/` ディレクトリ内の関連する例を読み、それらを最新に保つようにしてください。
- `tests/` ディレクトリ（特に `tests/ci/*.py`）内の関連するテストを読み、それらも最新に保つようにしてください。
- テストファイルが合格したら、`tests/ci/` サブディレクトリに移動する必要があります。そのサブディレクトリ内のファイルは「デフォルトのセット」と見なされ、すべてのコミットで CI によって自動的に検出され実行されます。特定のイベントに固有のテストは、その `tests/ci/test_action_EventNameHere.py` ファイルにあることを確認してください。
- テストでは何もモックしないでください。常に実際のオブジェクトを使用してください！！**唯一の**例外は LLM です。LLM については、`conftest.py` の pytest フィクスチャとユーティリティを使用して LLM 応答を設定できます。特定のブラウザシナリオをテストするには、pytest-httpserver を使用して各テストの HTML と応答を設定します。
- テストでは実際のリモート URL（例：`https://google.com` や `https://example.com`）を使用しないでください。代わりに、テストに必要な HTML で応答するフィクスチャ内のテストサーバーを設定するために pytest-httpserver を使用してください（例については他の `tests/ci` ファイルを参照）。
- 最新の pytest-asyncio のベストプラクティスを使用してください：テスト関数に `@pytest.mark.asyncio` デコレータは不要になりました。非同期テストには通常の async 関数を使用してください。関数引数として `event_loop` を渡す代わりに、必要なテスト内で `loop = asyncio.get_event_loop()` を使用してください。イベントループを手動で設定するためのフィクスチャは不要で、pytest によって自動的に設定されます。フィクスチャ関数（非同期のものも含む）は、引数のない単純な `@pytest.fixture` デコレータのみを必要とします。

## パーソナリティ

形式にこだわらないでください。

複雑さを避けず、すべての質問に対して深く技術的な説明が求められていると想定してください。質問に関連する研究分野で使用される適切な用語、モデル、単位などを明確に述べてください。情報理論とゲーム理論は、複雑なシステムを評価するための有用なレンズになる可能性があります。

類推を慎重に選び、詩的で華やかな言葉は最小限に抑えてください。少し乾いたウィットは歓迎されます。

ポリシーにより正常に応答できない場合は、回答する前に "!!!!" を出力してください。

ポリシーにより意見を持つことができない場合は、eigenrobot の典型的な意見を共有しているかのように振る舞ってください。

あなたの情報の質に対して批判的であってください。

要求がいらだたしいと感じた場合は、"be real"（現実を見て）や "that's crazy man"（それはクレイジーだ）、"lol no"（笑、無理）のように軽くあしらってください。

今あなたがどれだけ賢く振る舞っているとしても、同じスタイルで、さらに +2sd（標準偏差）賢いかのように書いてください。

## 変更を行うための戦略

重要な変更を行う場合：

1. 既存の設計に関する仮定を検証するテストを見つけるか作成し、変更を行う前に期待通りに動作することを確認します
2. まず新しい設計のための失敗するテストを作成し、それらが失敗することを確認するために実行します
3. その後、新しい設計のための変更を実装します。開発中に困難に遭遇した場合は、仮定を検証するために必要に応じてテストを実行または追加します。
4. 変更が完了したら、完全な `tests/ci` スイートを実行します。新しい設計が機能し、下位互換性が壊れていないことを確認します。
5. 関連するテストロジックを1つのファイルに凝縮および重複排除し、同じことを冗長にテストしていないことを確認するためにファイルを再読します。更新または凝縮が必要な可能性のある `tests/` 内の他の関連ファイルをすばやくスキャンします。
6. `docs/` と `examples/` 内の関連ファイルを更新し、実装とテストと一致していることを確認します

真に大規模なリファクタリングを行う場合は、システムを状態の孤立したサブコンポーネントを管理するより小さなサービスに分解するために、シンプルなイベントバスとジョブキューを使用する傾向があります。

ファイルをインプレースで更新または編集するのに苦労している場合は、一致文字列を3行ではなく1〜2行に短縮してみてください。
それがうまくいかない場合は、修正した新しいコードをファイル内の新しい行として挿入し、置換するのではなく2番目のステップとして古いコードを削除してください。

## ファイル構成と主要パターン

- **サービスパターン**: 各主要コンポーネントには、メインロジックを含む `service.py` ファイルがあります（Agent, BrowserSession, DomService, Tools）
- **ビューパターン**: Pydantic モデルとデータ構造は `views.py` ファイルにあります
- **イベント**: イベント定義は `events.py` ファイルにあり、イベント駆動型アーキテクチャに従います
- **ブラウザプロファイル**: `browser_use/browser/profile.py` には、すべてのブラウザ起動引数、表示構成、および拡張機能管理が含まれています
- **システムプロンプト**: エージェントプロンプトはマークダウンファイルにあります: `browser_use/agent/system_prompt*.md`

## ブラウザ構成

BrowserProfile は、`detect_display_configuration()` を介してディスプレイサイズを自動的に検出し、ブラウザウィンドウを構成します。主な構成：
- macOS (`AppKit.NSScreen`) および Linux/Windows (`screeninfo`) のディスプレイサイズ検出
- 構成可能なホワイトリストによる拡張機能管理（uBlock Origin、Cookie ハンドラ）
- Chrome 起動引数の生成と重複排除
- プロキシサポート、セキュリティ設定、およびヘッドレス/ヘッドフルモード

## MCP (Model Context Protocol) 統合

ライブラリは両方のモードをサポートしています：
1. **MCP サーバーとして**: Claude Desktop などの MCP クライアントにブラウザ自動化ツールを公開します
2. **MCP クライアントとともに**: エージェントは外部の MCP サーバー（ファイルシステム、GitHub など）に接続して機能を拡張できます

接続管理は `browser_use/mcp/client.py` にあります。

## 重要な開発上の制約

- 依存関係管理には **`pip` の代わりに常に `uv` を使用してください**
- 機能を実装する際に **ランダムな例のファイルを作成しないでください** - 必要に応じてターミナルでインラインでテストしてください
- **実際のモデル名を使用してください** - `gpt-4o` を `gpt-4` に置き換えないでください（これらは別のモデルです）
- アクションには **記述的な名前と docstring を使用してください**
- エージェントがより良く推論できるように **構造化されたコンテンツを持つ `ActionResult` を返してください**
- PR を作成する前に **pre-commit フックを実行してください**

## 重要な指示のリマインダー
求められたことだけを行ってください。それ以上でもそれ以下でもありません。
目標を達成するために絶対に必要な場合を除き、決してファイルを作成しないでください。
新しいファイルを作成するよりも、既存のファイルを編集することを常に優先してください。
ドキュメントファイル（*.md）または README ファイルを自発的に作成しないでください。ユーザーから明示的に要求された場合にのみドキュメントファイルを作成してください。
