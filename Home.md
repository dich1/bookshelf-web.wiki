# コマンド集
```
- コントローラーだけ作る
bin/rails g controller books index --skip-template-engine
- モデルとマイグレーションファイル作る
bin/rails g model book title:string image:string status:integer return_date:date 
bin/rails g model book_detail memo:text  
- マイグレート
bin/rake db:migrate
- マイグレート状態確認
bin/rake db:migrate:status
- 1つマイグレートを戻す
bin/rake db:rollback
```

