## Symfonyのディレクトリ構成

```
Symfony
├── app #設定や画面テンプレートを格納し、基本的にPHPのコードは格納しない
│   ├── Resources
│   │   └── views (1)　# 画面テンプレートを格納
│   └── config　# 設定ファイルを格納（カーネルのためのルート定義ファイル等）
│
├── bin　# コマンドラインツールを格納
│
├── src　# 自分が作成するソースコードを格納
│   ├── AppBundle　(a) # アプリケーションのソースコードを格納
│   │  ├── Controller　# コントローラ（ページの種類に合わせたルーティング、テンプレートのレンダリング）を格納
│   │  ├── Entity #エンティティを格納
│   │  ├── Repository #レポジトリを格納
│   │  ├── Form #フォーム
│   │  └── Resources
│   │       └── views  (2) #画面テンプレートを格納 
│   │           
│   └── その他のBundle  (b) #汎用的なライブラリのソースコードを格納
│   
├── test #自動テスト（Unit tests等）
│  
├── var #自動生成されるファイル（cache、logs等）
│
├── vendor (c)  #composerでインストールしたパッケージを格納（Doctrine等）　
│
└── web #ドキュメントルート（css, javascript, image等）
```