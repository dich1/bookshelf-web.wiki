# URL対応表
|API名 | sinatra URL | sinatra body | rails URL | rails body |
----|----|----|----|---- 
| 本一覧取得 | get /api/books/ ?page= &status= |  | get /api/books/ |  |
| 本ステータス毎数取得 | get /api/books/count/ |  | get /api/books/count/ |  |
| 本登録 | post /api/book/ | title image status | post /api/books/ | title image status |
| 本更新 | put /api/book/ | id title image status |  |  |
| 本削除 | delete /api/book/ | id | delete /api/books/:id |  |
| 申請中更新 | put /api/book/petition/ | id |  |  |
| 貸出中更新 | put /api/book/reading/ | id |  |  |
| 保管中更新 | put /api/book/safekeeping/ | id |  |  |
| 返却日更新 | put /api/book/return-date/ | id return-date |  |  |
| 本詳細取得 | get /api/book/detail/ | id |  |  |
| 本詳細更新 | get /api/book/detail/ | id memo |  |  |