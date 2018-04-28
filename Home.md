# コマンド集
```
## generate系  
- コントローラーだけ作る
bin/rails g controller books index --skip-template-engine
- モデルとマイグレーションファイル作る
bin/rails g model book title:string image:string status:integer return_date:date 
bin/rails g model book_detail memo:text  

## マイグレート系
- マイグレート
bin/rake db:migrate
- マイグレート状態確認
bin/rake db:migrate:status
- 1つマイグレートを戻す
bin/rake db:rollback

## コンソール系
- DB
bin/rails db
- rails
bin/rails c
- カラム名取得
Book.column_names
- テストデータ作成
book = Book.new(title: "エンジニアリング組織論への招待", image: "360a814e-c694-4cc7-bfc4-cde8aba05c6e.jpg", status: 2, return_date: "0000-00-00")
```

