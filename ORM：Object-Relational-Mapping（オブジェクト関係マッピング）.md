### **◇ ORMとは**
オブジェクトとデータベースのレコードを関連付けるプログラミング技法のこと。

### **◇ PHPで使われているORMの種類**
- Doctrine：https://www.doctrine-project.org/api/orm/2.5/doc-index.html
- Propel
- PHPDAO
- php activerecord
- idiorm

### **◇ Doctrineのマッピングの形式**
![表5-1](https://user-images.githubusercontent.com/42175286/56472012-51185f80-6494-11e9-97af-7f6f52352b17.png)

### **◇ レコード、フィールド、カラムとは**
![レコードとは](https://user-images.githubusercontent.com/42175286/56479245-55259b00-64ef-11e9-82a6-6c5f932898f0.JPG)
引用リンク：プロメモ，https://26gram.com/database-terms

### **◇ PHP、Doctrine、データベースの関係の概要**
（１）PHPがDoctrineを呼び出す
（２）DoctrineはSQLクエリをデータベースに送信
（３）データベースがレコードをORMに返信
（４）DoctrineはPHPにオブジェクトを返信
![Symfony4_図4-2](https://user-images.githubusercontent.com/42175286/56432685-47aebc00-6309-11e9-9606-d8d2d8286940.png)

### **◇ Doctrineに含まれているデータベースの操作に必要なクラス**
![Doctrineに含まれるファイル](https://user-images.githubusercontent.com/42175286/56889760-43756200-6ab2-11e9-9cbb-bfe808e76bb6.png)

### **◇ エンティティの仕組み**
ORMは、データベースから取り出されたレコードをエンティティのインスタンスに変換する。
![Symfony4_図4-9](https://user-images.githubusercontent.com/42175286/56432412-3618e480-6308-11e9-9d7d-734747f8184e.png)
