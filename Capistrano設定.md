https://qiita.com/yu_0105/items/087055eaabfef022142f
https://qiita.com/areaz_/items/28692ce46a899291b85b
https://qiita.com/shizuma/items/2b2f873a0034839e47ce
https://qiita.com/naoki_mochizuki/items/657aca7531b8948d267b
https://qiita.com/tisk_jdb/items/61025d32862555846865

```
# secret.yml設定
bundle exec cap production deploy:cp_config_files

# 静的ファイルプリコンパイル 
bundle exec cap production deploy:assets:precompile

# デプロイ前確認
bundle exec cap production deploy:check --trace

# デプロイ
bundle exec cap production deploy --trace

# ミドルウェア設定変更時(TODO rakeに登録)
ssh　本番に接続
cd /var/www/bookshelf-web/current/
bundle exec puma -C config/puma.rb -d
bundle exec pumactl restart
```