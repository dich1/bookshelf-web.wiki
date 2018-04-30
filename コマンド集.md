# コマンド集
```
## generate、destoroy系  
- 階層指定してコントローラーだけ(CRUDメソッドを含む)
bin/rails g scaffold_controller api::book --skip-template-engine --skip-helper --skip-jbuilder
bin/rails d scaffold_controller api::book --skip-template-engine --skip-helper --skip-jbuilder
- モデルとマイグレーションファイル
bin/rails g model book title:string image:string status:integer return_date:date
bin/rails d model book title:string image:string status:integer return_date:date
bin/rails g model book_detail memo:text
bin/rails d model book_detail memo:text  

## マイグレート系
- マイグレート
bin/rake db:migrate
- マイグレート状態確認
bin/rake db:migrate:status
- 1つマイグレートを戻す
bin/rake db:rollback

## ドキュメント生成系
brew install Graphviz(ER図、クラス図生成で必要)
gem install yard(クラス図生成で必要)
- ER図
bin/rake erd attributes=foreign_keys,primary_keys,content,timestamp filename=erd filetype=pdf
- クラス図
yard doc 
yard graph --full -f bookshelf.dot
dot -Tpng bookshelf.dot -o bookshelf.png
- ファイル
yardoc books_controller.rb

## コンソール系
- DB
bin/rails db
   - 終了
   ¥q
   - テーブル定義
   \d books
- rails
bin/rails c
   - データ改行(SELECTの結果を見易くする)
   ¥x
   - 終了
   quite
- カラム名取得
Book.column_names
BookDetail.column_names
- テストデータ作成
book = Book.new(title: "エンジニアリング組織論への招待", image: "360a814e-c694-4cc7-bfc4-cde8aba05c6e.jpg", status: 2, return_date: "0000-00-00")
book_detail = BookDetail.new(memo: "メモ情報")
- テストデータ保存
book.save
book_detail.save
- データ取得系
Book.all
Book_detail.all
Book.find(1)
Book.find_by(status: 2)
Book.first
Book.last
Book.where(status: 2).first
Book.where(status: 2).last
- データ削除系
book = Book.find(1)
book.destroy
Book.destroy_all
```

