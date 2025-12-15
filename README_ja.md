<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/2ccdb752-22fb-41c7-8948-857fc1ad7e24"">
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/774a46d5-27a0-490c-b7d0-e65fcbbfa358">
  <img alt="Shows a black Browser Use Logo in light color mode and a white one in dark color mode." src="https://github.com/user-attachments/assets/2ccdb752-22fb-41c7-8948-857fc1ad7e24"  width="full">
</picture>

<div align="center">
    <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/9955dda9-ede3-4971-8ee0-91cbc3850125"">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/6797d09b-8ac3-4cb9-ba07-b289e080765a">
    <img alt="The AI browser agent." src="https://github.com/user-attachments/assets/9955dda9-ede3-4971-8ee0-91cbc3850125"  width="400">
    </picture>
</div>

<div align="center">
<a href="https://cloud.browser-use.com"><img src="https://media.browser-use.tools/badges/package" height="48" alt="Browser-Use Package Download Statistics"></a>
</div>

---

<div align="center">
<a href="#demos"><img src="https://media.browser-use.tools/badges/demos" alt="Demos"></a>
<img width="16" height="1" alt="">
<a href="https://docs.browser-use.com"><img src="https://media.browser-use.tools/badges/docs" alt="Docs"></a>
<img width="16" height="1" alt="">
<a href="https://browser-use.com/posts"><img src="https://media.browser-use.tools/badges/blog" alt="Blog"></a>
<img width="16" height="1" alt="">
<a href="https://browsermerch.com"><img src="https://media.browser-use.tools/badges/merch" alt="Merch"></a>
<img width="100" height="1" alt="">
<a href="https://github.com/browser-use/browser-use"><img src="https://media.browser-use.tools/badges/github" alt="Github Stars"></a>
<img width="4" height="1" alt="">
<a href="https://x.com/intent/user?screen_name=browser_use"><img src="https://media.browser-use.tools/badges/twitter" alt="Twitter"></a>
<img width="4 height="1" alt="">
<a href="https://link.browser-use.com/discord"><img src="https://media.browser-use.tools/badges/discord" alt="Discord"></a>
<img width="4" height="1" alt="">
<a href="https://cloud.browser-use.com"><img src="https://media.browser-use.tools/badges/cloud" height="48" alt="Browser-Use Cloud"></a>
</div>

</br>

🌤️ セットアップをスキップしたいですか？より高速でスケーラブル、かつステルス機能を備えたブラウザ自動化には、私たちの **[クラウド](https://cloud.browser-use.com)** をご利用ください！

# 🤖 LLM クイックスタート

1. お気に入りのコーディングエージェント（Cursor、Claude Code など）に [Agents.md](https://docs.browser-use.com/llms-full.txt) を参照させてください。
2. プロンプトを入力して始めましょう！

<br/>

# 👋 人間向けクイックスタート

**1. [uv](https://docs.astral.sh/uv/) を使って環境を作成します (Python>=3.11):**
```bash
uv init
```

**2. Browser-Use パッケージをインストールします:**
```bash
#  私たちは毎日出荷しています - 最新バージョンを使用してください！
uv add browser-use
uv sync
```

**3. [Browser Use Cloud](https://cloud.browser-use.com/new-api-key) から API キーを取得し、`.env` ファイルに追加します（新規登録で $10 分の無料クレジットがもらえます）:**
```
# .env
BROWSER_USE_API_KEY=your-key
```

**4. Chromium ブラウザをインストールします:**
```bash
uvx browser-use install
```

**5. 最初のエージェントを実行します:**
```python
from browser_use import Agent, Browser, ChatBrowserUse
import asyncio

async def example():
    browser = Browser(
        # use_cloud=True,  # Browser Use Cloud のステルスブラウザを使用するにはコメントアウトを外してください
    )

    llm = ChatBrowserUse()

    agent = Agent(
        task="Browser-Use リポジトリのスター数を見つけてください",
        llm=llm,
        browser=browser,
    )

    history = await agent.run()
    return history

if __name__ == "__main__":
    history = asyncio.run(example())
```

詳細については、[ライブラリドキュメント](https://docs.browser-use.com) および [クラウドキュメント](https://docs.cloud.browser-use.com) をご覧ください！

<br/>

# 🔥 サンドボックスへのデプロイ

エージェント、ブラウザ、永続性、認証、Cookie、LLM の管理は私たちが行います。エージェントはブラウザのすぐそばで実行されるため、レイテンシーは最小限です。

```python
from browser_use import Browser, sandbox, ChatBrowserUse
from browser_use.agent.service import Agent
import asyncio

@sandbox()
async def my_task(browser: Browser):
    agent = Agent(task="Hacker News のトップ記事を見つける", browser=browser, llm=ChatBrowserUse())
    await agent.run()

# 通常の非同期関数と同様に呼び出すだけです
asyncio.run(my_task())
```

詳細は [本番環境への移行](https://docs.browser-use.com/production) をご覧ください。

<br/>

# 🚀 テンプレートクイックスタート

**もっと速く始めたいですか？** すぐに実行できるテンプレートを生成しましょう：

```bash
uvx browser-use init --template default
```

これにより、動作するサンプルを含む `browser_use_default.py` ファイルが作成されます。利用可能なテンプレート：
- `default` - すぐに始めるための最小構成
- `advanced` - 詳細なコメント付きの全設定オプション
- `tools` - カスタムツールやエージェント拡張の例

カスタム出力パスを指定することもできます：
```bash
uvx browser-use init --template default --output my_agent.py
```

<br/>

# デモ


### 📋 フォーム入力
#### タスク = "私の履歴書と情報を使って、この求人に応募してください。"
![Job Application Demo](https://github.com/user-attachments/assets/57865ee6-6004-49d5-b2c2-6dff39ec2ba9)
[サンプルコード ↗](https://github.com/browser-use/browser-use/blob/main/examples/use-cases/apply_to_job.py)


### 🍎 食料品の買い物
#### タスク = "このリストの商品を Instacart に入れてください。"

https://github.com/user-attachments/assets/a6813fa7-4a7c-40a6-b4aa-382bf88b1850

[サンプルコード ↗](https://github.com/browser-use/browser-use/blob/main/examples/use-cases/buy_groceries.py)


### 💻 パーソナルアシスタント
#### タスク = "カスタム PC 用のパーツを探すのを手伝ってください。"

https://github.com/user-attachments/assets/ac34f75c-057a-43ef-ad06-5b2c9d42bf06

[サンプルコード ↗](https://github.com/browser-use/browser-use/blob/main/examples/use-cases/pcpartpicker.py)


### 💡[その他の例はこちら ↗](https://docs.browser-use.com/examples) スターもお待ちしています！

<br/>

## 統合、ホスティング、カスタムツール、MCP などについては [ドキュメント ↗](https://docs.browser-use.com) をご覧ください。

<br/>

# FAQ

<details>
<summary><b>使用するのに最適なモデルは何ですか？</b></summary>

私たちはブラウザ自動化タスク用に **ChatBrowserUse()** を特別に最適化しました。平均して、他の SOTA（最先端）モデルよりも 3～5 倍速く、同等の精度でタスクを完了します。

**価格（100万トークンあたり）:**
- 入力トークン: $0.20
- キャッシュされた入力トークン: $0.02
- 出力トークン: $2.00

その他の LLM プロバイダーについては、[サポートされているモデルのドキュメント](https://docs.browser-use.com/supported-models) をご覧ください。
</details>


<details>
<summary><b>エージェントでカスタムツールを使用できますか？</b></summary>

はい！カスタムツールを追加してエージェントの機能を拡張できます：

```python
from browser_use import Tools

tools = Tools()

@tools.action(description='このツールが行うことの説明。')
def custom_tool(param: str) -> str:
    return f"Result: {param}"

agent = Agent(
    task="あなたのタスク",
    llm=llm,
    browser=browser,
    tools=tools,
)
```

</details>

<details>
<summary><b>無料で利用できますか？</b></summary>

はい！Browser-Use はオープンソースであり、無料で使用できます。LLM プロバイダー（OpenAI、Google、ChatBrowserUse、または Ollama でローカルモデルを実行するなど）を選択するだけです。
</details>

<details>
<summary><b>認証はどのように扱いますか？</b></summary>

認証の例をご覧ください：
- [実際のブラウザプロファイルの使用](https://github.com/browser-use/browser-use/blob/main/examples/browser/real_browser.py) - 保存されたログイン情報を含む既存の Chrome プロファイルを再利用します
- インボックス付きの一時的なアカウントを使用したい場合は、AgentMail を選択してください
- 認証プロファイルをリモートブラウザと同期するには、`curl -fsSL https://browser-use.com/profile.sh | BROWSER_USE_API_KEY=XXXX sh` を実行します（XXXX をあなたの API キーに置き換えてください）

これらの例は、セッションを維持し、認証をシームレスに処理する方法を示しています。
</details>

<details>
<summary><b>CAPTCHA（キャプチャ）をどうやって解決しますか？</b></summary>

CAPTCHA の処理には、より優れたブラウザフィンガープリントとプロキシが必要です。[Browser Use Cloud](https://cloud.browser-use.com) を使用してください。これは、検出や CAPTCHA チャレンジを回避するように設計されたステルスブラウザを提供します。
</details>

<details>
<summary><b>本番環境に移行するにはどうすればよいですか？</b></summary>

Chrome は大量のメモリを消費する可能性があり、多数のエージェントを並行して実行するのは管理が難しい場合があります。

本番環境のユースケースには、以下を処理する [Browser Use Cloud API](https://cloud.browser-use.com) を使用してください：
- スケーラブルなブラウザインフラストラクチャ
- メモリ管理
- プロキシローテーション
- ステルスブラウザフィンガープリント
- 高性能な並列実行
</details>

<br/>

<div align="center">

**コンピュータに何をすべきか伝えれば、それは実行されます。**

<img src="https://github.com/user-attachments/assets/06fa3078-8461-4560-b434-445510c1766f" width="400"/>

[![Twitter Follow](https://img.shields.io/twitter/follow/Magnus?style=social)](https://x.com/intent/user?screen_name=mamagnus00)
&emsp;&emsp;&emsp;
[![Twitter Follow](https://img.shields.io/twitter/follow/Gregor?style=social)](https://x.com/intent/user?screen_name=gregpr07)

</div>

<div align="center"> Made with ❤️ in Zurich and San Francisco </div>
