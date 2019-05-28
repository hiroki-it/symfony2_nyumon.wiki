# ページ更新の種類
- 同期通信

- 非同期通信（Ajaxが行える通信方法）

# Ajax：Asynchronous JavaScript + XML の構成
### ◇ DOM
Ajaxを使って動的なWebページを作成するときに、HTML・XML上のどの要素を変更するかを指定します。そこでDOMはHTMLやXMLを「ツリー構造」として展開し、アプリケーション側に文章の情報を伝え、加工や変更をしやすくするものです。

### ◇ XMLHttpRequest
ブラウザ上でサーバーとHTTP通信を行うためのAPI

# Ajaxにおける処理フロー 
1. ページ上で任意のイベントが発生（ボタンクリックなど）
1. JavaScript + XMLHttpRequestでサーバーに対してリクエストを送信（非同期通信）。レスポンスして欲しい情報を指定してリクエスト。
1. サーバーで受け取った情報を処理。サーバーの処理中もクライアントは操作を継続可能。
1. 処理結果をJSONやXMLなどの形式でレスポンス
1. レスポンスを受けて、DOMでページを更新

![Ajaxの処理フロー](https://user-images.githubusercontent.com/42175286/58467340-6741cb80-8176-11e9-9692-26e6401f1de9.png)

引用１：初心者目線でAjaxの説明，https://qiita.com/hisamura333/items/e3ea6ae549eb09b7efb9  
引用２：insyte，https://www.insyteconsultancyservices.com/ajax-dom.html