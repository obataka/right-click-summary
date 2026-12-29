# Privacy Policy — Right-Click Summary for YouTube

Last updated: 2026-12-29

[English](#english) | [日本語](#日本語)

## English

Right-Click Summary for YouTube ("the extension") shows a short AI summary of a YouTube video when you right-click it. This policy explains what data the extension handles and where it goes. Items marked "Pro" apply only if you use the optional paid features.

### Data the extension handles

| Data | Purpose | Where it is stored |
| :--- | :--- | :--- |
| The URL of the video you chose to summarize, and an instruction text | Sent to the Gemini API to create the summary | Only the video ID is stored, together with the summary |
| Your Gemini API key | Used to call the Gemini API on your behalf | Only on your device (`chrome.storage.local`). Not synced between devices |
| Summaries, with the video title and the date and time of the summary, and your summary language setting | Show a summary again without calling the API, search past summaries (Pro), and remember your preference | Only on your device (`chrome.storage.local`) |
| Pro: presets (the names and instructions you write) | The instruction of the preset you use is sent to the Gemini API in place of the default focus | Only on your device (`chrome.storage.local`) |
| Pro: questions you ask about a video, and the answers | Sent to the Gemini API with the summary and the earlier questions and answers of that popup, to answer your question | In memory (`chrome.storage.session`) until you close the popup or the browser. Not written to disk |
| Pro: your license key, the activation ID, and the dates of the license checks | Confirm that your Pro license is valid | Only on your device (`chrome.storage.local`). Not synced between devices |

### Where data is sent

- **Google's Gemini API** (`https://generativelanguage.googleapis.com`): used with your own API key, only when you ask for a summary, ask a question about a video (Pro), or press the "Test" button.
- **Polar** (`https://api.polar.sh`), the payment provider that issues Pro licenses: used only if you enter a license key. If you do not, the extension never contacts Polar. See "Pro license" below.
- The extension sends data to no other destination.
- The extension **never sends any data to servers operated by the developer.** The developer has no server and cannot see your API key, the videos you summarize, the summaries, or your questions.
- The extension does not read your browsing history, YouTube account information, comments, or any page content. It uses only the URL and title of the video you choose to summarize (from the link you right-clicked, or the page you are watching) and the click position used to place the popup. The title is stored on your device and is not sent anywhere.

### Pro license

When you activate a license, the extension asks for your permission to contact Polar. After that, it sends the following to Polar:

| What is sent | When |
| :--- | :--- |
| License key, the developer's organization ID, and a device label made of "Chrome" and your operating system (for example "Chrome · mac") | When you activate the license |
| License key, organization ID, and activation ID | About once a day, and when you press "Check now", to confirm that the license is still valid |
| License key, organization ID, and activation ID | When you deactivate the license on the device |

The purpose is only to confirm the license and to count the devices it is used on (up to 3). No video, summary, question, or API key is sent to Polar.

Purchases take place on Polar's website. **Neither the extension nor any server of the developer handles your payment details** such as card numbers. Polar handles your purchase information under its own [privacy policy](https://polar.sh/legal/privacy-policy), and makes order information (such as your name and email address) available to the developer as the seller.

### How Google handles the data

Requests to the Gemini API are governed by Google's terms, not by this extension. Under the [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms), when you use the **free (unpaid) tier**, Google may use the content you submit and the generated responses to provide, improve, and develop Google products and machine learning technologies, and human reviewers may read and annotate API input and output. On the paid tier, Google states that it does not use prompts or responses to improve its products. The extension itself adds no personal information. The presets and questions you write (Pro) are sent as you wrote them, so do not include personal or confidential information in them.

### What the extension does not do

- No advertising, analytics, or tracking.
- No sale of data, and no transfer to third parties other than the requests to Google and Polar described above.
- No remote code: all code is included in the extension package.

### Removing your data

On the extension's options page you can delete your API key and presets, and deactivate your license (this deletes the license key from the device). With Pro, you can also delete past summaries one by one on the history page. Removing the extension deletes everything it stored on your device. To free the device slot at Polar as well, deactivate the license before you remove the extension.

### Contact

Please open an issue at <https://github.com/obataka/right-click-summary/issues>.

## 日本語

YouTube 右クリック要約（以下「本拡張機能」）は、YouTube の動画を右クリックすると、AI による短い要約を表示します。本ポリシーは、本拡張機能が扱うデータと、その送信先を説明します。「Pro」と書いた項目は、任意の有料機能を使う場合だけに当てはまります。

### 扱うデータ

| データ | 用途 | 保存場所 |
| :--- | :--- | :--- |
| 要約を選んだ動画の URL と、指示文 | 要約を作るために Gemini API へ送る | 動画 ID だけを、要約と一緒に保存する |
| あなたの Gemini API キー | あなたの代わりに Gemini API を呼び出す | お使いの端末内だけ（`chrome.storage.local`）。端末間で同期しない |
| 要約結果（動画のタイトル・要約した日時を含む）と、要約の言語の設定 | 同じ動画を再度要約せずに表示する、過去の要約を検索する（Pro）、設定を覚える | お使いの端末内だけ（`chrome.storage.local`） |
| Pro: プリセット（あなたが書いた名前と指示文） | 使うプリセットの指示文を、既定の観点の代わりに Gemini API へ送る | お使いの端末内だけ（`chrome.storage.local`） |
| Pro: 動画についての質問と、その回答 | 質問に答えるために、要約と、その小窓でのそれまでの質問・回答とともに Gemini API へ送る | 小窓かブラウザを閉じるまでメモリに置く（`chrome.storage.session`）。ディスクには書かない |
| Pro: ライセンスキー・有効化の ID・ライセンスを確認した日時 | Pro のライセンスが有効かを確かめる | お使いの端末内だけ（`chrome.storage.local`）。端末間で同期しない |

### 送信先

- **Google の Gemini API**（`https://generativelanguage.googleapis.com`）: あなたの API キーを使い、要約を選んだとき、動画について質問したとき（Pro）、「テスト」ボタンを押したときにだけ送ります。
- **Polar**（`https://api.polar.sh`。Pro のライセンスを発行する決済事業者）: ライセンスキーを入力した場合にだけ送ります。入力しなければ、本拡張機能が Polar と通信することはありません。下の「Pro のライセンス」を参照してください。
- これ以外の送信先はありません。
- **開発者が運営するサーバーへは、一切データを送りません。** 開発者はサーバーを持たず、あなたの API キー・要約した動画・要約結果・質問を見ることはできません。
- 閲覧履歴、YouTube のアカウント情報、コメント、ページの内容は読みません。使うのは、要約を選んだ動画の URL とタイトル（右クリックしたリンク、または見ているページから取得）と、小窓を出す位置に使うクリック位置だけです。タイトルは端末内に保存し、どこへも送りません。

### Pro のライセンス

ライセンスを有効化するとき、本拡張機能は Polar との通信の許可を求めます。その後、次の情報を Polar へ送ります。

| 送るもの | 時機 |
| :--- | :--- |
| ライセンスキー・開発者の組織 ID・端末の表示名（「Chrome」と OS の名前。例: 「Chrome · mac」） | ライセンスを有効化したとき |
| ライセンスキー・組織 ID・有効化の ID | およそ1日1回と、「今すぐ確認」を押したとき（ライセンスが今も有効かを確かめるため） |
| ライセンスキー・組織 ID・有効化の ID | その端末でライセンスを解除したとき |

目的は、ライセンスの確認と、使用している端末の台数（3台まで）の管理だけです。動画・要約・質問・API キーは Polar へ送りません。

購入は Polar のサイトで行います。カード番号などの**決済情報を、本拡張機能も開発者のサーバーも扱いません。** 購入の情報は Polar が[プライバシーポリシー](https://polar.sh/legal/privacy-policy)に従って扱い、注文の情報（氏名・メールアドレスなど）は販売者である開発者も見られます。

### Google 側でのデータの扱い

Gemini API への送信内容は、本拡張機能ではなく Google の規約に従って扱われます。[Gemini API 追加利用規約](https://ai.google.dev/gemini-api/terms)によると、**無料枠（Unpaid Services）**では、送信した内容と生成された応答が、Google の製品・機械学習技術の提供・改善・開発に使われることがあり、人間のレビュアーが入力と出力を読んで注釈を付けることがあります。有料枠では、Google は入力と応答を製品の改善に使わないとしています。本拡張機能があなたの個人情報を付け加えることはありません。あなたが書いたプリセットと質問（Pro）はそのまま送られるので、個人情報や秘密の情報を書かないでください。

### 行わないこと

- 広告・解析・追跡は行いません。
- データを販売しません。上に書いた Google と Polar への送信のほかに、第三者へ提供しません。
- 外部からコードを読み込みません（すべてのコードは拡張機能のパッケージに含まれます）。

### データの削除

オプションページで、API キーとプリセットの削除、ライセンスの解除（端末からライセンスキーを消します）ができます。Pro では、履歴の画面で過去の要約を1件ずつ削除できます。本拡張機能を削除すると、端末内に保存したものはすべて削除されます。Polar 側の端末の枠も空けるには、本拡張機能を削除する前にライセンスを解除してください。

### 問い合わせ

<https://github.com/obataka/right-click-summary/issues> に Issue を作成してください。
